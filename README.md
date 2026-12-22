# Yobi plugins

Connect your AI app to [Yobi](https://agents.yib.io): read and reply to your team chat, files, forms and meetings.

Every package here points at the same remote MCP server, `https://mcp.yib.io/mcp`. You sign in with OAuth and pick what the app may do. Switch on **Read-only** and it can read but not post, save, share or call.

Docs: https://agents.yib.io/help/connectors · Support: support@yobi.com

## Packages

| Folder | For |
|---|---|
| `plugins/claude` | Claude Code. Add it with `/plugin marketplace add yib-inc/yobi-plugins`, then `/plugin install yobi@yobi` |
| `plugins/codex` | ChatGPT and Codex |
| `plugins/cursor` | Cursor |
| `plugins/antigravity` | Antigravity |
| `plugins/gemini-cli` | Gemini CLI extension |
| `plugins/grok` | Grok marketplace entry |
| `mcp-registry/server.json` | Official MCP Registry entry (`io.yib/yobi`) |

## License

MIT, see [LICENSE](LICENSE).
