# Project Structure

```
ServerSideEvents.sln              # Solution file (single project)
ServerSideEvents/                 # Main web API project
├── Program.cs                    # Application entry point, DI setup, and all route definitions
├── NotificationMessage.cs        # Data model for SSE notification payloads
├── MoqDataRetrieverService.cs    # Singleton service that generates fake notification data via Bogus
├── ServerSideEvents.csproj       # Project file (.NET 8 Web SDK)
├── ServerSideEvents.http         # HTTP request file for quick endpoint testing
├── Properties/
│   └── launchSettings.json       # Dev server profiles (http, https, IIS Express)
├── appsettings.json              # Base application configuration
└── appsettings.Development.json  # Development-specific overrides
assets/                           # Static assets (screenshots for README)
```

## Architecture Notes

- **Single-project solution** — no class libraries, test projects, or shared projects
- **Flat file layout** — all source files sit directly in the `ServerSideEvents/` folder, no subdirectories for models or services
- **Minimal API pattern** — `Program.cs` is the sole routing file. New endpoints go there.
- **Service layer** — business/data logic lives in dedicated service classes (e.g., `MoqDataRetrieverService`) registered in DI, not inline in route handlers
- **One model per file** — `NotificationMessage.cs` defines a single POCO. Follow this convention for new models.
