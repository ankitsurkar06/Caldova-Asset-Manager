# Dependency Map

Caldova Asset Manager declares 90 package entries across the active SDK-style project file and the retained legacy packages.config file. The application currently uses nine active PackageReference entries in a net10.0 project.

## Dependencies

```mermaid
flowchart LR
    App["Caldova Asset Manager"]

    subgraph Web["Web Frameworks"]
        Core["ASP.NET Core 10 Runtime"]
        IdentityCore["Identity EF Core 10.0.0"]
    end

    subgraph Data["Database and ORM"]
        EFSQL["EF Core SQL Server 10.0.0"]
    end

    subgraph Auth["Security"]
        Facebook["Facebook Authentication 10.0.0"]
        Google["Google Authentication 10.0.0"]
        MicrosoftAuth["Microsoft Authentication 10.0.0"]
        Twitter["Twitter Authentication 10.0.0"]
    end

    subgraph Util["Utilities"]
        Newtonsoft["Newtonsoft.Json 13.0.3"]
        RuntimeCache["System.Runtime.Caching 10.0.0"]
        Pkcs["System.Security.Cryptography.Pkcs 10.0.13"]
    end

    subgraph Legacy["Retained Legacy Package Set"]
        LegacyPackages["81 packages from packages.config"]
    end

    subgraph Secrets["External Secrets and Identity"]
        AzureIdentity["Azure Identity 1.11.4"]
        KeyVault["Azure Key Vault Secrets 4.6.0"]
        MSIdentity["Microsoft Identity Client 4.61.3"]
    end

    App -->|"web hosting"| Web
    App -->|"persistence"| Data
    App -->|"social sign-in"| Auth
    App -->|"JSON and runtime utilities"| Util
    App -.->|"not active in SDK project"| Legacy
    App -.->|"retained package set"| Secrets
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---:|---|---|
| Web Frameworks | 2 | ASP.NET Core 10 runtime, Microsoft.AspNetCore.Identity.EntityFrameworkCore 10.0.0 | Active modern web and identity hosting stack |
| Database / ORM | 1 | Microsoft.EntityFrameworkCore.SqlServer 10.0.0 | Active SQL Server data access |
| Security | 4 | Facebook, Google, Microsoft, and Twitter authentication 10.0.0 | Optional provider integrations configured at runtime |
| Utilities | 3 | Newtonsoft.Json 13.0.3, System.Runtime.Caching 10.0.0, System.Security.Cryptography.Pkcs 10.0.13 | JSON, caching, and package utility support |
| Secrets and Identity | 3 | Azure.Identity 1.11.4, Azure.Security.KeyVault.Secrets 4.6.0, Microsoft.Identity.Client 4.61.3 | Present in the retained legacy package set and referenced by Azure configuration code |
| Retained Legacy | 81 | ASP.NET MVC 5.2.3, EF6 6.5.1, OWIN, Unity, SignalR, Web API, Swashbuckle | Declared in packages.config but not active SDK-style PackageReference entries |

### Version & Compatibility Risks

The active project targets .NET 10 and uses EF Core and Identity packages at 10.0.0, a current and internally aligned modern stack. The 81-entry packages.config set is from the retained legacy ASP.NET MVC, .NET Framework, EF6, OWIN, Unity, SignalR, and Web API stack and is not included as active PackageReference content. Several of those declarations, including ASP.NET MVC 5.2.3 and ASP.NET Identity packages 2.2.1, require migration planning if any legacy source or package activation is restored.

### Notable Observations

- The repository contains a dual dependency state: nine active SDK-style packages for net10.0 and 81 retained packages.config declarations for the legacy application.
- EF Core 10 and Identity EF Core 10 replace legacy Entity Framework 6 usage at build time, although EF6 is still declared in packages.config.
- Azure.Identity, Azure Key Vault Secrets, Microsoft.Identity.Client, and Microsoft IdentityModel packages are relevant to external secret and authentication configuration.
- The active project has no declared test framework or test-package dependency.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| No test dependencies detected | - | Neither the active project file nor packages.config declares JUnit, xUnit, NUnit, MSTest, Moq, or another test framework |

Total test-scope dependencies: 0

No test dependencies detected. Test infrastructure is not declared by either package manifest.
