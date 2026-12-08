---
name: agentive-tools
description: Complete Agentive MCP tool map — every workspace, Target, Deal Room, document, and confirm-and-run feature available from chat.
---

# Agentive tools (complete map)

Use only tool results. Never invent accounts, people, deals, ICPs, or scores.
Do not initiate purchases or payment flows in chat. Do not access any workspace other than the connected Agentive account.
Destructive bulk deletes are not supported.

When setup is incomplete, prefer the **get-started** skill first. For day-to-day work, prefer **use-agentive**. This skill is the full tool encyclopedia.

## Panel vs chat

| Goal | Tools |
| --- | --- |
| Open / navigate the Agentive panel | `resolve_agentive_destination` → when `navigation_status` is `ready_to_open`, call `open_agentive_workspace` with `ui.path` |
| Navigate an open panel to a resolved path | `navigate_agentive_panel` |
| First panel bootstrap (host UI) | `bootstrap_agentive_workspace` (app-only; do not call from normal chat) |
| Read what the panel is showing | `get_workspace_screen` |
| Resolve a person/account/deal for the current screen | `resolve_agentive_screen_record` |
| Open Mojo for a pinned person/account/deal | `open_in_mojo` |
| Connector / auth health | `agentive_status` |

Saved write tools already return a `ui.path` with the right tab (`?step=` / `?tab=`) and `?r=` so an open panel remounts on the matching screen.

## Selling profile & Target ICPs

| Goal | Tool | Notes |
| --- | --- | --- |
| Setup progress | `get_onboarding_status` | Follow `next_step` |
| Open a setup step in the panel | `open_onboarding_setup` | `step`: company, solutions, personas, icp |
| Save company | `update_company_profile` | Website and/or description |
| Replace solutions list | `update_solutions` | Confirm full list first |
| Replace personas list | `update_personas` | Confirm full list first |
| Point user to generate ICPs | `request_icp_generation` | Generation runs in Target UI |
| List pending recommendations | `list_icp_recommendations` | Lead with primary |
| Accept recommendations | `accept_icp_recommendations` | Only names/ids the user chose → Saved tab |
| List accepted / saved ICPs | `list_icps` | |
| Read one ICP | `get_icp` | |
| Improve an ICP definition | `improve_icp` | Opens Targets with refresh |
| Create a named account list | `create_account_list` | Lands on Saved |
| Open the Target UI to create an ICP | `open_onboarding_setup` with `step=icp` | Finish creation in Target |
| Generate Scout (gated) | `request_scout_generation` | Then `confirm_scout_generation` after yes |

## Workspace research

| Goal | Tool |
| --- | --- |
| Search accounts | `search_accounts` |
| Search people in the connected workspace | `search_people` |
| Read a workspace person's name, title and employer | `run_person_intelligence` |
| Opportunity / deal brief | `run_opportunity_intelligence` |
| Deal Room board | `list_deal_room` |
| Meeting prep (person flow) | `start_person_meeting_prep` |

## Documents (async)

| Goal | Tool |
| --- | --- |
| Generic PDF / deck / CSV | `generate_document` |
| Meeting prep file | `generate_meeting_prep_document` |
| Account plan | `generate_account_plan` |
| Opportunity plan | `generate_opportunity_plan` |

Tell the user the download card appears in Mojo when ready. Use pinned person/account/deal context when present.

## Confirm-and-run writes

Never execute these without an explicit yes from the user.

| Goal | Propose | Confirm |
| --- | --- | --- |
| Create a deal on an account | `propose_create_deal` (`account_name` required) | `confirm_create_deal` |
| Generate Scout | `request_scout_generation` | `confirm_scout_generation` |
| Follow an account | `propose_follow_account` | `confirm_follow_account` |
| Add an existing opportunity to Deal Room | `propose_add_deal_to_room` | `confirm_add_deal_to_room` |

Use the returned approval ID only with the matching confirmation tool. Set `approve` to false if the user cancels.
