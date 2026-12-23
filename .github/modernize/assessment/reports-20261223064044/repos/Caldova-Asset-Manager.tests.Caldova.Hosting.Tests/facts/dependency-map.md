# Dependency Map

The hosting test project declares 5 direct dependencies, including 3 test-runtime packages and 2 application packages exercised through its project reference.

## Dependencies

```mermaid
flowchart LR
    App["Caldova.Hosting.Tests"]

    subgraph Web["Web Framework and Test Hosting"]
        MvcTesting["ASP.NET Core Mvc.Testing v10.0.0"]
    end
    subgraph DB["Database and ORM"]
        EFInMemory["EF Core InMemory v10.0.0"]
    end
    subgraph Util["Utilities"]
        TestSdk["Microsoft.NET.Test.Sdk v17.14.1"]
        ProjectRef["Referenced Caldova web application"]
    end

    App -->|"hosting"| MvcTesting
    App -->|"isolated database"| EFInMemory
    App -->|"test execution"| TestSdk
    App -->|"application under test"| ProjectRef
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---:|---|---|
| Web Framework and Test Hosting | 1 | Microsoft.AspNetCore.Mvc.Testing 10.0.0 | Creates in-process ASP.NET Core hosts |
| Database and ORM | 1 | Microsoft.EntityFrameworkCore.InMemory 10.0.0 | Replaces SQL Server in most tests |
| Test utilities | 3 | Microsoft.NET.Test.Sdk, xUnit, xUnit runner | Main test infrastructure |

The count above separates test-scoped infrastructure from runtime application dependencies.

### Version & Compatibility Risks

The test project targets .NET 10.0 and uses aligned 10.0.0 Microsoft packages, which is appropriate if the project and SDK remain synchronized. The xUnit runner is version 3.1.4 while the xUnit core library is 2.9.3; this is an allowed runner/core pairing but may warrant periodic compatibility verification.

### Notable Observations

- EF InMemory is used for isolation, while production is SQL Server-backed, so provider-specific behavior is not fully covered.
- The test project has a direct project reference to the web application, avoiding package publication as an integration boundary.
- Test dependencies are declared directly and the test-data directory is copied to the output directory.

## Test Dependencies

| Framework | Version | Notes |
|---|---:|---|
| Microsoft.AspNetCore.Mvc.Testing | 10.0.0 | Runtime integration-test hosting |
| Microsoft.EntityFrameworkCore.InMemory | 10.0.0 | Isolated EF data store |
| Microsoft.NET.Test.Sdk | 17.14.1 | Test discovery and execution |
| xUnit | 2.9.3 | Facts and theories |
| xUnit runner visualstudio | 3.1.4 | Visual Studio test adapter; private assets |

Total test-scope dependencies: 5

The suite provides web-host, HTTP, identity, cookie, Data Protection, and EF guard coverage. No explicit contract-testing or snapshot-testing package is declared.
