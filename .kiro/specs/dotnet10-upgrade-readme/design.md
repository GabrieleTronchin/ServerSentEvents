# Design Document

## Overview

This document describes the technical design for upgrading the Server-Sent Events project from .NET 8 to .NET 10, updating all NuGet dependencies, and completely rewriting the README.md with Mermaid diagrams and comprehensive documentation.

The project is a single-project ASP.NET Core Minimal API solution that exposes an SSE endpoint (`/SSE`) for real-time streaming of notification messages generated via the Bogus library. The upgrade involves three main areas:

1. **Framework upgrade**: Migration from `net8.0` to `net10.0` in the project file
2. **Dependency updates**: Update Swashbuckle.AspNetCore, Bogus, and Microsoft.AspNetCore.OpenApi to the latest versions compatible with .NET 10
3. **README rewrite**: Creation of a comprehensive README with Mermaid diagrams, structured sections, real-time technology comparison, SSE limitations, and best practices

### Research Findings

- **.NET 10** was released in November 2025 as an LTS version (supported until November 2028). The target framework moniker is `net10.0`. ([Source: Microsoft DevBlogs](https://devblogs.microsoft.com/dotnet/announcing-dotnet-10/))
- **Swashbuckle.AspNetCore** was removed from the default ASP.NET Core project templates starting with .NET 9, but the package itself continues to be actively maintained. Version **10.1.7** is the latest stable release on NuGet and is fully compatible with .NET 10. The existing Swagger UI setup (`AddSwaggerGen`, `UseSwagger`, `UseSwaggerUI`) works without changes. ([Source: NuGet](https://www.nuget.org/packages/Swashbuckle.AspNetCore/))
- **Bogus** version 35.6.5 is the latest stable release, targeting .NET 6.0+ (compatible with .NET 10). ([Source: NuGet](https://www.nuget.org/packages/bogus))
- **Microsoft.AspNetCore.OpenApi** version 10.0.5 is available for `net10.0`. ([Source: NuGet](https://www.nuget.org/packages/microsoft.aspnetcore.openapi/))

## Architecture

The project architecture remains unchanged in structure: a single-project solution with the Minimal API pattern. The upgrade updates the underlying framework and package versions while preserving the existing Swashbuckle-based Swagger UI setup.

### Current Architecture (Pre-Upgrade)

```mermaid
graph LR
    Client["HTTP Client"] -->|GET /SSE| Program["Program.cs<br/>(Minimal API)"]
    Program --> Service["MoqDataRetrieverService"]
    Service --> Bogus["Bogus Library"]
    Program -->|Swagger UI| Swashbuckle["Swashbuckle.AspNetCore"]
```

### Post-Upgrade Architecture

```mermaid
graph LR
    Client["HTTP Client"] -->|GET /SSE| Program["Program.cs<br/>(Minimal API)"]
    Program --> Service["MoqDataRetrieverService"]
    Service --> Bogus["Bogus Library<br/>(35.6.5)"]
    Program -->|Swagger UI| Swashbuckle["Swashbuckle.AspNetCore<br/>(10.1.7)"]
    Program -->|OpenAPI metadata| OpenApi["Microsoft.AspNetCore.OpenApi<br/>(10.0.5)"]
```

### Design Decisions

1. **Keep Swashbuckle.AspNetCore**: Although Swashbuckle was removed from the default .NET 9+ project templates, the package itself is actively maintained and fully compatible with .NET 10 (version 10.1.7). The existing Swagger UI setup is preserved as-is, including `AddEndpointsApiExplorer()`, `AddSwaggerGen()`, `UseSwagger()`, and `UseSwaggerUI()`.

2. **Maintain Minimal API pattern**: The current pattern with routes defined in `Program.cs` is fully supported in .NET 10 and requires no structural changes.

3. **README with inline Mermaid diagrams**: Diagrams will use inline Mermaid format, rendered natively by GitHub without requiring additional external images.

4. **Modular README structure**: The README will be organized into well-defined sections to facilitate navigation and progressive understanding of the project.

## Components and Interfaces

### 1. Project File (`ServerSideEvents.csproj`)

**Required changes:**
- `<TargetFramework>` from `net8.0` to `net10.0`
- Update `Bogus` from 35.5.1 to 35.6.5
- Update `Microsoft.AspNetCore.OpenApi` from 8.0.7 to 10.0.5
- Update `Swashbuckle.AspNetCore` from 6.4.0 to 10.1.7

**Expected final state:**
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Bogus" Version="35.6.5" />
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.5" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="10.1.7" />
  </ItemGroup>
</Project>
```

### 2. Entry Point (`Program.cs`)

**No structural changes required.** The existing Swagger/Swashbuckle setup is fully compatible with .NET 10 when using Swashbuckle.AspNetCore 10.1.7. The file remains as-is:

```csharp
using ServerSideEvents;
using System.Text.Json;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddSingleton<MoqDataRetrieverService>();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.MapGet("/SSE", async (CancellationToken ct, MoqDataRetrieverService service, HttpContext ctx) =>
{
    ctx.Response.Headers.TryAdd("Content-Type", "text/event-stream");
    while (!ct.IsCancellationRequested)
    {
        var messages = service.GetNewMessages();
        foreach (var msg in messages)
        {
            await ctx.Response.WriteAsync($"data: ");
            await JsonSerializer.SerializeAsync(ctx.Response.Body, msg);
            await ctx.Response.WriteAsync($"\n\n");
            await ctx.Response.Body.FlushAsync();
        }
    }
})
.WithName("ServerSideEvents")
.WithOpenApi();

app.Run();
```

### 3. Data Model (`NotificationMessage.cs`)

No changes required. The POCO model is compatible with .NET 10 without modifications.

### 4. Mock Service (`MoqDataRetrieverService.cs`)

No structural changes required. Bogus 35.6.5 is backward compatible. The `Faker<T>` API used remains stable.

### 5. Launch Settings (`Properties/launchSettings.json`)

**No changes required.** The `launchUrl` remains `"swagger"` across all profiles (http, https, IIS Express), since Swagger UI is kept.

### 6. README.md

**Complete rewrite** with the following section structure:

1. **Title and Badges** — Project name, .NET 10 badge, project status
2. **Introduction** — SSE protocol explanation, unidirectional communication, project purpose
3. **Real-Time Solutions Comparison** — HTTP Polling vs WebSocket/SignalR vs SSE
4. **Why SSE** — Justification for the technology choice
5. **Features** — List of main capabilities
6. **Architecture Diagram** — Mermaid graph: components and data flow
7. **SSE Request Flow Diagram** — Mermaid sequence diagram of the request lifecycle
8. **Prerequisites** — .NET 10 SDK, compatible IDE
9. **Quick Start** — Clone, restore, build, run commands
10. **Project Structure** — ASCII tree view of files
11. **Testing** — curl + Postman with existing screenshot
12. **Technology Stack** — Table of technologies/versions/purpose (including Swashbuckle.AspNetCore for Swagger UI)
13. **Limitations and Best Practices** — Connection limits, HTTP/2, alternatives
14. **Useful Resources / References** — MDN link, official documentation

## Data Models

### NotificationMessage (unchanged)

```csharp
public class NotificationMessage
{
    public string Title { get; set; }
    public string Message { get; set; }
}
```

This model requires no changes. The `Title` and `Message` properties are serialized to JSON via `System.Text.Json` and sent as `data:` frames in the SSE stream.

### SSE Message Format (unchanged)

The SSE message format remains compliant with the `text/event-stream` standard:

```
data: {"Title":"...","Message":"..."}

```

Each message is prefixed with `data: `, followed by the serialized JSON of the `NotificationMessage`, and terminated by two newlines (`\n\n`).

### README Structure (new)

The README is a structured Markdown document. Its structure is defined by the design as follows:

| Section | Content Type | Requirement |
|---|---|---|
| Title + Badges | Text + shields.io images | Req. 4.1, 4.5 |
| Introduction | Prose + MDN link | Req. 4.2, 12.1, 12.2 |
| Real-Time Comparison | Comparative table/list | Req. 4.3, 4.4 |
| Features | Bullet list | Req. 4.6 |
| Architecture | Mermaid diagram (graph) | Req. 5.1, 5.2, 5.3 |
| SSE Flow | Mermaid diagram (sequence) | Req. 6.1, 6.2, 6.3 |
| Prerequisites | List | Req. 7.1 |
| Quick Start | Code blocks | Req. 7.2, 7.3 |
| Project Structure | ASCII tree | Req. 8.1, 8.2 |
| Testing | Text + code + image | Req. 9.1–9.5 |
| Technology Stack | Table | Req. 10.1, 10.2 |
| Limitations and Best Practices | Structured prose | Req. 11.1–11.5 |
| Useful Resources | Link list | Req. 12.1, 12.2 |

## Error Handling

### Post-Upgrade Compilation Errors

| Scenario | Probable Cause | Resolution Strategy |
|---|---|---|
| Deprecated APIs in .NET 10 | Methods removed or renamed | Consult the Microsoft migration guide and replace with recommended alternatives |
| NuGet package incompatibility | Version not compatible with `net10.0` | Search for the compatible version on NuGet.org or replace with an alternative package |
| Swashbuckle version mismatch | Old Swashbuckle version incompatible with .NET 10 | Update to Swashbuckle.AspNetCore 10.1.7 which supports .NET 10 |
| Nullable reference type warnings | Stricter rules in .NET 10 | Add appropriate nullable annotations or suppress specific warnings |

### Runtime Errors

| Scenario | Probable Cause | Resolution Strategy |
|---|---|---|
| `/SSE` endpoint not responding | Error in service registration or routing | Verify that `MoqDataRetrieverService` is registered and the endpoint is mapped |
| Swagger UI not accessible | Incorrect middleware configuration or missing package | Verify that `UseSwagger()` and `UseSwaggerUI()` are called within the Development block and Swashbuckle.AspNetCore 10.1.7 is referenced |
| JSON serialization error | Changes in `System.Text.Json` between .NET 8 and 10 | Verify serialization options compatibility |

### README Errors

| Scenario | Probable Cause | Resolution Strategy |
|---|---|---|
| Mermaid diagrams not rendering | Invalid Mermaid syntax | Validate syntax with the Mermaid live editor before committing |
| Screenshot not displaying | Incorrect relative path | Verify that the path `./assets/postmanTest.png` is correct |
| Badges not displaying | Incorrect shields.io URL | Test badge URLs in a Markdown preview |

## Testing Strategy

### Why Property-Based Tests Do NOT Apply

This feature primarily involves:
- **Configuration changes** (.csproj file, target framework, package versions)
- **Dependency version updates** (Swashbuckle, Bogus, Microsoft.AspNetCore.OpenApi)
- **Documentation writing** (Markdown content for the README)

None of these activities involve pure functions with variable input/output behavior, parsers, serializers, data transformations, or algorithms. The acceptance criteria verify build success, correct file content, and documentation structure — all verifiable with example-based tests or smoke tests. Property-based testing is not appropriate here.

### Testing Approach

#### 1. Smoke Tests — Build and Startup

- **Build verification**: Run `dotnet build` after the upgrade and verify zero errors
- **Startup verification**: Run `dotnet run` and verify the application starts correctly
- **SSE endpoint verification**: Send a GET request to `/SSE` and verify the content-type is `text/event-stream` and JSON data is received
- **Swagger UI verification**: Access `/swagger` in Development mode and verify the Swagger UI is accessible and displays the SSE endpoint

#### 2. Example-Based Tests — File Content

- **Verify .csproj**: Check that `<TargetFramework>` is `net10.0`, Swashbuckle.AspNetCore is updated to 10.1.7, Bogus to 35.6.5, and Microsoft.AspNetCore.OpenApi to 10.0.5
- **Verify Program.cs**: Check that the existing Swashbuckle setup (`AddEndpointsApiExplorer`, `AddSwaggerGen`, `UseSwagger`, `UseSwaggerUI`) is preserved
- **Verify launchSettings.json**: Check that `launchUrl` remains `"swagger"` across all profiles

#### 3. Example-Based Tests — README Content

- **Verify structure**: Check for the presence of all required sections (title, introduction, diagrams, prerequisites, quick start, project structure, testing, technology stack, limitations, references)
- **Verify Mermaid diagrams**: Check for the presence of ` ```mermaid ` blocks with valid syntax
- **Verify links**: Check for the presence of the MDN link and resource references
- **Verify screenshot**: Check that the Postman image reference is present and correct (`./assets/postmanTest.png`)
- **Verify tables**: Check for the presence of tables (real-time comparison, technology stack)
- **Verify badges**: Check for the presence of .NET version and project status badges
- **Verify commands**: Check for the presence of clone, restore, build, run, and curl commands
- **Verify URLs**: Check that `http://localhost:5059` and `https://localhost:7095` URLs are present
- **Verify Swagger references**: Check that the README references Swagger UI (not Scalar) in the features, technology stack, and quick start sections

#### 4. Manual Verification

- **Mermaid rendering**: Visually verify that Mermaid diagrams render correctly on GitHub
- **README navigability**: Verify that the README structure is clear and easy to navigate
- **Swagger UI**: Visually verify that the Swagger UI works correctly at `/swagger` and displays the SSE endpoint
- **End-to-end SSE flow**: Manually verify with curl or Postman that the SSE stream works as before the upgrade
