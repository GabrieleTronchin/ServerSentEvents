# Product Overview

Server-Sent Events (SSE) demo API built with .NET. It exposes a single streaming endpoint (`/SSE`) that pushes real-time notification messages to clients over a persistent HTTP connection using the `text/event-stream` content type.

The server generates fake notification data (title + message) via the Bogus library at a 5-second interval, simulating a real-time data feed. This is a learning/testing project, not a production service.

## Key Concepts

- **SSE protocol**: One-way server-to-client streaming over HTTP. The client opens a GET request and the server keeps the connection alive, writing `data:` frames as new events arrive.
- **Mock data**: All notification content is randomly generated. There is no database or external data source.
