# Data Architecture & Persistence Layer

The data layer centers on one Entity Framework Core model over SQL Server, with ASP.NET Identity entities maintained in the same database. Persistence is handled through EF Core DbContext operations and a legacy SQL/schema migration set.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| Website | SQL Server | Development/host-supplied | Microsoft.EntityFrameworkCore.SqlServer / Microsoft.Data.SqlClient | External named connection or host environment override; no fallback destination is configured | EF Core migrations/model snapshot plus SQL deployment scripts |
| Website | SQL Server 2017 Web (Azure IaaS template) | Azure workshop deployment | SQL Server 2017, SQL port 1433 | `CaldovaAssetManagerDB` on the SQL VM; credentials are deployment parameters | SQL migration scripts downloaded and executed by the deployment custom-script/DSC extensions |
| Identity tables | SQL Server | All runtime profiles | EF Core SQL Server provider | Same database as application entities | EF Core model mapping plus legacy SQL DDL |

The database provider rejects a missing connection and requires an externally supplied SQL Server destination. The legacy environment configuration contains historical .NET Framework settings but is excluded from the ASP.NET Core project. EF schema behavior is model-driven; the repository includes a one-time SQL migration and post-deployment seed script rather than a separate runtime migration framework.

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| Catalog/store | Categories, Products | EF Core 10 | System.Runtime.Caching MemoryCache | Categories are loaded with products; product cache entries and invalidation are application-managed |
| Commerce/cart | CartItems, Orders, OrderDetails | EF Core 10 | Session-backed cart storage plus database cart rows | Checkout converts cart items to order details in one controller/context flow |
| Promotions/rainchecks | Rainchecks, Stores | EF Core 10 | None identified | Rainchecks reference products and issuing stores |
| Identity/accounts | AspNetUsers, AspNetRoles, AspNetUserClaims, AspNetUserLogins, AspNetUserRoles | EF Core Identity with LegacyUserStore | None identified | Legacy ASP.NET Identity 2 table shapes are preserved without schema replacement |

## Entity Model

The core persisted model contains catalog, commerce, promotion, and Identity entities. Relationships are mapped directly in `CaldovaAssetManagerContext`.

```mermaid
erDiagram
    Category ||--o{ Product : "contains"
    Product ||--o{ CartItem : "appears in"
    Product ||--o{ OrderDetail : "appears in"
    Product ||--o{ Raincheck : "has"
    Store ||--o{ Raincheck : "issues"
    Order ||--|{ OrderDetail : "contains"
    ApplicationUser ||--o{ AspNetUserClaim : "has"
    ApplicationUser }o--o{ AspNetRole : "assigned"
    ApplicationUser ||--o{ AspNetUserLogin : "has"

    Category {
        int CategoryId PK
        string Name
        string Description
        string ImageUrl
    }
    Product {
        int ProductId PK
        string SkuNumber
        int CategoryId FK
        int RecommendationId
        string Title
        decimal Price
        decimal SalePrice
        string Description
        datetime Created
        int Inventory
    }
    CartItem {
        int CartItemId PK
        string CartId
        int ProductId FK
        int Count
        datetime DateCreated
    }
    Order {
        int OrderId PK
        datetime OrderDate
        string Username
        string Name
        string Address
        string City
        string State
        string PostalCode
        string Country
        string Phone
        string Email
        decimal Total
    }
    OrderDetail {
        int OrderDetailId PK
        int OrderId FK
        int ProductId FK
        int Count
        decimal UnitPrice
    }
    Raincheck {
        int RaincheckId PK
        string Name
        int ProductId FK
        int Count
        double SalePrice
        int StoreId FK
    }
    Store {
        int StoreId PK
        string Name
    }
    ApplicationUser {
        string Id PK
        string Name
        string UserName
        string Email
        string PasswordHash
        string PhoneNumber
    }
    AspNetRole {
        string Id PK
        string Name
    }
    AspNetUserClaim {
        int Id PK
        string UserId FK
        string ClaimType
        string ClaimValue
    }
    AspNetUserLogin {
        string LoginProvider PK
        string ProviderKey PK
        string UserId PK "composite PK and FK to ApplicationUser"
    }
```

Entity definitions and model configuration are primarily in `Caldova-Asset-Manager.Website/Models/`. `CaldovaAssetManagerContext.cs` maps the business tables and identity compatibility columns, configures decimal precision, and adds a Raincheck-to-Store foreign key. Product navigation ignores `ProductDetailList`, because `ProductDetails` is persisted JSON text. EF operations use `SaveChangesAsync` or `SaveChanges`; no explicit `TransactionScope` or EF transaction annotation is present. Cart checkout performs sequential adds and saves through the EF context, while raincheck insertion saves immediately.

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| Catalog/store | `ICaldovaAssetManagerContext` / EF `DbSet<Product,Category>` | `Products.Where(...); Products.FirstOrDefaultAsync(...); Categories.Include("Products")`; `Products.Add/Remove` | Product filtering, category browsing, add/update/delete operations |
| Commerce/cart | `ShoppingCart` plus `ICaldovaAssetManagerContext` | `CartItems.SingleOrDefault(...)`; `GetCartItems()`; `GetCount()`; `GetTotal()`; `CreateOrder(Order)` | Cart retrieval, quantity aggregation, cart-to-order conversion |
| Commerce/orders | `IOrdersQuery` / `OrdersQuery` | `IndexHelperAsync(...)`; `FindOrderAsync(int)`; `GetOrderQuery(...)`; `FillOrderDetails(...)` | Date/user-filtered order searches and eager loading of order lines and products |
| Promotions/rainchecks | `IRaincheckQuery` / `RaincheckQuery` | `GetAllAsync()`; `FindAsync(int)`; `AddAsync(Raincheck)`; `FillRaincheckValuesAsync(...)` | Load, create, and aggregate rainchecks with product, category, and store references |
| Catalog search/recommendations | `IProductSearch` / `StringContainsProductSearch`; `IRecommendationEngine` | `SearchAsync(string)`; `GetRecommendationsAsync(string)` | Text search and external product-ID recommendation resolution |
| Identity/accounts | `LegacyUserStore` / `LegacyRoleStore` | Identity `IQueryableUserStore`, `IUserPasswordStore`, role lookup and create/update operations | Preserve the legacy Identity schema while using ASP.NET Identity APIs |

The base EF `DbSet` interfaces provide standard LINQ CRUD behavior, and custom repository classes are direct EF abstractions rather than separate persistence implementations. The notable bulk-style aggregation is in `OrdersQuery.FillOrderDetails`, which queries details and then products for a list of orders.

## Caching Strategy

| Layer | Cache/Region | Policy | Pattern and rationale |
|---|---|---|---|
| Catalog | `topselling`, `newarrivals`, `latestProduct`, `product_<id>` | 10-minute absolute or sliding expiration | In-memory read cache-aside for frequently read catalog data and newest/latest product presentation |
| Admin/catalog | `product_<id>`, `latestProduct` | 10-minute expiration plus explicit removal on create/update/delete | Cache invalidation keeps product detail and layout caches aligned with writes |
| Session | ASP.NET Core distributed memory cache and session store | Process-local distributed memory cache; no external store configured | Stores cart ID and essential session state; session data is not a database replacement |
| EF/query | None configured | No second-level/query cache identified | EF LINQ queries use the SQL database directly |

Caching is implemented with `System.Runtime.Caching.MemoryCache` for catalog pages and ASP.NET Core distributed memory cache for session infrastructure. No Redis, SQL cache, Entity Framework second-level cache, TTL profile, or clustered cache is configured.

## Data Ownership Boundaries

The application uses a logically shared SQL Server database for catalog, cart, order, raincheck, store, and Identity data; there is no database-per-service topology. All modules access the same `CaldovaAssetManagerContext`, with only `DbSet` ownership and controller/service responsibilities providing logical boundaries.

There is no documented cross-service REST data access. Modules aggregate data through direct DbSet queries and in-process interfaces. `OrdersQuery` performs a bulk order-detail lookup and then product lookups for display enrichment, rather than calling a separate service. Catalog and recommendation code also map external recommendation IDs back to `Products` in the shared database.

Writes are normally controller or context-local rather than CQRS-separated. The database remains the system of record; session memory holds transient cart identifiers and MemoryCache holds derived display data. Cache invalidation is best-effort and application-process-local.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification | Controls in Place |
|---|---|---|---|
| ApplicationUser / AspNetUsers | Name, username, email, password hash, phone number | PII and credentials | Password hashing and Identity stores; no field-level masking or application-level encryption-at-rest implementation is configured |
| Order | Name, address, city, state, postal code, country, phone, email, username | PII | Stored in SQL Server fields; no field-level masking or application-level encryption-at-rest implementation is identified |
| CartItem / OrderDetail | Cart identifier and product quantities | Low sensitivity / session/commercial data | Database storage; no additional masking |
| Product / Category / Store / Raincheck | Catalog and promotional fields | None detected | Normal catalog controls; no PII detected |

PII is present in user and order records. Source review found no database encryption-at-rest setting, data-masking configuration, or field-level access-control implementation in the application model; hosting/database-layer controls are deployment responsibilities outside the source model.
