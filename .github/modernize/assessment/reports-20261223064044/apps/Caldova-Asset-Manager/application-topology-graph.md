# Topology Graph: Caldova-Asset-Manager

Analyzed 3 service(s) across 2 repositor(y/ies) for application "Caldova-Asset-Manager" on 2026-12-23 06:41 UTC.

## Services

```mermaid
flowchart TD
website["Caldova-Asset-Manager.Website\n(Frontend)"]
database["Caldova-Asset-Manager.Database\n(DataService)"]
hostingtests["Caldova.Hosting.Tests\n(Unknown)"]
hostingtests -->|"DirectReference"| website
```

## Service Details

| Service | Role | Language | Source Repository |
|---------|------|----------|------------------|
| Caldova-Asset-Manager.Website | Frontend | dotnet | Caldova-Asset-Manager.IaaS2PaaSWeb |
| Caldova-Asset-Manager.Database | DataService | sql | Caldova-Asset-Manager.IaaS2PaaSWeb |
| Caldova.Hosting.Tests | Unknown | dotnet | Caldova-Asset-Manager.tests.Caldova.Hosting.Tests |

## Service Dependencies

| Service | Depends On | Dependency Type | Evidence |
|---------|-----------|-----------------|----------|
| Caldova.Hosting.Tests | Caldova-Asset-Manager.Website | DirectReference | Caldova.Hosting.Tests.csproj: `<ProjectReference Include="..\..\IaaS2PaaSWeb\Caldova-Asset-Manager.Website\Caldova-Asset-Manager.csproj" />` |
