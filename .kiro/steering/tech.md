# Tech Stack

## Runtime & Language

- **.NET 8** (LTS) — `net8.0` target framework
- **C# 12** with nullable reference types and implicit usings enabled
- **ASP.NET Core Minimal APIs** — no controllers, routes defined directly in `Program.cs`

## Libraries

| Package | Version | Purpose |
|---|---|---|
| Bogus | 35.5.1 | Fake data generation for mock notifications |
| Microsoft.AspNetCore.OpenApi | 8.0.7 | OpenAPI metadata for minimal API endpoints |
| Swashbuckle.AspNetCore | 6.4.0 | Swagger UI and OpenAPI spec generation |

## Build System

- **SDK**: `Microsoft.NET.Sdk.Web`
- **Solution file**: `ServerSideEvents.sln` (Visual Studio 17 format)
- **Project file**: `ServerSideEvents/ServerSideEvents.csproj`

## Common Commands

```bash
# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run the application (defaults to http://localhost:5059)
dotnet run --project ServerSideEvents

# Run with HTTPS profile
dotnet run --project ServerSideEvents --launch-profile https
```

## Development URLs

| Profile | URL |
|---|---|
| http | `http://localhost:5059` |
| https | `https://localhost:7095` |

Swagger UI is available at `/swagger` in Development mode.

## Code Style Conventions

- Minimal API style — all routing in `Program.cs`, no controller classes
- Services registered as singletons via `builder.Services.AddSingleton<T>()`
- `System.Text.Json` for JSON serialization (no Newtonsoft)
- Async streaming pattern: write directly to `HttpContext.Response.Body` with manual flush
