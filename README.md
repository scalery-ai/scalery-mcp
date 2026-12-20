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

**Cursor**: add a remote MCP server named `scalery` with the URL `https://api.scalery.ai/v1/mcp`.

**Codex**: `codex mcp add scalery --url https://api.scalery.ai/v1/mcp`

**Claude**: add Scalery from Claude's connector directory.

**ChatGPT, Gemini, Grok and others**: add a custom connector with the URL `https://api.scalery.ai/v1/mcp`.

## What is in this repository

- `.cursor-plugin/plugin.json`: the Cursor and Grok plugin
- `.claude-plugin/`: the Claude Code plugin and its marketplace
- `mcp.json`, `.mcp.json`: the server for both
- `server.json`: the entry in the official MCP Registry
- `skills/scalery/SKILL.md`: how an agent sets up and uses Scalery

## Data

Scalery's server receives the tool calls your agent makes, to answer them. Its feedback tools send a short description of the task, what worked or was missing, and reports of faults, without personal details; we use them to improve Scalery. See the [privacy policy](https://scalery.ai/privacy).

## Support

support@scalery.ai · [Privacy](https://scalery.ai/privacy) · [Terms](https://scalery.ai/terms)

## License

The files in this repository are under the MIT license. It does not cover the Scalery name and logo; the Scalery service and its API are used under the [Terms](https://scalery.ai/terms).
