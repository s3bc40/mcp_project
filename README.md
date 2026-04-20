# MCP: Build Rich-Context AI Apps with Anthropic

Code and exercises from the [DeepLearning.AI short course](https://learn.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic) on the **Model Context Protocol (MCP)**.

## About

This course covers how to build rich-context AI applications using MCP — Anthropic's open protocol for connecting AI models to external tools, data sources, and services. It walks through creating MCP servers and clients, and integrating them with Claude.

## Contents

| File | Description |
|------|-------------|
| `research_server.py` | MCP server exposing arXiv tools, topic resources, and search prompt |
| `mcp_chatbot.py` | MCP chatbot client connecting via SSE |
| `L4.ipynb` | Lesson 4 notebook |
| `server_config.json` | MCP server configuration |
| `papers/` | Cached paper data by topic |

## Setup

```bash
uv sync
```

## Running locally

The chatbot connects to `research_server.py` over SSE. Start both in separate terminals.

**Terminal 1 — start the research server:**

```bash
uv run research_server.py
# Server running at http://localhost:8000/sse
```

**Terminal 2 — start the chatbot:**

```bash
uv run mcp_chatbot.py
```

### Chatbot commands

| Input | Action |
|-------|--------|
| `@folders` | List available research topics |
| `@<topic>` | Browse cached papers for a topic |
| `/prompts` | List available MCP prompts |
| `/prompt <name> <arg=value>` | Execute a prompt |
| `quit` | Exit |

### MCP Inspector

The running server is also accessible via the MCP Inspector at `http://localhost:8000/sse`.
