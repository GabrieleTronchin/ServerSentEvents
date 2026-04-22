# Implementation Plan: .NET 10 Upgrade and README Rewrite

## Overview

This plan covers upgrading the ServerSideEvents project from .NET 8 to .NET 10, updating all NuGet dependencies to their latest compatible versions, and completely rewriting the README.md with comprehensive documentation including Mermaid diagrams. Swashbuckle.AspNetCore is kept — no migration to Scalar or native OpenAPI.

## Tasks

- [x] 1. Upgrade project file to .NET 10 with updated dependencies
  - [x] 1.1 Update `ServerSideEvents/ServerSideEvents.csproj` target framework and package versions
    - Change `<TargetFramework>` from `net8.0` to `net10.0`
    - Update `Bogus` from 35.5.1 to 35.6.5
    - Update `Microsoft.AspNetCore.OpenApi` from 8.0.7 to 10.0.5
    - Update `Swashbuckle.AspNetCore` from 6.4.0 to 10.1.7
    - Do NOT change `<Nullable>enable</Nullable>` or `<ImplicitUsings>enable</ImplicitUsings>`
    - Do NOT add or remove any packages
    - _Requirements: 1.1, 1.2, 2.1, 2.2, 2.3, 2.4_

  - [x] 1.2 Verify the project builds successfully
    - Run `dotnet restore` followed by `dotnet build` on the solution
    - Confirm zero errors and zero warnings related to deprecated packages
    - Confirm that `Program.cs`, `NotificationMessage.cs`, `MoqDataRetrieverService.cs`, and `launchSettings.json` require NO changes
    - _Requirements: 1.2, 2.4, 3.1, 3.2_

- [x] 2. Checkpoint — Verify upgrade integrity
  - Ensure the build passes with zero errors, ask the user if questions arise.

- [x] 3. Rewrite README.md — Title, introduction, and real-time comparison
  - [x] 3.1 Write the title, badges, and introduction section
    - Add a main title identifying the project as a Server-Sent Events demo with .NET
    - Add shields.io badges for .NET version and project status
    - Write an introductory paragraph explaining the SSE protocol, unidirectional server-to-client communication, and the project purpose
    - Include a reference to the MDN documentation for SSE in context
    - _Requirements: 4.1, 4.2, 4.5, 12.1, 12.2_

  - [x] 3.2 Write the real-time solutions comparison and SSE justification sections
    - Present the three main real-time solutions: HTTP Polling, WebSocket/SignalR, and SSE
    - Briefly describe how each works with their trade-offs
    - Justify the choice of SSE for unidirectional scenarios, highlighting advantages over polling (lower overhead) and over WebSocket (simplicity)
    - _Requirements: 4.3, 4.4_

  - [x] 3.3 Write the features section
    - List the main capabilities: real-time streaming, mock data generation with Bogus, Swagger UI documentation
    - _Requirements: 4.6_

- [x] 4. Rewrite README.md — Architecture and flow diagrams
  - [x] 4.1 Write the architecture diagram section
    - Create an inline Mermaid `graph` diagram showing: Client, SSE Endpoint (`/SSE`), MoqDataRetrieverService, NotificationMessage, and Swagger UI
    - Show the direction of data flow from data generation to the client
    - _Requirements: 5.1, 5.2, 5.3_

  - [x] 4.2 Write the SSE request flow diagram section
    - Create an inline Mermaid `sequenceDiagram` illustrating: client connection, `text/event-stream` header setup, data generation loop, JSON serialization, sending to client, and disconnection via CancellationToken
    - Show the cyclic streaming behavior
    - _Requirements: 6.1, 6.2, 6.3_

- [x] 5. Rewrite README.md — Setup, structure, and testing
  - [x] 5.1 Write the prerequisites and quick start sections
    - List prerequisites: .NET 10 SDK and a compatible IDE
    - Provide exact commands: clone, restore, build, run
    - Include complete URLs for the http profile (`http://localhost:5059`) and https profile (`https://localhost:7095`)
    - Include the command to access Swagger UI and the SSE endpoint
    - _Requirements: 7.1, 7.2, 7.3_

  - [x] 5.2 Write the project structure section
    - Present the file and folder structure in ASCII tree format
    - Include a brief description of each file's role
    - _Requirements: 8.1, 8.2_

  - [x] 5.3 Write the testing section
    - Describe testing with curl (include a complete curl command example)
    - Describe testing with Postman: step-by-step flow (open Postman, create GET request, enter URL, send, observe updates)
    - Include the existing Postman screenshot (`./assets/postmanTest.png`) with an explanatory caption
    - Include an example of the JSON message format received from the SSE stream
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

- [x] 6. Rewrite README.md — Tech stack, limitations, and references
  - [x] 6.1 Write the technology stack section
    - Create a table with columns: technology name, version, and purpose
    - Include at minimum: .NET 10, ASP.NET Core Minimal APIs, Bogus 35.6.5, Microsoft.AspNetCore.OpenApi 10.0.5, Swashbuckle.AspNetCore 10.1.7
    - Reference Swagger UI (NOT Scalar) as the API documentation tool
    - _Requirements: 10.1, 10.2_

  - [x] 6.2 Write the limitations and best practices section
    - Document the browser concurrent connection limit (~6 per domain under HTTP/1.1)
    - Explain the impact on multi-tab usage
    - Indicate HTTP/2 multiplexing as the primary solution
    - Indicate WebSocket as the recommended alternative for high-concurrency or bidirectional scenarios
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_

  - [x] 6.3 Write the useful resources / references section
    - Include a link to the MDN documentation for Server-Sent Events
    - Include links to other relevant official documentation
    - _Requirements: 12.1, 12.2_

- [x] 7. Final checkpoint — Verify build and README completeness
  - Ensure the project still builds with zero errors after all changes
  - Verify the README contains all 14 required sections
  - Verify Mermaid diagram syntax is valid
  - Verify the Postman screenshot reference path is correct (`./assets/postmanTest.png`)
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- No source code changes are needed in `Program.cs`, `NotificationMessage.cs`, `MoqDataRetrieverService.cs`, or `launchSettings.json`
- Swashbuckle.AspNetCore is kept at version 10.1.7 — no migration to Scalar or native OpenAPI
- Property-based tests do not apply to this feature (configuration changes + documentation writing)
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation after the upgrade and after the full implementation
