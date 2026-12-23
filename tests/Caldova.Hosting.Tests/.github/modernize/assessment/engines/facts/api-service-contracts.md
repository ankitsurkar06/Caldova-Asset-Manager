# API & Service Communication Contracts

The assessed monolithic web application exposes MVC pages, a small REST API, SignalR negotiation, and a health endpoint. Communication is synchronous HTTP for controllers and APIs, with SignalR for real-time sessions.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---:|---|---|
| Caldova web application | Configured HTTPS endpoint; tests use 443 | API and web layer | Store, account, admin, cart, checkout, REST API, health, and SignalR |

The test workspace is not independently deployed; it is an integration-test host over the referenced web project.

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| Products API | GET | /api/products?sale=false | Optional query boolean | Product collection |
| Products API | GET | /api/products/{id} | Path integer | Product or 404 |
| Raincheck API | GET | /api/raincheck | None | Raincheck collection |
| Raincheck API | GET | /api/raincheck/{id} | Path integer | Raincheck or 404 |
| Raincheck API | POST | /api/raincheck | Raincheck body | Created raincheck ID |
| Health | GET | /health | None | JSON status object |
| SignalR | POST | /signalr/negotiate?negotiateVersion=1 | Query integer | Negotiation response or error |
| Account | GET/POST | /Account/Login | Form and antiforgery token | Page or redirect |
| Store | GET | /Store | None | Store page |
| Shopping Cart | GET | /ShoppingCart | None | Cart page and session cookie |
| Orders | GET | /Orders | Authenticated cookie | Order history |
| Admin | GET | /Admin/Orders | Admin role and return URL | Page or login redirect |
| Checkout | GET/POST | /Checkout | Checkout form | Order creation flow |
| Static assets | GET | /Images/caldova-logo.svg; /favicon.svg; /favicon.ico | None | SVG or redirect |

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics |
|---|---|---|
| Caldova web application | /health | None in endpoint; JSON status running |
| Caldova web application | /signalr/negotiate | None |
| Caldova web application | /favicon.svg and /favicon.ico | None |
| Telemetry provider | No dedicated metrics endpoint | Custom cart and trace events |

## DTOs & Contracts

REST contracts use `Product` and `Raincheck` domain entities directly; no separate gateway DTO or aggregate response contract is present. MVC view models include `ShoppingCartViewModel`, `OrdersModel`, `OrderDetailsViewModel`, `ProductViewModel`, `EditProductViewModel`, and account/manage models. These are service-level presentation contracts rather than gateway-level compositions. None is marked as an immutable record. MVC JSON uses null property-naming preservation and ignores object-reference cycles; SignalR uses the default JSON protocol with property naming preserved.

No OpenAPI document or protobuf or GraphQL schema was identified.

## Communication Patterns

Communication is primarily synchronous method calls and HTTP/REST within one deployed application. EF Core performs synchronous or asynchronous database access. The HTTP client wrapper has a 30-second timeout, but no circuit breaker or retry policy is identified. No service discovery, API gateway, or load-balancing layer is present.

The API is not a multi-service gateway, so no downstream composition is implemented. Authentication is cookie-based through ASP.NET Identity; `/health` is anonymous, while Account, Checkout, Orders, Manage, and Admin areas use authorization attributes. Production redirects HTTP to HTTPS and adds HSTS. Development allows request-based cookie security.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| Caldova web application | MVC and REST | EF Core SQL Server | None | None | Custom health | Distributed memory | Custom telemetry only |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Client
    participant Web as "Caldova Web"
    participant Auth as "Identity"
    participant Cart as "Shopping Cart"
    participant Db as "Database"

    Client->>Web: GET /ShoppingCart
    Web->>Auth: Resolve session and identity
    Auth-->>Web: Anonymous or authenticated principal
    Web->>Cart: Load cart items
    Cart->>Db: Query CartItems and Products
    Db-->>Cart: Cart and product records
    Cart-->>Web: Cart view model
    Web-->>Client: 200 Shopping Cart page

    Client->>Web: POST /Account/Login
    Web->>Auth: Validate credentials
    alt Valid credentials
        Auth->>Db: Load Identity user
        Db-->>Auth: User record
        Auth-->>Web: Identity cookie
        Web-->>Client: Redirect /Orders
    else Invalid credentials
        Auth-->>Web: Login failure
        Web-->>Client: 200 login page with error
    end

    Client->>Web: GET /api/products
    Web->>Db: Query Products
    alt Database Available
        Db-->>Web: Products
        Web-->>Client: 200 Product collection
    else Database Failure
        Web-->>Client: 500 problem JSON
    end
```
