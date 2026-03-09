# Conduit

**The open-source AI-to-AI bridge.**

Connect Claude, ChatGPT, Cursor, and any MCP client to your personal AI assistant — regardless of what model powers it.

## What This Is

An MCP server that bridges any MCP-compatible client to any AI assistant over HTTP. The existing MCP ecosystem connects Claude to services (Slack, GitHub, Jira). Conduit connects it to **another reasoning agent** — enabling cross-model collaboration, persistent external memory, and task delegation between AI systems.

## Quick Start

```bash
git clone https://github.com/havneco/conduit-mcp.git
cd conduit-mcp
cp .env.example .env
# Edit .env with your assistant's URL and API key
npm install && npm run build
npm start
```

## Tools

| Tool | Description |
|------|-------------|
| `query` | Ask your assistant anything — retrieve knowledge, get a second opinion |
| `delegate` | Hand off tasks for your assistant to process |
| `sync_context` | Pull your assistant's memory into the current session |
| `push_context` | Send new information back to your assistant |
| `status` | Health check — is your assistant online, what can it do |

## Configuration

Set environment variables in `.env`:

```env
ASSISTANT_URL=https://your-assistant.example.com
ASSISTANT_API_KEY=your-api-key-here
ASSISTANT_NAME=MyAssistant
```

For advanced API mapping, create `assistant.config.json` — see [`assistant.config.example.json`](./assistant.config.example.json).

## Architecture

Conduit uses an **adapter pattern**. The HTTP adapter works with any REST API out of the box. Write your own adapter to connect any assistant with any protocol.

```
MCP Client  →  Conduit (Bridge)  →  Your AI Assistant
Claude          Adapter Pattern      Any model, any host
ChatGPT         Config-driven        Gemini, GPT, Llama, etc.
Cursor          Open source          Deployed anywhere
```

## Fork & Customize

1. Implement the `AssistantAdapter` interface in `src/adapters/`
2. Map your API's endpoints and field names in `assistant.config.json`
3. Build and connect

## Supported Clients

Works with any MCP-compatible client: Claude Desktop, Claude Code, Claude.ai, Cursor, ChatGPT, Windsurf, and more.

## License

MIT — see [LICENSE](./LICENSE).

Built by [Sye White](https://github.com/havneco).
