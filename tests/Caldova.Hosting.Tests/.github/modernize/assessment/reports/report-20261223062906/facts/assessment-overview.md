# Assessment overview

The assessment covers the hosting test project, with referenced application code providing context.

## Supplementary documents

- [Architecture diagram](architecture-diagram.md) — components and their relationships.
- [Dependency map](dependency-map.md) — project and package dependencies.
- [API and service contracts](api-service-contracts.md) — endpoints and service communication.
- [Data architecture](data-architecture.md) — persistence and data models.
- [Configuration inventory](configuration-inventory.md) — configuration sources and settings.
- [Business workflows](business-workflows.md) — workflows exercised by the tests.

## Limitations

- The core analyzer reported that MSBuild was not found, so its project analysis may be incomplete.
- The CWE checks exclude test files; the assessed directory contains only test source files. Their results do not establish the security of the referenced application.
- The .NET upgrade assessment could not run because its required assessment tools were unavailable. The test project already targets .NET 10.
