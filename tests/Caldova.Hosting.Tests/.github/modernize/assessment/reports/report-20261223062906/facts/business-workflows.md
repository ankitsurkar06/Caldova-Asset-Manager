# Core Business Workflows

The application supports an asset and store workflow covering catalog browsing, shopping cart management, authenticated purchasing, raincheck handling, account management, and administrative order operations.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| Product | Catalog | Sellable product with price and inventory data | Category, cart items, order details, rainchecks |
| Category | Catalog | Product grouping and merchandising category | Has products |
| CartItem | Shopping | A product quantity attached to a cart/session | Belongs to Product |
| Order | Checkout | Customer purchase with shipping and contact details | Has order details |
| OrderDetail | Checkout | Purchased product quantity and unit price | Links Order and Product |
| Raincheck | Promotions/Store | Deferred purchase opportunity | Links Product and issuing Store |
| Store | Promotions/Store | Physical or logical issuer of rainchecks | Issues rainchecks |
| ApplicationUser | Identity | Customer identity and authentication principal | Assigned Identity roles |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| Store and Search | Catalog | Product, Category | EF Core, product search |
| Shopping Cart | Cart | CartItem | EF Core, session, shipping tax calculator |
| Checkout and Orders | Sales | Order, OrderDetail | Identity, EF Core |
| Raincheck API | Promotions | Raincheck | EF Core query service |
| Account and Admin | Identity and Administration | ApplicationUser, role data | ASP.NET Identity, authorization |

These contexts remain within one application and share one EF Core context rather than independent services.

## Primary Workflows

### Workflow 1: Browse and Add to Cart

The shopper opens the store or shopping-cart page, identifies a product, and invokes add-to-cart. The cart resolves items against the current session, loads or creates the product-backed item, updates quantity, persists changes, and returns to the cart view.

Business rules include product existence, cart item quantity mutation, and cart cost calculation.

### Workflow 2: Authenticate and View Orders

The shopper requests login or a protected order page. Login emits an antiforgery token and posts credentials. Valid credentials create a secure Identity cookie and redirect to the requested order page; invalid credentials return the login page with an error and no Identity cookie.

Protected pages reject anonymous or unauthorized users and redirect to login.

### Workflow 3: Create and Review an Order

An authenticated user submits checkout details and cart contents. The checkout process creates order and order-detail data, calculates totals, and records customer delivery fields. Orders can later be filtered and reviewed through the order query workflow.

Business validation includes required shipping fields, postal/email/phone formats, unique email identity, password requirements, and account lockout after repeated failures.

### Workflow 4: Issue or Retrieve Rainchecks

The raincheck API lists rainchecks, retrieves one by ID, or creates a raincheck. Missing IDs return NotFound and invalid key values are rejected by range/argument checks.

## Cross-Service Data Flows

No microservice gateway or cross-service transaction exists. Within the monolith, cart, order, and raincheck workflows join Product records to aggregate line items or pricing. The application does not expose a gateway composition endpoint; data is loaded directly through EF Core. Test fixtures verify that protected and API flows fail predictably without a SQL server connection in isolated mode.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant Shopper
    participant Web as "Store Web"
    participant Auth as "Identity"
    participant Cart as "Cart Workflow"
    participant DB as "Database"

    Shopper->>Web: Browse or open cart
    Web->>Cart: Resolve session cart
    Cart->>DB: Load cart products
    DB-->>Cart: Cart and product records
    Cart-->>Web: Cart totals
    Web-->>Shopper: Shopping cart page

    Shopper->>Web: Submit checkout
    Web->>Auth: Require authenticated principal
    alt Authenticated
        Web->>Cart: Validate cart and shipping fields
        alt Validation passes
            Cart->>DB: Create Order and OrderDetails
            DB-->>Cart: Saved purchase
            Cart-->>Shopper: Order confirmation
        else Validation fails
            Cart-->>Shopper: Show corrected checkout form
        end
    else Anonymous
        Auth-->>Web: Login required
        Web-->>Shopper: Redirect to login
    end
```

## Business Rules & Decision Logic

**Business Rules**

- Product title, SKU, description, price, and inventory have required or range constraints.
- Order contact fields are required and constrained in length; email and phone fields use format validation.
- Product prices and cost summaries use decimal currency values with precision configured for persistence.
- ASP.NET Identity requires unique email addresses, a minimum password length, and applies account lockout after repeated failures.
- The cart stores item quantities and derives item counts and totals for the cart view.
- Administrator operations are restricted to users with the configured Admin role.

**Cross-Cutting Concerns**

- Checkout and cart mutations persist changes through EF Core; the test suite has no direct transaction coverage for distributed compensation.
- Production and test clients receive problem JSON instead of exposed SQL failure details.
- Telemetry traces and events record cart and server operations.
- Authorization is enforced for protected Account, Checkout, Orders, Manage, and Admin workflows.
