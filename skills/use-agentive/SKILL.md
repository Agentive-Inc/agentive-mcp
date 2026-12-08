---
name: use-agentive
description: Work in the Agentive B2B sales workspace from chat — Scout, Deal Room, people, accounts, Target ICPs, documents, selling-profile setup, and confirm-and-run writes.
---

# Use Agentive

Agentive is a **B2B sales research and pipeline workspace**. Use it when the user wants account/people research, Deal Room pipeline help, Target ICPs, Scout, meeting prep, or selling-profile setup for the connected Agentive account only.

If `get_onboarding_status` shows setup incomplete, follow the **get-started** skill. For the full tool encyclopedia, see **agentive-tools**.

## Chat vs panel

- Answer research questions in chat from tools.
- Open the panel when the user asks to see something: `resolve_agentive_destination` → `open_agentive_workspace` when `ready_to_open`.
- Soft-nav after writes uses returned `ui.path` (`?step=` / `?tab=` / `?r=`). Prefer that path so Company, Solutions, Personas, ICPs, and Saved tabs refresh correctly.

## Workspace reads

| Ask | Tool |
| --- | --- |
| Accounts | `search_accounts` |
| Workspace people (no web search) | `search_people` |
| Workspace person's name, title and employer | `run_person_intelligence` |
| Deal brief | `run_opportunity_intelligence` |
| Deal Room pipeline | `list_deal_room` |
| Target ICPs (saved) | `list_icps`, `get_icp` |
| Pending ICP recommendations | `list_icp_recommendations` |
| What’s on screen | `get_workspace_screen` |
| Connector health | `agentive_status` |

## Selling profile & Target

| Ask | Tool |
| --- | --- |
| Progress | `get_onboarding_status` |
| Open a step in panel | `open_onboarding_setup` |
| Company / solutions / personas | `update_company_profile`, `update_solutions`, `update_personas` |
| Generate ICPs (UI) | `request_icp_generation` |
| Accept ICPs | `accept_icp_recommendations` |
| Improve ICP | `improve_icp` |
| Account list | `create_account_list` |

`update_solutions` and `update_personas` replace the whole list — confirm the final list first.

## Documents

| Ask | Tool |
| --- | --- |
| Meeting prep file | `generate_meeting_prep_document` or `start_person_meeting_prep` |
| Account plan | `generate_account_plan` |
| Opportunity plan | `generate_opportunity_plan` |
| Other PDF/deck/CSV | `generate_document` |
| Open Mojo for pinned context | `open_in_mojo` |

Jobs are async — say the download card appears in Mojo when ready.

## Confirm then run

| Ask | Propose | After user says yes |
| --- | --- | --- |
| Create a deal on an account | `propose_create_deal` (needs `account_name`) | `confirm_create_deal` |
| Generate Scout | `request_scout_generation` | `confirm_scout_generation` |
| Follow an account | `propose_follow_account` | `confirm_follow_account` |
| Add an existing opportunity to Deal Room | `propose_add_deal_to_room` | `confirm_add_deal_to_room` |

Never run those writes without an explicit yes.

## Always

- Use only tool data. Do not invent accounts, people, deals, or scores.
- Do not initiate purchases or payment flows in chat.
- Do not read another customer’s Agentive workspace.
- Refuse bulk delete of accounts/deals.
