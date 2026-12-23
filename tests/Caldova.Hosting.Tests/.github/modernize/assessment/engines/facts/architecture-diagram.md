# Architecture Diagram

This fact set assesses the .NET 10 hosting test workspace and its referenced Caldova Asset Manager web application. The evidence is primarily integration-test code plus the referenced application project.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client and Test Layer"]
        Browser["HTTP Test Client"]
        TestCases["xUnit Hosting Tests"]
    end
    subgraph Web["ASP.NET Core Web Application"]
        MVC["MVC and API Controllers"]
        Identity["ASP.NET Core Identity"]
        SignalR["Announcement SignalR Hub"]
        Session["Session and Antiforgery"]
    end
    subgraph Data["Data and Cache Layer"]
        EF["Entity Framework Core"]
        SQL[("SQL Server")]
        InMemory[("EF InMemory for Tests")]
        Cache[("Distributed Memory Cache")]
    end
    subgraph External["External Integrations"]
        Providers["Optional OAuth Providers"]
        DataProtection["Data Protection Key Store"]
        AzureML["Recommendation Service"]
    end

    Browser -->|"HTTPS requests"| MVC
    TestCases -->|"WebApplicationFactory"| MVC
    MVC --> Identity
    MVC --> Session
    MVC --> EF
    EF -->|"production SQL"| SQL
    EF -->|"isolated test data"| InMemory
    Identity -->|"cookie authentication"| Browser
    MVC -->|"session state"| Cache
    MVC --> SignalR
    Identity -->|"external login options"| Providers
    MVC -->|"persist and load keys"| DataProtection
    MVC -->|"recommendations"| AzureML
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---:|---|
| Test | .NET | 10.0 | Hosting integration test runtime |
| Test framework | xUnit | 2.9.3 | Test cases and theories |
| Test host | ASP.NET Core Mvc.Testing | 10.0.0 | In-process web application factory |
| Web | ASP.NET Core | 10.0.13 | MVC, API, authentication, and hosting |
| Data access | Entity Framework Core | 10.0.0 | SQL Server and in-memory test persistence |
| Identity | ASP.NET Core Identity EntityFrameworkCore | 10.0.0 | Accounts, roles, password and cookie authentication |
| Real-time | ASP.NET Core SignalR | 10.0 | WebSocket negotiation and announcements |
| JSON | Newtonsoft.Json | 13.0.3 | Legacy JSON serialization support |

### Data Storage & External Services

Production persistence uses SQL Server through Entity Framework Core. Hosting tests replace the DbContext with a unique EF InMemory database and may install a SQL connection interceptor to verify that no real SQL server is contacted. Session state is held in distributed memory, while Data Protection keys are persisted to a configured absolute key directory or Azure App Service HOME. Optional Facebook, Google, Microsoft, and Twitter authentication providers and an HTTP recommendation integration are external dependencies.

### Key Architectural Decisions

- `WebApplicationFactory<Program>` provides isolated integration-test hosts rather than a separate deployed test service.
- Production and development hosts share the same application entry point, while test configuration swaps persistence, Data Protection, environment, and forwarded-host behavior.
- The application combines MVC views, a small REST API, ASP.NET Identity, SignalR, and EF Core in a monolithic web project.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        Controllers["MVC Controllers"]
        Admin["Admin Controllers"]
        Api["API Controllers"]
        Hub["AnnouncementHub"]
    end
    subgraph Business["Business Logic"]
        Cart["ShoppingCart"]
        Queries["IOrdersQuery and IRaincheckQuery"]
        Search["Product Search"]
        Shipping["Shipping Tax Calculator"]
        Recommendations["Recommendation Engine"]
    end
    subgraph DataAccess["Data Access"]
        Context["CaldovaAssetManagerContext"]
        IdentityStores["Legacy Identity Stores"]
        EFModels["EF Core Entities"]
    end
    subgraph Infrastructure["Infrastructure and Cross-cutting"]
        Auth["Identity and Authorization"]
        Session["Session and Antiforgery"]
        DataProtection["Data Protection"]
        Telemetry["Telemetry Provider"]
        TestHost["HostingTestFactory"]
    end

    Controllers -->|"delegates business operations"| Cart
    Controllers -->|"queries"| Queries
    Admin -->|"manages products and orders"| Context
    Api -->|"queries and updates"| Context
    Api --> Queries
    Cart -->|"calculates totals"| Shipping
    Controllers -->|"searches products"| Search
    Controllers -->|"returns recommendations"| Recommendations
    Queries --> Context
    Cart --> Context
    Context --> EFModels
    IdentityStores --> Context
    Auth -.->|"protects"| Controllers
    Auth -.->|"protects"| Admin
    Session -.->|"wraps"| Presentation
    DataProtection -.->|"protects cookies and tokens"| Auth
    Telemetry -.->|"observes"| Cart
    TestHost -.->|"injects test services"| DataAccess
    TestHost -.->|"creates isolated host"| Presentation
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| MVC and API Controllers | Presentation | ASP.NET Core controllers | HTTP entry points for store, account, admin, cart, checkout, and APIs |
| AnnouncementHub | Presentation | SignalR hub | Negotiation and announcement channel |
| ShoppingCart | Business | Domain service/helper | Cart membership and item mutations |
| IOrdersQuery / IRaincheckQuery | Business | Query services | Filtered order and raincheck queries |
| CaldovaAssetManagerContext | Data Access | EF Core DbContext | Identity and commercial entity persistence |
| Legacy Identity Stores | Infrastructure | ASP.NET Identity stores | Preserve legacy identity table compatibility |
| HostingFactory | Test | WebApplicationFactory | Creates isolated Production or Development hosts |
| SqlConnectionGuard | Test | EF interceptor | Proves SQL is not contacted for test operations |
