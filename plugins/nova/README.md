# Nova by CIVAI

One connector for every Nova feature: agents, chats, leads, outreach, ads, products and payments. Also covers Nova Inbox, content and loops. It lists find_tools, run_tool and the most used tools, and every tool runs by name.

**Keywords:** mcp-server, model-context-protocol, nova-by-civai, remote-mcp, streamable-http, civai, cursor, claude-desktop, nova

Remote **Model Context Protocol (MCP)** server from **Nova by CIVAI**. Connect from **Cursor**, **Claude Desktop**, **Claude Code**, or any MCP client that supports **Streamable HTTP**.

## Links

| Resource | URL |
|----------|-----|
| MCP endpoint | https://nova.civai.co/mcp/agents/nova |
| Agent page | https://nova.civai.co/agent/nova |
| API keys | https://nova.civai.co/api-keys |
| Official Registry | `co.civai.nova/nova` |

## Authentication

Tool discovery (`initialize`, `tools/list`) is open, so you can see every tool before signing up. Calling a tool needs a Nova account, through either of two paths:

1. **OAuth 2.1 (sign in when prompted).** Clients that support MCP OAuth, such as Claude Code, ChatGPT and Codex, open a Nova sign-in on first use. Nothing to configure.
   - Protected resource metadata: https://nova.civai.co/.well-known/oauth-protected-resource/mcp/agents/nova
   - Authorization server: https://nova.civai.co (metadata at `/.well-known/oauth-authorization-server`)
2. **API key.** For clients without OAuth (Cursor, Cline, scripts), sign in at [nova.civai.co/api-keys](https://nova.civai.co/api-keys), create a programmatic key, and send it as `Authorization: Bearer <key>` or `X-API-Key: <key>`.

## Cursor Marketplace plugin

This repository ships a **Cursor Plugin** manifest (`.cursor-plugin/plugin.json` + root `mcp.json`) for one-click install after marketplace review. Users configure `NOVA_API_KEY` in Cursor **Plugins → Configure** (never commit secrets).

Local test: copy this folder to `~/.cursor/plugins/local/nova`, reload the window, set `NOVA_API_KEY`, verify MCP tools load.

## Cursor (manual MCP)

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nova": {
      "url": "https://nova.civai.co/mcp/agents/nova",
      "headers": {
        "Authorization": "Bearer YOUR_NOVA_API_KEY"
      }
    }
  }
}
```

## Claude Code

Install as a plugin from the Nova marketplace, which prompts for your API key on first enable:

```bash
/plugin marketplace add civai-technologies/nova-catalog-mcp-plugins-by-nova-civai
/plugin install nova --marketplace civai-technologies/nova-catalog-mcp-plugins-by-nova-civai
```

Or add the MCP server directly:

```bash
claude mcp add --transport http nova \
  https://nova.civai.co/mcp/agents/nova \
  --header "Authorization: Bearer $NOVA_API_KEY"
```

Setting this up on someone's behalf? [`llms-install.md`](./llms-install.md) is written for that.

## Transport

- **Type:** Streamable HTTP (stateless)
- **Auth:** OAuth 2.1, or a Nova API key as `Authorization: Bearer` / `X-API-Key`
- **Tools:** 395

## Tools

- `find_tools`
- `run_tool`
- `cadmin__call_node_function`
- `admin__get_chat`
- `admin__list_chats`
- `admin__compose_draft`
- `admin__send_message`
- `admin__update_agent`
- `admin__get_agent`
- `admin__replace_session_label`
- `admin__get_scan`
- `cadmin__get_session_trace`
- `cadmin__list_capability_runs`
- `admin__run_scan`
- `cadmin__get_graph`
- `cadmin__run_capability`
- `admin__import_leads`


## Data and usage

- **Where it runs.** The server is hosted by CIVAI on nova.civai.co. Requests and their results are processed on CIVAI's servers under the [Privacy Policy](https://nova.civai.co/privacy) and [Terms](https://nova.civai.co/terms).
- **What an account can run.** Usage depends on the plan of the signed-in Nova account. Current plans and limits are on the [agent page](https://nova.civai.co/agent/nova).
- **No local install.** Nothing runs on your machine; it cannot work offline.

## About Nova by CIVAI

**Nova by CIVAI** is a platform for running, building, and deploying AI agents. This MCP server exposes **Nova by CIVAI** tools to external MCP hosts without sharing upstream credentials.

| | |
|---|---|
| **Company** | CIVAI TECHNOLOGIES |
| **Creator** | [Kayode Femi Amoo](https://x.com/usecodenaija) |
| **Product** | [Nova by CIVAI](https://nova.civai.co) |

## License

The files in this repository (README, manifests, icon, install guides) are MIT licensed. See [LICENSE](LICENSE).

The MCP server itself is a hosted CIVAI service. Its implementation is proprietary and is not in this repository; the MIT license does not cover it.
