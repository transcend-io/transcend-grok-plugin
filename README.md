# Transcend for Grok Build

Connect [Grok Build](https://docs.grok.com/build/agents-window/mcp) to Transcend’s hosted Model Context Protocol (MCP) server. Agents can help triage cookies, run assessments, manage data inventory, handle data subject requests (DSRs), and more — within the permissions you approve.

**MCP URL (US):** `https://mcp.us.transcend.io/mcp`

## Requirements

- A Transcend organization with **Agentic Assist** (Early Access)
- **Enable AI for Organization** on in [Administration → AI Settings](https://app.transcend.io/admin/ai-settings)
- **Allow MCP sign-in** on in the same AI Settings page
- A Transcend user account in that organization

## Install

1. Install this plugin from the Grok Build Marketplace, or add the MCP URL manually (see [Hosted Server Setup](https://docs.transcend.io/docs/artificial-intelligence/mcp/mcp-hosted-server-setup)).
2. Select **Connect** / sign in when prompted.
3. On the Transcend consent screen, choose your organization and approve scopes.

This plugin declares the public OAuth client ID `transcend_mcp_cursor`. That ID is documented for Cursor / Grok Build and is not a secret. Transcend does not support dynamic client registration.

## Manual `mcp.json` (without the plugin)

```json
{
  "mcpServers": {
    "transcend": {
      "url": "https://mcp.us.transcend.io/mcp",
      "auth": {
        "CLIENT_ID": "transcend_mcp_cursor"
      }
    }
  }
}
```

## Smoke test

Ask: “List the data silos in my Transcend organization.”

Approve the tool call. Confirm `inventory_list_data_silos` (or the equivalent inventory tool) succeeds.

## Docs and privacy

- [MCP: Hosted Server Setup](https://docs.transcend.io/docs/artificial-intelligence/mcp/mcp-hosted-server-setup)
- [Privacy](https://privacy.transcend.io/)
- [Website](https://transcend.io)

## Network endpoints

| Endpoint                          | Purpose                  |
| --------------------------------- | ------------------------ |
| `https://mcp.us.transcend.io/mcp` | Hosted MCP (US)          |
| `https://api.us.transcend.io`     | Transcend US API / OAuth |

No API keys or client secrets are stored in this repository. Auth is browser OAuth only.
