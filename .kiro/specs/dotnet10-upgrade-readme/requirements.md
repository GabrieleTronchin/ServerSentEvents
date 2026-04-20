# Requirements Document

## Introduction

This document defines the requirements for upgrading the Server-Sent Events (SSE) project from .NET 8 to .NET 10, updating all NuGet dependencies to compatible versions, and completely rewriting the README.md file to make it more comprehensive, including diagrams and visual sections that help understand the architecture and behavior of the project.

## Glossary

- **Project**: The ServerSideEvents solution composed of the solution file `ServerSideEvents.sln` and the project `ServerSideEvents/ServerSideEvents.csproj`
- **Project_File**: The `ServerSideEvents.csproj` file that defines the target framework and NuGet dependencies
- **Target_Framework**: The .NET framework identifier specified in the `<TargetFramework>` tag of the Project_File (e.g., `net10.0`)
- **NuGet_Dependencies**: The packages referenced in the Project_File via `<PackageReference>` tags, currently Bogus, Microsoft.AspNetCore.OpenApi, and Swashbuckle.AspNetCore
- **README**: The `README.md` file in the repository root that documents the project
- **Architecture_Diagram**: A visual representation (in Mermaid format or image) illustrating the system components and their interactions
- **Flow_Diagram**: A visual representation (in Mermaid format or image) illustrating the execution flow of an SSE request
- **Build_Pipeline**: The Project compilation process via the `dotnet build` command
- **SSE_Endpoint**: The HTTP GET `/SSE` endpoint that provides the server-sent event stream
- **HTTP_Polling**: A real-time technique where the client sends periodic requests to the server to check for new data
- **WebSocket**: A bidirectional full-duplex communication protocol over a single TCP connection, also used via the SignalR library in the .NET ecosystem
- **SSE**: Server-Sent Events, a unidirectional server-to-client communication protocol over HTTP, based on the `text/event-stream` content type
- **Concurrent_Connection_Limit**: A browser restriction that limits approximately 6 simultaneous SSE connections per domain under the HTTP/1.1 protocol
- **HTTP/2**: A version of the HTTP protocol that supports multiplexing, allowing concurrent SSE connections beyond the HTTP/1.1 limit
- **MDN_Documentation**: The Mozilla Developer Network reference page for Server-Sent Events

## Requirements

### Requirement 1: Upgrade Target Framework to .NET 10

**User Story:** As a developer, I want the project to use .NET 10 as the target framework, so that I can benefit from the latest features, performance improvements, and long-term support.

#### Acceptance Criteria

1. WHEN the Project_File is updated, THE Build_Pipeline SHALL compile the Project with the `<TargetFramework>` tag set to `net10.0`
2. WHEN the Project is compiled with target `net10.0`, THE Build_Pipeline SHALL complete the compilation without errors
3. WHEN the Project is run after the upgrade, THE SSE_Endpoint SHALL respond to GET requests with content-type `text/event-stream` as in the previous version

### Requirement 2: Upgrade NuGet Dependencies

**User Story:** As a developer, I want all NuGet dependencies to be updated to the latest stable versions compatible with .NET 10, so that I have bug fixes, security patches, and guaranteed compatibility.

#### Acceptance Criteria

1. WHEN the NuGet_Dependencies are updated, THE Project_File SHALL reference the latest stable version of the Bogus package compatible with `net10.0`
2. WHEN the NuGet_Dependencies are updated, THE Project_File SHALL reference the latest stable version of the Microsoft.AspNetCore.OpenApi package compatible with `net10.0`
3. WHEN the NuGet_Dependencies are updated, THE Project_File SHALL reference the latest stable version of the Swashbuckle.AspNetCore package compatible with `net10.0`, or replace Swashbuckle with native ASP.NET Core OpenAPI support if Swashbuckle is no longer compatible
4. WHEN all NuGet_Dependencies are updated, THE Build_Pipeline SHALL complete the compilation without errors or warnings related to deprecated packages
5. IF a dependency does not have a version compatible with `net10.0`, THEN THE Project_File SHALL replace the dependency with an equivalent compatible alternative

### Requirement 3: Source Code Adaptation

**User Story:** As a developer, I want the source code to be adapted to use .NET 10 APIs and conventions, so that the project leverages new features and does not use deprecated APIs.

#### Acceptance Criteria

1. WHEN the Project is compiled with `net10.0`, THE Build_Pipeline SHALL produce zero warnings related to deprecated APIs
2. IF an API used in the source code has been deprecated in .NET 10, THEN THE Project SHALL replace the deprecated API with the recommended alternative from the official Microsoft documentation
3. WHEN the Project is run after adaptation, THE SSE_Endpoint SHALL generate and transmit notification messages in JSON format identical to the previous version

### Requirement 4: README Introduction Section

**User Story:** As a repository visitor, I want to find in the README a clear and complete description of the project that includes the context of available real-time solutions, so that I can immediately understand what the project does, what it is for, and why SSE is the appropriate choice.

#### Acceptance Criteria

1. THE README SHALL contain a main title that identifies the project as a Server-Sent Events demo with .NET
2. THE README SHALL contain an introductory paragraph that explains what the SSE protocol is, how unidirectional server-to-client communication works, and what the purpose of the project is
3. THE README SHALL contain a subsection that presents the three main solutions for real-time communication: HTTP_Polling, WebSocket (including SignalR), and SSE, briefly describing how each one works
4. THE README SHALL contain an explanation that justifies the choice of SSE as the appropriate solution for unidirectional server-to-client communication scenarios, highlighting the advantages over HTTP_Polling (lower overhead, no continuous polling) and over WebSocket (simplicity, sufficient when bidirectional communication is not needed)
5. THE README SHALL contain a list of badges or indicators showing the .NET version used and the project status
6. THE README SHALL contain a "Features" section that lists the main capabilities of the project (real-time streaming, mock data generation, Swagger documentation)

### Requirement 5: Architecture Diagram in the README

**User Story:** As a repository visitor, I want to see a diagram of the project architecture, so that I can visually understand how the components are organized and how they interact with each other.

#### Acceptance Criteria

1. THE README SHALL contain an Architecture_Diagram that shows the main components: Client, SSE_Endpoint, MoqDataRetrieverService, and NotificationMessage
2. THE Architecture_Diagram SHALL be in inline Mermaid format in the Markdown, so that it is rendered directly on GitHub
3. THE Architecture_Diagram SHALL show the direction of data flow from the data generation service to the client through the SSE endpoint

### Requirement 6: SSE Request Flow Diagram in the README

**User Story:** As a repository visitor, I want to see a sequence diagram that illustrates the flow of an SSE request, so that I can understand step by step what happens when a client connects.

#### Acceptance Criteria

1. THE README SHALL contain a Flow_Diagram that illustrates the sequence: client connection, `text/event-stream` header setup, data generation loop, JSON serialization, and sending to the client
2. THE Flow_Diagram SHALL be in inline Mermaid format in the Markdown, so that it is rendered directly on GitHub
3. THE Flow_Diagram SHALL show the cyclic streaming behavior until client disconnection via CancellationToken

### Requirement 7: Prerequisites and Quick Start Section in the README

**User Story:** As a developer cloning the repository, I want to find clear instructions on how to configure and start the project, so that I can run it locally without difficulty.

#### Acceptance Criteria

1. THE README SHALL contain a "Prerequisites" section that lists the necessary requirements: .NET 10 SDK and a compatible IDE
2. THE README SHALL contain a "Quick Start" section with the exact commands to clone the repository, restore dependencies, build, and run the project
3. THE README SHALL contain the commands to access Swagger UI and the SSE endpoint, including the complete URLs for the http and https profiles

### Requirement 8: Project Structure Section in the README

**User Story:** As a developer, I want to find in the README a description of the folder and file structure, so that I can quickly navigate the source code.

#### Acceptance Criteria

1. THE README SHALL contain a "Project Structure" section that lists all main files and folders with a brief description of each one's role
2. THE README SHALL present the structure in tree format for easier visual reading

### Requirement 9: Endpoint Testing Section in the README

**User Story:** As a developer, I want to find in the README detailed instructions on how to test the SSE endpoint with different tools, including a step-by-step flow for Postman, so that I can verify the project's functionality in a practical and immediate way.

#### Acceptance Criteria

1. THE README SHALL contain a "Testing" section that describes how to test the SSE endpoint using at least two methods: curl from the terminal and Postman
2. THE README SHALL include a complete curl command example to connect to the SSE endpoint
3. THE README SHALL include a subsection dedicated to Postman testing containing the following steps: open Postman, create a new GET request, enter the SSE endpoint URL, send the request, and observe real-time updates in the response
4. THE README SHALL include the existing Postman screenshot (`assets/postmanTest.png`) with an explanatory caption, positioned in the Postman subsection as a visual reference of the expected results
5. THE README SHALL include an example of the JSON message format received from the SSE stream

### Requirement 10: Technologies Used Section in the README

**User Story:** As a repository visitor, I want to see a summary of the technologies and libraries used, so that I can quickly evaluate the project's technology stack.

#### Acceptance Criteria

1. THE README SHALL contain a "Technology Stack" section that lists in table format: technology name, version, and purpose of use
2. THE README SHALL include in the table at least: .NET 10, ASP.NET Core Minimal APIs, Bogus, and the OpenAPI documentation system used

### Requirement 11: SSE Limitations and Best Practices Section in the README

**User Story:** As a developer, I want to find in the README a section that describes the known limitations of the SSE protocol and best practices to mitigate them, so that I can make informed architectural decisions when using SSE in my projects.

#### Acceptance Criteria

1. THE README SHALL contain a "Limitations and Best Practices" section dedicated to SSE protocol restrictions
2. THE README SHALL document the Concurrent_Connection_Limit, explaining that browsers can maintain approximately 6 simultaneous SSE connections per domain under HTTP/1.1
3. THE README SHALL explain the impact of the Concurrent_Connection_Limit on multi-tab usage, highlighting that multiple tabs open to the same domain share the limit and can exhaust available connections
4. THE README SHALL indicate HTTP/2 as the primary solution, explaining that HTTP/2 multiplexing allows overcoming the HTTP/1.1 concurrent connection limit
5. THE README SHALL indicate WebSocket as the recommended alternative for high-concurrency scenarios or those requiring bidirectional communication

### Requirement 12: MDN Documentation Reference in the README

**User Story:** As a developer, I want to find in the README a direct reference to the official MDN documentation on Server-Sent Events, so that I can dive deeper into the protocol and its technical specifications.

#### Acceptance Criteria

1. THE README SHALL contain a link to the MDN_Documentation for Server-Sent Events (MDN Web Docs page on the EventSource interface or the SSE guide)
2. THE README SHALL position the MDN_Documentation reference in a dedicated "Useful Resources" or "References" section, or in the README introduction section contextually with the SSE protocol explanation
