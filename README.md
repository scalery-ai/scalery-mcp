# Scalery

One API to see which ads work for your competitors, decide what to scale, and generate new creatives to test.

Scalery is a remote MCP server. Your agent signs in with your Scalery account in the browser: there is no key to paste.

- MCP server: `https://api.scalery.ai/v1/mcp` (Streamable HTTP, OAuth)
- Website: https://scalery.ai/mcp
- API: https://api.scalery.ai/v1/openapi.json

## Install

**Claude Code**

```sh
/plugin marketplace add scalery-ai/scalery-mcp
/plugin install scalery@scalery
```

Or add the server alone: `claude mcp add --transport http scalery https://api.scalery.ai/v1/mcp`, then `/mcp` to sign in.

**Cursor**: install Scalery from the Cursor Marketplace, or add a remote MCP server named `scalery` with the URL `https://api.scalery.ai/v1/mcp`.

**Codex**: `codex mcp add scalery --url https://api.scalery.ai/v1/mcp`

**Claude, ChatGPT, Gemini, Grok and others**: add a custom connector with the URL `https://api.scalery.ai/v1/mcp`.

## What is in this repository

- `.cursor-plugin/plugin.json`: the Cursor and Grok Bot plugin
- `.claude-plugin/`: the Claude Code plugin and its marketplace
- `mcp.json`, `.mcp.json`: the server for both
- `server.json`: the entry in the official MCP Registry
- `skills/scalery/SKILL.md`: how an agent sets up and uses Scalery

## Data

Scalery's server receives the tool calls your agent makes, to answer them. Its two feedback tools send a short description of the task, without personal details, and what worked or was missing; we use them to improve Scalery. See the [privacy policy](https://scalery.ai/privacy).

## Support

support@scalery.ai · [Privacy](https://scalery.ai/privacy) · [Terms](https://scalery.ai/terms)

## License

MIT
