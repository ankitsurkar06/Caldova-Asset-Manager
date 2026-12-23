# Data Architecture & Persistence Layer

The data layer contains a single EF Core context with commercial, cart, store, and ASP.NET Identity entities. The production provider is SQL Server, while hosting tests use EF InMemory.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| Caldova web app | SQL Server | Production/other | Microsoft.EntityFrameworkCore.SqlServer 10.0.0 | DefaultConnectionString or SQLCONNSTR_DefaultConnectionString; must be configured | EF migration files under Migrations |
| Hosting test host | EF InMemory | Production and Development test fixtures | EF Core InMemory 10.0.0 | Unique GUID database name | None; test-created model |
| Test SQL failure host | SQL Server configuration but intercepted | Production failSql fixture | SQL interceptor | Mocked; SQL connection opening is rejected | None |

The test fixture supplies a SQL-shaped configuration but normally removes registered DbContext options and adds EF InMemory. Development tests may use an ephemeral Data Protection provider.

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| Caldova web application | Products, Categories, Orders, OrderDetails, CartItems, Rainchecks, Stores, Identity tables | EF Core 10 | Distributed memory cache | Single application owns the model and shared relational database |
| Hosting test host | Same entities in isolated EF InMemory store | EF Core InMemory | Session cookie state only | No persistent test database |

## Entity Model

```mermaid
erDiagram
    Category ||--o{ Product : "contains"
    Product ||--o{ CartItem : "is in"
    Product ||--o{ OrderDetail : "is ordered as"
    Product ||--o{ Raincheck : "has"
    Store ||--o{ Raincheck : "issues"
    Order ||--o{ OrderDetail : "contains"
    ApplicationUser o{--o{ IdentityRole : "assigned"

    ApplicationUser {
        string Id PK
        string UserName UK
        string Email UK
        string Name
        string PasswordHash
        string SecurityStamp
    }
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
        string Title
        decimal Price
        decimal SalePrice
        string Description
        int Inventory
    }
    CartItem {
        int CartItemId PK
        string CartId
        int ProductId FK
        int Count
    }
    Order {
        int OrderId PK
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
        int ProductId FK
        int StoreId FK
        string Name
        int Count
        double SalePrice
    }
    Store {
        int StoreId PK
        string Name
    }
```

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| Store application | ICaldovaAssetManagerContext | DbSets for Products, Orders, CartItems, and others | Central EF data access surface |
| Store application | IOrdersQuery | IndexHelperAsync; FindOrderAsync | Filter order history and find an order |
| Store application | IRaincheckQuery | GetAllAsync; FindAsync; AddAsync | Read or create rainchecks |
| Store application | IProductSearch | Search contract | Locate products for store/search pages |
| Store application | IShippingTaxCalculator | CalculateCost | Compute cart/order cost summary |

Standard inherited EF CRUD operations are not repeated.

## Caching Strategy

The application registers ASP.NET Core distributed memory cache and session middleware. Session and authentication cookies are the configured state mechanism, while no explicit entity-level cache attributes or Redis provider were identified. EF data is not configured with a second-level cache. Shopping-cart and layout data are reconstructed from the database/session identity for each request.

## Data Ownership Boundaries

The monolith uses one logical SQL Server database and EF Core context. All bounded contexts share this store rather than database-per-service isolation. There is no microservice cross-store access; direct DbContext access is used inside the application and controllers. The SQL guard used by integration tests demonstrates an explicit prohibition on unexpected SQL access during in-memory operations.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification | Controls in Place |
|---|---|---|---|
| ApplicationUser | Email, identity and password hash | PII | ASP.NET Identity password hashing and secure cookies; no field-level masking documented |
| Order | Name, address, city, state, postal code, country, phone, email, username | PII | No field-level encryption or masking identified |
| CartItem | Session/cart identifier, product association | Low/session data | Session and antiforgery cookies are HttpOnly and environment-dependent SecurePolicy |
| Product, Category, Store, Raincheck | Commercial and operational fields | None or internal | No special classification controls identified |
