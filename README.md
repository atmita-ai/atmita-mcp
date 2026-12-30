# Atmita MCP

Connect any AI to your [Atmita](https://www.atmita.com) personal agent over MCP. One connection gives the AI you already use a line to your agent — and through it, every account your agent is connected to: WhatsApp, email, calendar, and 100+ tools.

**Endpoint (remote, streamable HTTP):**

```
https://mcp.atmita.com/mcp
```

Auth is OAuth 2.1 (dynamic client registration + PKCE) — paste the URL, sign in with your Atmita account (Google, Apple, or email), approve, done. New to Atmita? The sign-in page creates your account on the spot.

## Tools

| Tool | What it does |
|---|---|
| `send_message` | Send a message to your Atmita agent. It runs a full agent turn in the background — the reply is also left for you on the Tasks page in Atmita (or filed silently, your caller's choice). |
| `get_result` | Poll the agent's reply for an earlier `send_message`. |
| `read_inbox` | Read the messages your Atmita agent left for this connection. |

The connection also serves your agent's own tools, Library and instructions, so the AI you connect can use them directly, on that AI's own model subscription. Every such call runs as you, through your agent's connected apps.

## Connect

- **claude.ai** — Settings → Connectors → Add custom connector → paste the URL.
- **Claude Code** — `claude mcp add --transport http -s user atmita https://mcp.atmita.com/mcp`, then `/mcp` → authenticate.
- **ChatGPT** — Settings → Apps → Advanced → Developer mode → add connector with the URL.
- **Cursor** — [Add to Cursor](https://cursor.com/en/install-mcp?name=atmita&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AuYXRtaXRhLmNvbS9tY3AifQ%3D%3D), or add `{"atmita": {"url": "https://mcp.atmita.com/mcp"}}` to `mcp.json`.
- **GitHub Copilot CLI** — `copilot mcp add --transport http atmita https://mcp.atmita.com/mcp`, then sign in to Atmita when Copilot connects.
- **Kiro** — [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=atmita&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.atmita.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D), then sign in to Atmita in the browser.
- **Gemini CLI** — `gemini extensions install https://github.com/atmita-ai/atmita-mcp`, then `/mcp auth atmita`.
- **Zapier** — add "MCP Client by Zapier" to a Zap, paste the URL, mark it as requiring OAuth.

## Requirements and limits

- An Atmita account. It is free to start.
- `send_message` runs your Atmita agent, which uses your Atmita credits. When the connected AI uses your agent's tools itself, it runs on its own model; only tools that run a paid service (such as cloud browser tasks, image and video generation, or transcription) use credits.
- A client that can sign in to a remote MCP server over OAuth in a browser. No API key is stored in this repo or in your client's config.

## Spec

Stateless streamable HTTP per MCP spec 2025-11-25. OAuth discovery: [`/.well-known/oauth-protected-resource/mcp`](https://mcp.atmita.com/.well-known/oauth-protected-resource/mcp). The server implementation lives in Atmita's main (private) codebase; this repo is its public front door.

This repo is also a plugin in the [Agent Plugins](https://agent-plugins.org) 1.0.0 format: `plugin.json` describes it and `mcp.json` declares the server. `gemini-extension.json` is the same connection for Gemini CLI.

## Privacy and support

- Privacy policy: [atmita.com/legal/privacy](https://www.atmita.com/legal/privacy)
- Terms of service: [atmita.com/legal/terms](https://www.atmita.com/legal/terms)
- Support: [support@atmita.com](mailto:support@atmita.com)

## License

The files in this repo (this README and the manifests) are under the [MIT License](LICENSE). The Atmita service and its code are not part of this repo and are not covered by it.
