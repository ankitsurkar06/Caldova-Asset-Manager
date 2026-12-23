# Architecture Diagram

Caldova Asset Manager is an ASP.NET Core 10 server-rendered commerce application with MVC views, REST-style API controllers, SignalR announcements, Entity Framework Core data access, and external identity and recommendation integrations.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
        Mobile["API Clients"]
    end

    subgraph Presentation["Presentation and API Layer - ASP.NET Core 10"]
        MVC["MVC Controllers and Razor Views"]
        API["REST API Controllers"]
        SignalR["SignalR Hub"]
        Middleware["Session Authentication Authorization Filters"]
    end

    subgraph Business["Application Services"]
        Catalog["Catalog Store and Search"]
        Orders["Orders and Rainchecks"]
        Cart["Shopping Cart and Checkout"]
        Account["Account and Identity Services"]
        Recommender["Azure ML Recommendation Engine"]
        Telemetry["Logging and Telemetry"]
    end

    subgraph Data["Data Access Layer"]
        EF["Entity Framework Core 10"]
        Context["Caldova Asset Manager DbContext"]
        Stores["Legacy Identity Stores"]
    end

    subgraph Storage["Data Storage"]
        SQL[("SQL Database")]
        Session[("Distributed Memory Cache")]
        ObjectCache[("System Runtime ObjectCache")]
    end

    subgraph External["External Services"]
        Social["Facebook Google Microsoft Twitter"]
        AzureML["Azure Machine Learning Endpoint"]
        HTTP["Outbound HTTP Services"]
    end

    subgraph Legacy["Retained Legacy Implementation - Not Compiled"]
        ExternalSecrets["ExternalSecretConfiguration"]
        LegacyKV["Azure Key Vault Packages"]
    end

    Browser -->|"HTTP page and form requests"| MVC
    Mobile -->|"HTTP API requests"| API
    Browser -->|"real-time announcements"| SignalR
    MVC --> Middleware
    API --> Middleware
    Middleware --> Catalog
    Middleware --> Orders
    Middleware --> Cart
    Middleware --> Account
    MVC --> Recommender
    Catalog --> EF
    Orders --> EF
    Cart --> EF
    Account --> Stores
    Recommender -->|"recommendation request"| HTTP
    HTTP -->|"JSON response"| AzureML
    EF --> Context -->|"SQL queries"| SQL
    Catalog -->|"product and catalog cache"| ObjectCache
    Session -.->|"session backing cache"| Middleware
    Account --> Social
    ExternalSecrets -.->|"source remains excluded"| LegacyKV
    Telemetry -.->|"application diagnostics"| MVC
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | ASP.NET Core MVC | 10.0 | Server-rendered web application and REST API endpoints |
| Real-time | ASP.NET Core SignalR | 10.0 | Announcement and real-time hub communication |
| Business | Coded application services | Project implementation | Catalog, cart, checkout, account, order, raincheck, search, and recommendation workflows |
| Identity | ASP.NET Core Identity | 10.0.0 | Authentication and user and role management |
| Data access | Entity Framework Core SQL Server | 10.0.0 | Relational persistence and existing schema mapping |
| Data storage | SQL database | External | Products, categories, users, orders, stores, cart items, and rainchecks |
| Cache | ASP.NET distributed memory cache | 10.0 | Session-state backing and in-process distributed-cache services |
| Object cache | System.Runtime.Caching MemoryCache | 10.0.0 | Active catalog, product, and layout cache entries |
| External AI | Azure ML HTTP integration | Configured externally | Frequently bought together recommendations |
| Retained legacy secrets | Azure Key Vault packages and ExternalSecretConfiguration source | Legacy only | Not compiled or active in the current SDK-style project |

### Data Storage & External Services

The application uses a SQL database through Entity Framework Core and Microsoft SQL Server. Session state uses ASP.NET Core distributed memory cache, while catalog and product data use the separate active System.Runtime.Caching.MemoryCache default object cache. Social authentication can use Facebook, Google, Microsoft, and Twitter providers. Recommendation requests are sent over HTTP to an Azure Machine Learning endpoint.

Azure Key Vault is not an active integration in the current architecture: ExternalSecretConfiguration.cs is excluded explicitly by the net10.0 csproj, and its Azure Core, Azure Identity, and Azure Key Vault Secrets packages exist only in retained legacy packages.config declarations. The excluded source and legacy package set are therefore retained implementation, not a compiled runtime dependency.

### Key Architectural Decisions

- ASP.NET Core dependency injection wires context, queries, product search, shipping calculation, recommendations, account messaging, HTTP clients, and telemetry into MVC and API components.
- Entity Framework Core maps to an existing SQL schema and includes compatibility mappings for a legacy ASP.NET Identity 2 identity schema.
- Active external configuration supplies database connection strings, authentication credentials, and recommendation settings rather than hard-coding them.
- System.Runtime.Caching.MemoryCache and ASP.NET Core distributed memory cache are separate active mechanisms: MemoryCache holds catalog and product objects, while the distributed memory cache is registered for session state.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        WebCtrls["MVC Controllers"]
        AdminCtrls["Admin Area Controllers"]
        ApiCtrls["REST API Controllers"]
        Views["Razor Views"]
        Hub["AnnouncementHub"]
    end

    subgraph Business["Business Logic"]
        OrdersSvc["OrdersQuery"]
        RainSvc["RaincheckQuery"]
        SearchSvc["StringContainsProductSearch"]
        ShippingSvc["DefaultShippingTaxCalculator"]
        RecommendSvc["Recommendation Engine"]
        AccountSvc["AccountMessageSender"]
        Telemetry["TelemetryProvider"]
    end

    subgraph DataAccess["Data Access"]
        DbContext["CaldovaAssetManagerContext"]
        ContextInterface["ICaldovaAssetManagerContext"]
        Entities["Domain Entities"]
        LegacyStores["Legacy User and Role Stores"]
    end

    subgraph Infrastructure["Infrastructure"]
        LayoutFilter["LayoutDataAttribute"]
        Identity["Identity and SignIn Managers"]
        HttpClient["HttpClientWrapper"]
        Session["Session and Memory Cache"]
        ObjectCache["System Runtime MemoryCache"]
        LegacySecrets["Retained ExternalSecretConfiguration"]
    end

    WebCtrls -->|"delegates workflows"| OrdersSvc
    WebCtrls -->|"searches and recommends"| SearchSvc
    WebCtrls -->|"sends account operations"| AccountSvc
    AdminCtrls -->|"uses admin workflows"| OrdersSvc
    AdminCtrls -->|"publishes announcements"| Hub
    ApiCtrls -->|"queries data"| ContextInterface
    WebCtrls -->|"renders"| Views
    WebCtrls -->|"applies layout data"| LayoutFilter
    OrdersSvc --> ContextInterface
    RainSvc --> ContextInterface
    SearchSvc --> Entities
    ShippingSvc -.->|"used during cart and checkout"| WebCtrls
    RecommendSvc --> HttpClient
    AccountSvc --> Identity
    Telemetry -.->|"records activity"| WebCtrls
    LayoutFilter -.->|"intercepts view results"| WebCtrls
    Identity --> LegacyStores
    LegacyStores --> DbContext
    ContextInterface -.->|"implemented by"| DbContext
    DbContext -->|"maps"| Entities
    Session -.->|"supports session state"| WebCtrls
    ObjectCache -.->|"caches catalog and product data"| WebCtrls
    LegacySecrets -.->|"excluded source not at runtime"| WebCtrls
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| Account, Checkout, Home, Manage, Orders, Recommendations, Search, ShoppingCart, and Store controllers | Presentation | MVC Controllers | Handle web pages, user actions, checkout, catalog, search, cart, recommendations, and account flows |
| Admin StoreManager, Customer, Orders, and Raincheck controllers | Presentation | Admin MVC Controllers | Provide administration for catalog, customers, orders, and rainchecks |
| Products and Raincheck API controllers | Presentation | API Controllers | Expose product and raincheck HTTP operations |
| Razor views and layouts | Presentation | Views | Render server-side user interfaces and shared layout data |
| AnnouncementHub | Presentation | SignalR Hub | Broadcast real-time announcements |
| OrdersQuery and RaincheckQuery | Business Logic | Query Services | Provide read-oriented order and raincheck operations |
| StringContainsProductSearch | Business Logic | Search Service | Search products by string matching |
| Recommendation Engine | Business Logic | Recommendation Services | Generate Azure ML-backed and fallback recommendations |
| DefaultShippingTaxCalculator | Business Logic | Calculation Service | Calculate shipping and tax values |
| AccountMessageSender | Business Logic | Account Service | Send account-related messages through configured providers |
| TelemetryProvider | Infrastructure | Telemetry Service | Send application diagnostics through the configured provider |
| CaldovaAssetManagerContext | Data Access | EF Core DbContext | Persist application entities and legacy ASP.NET Identity-compatible data |
| Domain entities | Data Access | EF Core Entities | Represent products, categories, orders, cart items, rainchecks, stores, and users |
| Legacy user and role stores | Data Access | Identity Stores | Adapt ASP.NET Core Identity to the existing Identity 2 schema |
| LayoutDataAttribute | Infrastructure | MVC Filter | Attach shared layout data to view results |
| HttpClientWrapper | Infrastructure | HTTP Client | Perform outbound recommendation and HTTP integrations |
| Session and memory cache | Infrastructure | State Services | Maintain session and distributed cache state |
| System.Runtime.Caching MemoryCache | Infrastructure | Object Cache | Cache catalog, product, and layout values; invalidate product entries on updates |
| ExternalSecretConfiguration | Retained legacy | Excluded Secret Service | Source and Azure Key Vault packages are not compiled by the active net10.0 project |
