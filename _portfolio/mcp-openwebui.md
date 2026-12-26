---
title: MCP tools in OpenWebUI
description: Giving a language model working math tools over the Model Context Protocol, then using them from a self-hosted chat interface.
thumbnail: /assets/images/mcp-openwebui/tool-in-action.webp
thumbnail_alt: A chat in OpenWebUI where the model calls a multiply tool and reports the exact result
period: June 2025
context: Personal project
stack: [Python, MCP SDK, LangGraph, mcpo, OpenWebUI, Docker]
links:
  - label: Write-up
    url: /blog/mcp-openwebui/
order: 4
---

On its own, gpt-4o-mini gets arithmetic on very large numbers wrong, so I gave it a calculator. I wrote a small server for the Model Context Protocol (MCP), a standard way to connect language models to outside tools, and then made it work in the OpenWebUI instance on my home server.

- **Tool server:** a Python program built on the MCP SDK, with one tool to add and one to multiply.
- **Agent:** a LangGraph loop, adapted from code I found on GitHub, in which gpt-4o-mini decides when to call the tools.
- **OpenWebUI:** mcpo, running in Docker, translates MCP into the OpenAPI format that OpenWebUI expects.
