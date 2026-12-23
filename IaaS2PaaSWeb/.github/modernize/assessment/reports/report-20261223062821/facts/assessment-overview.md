# Assessment Overview

- [Architecture diagram](architecture-diagram.md) — application layers and component relationships.
- [Dependency map](dependency-map.md) — project dependencies and their relationships.
- [API and service contracts](api-service-contracts.md) — endpoints and service communication.
- [Data architecture](data-architecture.md) — persistence, entities, and data flows.
- [Configuration inventory](configuration-inventory.md) — application settings and external configuration.
- [Business workflows](business-workflows.md) — principal user and business processes.

The core assessment reported that MSBuild was not found, so its findings may be incomplete. The .NET upgrade assessment could not run because its required assessment service was unavailable. The dependency scan covered the web project's direct and transitive NuGet packages; the deployment project is not a PackageReference project.

The security assessment is based on static review. Memory-safety rules were not applicable to the managed-code scan; no runtime testing was performed.
