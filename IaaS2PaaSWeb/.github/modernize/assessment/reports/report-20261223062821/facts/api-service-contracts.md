# API & Service Communication Contracts

The project exposes a single ASP.NET web application with MVC pages and a small REST API surface, plus a SQL-backed persistence dependency and an optional HTTPS recommendation service. Communication is primarily synchronous; no message broker or gateway aggregation tier is implemented.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---:|---|---|
| Caldova-Asset-Manager web application | Not declared | API and UI | Serves MVC pages, account/admin workflows, REST APIs, and SignalR hub |
| SQL Server database | Not declared | Infrastructure / data | Stores catalog, cart, order, customer, and raincheck data |
| Azure Machine Learning scoring service | External HTTPS endpoint | External business service | Returns frequently-bought-together product IDs when recommendations are enabled |

The solution also contains an Azure Resource Manager deployment project, but it defines infrastructure rather than an independently running application service.

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| Web API | GET | `/api/products?sale={bool}` | Optional `sale` query parameter | Product collection |
| Web API | GET | `/api/products/{id}` | Integer path parameter | Product or 404 |
| Web API | GET | `/api/raincheck` | None | Raincheck collection |
| Web API | GET | `/api/raincheck/{id}` | Integer path parameter | Raincheck or 404 |
| Web API | POST | `/api/raincheck` | `Raincheck` JSON body | Integer raincheck ID |
| MVC application | GET | `/Search/Index?q={text}` | Query string | Search results view |
| MVC application | GET | `/Store/Index`, `/Store/Browse/{categoryId}`, `/Store/Details/{id}` | Category or product path/query values | Store views |
| MVC application | GET/POST | `/ShoppingCart/Index`, `/ShoppingCart/AddToCart/{id}` | Product ID path value | Cart view or redirect |
| MVC application | POST | `/ShoppingCart/RemoveFromCart/{id}` | Product ID and antiforgery token | JSON removal summary |
| MVC application | GET/POST | `/Checkout/AddressAndPayment` | `Order` form; promo code | Checkout view, validation response, or redirect |
| MVC application | GET | `/Checkout/Complete/{id}` | Order ID | Owned order view or error |
| MVC application | GET | `/Orders/Index`, `/Orders/Details/{id}` | Optional date/ID parameters | Authorized customer order views |
| MVC application | GET/POST | `/Account/*` account forms | Login, registration, password, external-login, verification view models | Redirect, view, or status |
| MVC application | GET/POST | `/Manage/*` account management forms | Password, phone, external-login view models | Redirect or view |
| MVC application | GET/POST | `/Recommendations/GetRecommendations?productId={id}` | Product ID | Partial recommendations view or empty result |
| Admin MVC | GET/POST | `/Admin/Customer/*` | Username/email/phone search and customer ID | Admin customer views |
| Admin MVC | GET/POST | `/Admin/Orders/*` | Username, dates, order ID | Admin order views |
| Admin MVC | GET/POST | `/Admin/Raincheck/*` | None or raincheck form data | Admin raincheck views |
| Admin MVC | GET/POST | `/Admin/StoreManager/*` | Product and product-ID parameters | Product CRUD views and redirects |

No URL/header/query API version is declared. Attribute routes use the API default conventional route for MVC APIs, and REST API classes use `/api/{controller}`.

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics |
|---|---|---|
| Web application | `GET /health` | None; returns running status |
| Web application | `/signalr` | None; SignalR hub transport |
| Web application | Legacy Swagger UI/documentation configuration | None declared |

Application telemetry records traces and events for cart and order operations. These are provider abstractions, with no Prometheus or health-check UI endpoint identified. Legacy Swashbuckle configuration exists but is excluded from the current `net10.0` project compile and is not a verified current runtime route.

## DTOs & Contracts

REST service-level contracts include `Product` and `Raincheck`; `Raincheck` is a request and response model, while `Product` is a response and also an admin/catalog mutation model. MVC contracts include `Order`, account view models, `ShoppingCartViewModel`, `ShoppingCartRemoveViewModel`, `OrderDetailsViewModel`, `OrdersModel`, `EditProductViewModel`, and related home/store models. They are service/UI models rather than gateway aggregation DTOs: no gateway composition type is present.

The project has no immutable C# record DTOs or frozen DTO classes. Swagger 2.0 generation is present only in legacy excluded configuration. JSON serialization uses System.Text.Json for MVC responses and Newtonsoft.Json for legacy Web API settings and Azure ML deserialization. Reference cycles are suppressed where configured.

## Communication Patterns

- **Synchronous REST:** The web application queries SQL Server through EF Core and calls the Azure ML scoring endpoint through `HttpClient` only when recommendations are enabled.
- **In-process calls:** MVC/API controllers call scoped repositories or utility services directly; no gRPC or message queue is present.
- **Resilience:** The Azure ML `HttpClient` has a 30-second timeout. No circuit breaker, retry, bulkhead, or fallback implementation is used in the current application. An excluded legacy external-secret client class contains Azure SDK retry settings, but it is not active in the modernized project.
- **External-service degradation:** Recommendation failure propagates or is logged at the HTTP call boundary; no explicit empty-recommendation fallback is implemented for exceptions.
- **Discovery and gateway:** SQL and external ML endpoints are configured URLs or connection strings, not service-discovery registrations. There is no API gateway or downstream aggregation.
- **Startup dependency:** The application requires a SQL connection string at startup and production configuration requires durable data-protection key storage.
- **Security:** Identity cookie authentication and role-based authorization protect checkout, orders, account management, and admin controllers. Account, login, and public store/search actions are anonymous as explicitly allowed. The application redirects HTTP to HTTPS in non-development environments and applies secure application-culture and anti-forgery cookie settings. Public REST endpoints have no authentication or authorization attributes. TLS is used for external Azure ML calls and HSTS/HTTPS redirection is enabled outside development.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| Caldova-Asset-Manager | ASP.NET Core MVC/API + SignalR | EF Core SQL Server | None | None | `/health` | In-memory/distributed memory session cache | Telemetry abstraction |
| SQL Server | None | SQL Server provider | None | None | None | None | None |
| Azure ML scoring | HTTPS REST external | None | Hardcoded configured URL | None | None | None | None |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Client
    participant Web as "Caldova Web"
    participant Auth as "Identity"
    participant Store as "Catalog and Cart"
    participant DB as "SQL Server"
    participant ML as "Azure ML"

    Client->>Web: GET or POST storefront request
    alt Recommendations Requested
        Web->>ML: GET scoring request
        ML-->>Web: Recommended product IDs
        alt ML Request Fails
            Web-->>Web: No explicit recommendation fallback
        end
    end
    Web->>Auth: Validate cookie and role where required
    Auth-->>Web: Principal or 401 403
    Web->>Store: Execute cart order or catalog operation
    Store->>DB: Query or save entities
    DB-->>Store: Entities or persistence result
    Store-->>Web: View model or JSON result
    Web-->>Client: 200 view JSON redirect or validation error
```
