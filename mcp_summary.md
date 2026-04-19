# Model Context Protocol (MCP) — Architecture Summary

Source: https://modelcontextprotocol.io/docs/concepts/architecture

---

## Scope

The Model Context Protocol includes the following projects:

- **MCP Specification**: Outlines implementation requirements for clients and servers.
- **MCP SDKs**: SDKs for different programming languages that implement MCP.
- **MCP Development Tools**: Tools for developing MCP servers and clients (e.g., MCP Inspector).
- **MCP Reference Server Implementations**: Reference implementations of MCP servers.

---

## Concepts of MCP

### Participants

MCP follows a **client-server architecture** where an **MCP host** (an AI application like Claude Code or Claude Desktop) establishes connections to one or more **MCP servers**. The host creates one **MCP client** per server, and each client maintains a dedicated connection.

| Participant  | Role                                                                 |
|--------------|----------------------------------------------------------------------|
| **MCP Host** | The AI application that coordinates and manages one or more MCP clients |
| **MCP Client** | Maintains a connection to an MCP server; obtains context for the host |
| **MCP Server** | A program that provides context to MCP clients                     |

**Example**: Visual Studio Code (host) connects to the Sentry MCP server and the local filesystem server — each connection is managed by a separate MCP client instance.

MCP servers can run **locally** (via STDIO transport) or **remotely** (via Streamable HTTP transport).

---

### Layers

MCP is composed of two layers:

| Layer            | Description                                                                                     |
|------------------|-------------------------------------------------------------------------------------------------|
| **Data Layer**   | JSON-RPC based protocol for client-server communication: lifecycle, tools, resources, prompts   |
| **Transport Layer** | Communication mechanisms and channels: connection setup, message framing, authorization      |

The **data layer** is conceptually the *inner* layer; the **transport layer** is the *outer* layer.

#### Data Layer

Implements JSON-RPC 2.0 and includes:

- **Lifecycle Management**: Connection initialization, capability negotiation, and termination.
- **Server Features**: Tools, Resources, and Prompts.
- **Client Features**: Sampling, Elicitation, and Logging.
- **Utility Features**: Notifications and progress tracking.

#### Transport Layer

Manages communication channels and authentication. Two supported mechanisms:

| Transport             | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| **Stdio Transport**   | Uses standard input/output for local inter-process communication. No network overhead.        |
| **Streamable HTTP**   | Uses HTTP POST + optional SSE for streaming. Supports OAuth, bearer tokens, API keys, etc.   |

---

### Data Layer Protocol

#### Lifecycle Management

MCP requires lifecycle management to negotiate capabilities supported by both client and server. Key stages: **initialization → capability negotiation → termination**.

#### Primitives

MCP primitives define what clients and servers can offer each other.

**Server-side primitives** (exposed by servers):

| Primitive     | Description                                                                              |
|---------------|------------------------------------------------------------------------------------------|
| **Tools**     | Executable functions AI can invoke (e.g., file ops, API calls, DB queries)              |
| **Resources** | Data sources providing contextual information (e.g., file contents, DB records)         |
| **Prompts**   | Reusable templates for structuring LLM interactions (e.g., system prompts, few-shot)    |

Each primitive supports:
- Discovery: `*/list`
- Retrieval: `*/get`
- Execution (tools only): `tools/call`

**Client-side primitives** (exposed by clients):

| Primitive       | Description                                                                            |
|-----------------|----------------------------------------------------------------------------------------|
| **Sampling**    | Servers request LLM completions from the client (`sampling/complete`)                 |
| **Elicitation** | Servers request additional input from users (`elicitation/request`)                   |
| **Logging**     | Servers send log messages to clients for debugging/monitoring                          |

**Cross-cutting utility primitives**:

| Primitive              | Description                                                                       |
|------------------------|-----------------------------------------------------------------------------------|
| **Tasks** *(Experimental)* | Durable execution wrappers for deferred results & status tracking (batch ops, workflows) |

#### Notifications

Real-time JSON-RPC 2.0 notification messages (no response required) allow servers to inform clients of dynamic changes (e.g., tool list updates).

---

## Summary

MCP is a structured, layered protocol designed to connect AI applications (hosts) to context providers (servers) in a standardized way. It separates concerns cleanly across a **transport layer** and a **data layer**, with rich **primitives** enabling bidirectional communication between clients and servers.
