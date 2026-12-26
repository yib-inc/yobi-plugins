# Yobi plugins

Connect your AI app to [Yobi](https://agents.yib.io): read and reply to your team chat, files, forms and meetings.

Every package here points at the same remote MCP server, `https://mcp.yib.io/mcp`. You sign in with OAuth 2.1 (PKCE) and pick what the app may do (`yobi:read` for read-only, or `yobi` for workspace read/write).

- **Docs:** https://agents.yib.io/help/connectors
- **Privacy Policy:** https://yobi.com/help/policies/privacy-policy/
- **Terms of Service:** https://yobi.com/help/policies/terms-of-service/
- **Support:** support@yobi.com · https://agents.yib.io/support

## Packages

| Folder | For |
|---|---|
| `plugins/claude` | Claude Code. Add it with `/plugin marketplace add yib-inc/yobi-plugins`, then `/plugin install yobi@yobi` |
| `plugins/codex` | ChatGPT and Codex |
| `plugins/cursor` | Cursor |
| `plugins/antigravity` | Antigravity |
| `plugins/gemini-cli` | Gemini CLI extension |
| `plugins/grok` | Grok Build plugin (`grok plugin install https://github.com/yib-inc/yobi-plugins.git#plugins/grok`) and xAI marketplace entry |
| `mcp-registry/server.json` | Official MCP Registry entry (`io.yib/yobi`) |

## License

MIT, see [LICENSE](LICENSE).
