# Chainlink MCP Server

MCP server for Chainlink. Agent-ready API for Chainlink.

Hosted at [chainlink.mcp.junct.dev/mcp](https://chainlink.mcp.junct.dev/mcp). Free to use. No auth. No API key required.

Part of [Junct](https://junct.dev) — the agent-readiness layer for the crypto stack.

## Quick Start

Add to your MCP client config (Claude Desktop, Cursor, Windsurf):

```json
{
  "mcpServers": {
    "chainlink": {
      "url": "https://chainlink.mcp.junct.dev/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## About

This MCP server is **deterministically generated** from the Chainlink API specification. Every tool maps 1:1 to a real API endpoint — no hallucinated endpoints, no phantom tools.

- **Protocol:** Chainlink
- **Endpoint:** `https://chainlink.mcp.junct.dev/mcp`
- **Transport:** Streamable HTTP
- **Auth:** None required
- **Documentation:** [chainlink.mcp.junct.dev/llms.txt](https://chainlink.mcp.junct.dev/llms.txt)
- **Server card:** [chainlink.mcp.junct.dev/.well-known/mcp/server.json](https://chainlink.mcp.junct.dev/.well-known/mcp/server.json)

## Links

- [Junct Dashboard](https://junct.dev/servers/chainlink)
- [llms.txt](https://chainlink.mcp.junct.dev/llms.txt)
- [agents.md](https://chainlink.mcp.junct.dev/agents.md)
- [OpenAPI spec](https://chainlink.mcp.junct.dev/openapi.json)

## Keywords

Chainlink, MCP server, DeFi, AI agent, agent-ready API, crypto tools, Model Context Protocol, hosted MCP
