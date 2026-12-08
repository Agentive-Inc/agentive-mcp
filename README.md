# Agentive MCP

Agentive is a B2B sales operations workspace accessible over [MCP](https://modelcontextprotocol.io). Connect any MCP-compatible client to your Agentive account to search accounts and people, review Deal Room opportunities, set up your selling profile and Target ICPs, and open a live Agentive panel beside the chat.

## Remote MCP server

| | |
| --- | --- |
| Endpoint | `https://mcp.beagentive.ai/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth (sign in with your Agentive account) |

This repository is the public **plugin / connector package** for directory listings. The server itself is hosted; clients do not run Agentive locally.

## Connect from a client

1. Add an MCP server / connector pointed at `https://mcp.beagentive.ai/mcp`.
2. Complete Agentive OAuth when the client prompts you.
3. Use the tools against the signed-in workspace only.

## What the tools do

- Check selling-profile setup and update company, solutions, and buyer personas
- List and summarize Deal Room opportunities
- Search workspace people and accounts (professional fields only)
- Open Target, Scout, and Deal Room views in the Agentive panel
- Propose follow, deal create/stage moves, Scout generation, and People-list changes; those writes run only after you confirm

## Data handling

This package stores nothing on the client machine. Tool calls go to `mcp.beagentive.ai`, which reads and writes only the Agentive account you sign in with. Tools do not access other customers’ workspaces. Consequential writes are propose-then-confirm. See [Privacy](https://beagentive.com/privacy) and the [Trust Center](https://beagentive.com/trust).

## Client-specific packaging

The **MCP endpoint and OAuth** are the same for every client. Directory UIs add thin wrappers:

| Surface | What this repo provides |
| --- | --- |
| Anthropic directory (plugin bundle) | `.claude-plugin/plugin.json`, `.mcp.json` (`type: http`), `skills/` |
| Anthropic directory (MCP connector) | Same URL only — submit in the portal; no extra repo files |
| Other MCP clients | Point the client at the endpoint above |

Do not put client-specific OAuth client IDs or secrets in this repo. Each host supplies its own OAuth client when required.

## Support

Email [support@beagentive.com](mailto:support@beagentive.com) · [beagentive.com](https://beagentive.com) · Docs: [FAQ](https://beagentive.com/faq) · [Terms](https://beagentive.com/terms)
