# Core Business Workflows

The application supports an asset retail catalog, customer shopping carts and checkout, account administration, rainchecks, and restricted operational management. Its primary end-to-end process is browsing the catalog, modifying a session cart, submitting an authenticated order, and confirming the order.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| Product | Catalog | Sellable inventory item with price, inventory, and recommendation metadata | Belongs to Category; may appear in CartItems, OrderDetails, and Rainchecks |
| Category | Catalog | Groups products and supplies catalog navigation | Has many Products |
| CartItem | Shopping Cart | Quantity and product reference for a browser session cart | References Product and belongs to a cart session |
| ShoppingCart | Shopping Cart | Session-scoped cart aggregation and order conversion | Contains CartItems; creates Order and OrderDetails |
| Order | Sales | Customer purchase record and shipping/contact details | Has many OrderDetails; belongs to a username |
| OrderDetail | Sales | Purchased product, quantity, and price snapshot | References Product and belongs to Order |
| ApplicationUser | Identity | Customer identity and display name | Owns username-based orders |
| Raincheck | Promotions / Store Operations | Store-issued product hold or sale price for a customer | References Product and issuer Store |
| Store | Promotions / Store Operations | Issuing retail location | Has issued Rainchecks |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| Store and Search controllers | Catalog discovery | Product, Category | SQL catalog; optional recommendation engine |
| ShoppingCart controller | Shopping Cart | CartItem, ShoppingCart | SQL; session state |
| Checkout and Orders controllers | Sales | Order, OrderDetail | SQL; authenticated Identity principal |
| Account and Manage controllers | Identity | ApplicationUser | ASP.NET Identity stores; external login providers |
| Admin StoreManager/Customer/Orders/Raincheck | Operations administration | Product, Customer, Order, Raincheck, Store | SQL and Identity; role authorization |
| Recommendations controller | Recommendations | Product ID recommendations | Azure ML scoring service |

All contexts share the same SQL database and do not exchange domain events. The web application is the source for cart, order, and catalog operations, while Identity is the source for customer authentication and the Azure ML service supplies derived product IDs.

## Primary Workflows

### Workflow 1: Purchase from catalog

1. The customer browses a category or product details.
2. The customer opens the shopping cart or chooses `AddToCart/{id}`.
3. `ShoppingCart` creates or retrieves the session cart, increments an existing item or creates a new cart line, and saves it.
4. The cart view calculates item count and cost summary.
5. An authenticated customer opens checkout; the order form is initialized from the current user.
6. The customer submits the order. Validation and the fixed promotional-code check run before persistence.
7. The order is added, cart items are converted to order details using current product prices, and the cart is emptied.
8. The order is saved and the customer is redirected to order completion.
9. Completion verifies that the order's username matches the current principal before displaying it.

### Workflow 2: Search and retrieve products

The search entry point passes the query to the product-search implementation, which performs text matching and returns products. Without an enabled recommendation setting, the UI omits recommendation calls. When enabled, the recommendation workflow sends a product ID to Azure ML and resolves returned IDs back to catalog products.

### Workflow 3: Product and raincheck administration

Administrators in the Admin area manage products and store rainchecks. Product creation sets creation time and validates product model rules before saving. Editing retains the original creation timestamp. Removal first requires an explicit confirmation action, then deletes the product and redirects to the product list. Customer and order administration search associated records and enforce the Admin role at the area base controller.

### Workflow 4: Account registration and profile management

Anonymous account actions support registration, login, password recovery/reset, external login, and confirmation. Authenticated account management supports password and phone operations. Registration requires valid identity details and password confirmation rules.

## Cross-Service Data Flows

There is no cross-service gateway aggregation. The web application composes data locally:

- The cart composes `CartItem` records with their `Product` entities for display.
- Checkout composes the submitted `Order`, current cart `CartItem` records, and catalog `Product` prices into `OrderDetail` records.
- Order details are joined back to products for customer order review and cost calculation.
- The recommendation flow is a simple derived-data call: the recommendation controller asks the Azure ML service for product IDs, then queries SQL for matching `Product` records.
- If Azure ML is unavailable, no business fallback is implemented; recommendation rendering can fail or return no recommendations rather than degrading to a complete alternate ranking.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant Customer
    participant Web as "Web Application"
    participant Identity
    participant Cart as "Shopping Cart"
    participant Catalog as "Catalog"
    participant DB as "SQL Server"

    Customer->>Web: Add product to cart
    Web->>Catalog: Find product
    Catalog->>DB: Load product
    DB-->>Catalog: Product
    Catalog-->>Web: Product
    Web->>Cart: Add or increment item
    Cart->>DB: Save cart item
    DB-->>Cart: Saved cart state
    Cart-->>Customer: Updated cart

    Customer->>Web: Submit checkout and promo code
    Web->>Identity: Require customer identity
    Identity-->>Web: Authenticated username
    Web->>Web: Validate order fields and promo code
    alt Validation or Promo Code Fails
        Web-->>Customer: Re-render checkout with errors
    else Valid Checkout
        Web->>Cart: Convert cart to order
        Cart->>Catalog: Resolve current product prices
        Catalog->>DB: Load cart products
        DB-->>Catalog: Products
        Catalog-->>Cart: Product price snapshots
        Cart->>DB: Save order and order details
        Cart->>DB: Empty cart
        DB-->>Cart: Persisted purchase
        Cart-->>Web: Order ID
        Web-->>Customer: Redirect to order completion
    end

    Customer->>Web: View order completion
    Web->>DB: Find order for username
    DB-->>Web: Order or no match
    Web-->>Customer: Confirmed order or error
```

## Business Rules & Decision Logic

**Validation rules**

- Order fields require name, address, city, state, postal code, country, phone, and email. Postal code is between 5 and 10 characters, address is 3 to 70, and email must match the configured email pattern.
- Product create/edit requires a title and description, title length 2 to 160, price 0.01 to 500.00, optional sale price in the same range, and SKU number.
- Registration and reset passwords require at least 6 characters and matching confirmation passwords. Identity also requires unique email, 5-minute lockout, and 5 failed attempts before lockout.
- Account and checkout forms use antiforgery validation; checkout additionally rejects any promo code other than `FREE`.

**Decision logic and state transitions**

- Adding an existing product increments its cart quantity; adding a new product creates one cart line.
- Removing an item decrements quantity while count is greater than one, and deletes the cart line at quantity one.
- Checkout creates `OrderDetails` for every cart line and sets the order total from item count multiplied by current product price.
- After checkout, the cart is emptied.
- Order completion is visible only when the order username matches the authenticated user.
- Admin operations require the `Admin` role.
- Recommendations are disabled unless the feature setting is enabled.

**Business constraints and integrity**

- A cart is keyed by a GUID stored in session data.
- Order ownership is username-based.
- Order details preserve unit price at conversion time.
- Product editing preserves the original creation timestamp.
- No database transaction scope or saga is explicitly declared around checkout conversion and persistence; EF Core `SaveChangesAsync` commits the order/detail/cart changes together if called through the same context.
- No audit trail entities or compensating workflow are identified.
