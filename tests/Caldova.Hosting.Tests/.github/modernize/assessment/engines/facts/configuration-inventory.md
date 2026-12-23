# Configuration & Externalized Settings Inventory

The assessed workspace uses .NET 10 project configuration, JSON fixtures, ASP.NET Core environment settings, Data Protection settings, and externally supplied SQL and authentication values.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| Test project | MSBuild project | Caldova.Hosting.Tests.csproj | Target framework, package references, project reference |
| Application project | MSBuild project | IaaS2PaaSWeb/Caldova-Asset-Manager.Website/Caldova-Asset-Manager.csproj | Runtime and application packages |
| Application settings | JSON | IaaS2PaaSWeb/Caldova-Asset-Manager.Website/appsettings.json | Base logging and empty connection settings |
| Hosting fixture | JSON | test-cases/testdata/configuration/hosting.json | Test origin, host, HTTPS, SQL, and provider flags |
| Expectations | JSON | test-cases/testdata/expectations/hosting.json | Health, asset, error, cookie, and SQL expectation values |
| Seed data | JSON | test-cases/testdata/seed-data/user.json | Test Identity user fixture |
| WebApplicationFactory settings | Environment dictionary | HostingPostMigrationIT.cs | Overrides configuration and environment per test |

No Spring, external Config Server, Kubernetes, Docker Compose, Vault, or Azure Key Vault source was found in this workspace.

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| Debug | MSBuild configuration default | Development compilation | Standard SDK build settings |
| Release | MSBuild configuration | Published/optimized build | Standard SDK build settings |
| Test | IsTestProject=true | xUnit integration test build | Mvc.Testing, EF InMemory, Test SDK |

No explicit custom MSBuild profile or conditional compilation symbol was found.

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Production | Default in hosting tests | appsettings.json plus test settings | Secure cookies, HSTS, HTTPS redirect, required SQL and key configuration |
| Development | WebApplicationFactory UseEnvironment | appsettings plus test settings | Request-based secure cookies and ephemeral Data Protection |
| App Service test variants | WEBSITE_INSTANCE_ID and HOME | Runtime dictionary | Durable key path under HOME |

## Properties Inventory

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| ConnectionStrings:DefaultConnectionString | Empty in appsettings | Production/Development test overrides | SQL configuration or SQLCONNSTR fallback |
| SQLCONNSTR_DefaultConnectionString | Null in tests | Production/Development | Environment-style fallback |
| AllowedHosts | "*" application; store.example.test fixture | Production test | appsettings or fixture |
| https_port | 443 fixture | Test | Hosting fixture |
| DataProtection:KeyPath | None; derived under HOME in App Service mode | Production test | Runtime setting or Azure environment |
| WEBSITE_INSTANCE_ID | Empty in normal test fixture | App Service variants | Runtime environment |
| HOME | Empty in normal test fixture | App Service variants | Runtime environment |
| Authentication:Facebook:Enabled | false | All test fixtures | Hosting fixture |
| Authentication:Google:Enabled | false | All test fixtures | Hosting fixture |
| Authentication:Microsoft:Enabled | false | All test fixtures | Hosting fixture |
| Authentication:Twitter:Enabled | false | All test fixtures | Hosting fixture |

The application also recognizes optional Authentication:<Provider>:ClientId and ClientSecret values. Logging keys for ASP.NET and EF Core are present in appsettings.

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| Caldova test host | .NET 10 web host; no heap flags or container limits | Not specified | One in-process WebApplicationFactory instance per test |
| Caldova web application | ASPNETCORE_ENVIRONMENT and Data Protection settings | Not specified | Not specified |

No JVM, container memory/CPU limit, K8s resource, or instance count configuration was found.

## Startup Dependency Chain

1. ASP.NET Core creates the web host.
2. SQL connection configuration must be present; startup rejects a missing connection.
3. In production outside App Service, Data Protection key configuration must be absolute or derived from HOME.
4. Optional authentication providers are validated only when enabled.
5. The host exposes static files, health, routing, session, authentication, authorization, SignalR, and controllers.

No Docker health probe or K8s readiness chain is configured in this workspace.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| ConnectionStrings:DefaultConnectionString | SQL credentials or connection string | [MASKED] |
| Authentication:<Provider>:ClientId | OAuth identifier | [MASKED] |
| Authentication:<Provider>:ClientSecret | OAuth secret | [MASKED] |
| DataProtection:KeyPath | Durable key storage location | [MASKED] or environment-derived path |
| Test seed user password | Test credential | [MASKED] |

### Secrets Provisioning Workflow

Secrets are supplied through external configuration or environment variables; no Key Vault, Vault, secret manager, or encrypted-property workflow is implemented in the assessed files. Production startup requires externally configured SQL connection state and Data Protection key storage. OAuth providers remain disabled unless enabled and their client identifiers/secrets are both present.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| Authentication:<Provider>:Enabled | false | Environment/configuration |
| ShowRecommendations | false | Hosting fixture |
| sale query filter | false | /api/products sale query parameter |

No feature-management framework or LaunchDarkly-style remote toggle was found.

## Framework & Runtime Versions

| Component | Version | Source |
|---|---:|---|
| Target .NET runtime | net10.0 | Test and web project files |
| Runtime framework patch | 10.0.13 | Caldova web project |
| ASP.NET Core Identity EF | 10.0.0 | Web project |
| EF Core SQL Server and InMemory | 10.0.0 | Project dependencies |
| ASP.NET Core Mvc.Testing | 10.0.0 | Test project |
| Newtonsoft.Json | 13.0.3 | Web project |
| System.Runtime.Caching | 10.0.0 | Web project |
| xUnit | 2.9.3 | Test project |
| Microsoft.NET.Test.Sdk | 17.14.1 | Test project |
