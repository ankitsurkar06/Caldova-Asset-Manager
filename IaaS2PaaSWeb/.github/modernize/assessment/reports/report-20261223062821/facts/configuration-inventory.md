# Configuration & Externalized Settings Inventory

The application has a small primary ASP.NET Core configuration surface plus historical .NET Framework configuration and Azure Resource Manager deployment templates. Runtime secrets are designed to be externalized or managed through host overrides and Azure infrastructure parameters, with no inline credential value in application configuration for the active code path.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| ASP.NET Core appsettings | JSON | `Caldova-Asset-Manager.Website/appsettings.json` | Active defaults for image path, recommendations, delay, allowed hosts, and logging |
| Environment/configuration providers | Host environment and command-line | Web host; precedence supplied by ASP.NET Core | SQL, data protection, authentication, email, and recommendation settings are resolved externally |
| SQL connection environment override | Environment variable | `SQLCONNSTR_DefaultConnectionString` | Preferred SQL destination override in the active startup path |
| Legacy web configuration | XML | `Caldova-Asset-Manager.Website/Web.Legacy.config` | Historical .NET Framework settings; excluded from the active project and should not be treated as runtime configuration |
| Debug web transform | XML transform | `Caldova-Asset-Manager.Website/Web.Debug.config` | Historical/empty transform behavior; no active connection transform |
| Release web transform | XML transform | `Caldova-Asset-Manager.Website/Web.Release.config` | Removes compilation debug and enables remote-only custom errors |
| Current web configuration | XML | `Caldova-Asset-Manager.Website/Web.config` | Empty active placeholder |
| Azure ARM workshop template | JSON | `Environments/WorkshopEnv.json` | Orchestrates VNet, web VM, SQL VM, and development workstation |
| ARM parameter files | JSON | `Environments/*.parameters.json` and `Environments/nestedtemplates/*.parameters.json` | Supply deployment names and secret-capable parameters; values are not documented here |
| Nested ARM templates | JSON | `Environments/nestedtemplates/{vNet,WebSrv,SqlSrv,VsDevWorkstation}.json` | Define VM SKUs, networking, images, DSC/custom scripts, and secure parameters |
| SQL migration scripts | SQL | `Caldova-Asset-Manager.Database/Migrations/` and `Post-Deployment/` | Schema and seed/deployment scripts referenced by ARM deployment |
| External secret source | Azure Key Vault | Referenced only by excluded legacy code | `ExternalSecretConfiguration.cs` is excluded from the active `.csproj`; Azure Key Vault packages are legacy-only |
| External repository | GitHub repository URI | Workshop ARM `repoUri` default | Deployment template may clone repository material onto workshop infrastructure |

No Spring, Node.js, Docker Compose, Kubernetes, config-server, Vault, AWS, or Azure App Configuration source was found.

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| Debug | Visual Studio/MSBuild `Debug`, or solution configuration | Development compilation | ASP.NET Core .NET 10 SDK project; standard Debug build settings |
| Release | Visual Studio/MSBuild `Release`, or solution configuration | Production package/build and historical web transform | Removes `debug` compilation and sets remote-only custom errors in the legacy transform |
| `Environments.deployproj` | Solution deployment project invocation | Deploy Azure workshop infrastructure | Azure ARM nested deployment resources and DSC/custom-script extensions |
| Legacy historical project settings | Not active; files excluded by `.csproj` | Preserve migration context and old configuration references | .NET Framework 4.7.2 assembly settings and EF6-related references |

The active project has no Maven/Gradle or JavaScript build profile. The solution exposes only Debug and Release solution configurations.

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Development | `IHostEnvironment.IsDevelopment()` / `ASPNETCORE_ENVIRONMENT=Development` | `appsettings.json`; standard ASP.NET Core environment provider chain | Secure cookie policy follows the request; Data Protection key path may use a host-provided path or Azure App Service `HOME` |
| Production/other | Non-development environment | `appsettings.json` plus host environment values | HSTS/HTTPS exception handling enabled; Data Protection key path is required outside App Service |
| Azure App Service/workshop | `WEBSITE_INSTANCE_ID` or host environment | Host environment plus appsettings | Durable key storage can derive under `HOME/data/Caldova-Asset-Manager/keys` |
| Azure workshop IaaS | ARM deployment parameters | ARM outputs and VM configuration | SQL and web VMs are provisioned; SQL uses 1433 and web VM uses 80 in NSG rules |
| Legacy profile | `Web.Legacy.config` excluded from active project | Historical XML config | .NET Framework 4.7.2 and EF6 settings; not activated by the active .NET 10 project |

No `appsettings.Development.json`, `appsettings.Production.json`, launch profile, or explicit `ASPNETCORE_ENVIRONMENT` file is present. Profile composition is therefore standard ASP.NET Core host configuration with environment-variable overrides.

## Properties Inventory

### Active ASP.NET Core settings

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `ConnectionStrings:DefaultConnectionString` | Not configured | All | appsettings/environment/configuration provider |
| `SQLCONNSTR_DefaultConnectionString` | None | All, host override | Environment variable |
| `ImagePath` | `/Images` | All | `appsettings.json` |
| `ShowRecommendations` | `false` | All | `appsettings.json`; environment override supported |
| `SiteDelayMilliseconds` | `0` | All | `appsettings.json`; environment override supported; must be nonnegative |
| `AllowedHosts` | `*` | All | `appsettings.json` |
| `Logging:LogLevel:Default` | `Information` | All | `appsettings.json` |
| `Logging:LogLevel:Microsoft` | `Warning` | All | `appsettings.json` |
| `Logging:LogLevel:Microsoft.EntityFrameworkCore` | `Warning` | All | `appsettings.json` |
| `DataProtection:KeyPath` | None | Production/other | Host configuration |
| `WEBSITE_INSTANCE_ID` | None | Azure App Service | Host environment |
| `HOME` | Host-dependent | Azure App Service | Host environment |

### Authentication, recommendation, email, and legacy public settings

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `Authentication:<Provider>:Enabled` | `false` (legacy) | All | Host/configuration; provider = Facebook, Google, Microsoft, Twitter |
| `Authentication:<Provider>:ClientId` / `:Key` | None | Enabled provider | Host configuration |
| `Authentication:<Provider>:ClientSecret` | None | Enabled provider | Active `Program.cs` host/configuration value; provider = Facebook, Google, Microsoft, Twitter |
| `Authentication:<Provider>:SecretName` | None | Legacy only | Excluded legacy `Web.Legacy.config`; not read by the active application |
| `MachineLearning:ScoringEndpoint` | Historical public endpoint in legacy XML | When recommendations enabled | Host/configuration |
| `MachineLearning:ModelName` | `sampletest` (legacy) | When recommendations enabled | Host/configuration |
| `MachineLearning:AccountKey` | None | When recommendations enabled | External host configuration; [MASKED] |
| `Email:SmtpHost` | None | Account email delivery | Host configuration |
| `Email:SmtpPort` | `587` | Account email delivery | Host configuration |
| `Email:From` | None | Account email delivery | Host configuration |
| `Email:UserName` | None | Account email delivery | Host configuration |
| `Email:Password` | None | Account email delivery | Host environment/secret store; [MASKED] |
| `KeyVault.Uri` | None | Legacy only | Excluded legacy `ExternalSecretConfiguration.cs`; not read by active startup |
| `KeyVault.ManagedIdentityClientId` | None | Legacy only | Excluded legacy `ExternalSecretConfiguration.cs`; not read by active startup |
| `Keys:ApplicationInsights:InstrumentationKey` | [MASKED] in legacy XML | Legacy only | Legacy XML; active startup does not read it |

The legacy XML contains an Application Insights key-like value, which is represented as `[MASKED]` in this inventory and is not reproduced. ARM deployment parameters for administrator and database credentials are likewise masked.

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| Web application | ASP.NET Core .NET 10; no custom JVM or process heap flags | Hosted on `Standard_D2_v2` workshop VM; OS memory allocation not explicitly split | One web VM; no application scaling configuration |
| SQL Server | SQL Server 2017 Web on Windows Server 2016; no JVM options | Hosted on `Standard_D4_v3` workshop VM | One SQL VM |
| Development workstation | Visual Studio 2017 workshop workstation | Template VM size not explicitly shown in nested workstation template | One workstation VM |
| ARM deployment | PowerShell DSC/custom scripts; no JVM options | Per nested VM hardware profile | One of each named workshop VM |

No container memory/CPU limits, JVM heap settings, Kubernetes resources, or autoscaling instance counts are defined. The active startup sets an HTTP client timeout of 30 seconds; it does not set Key Vault network/retry values or define container launch arguments.

## Startup Dependency Chain

1. VNet deployment → completes before web, SQL, and workstation deployments.
2. Web server VM and SQL Server VM → start after the VNet.
3. SQL Server custom script/DSC → applies database schema and post-deployment data after SQL VM resource creation.
4. Development workstation → starts after VNet, web server, and SQL server deployments.
5. Web application startup → requires a valid external SQL connection configuration and a valid Data Protection key path outside development/Azure App Service behavior.
6. `/health` → registered once the application has built and middleware is configured; it reports process status and is anonymous.

No Docker `depends_on`, dockerize/TCP wait, Kubernetes readiness probe, or Spring startup retry is present. ARM dependencies use nested-deployment resource dependencies only. The application uses an HTTP health route but no separate liveness/readiness split.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `SQLCONNSTR_DefaultConnectionString` | SQL connection secret/string | Host environment or app configuration; [MASKED] |
| `AdminUserPassword` | Azure VM administrator password | ARM secureString parameter; [MASKED] |
| `dbUserPassword` | SQL database user password | ARM secureString parameter; [MASKED] |
| `_artifactsLocationSasToken` | ARM artifact storage SAS token | ARM secureString parameter; [MASKED] |
| `WebSrvAdminPassword` | Web VM administrator password | ARM secureString parameter; [MASKED] |
| `Authentication:<Provider>:ClientSecret` | External OAuth provider secret | Active host/configuration value; [MASKED] |
| `MachineLearning:AccountKey` | Recommendation service account credential | External host configuration; [MASKED] |
| `Email:Password` | SMTP credential | External host/secret store; [MASKED] |
| `KeyVault:*` and `*:SecretName` | Legacy Key Vault vault, identity, and secret-name references | Excluded legacy code/configuration; not runtime-active |
| Password reset/account passwords | User-provided credentials | ASP.NET Identity password hash storage; plaintext is not an application configuration setting |

### Secrets Provisioning Workflow

The deployment parameters are modeled as `secureString` values and passed only through ARM parameter/deployment expressions. The ARM SQL custom script receives the database user and password as deployment parameters for database setup. The web and SQL VM administrator passwords are supplied by the same secure parameter model. No public parameter file value is reproduced here.

For active application secrets, the host provides SQL and SMTP values through environment/configuration. Provider secrets are read directly by `Program.cs` from `Authentication:<Provider>:ClientSecret` and must be supplied by the host or active configuration provider. Provider public IDs are read from `Authentication:<Provider>:ClientId`. No active Key Vault lookup, managed identity credential, or secret-name resolution occurs. Azure Key Vault settings and `*:SecretName` references appear only in excluded legacy files and do not participate in the active runtime configuration chain. Password, account, and provider secrets should remain outside source control and application logs.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| `ShowRecommendations` | `false` | `appsettings.json` or external configuration; controls recommendation UI and HTTP client account-key requirements |
| `Authentication.Facebook.Enabled` | `false` | Host/legacy appSettings and provider section |
| `Authentication.Google.Enabled` | `false` | Host/legacy appSettings and provider section |
| `Authentication.Microsoft.Enabled` | `false` | Host/legacy appSettings and provider section |
| `Authentication.Twitter.Enabled` | `false` | Host/legacy appSettings and provider section |

Provider registration is conditional at startup; enabled providers require public client IDs/keys and secrets. No LaunchDarkly, Unleash, .NET Feature Management package, or A/B-testing framework is present.

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| .NET runtime/SDK target | `net10.0` | `Caldova-Asset-Manager.Website.csproj` |
| Runtime framework patch | `10.0.13` | `.csproj` `RuntimeFrameworkVersion` |
| ASP.NET Core Identity EF Core | `10.0.0` | `.csproj` |
| EF Core SQL Server | `10.0.0` | `.csproj` |
| Facebook authentication | `10.0.0` | `.csproj` |
| Google authentication | `10.0.0` | `.csproj` |
| Microsoft account authentication | `10.0.0` | `.csproj` |
| Twitter authentication | `10.0.0` | `.csproj` |
| Newtonsoft.Json | `13.0.3` | `.csproj` |
| System.Runtime.Caching | `10.0.0` | `.csproj` |
| Azure Core/Identity/Key Vault SDK | Azure package references are legacy-only | Excluded legacy source and `packages.config`; not referenced by the active `.csproj` |
| SQL Server workshop image | SQL Server 2017 on Windows Server 2016 | ARM nested SQL template |
| Web VM OS | Windows Server 2016 | ARM nested web template |
| Web VM SKU | `Standard_D2_v2` | ARM nested web template |
| SQL VM SKU | `Standard_D4_v3` | ARM nested SQL template |
| Legacy target framework | .NET Framework 4.7.2 | `Web.Legacy.config` |
| Build tool | Visual Studio/MSBuild solution format 12.00 / VS 15 | `.sln` and SDK-style `.csproj` |
