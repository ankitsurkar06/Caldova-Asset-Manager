# $(CaldovaPublishSiteName)

## Summary

| Metric | Value |
|--------|-------|
| Total Issues | 12 |
| Mandatory Blockers | 0 |
| Potential Issues | 8 |

## Component Information

| Property | Value |
|----------|-------|
| Language | C# |
| Frameworks | net10.0 |
| Build tools | MSBuild |

## Cloud Readiness Issues

| Issue Name | Criticality | Story Points | Occurrences |
|------------|-------------|--------------|-------------|
| Data caching is detected | Potential | 3 | [14](#Data_caching_is_detected) |
| Local application configuration detected | Potential | 1 | [4](#Local_application_configuration_detected) |
| SMTP connections detected | Potential | 3 | [4](#SMTP_connections_detected) |
| Access to external resources via HTTP is detected | Potential | 3 | [2](#Access_to_external_resources_via_HTTP_is_detected) |
| Explicit password-based credentials usage is detected | Potential | 3 | [2](#Explicit_password-based_credentials_usage_is_detected) |
| Connection string is detected | Potential | 3 | [1](#Connection_string_is_detected) |
| Local or network IO operations detected | Potential | 3 | [1](#Local_or_network_IO_operations_detected) |
| Hardcoded sensitive data detected | Optional | 3 | [29](#Hardcoded_sensitive_data_detected) |
| Potential duplex communication is detected | Optional | 3 | [3](#Potential_duplex_communication_is_detected) |
| Connection strings without configuration builders detected | Optional | 3 | [2](#Connection_strings_without_configuration_builders_detected) |
| Static content detected | Optional | 3 | [1](#Static_content_detected) |

### Issue Details

<details id="Data_caching_is_detected">
<summary><b>Data caching is detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Utils/LayoutDataAttribute.cs (line 20, col 36)`
- `Caldova-Asset-Manager.Website/Utils/LayoutDataAttribute.cs (line 16, col 25)`
- `Caldova-Asset-Manager.Website/Controllers/HomeController.cs (line 38, col 16)`
- `Caldova-Asset-Manager.Website/Controllers/HomeController.cs (line 31, col 16)`
- `Caldova-Asset-Manager.Website/Controllers/HomeController.cs (line 34, col 30)`
- `Caldova-Asset-Manager.Website/Controllers/HomeController.cs (line 27, col 37)`
- `Caldova-Asset-Manager.Website/Controllers/StoreController.cs (line 56, col 16)`
- `Caldova-Asset-Manager.Website/Controllers/StoreController.cs (line 51, col 26)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 98, col 20)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 132, col 16)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 104, col 16)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 206, col 16)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 178, col 16)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 92, col 26)`

</details>

<details id="Local_application_configuration_detected">
<summary><b>Local application configuration detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/appsettings.json`

</details>

<details id="SMTP_connections_detected">
<summary><b>SMTP connections detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 13, col 14)`
- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 13, col 31)`
- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 20, col 14)`
- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 20, col 32)`

</details>

<details id="Access_to_external_resources_via_HTTP_is_detected">
<summary><b>Access to external resources via HTTP is detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Utils/HttpClientWrapper.cs (line 7, col 21)`
- `Caldova-Asset-Manager.Website/Utils/HttpClientWrapper.cs (line 9, col 29)`

</details>

<details id="Explicit_password-based_credentials_usage_is_detected">
<summary><b>Explicit password-based credentials usage is detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 19, col 33)`
- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 19, col 37)`

</details>

<details id="Connection_string_is_detected">
<summary><b>Connection string is detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Web.Legacy.config`

</details>

<details id="Local_or_network_IO_operations_detected">
<summary><b>Local or network IO operations detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Program.cs (line 56, col 39)`

</details>

<details id="Hardcoded_sensitive_data_detected">
<summary><b>Hardcoded sensitive data detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Web.Legacy.config`
- `Caldova-Asset-Manager.Website/Program.cs (line 70, col 25)`
- `Caldova-Asset-Manager.Website/Controllers/ManageController.cs (line 22, col 53)`
- `Caldova-Asset-Manager.Website/Controllers/ManageController.cs (line 23, col 50)`
- `Caldova-Asset-Manager.Website/Controllers/AccountController.cs (line 83, col 54)`
- `Caldova-Asset-Manager.Website/Security/AccountMessageSender.cs (line 19, col 79)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 39, col 24)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 58, col 24)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 48, col 24)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 35, col 24)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 54, col 24)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 40, col 55)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 59, col 55)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 40, col 85)`
- `Caldova-Asset-Manager.Website/Models/ManageViewModels.cs (line 59, col 85)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 106, col 24)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 87, col 24)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 102, col 24)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 107, col 55)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 66, col 24)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 83, col 24)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 88, col 55)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 107, col 82)`
- `Caldova-Asset-Manager.Website/Models/AccountViewModels.cs (line 88, col 82)`

</details>

<details id="Potential_duplex_communication_is_detected">
<summary><b>Potential duplex communication is detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Hubs/AnnouncementHub.cs (line 4, col 31)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 23, col 25)`
- `Caldova-Asset-Manager.Website/Areas/Admin/Controllers/StoreManagerController.cs (line 25, col 75)`

</details>

<details id="Connection_strings_without_configuration_builders_detected">
<summary><b>Connection strings without configuration builders detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Web.Legacy.config`

</details>

<details id="Static_content_detected">
<summary><b>Static content detected</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Caldova-Asset-Manager.csproj`

</details>

## Security Issues

> **Note:** These issues were generated by AI and may contain inaccuracies or incomplete information. Please review carefully.

| Issue Name | Criticality | Story Points | Files |
|------------|-------------|--------------|-------|
| CWE-778: Insufficient Logging | Potential | 3 | [1](#CWE-778_Insufficient_Logging) |

### Security Issue Details

<details id="CWE-778_Insufficient_Logging">
<summary><b>CWE-778: Insufficient Logging</b> — affected files</summary>

- `Caldova-Asset-Manager.Website/Controllers/AccountController.cs`

</details>

---

## Codebase Insights

> **Note:** These documents are generated by AI and may contain inaccuracies or incomplete information. Please review carefully.

1. **[Architecture Diagram](facts/architecture-diagram.md)** — Understand the big picture: system layers and component relationships
2. **[Dependency Map](facts/dependency-map.md)** — Know what the project depends on and where the risks are
3. **[API & Service Contracts](facts/api-service-contracts.md)** — See how services communicate and what contracts they expose
4. **[Data Architecture](facts/data-architecture.md)** — Explore data models, storage, and data flow patterns
5. **[Configuration Inventory](facts/configuration-inventory.md)** — Review how the application is configured across environments
6. **[Business Workflows](facts/business-workflows.md)** — Trace end-to-end business processes and domain logic

[Share feedback](https://aka.ms/ghcp-appmod/feedback)
