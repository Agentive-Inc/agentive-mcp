# Agentive for Claude

Agentive is a B2B sales operations workspace you can use from Claude. Search accounts and people in your connected Agentive workspace, review Deal Room opportunities, set up your selling profile and Target ICPs, and open a live Agentive panel beside the chat.

This public repository is the Claude Directory **plugin bundle**. The remote MCP server it connects to is hosted at `https://mcp.beagentive.ai/mcp` (OAuth with your Agentive account). Submit that URL separately as an **MCP connector** in the Claude developer portal, then submit this repo as the **Plugin bundle** (plugin at repository root).

## Connect

1. Install this plugin (or add the Agentive connector).
2. Connect the Agentive MCP server at `https://mcp.beagentive.ai/mcp`.
3. Sign in with your Agentive account through OAuth when prompted.

## What it does

- Check selling-profile setup and update company, solutions, and buyer personas
- List and summarize Deal Room opportunities
- Search workspace people and accounts (professional fields only)
- Open Target, Scout, and Deal Room views in the Agentive panel
- Propose follow, deal create/stage moves, Scout generation, and People-list changes; those writes run only after you confirm

## Data the plugin uses

The plugin itself stores nothing on your machine. Claude calls the Agentive MCP at `mcp.beagentive.ai`, which reads and writes only the Agentive account you sign in with. Tools do not access other customers’ workspaces. Consequential writes are propose-then-confirm. Agentive’s privacy and trust documents apply: [Privacy](https://beagentive.com/privacy), [Trust Center](https://beagentive.com/trust).

## Directory submission

| Kind | Source |
| --- | --- |
| MCP connector | `https://mcp.beagentive.ai/mcp` (OAuth) |
| Plugin bundle | This repository, path empty / root, default branch |

Listing fields: Documentation [FAQ](https://beagentive.com/faq) · Support `support@beagentive.com` · [Privacy](https://beagentive.com/privacy) · [Terms](https://beagentive.com/terms)

## Support

Email [support@beagentive.com](mailto:support@beagentive.com) or visit [beagentive.com](https://beagentive.com).
