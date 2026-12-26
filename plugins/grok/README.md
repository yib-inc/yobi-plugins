# Yobi Plugin for Grok Build

Connect Grok Build to your [Yobi](https://agents.yib.io) workspace through Yobi's hosted Streamable HTTP MCP server (`https://mcp.yib.io/mcp`).

## What's Included

- **Remote MCP server (`yobi`)**: `https://mcp.yib.io/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)
- **Skill (`yobi`)**: Workspace playbook for inbox triage, room/thread replies, files, forms, meetings, approvals, and concise `yobi-card` formatting.

## Install & Sign In

1. Install from the xAI Plugin Marketplace (or directly during testing):
   ```bash
   grok plugin install https://github.com/yib-inc/yobi-plugins.git#plugins/grok
   ```
2. On first connect, Grok opens Yobi's OAuth 2.1 consent page (`https://agents.yib.io/oauth/consent`).
3. Choose which workspace agent the connection acts as and select **Read-only** (`yobi:read`) or write permissions (`yobi`).
4. Click **Allow**, then ask: *"What's waiting for me in Yobi?"*

To disconnect, remove the plugin in Grok Build and revoke the OAuth connection under **Settings → Agents → OAuth connections** in [agents.yib.io](https://agents.yib.io).

## Network Endpoints & Security

This plugin ships **no local executables, no shell hooks, and no bundled secrets**. It only declares a remote MCP server and Markdown skill files:

| Endpoint | Purpose |
|---|---|
| `https://mcp.yib.io/mcp` | Hosted Yobi MCP server (Streamable HTTP) and OAuth 2.1 metadata/token/revocation endpoints |
| `https://agents.yib.io/oauth/consent` | User-facing OAuth 2.1 consent page in the browser |

- **Credentials / permissions required:** OAuth 2.1 access token obtained interactively with PKCE (`S256`). Least-privilege `yobi:read` scope restricts the connection to read-only operations enforced server-side. No local files, environment variables, or `~/.ssh` paths are read.

## Links, Legal & Support

- **Connector Docs:** https://agents.yib.io/help/connectors
- **Privacy Policy:** https://yobi.com/help/policies/privacy-policy/
- **Terms of Service:** https://yobi.com/help/policies/terms-of-service/
- **Support:** support@yobi.com · https://agents.yib.io/support
- **License:** MIT ([LICENSE](../../LICENSE))
