---
name: get-started
description: Set up an Agentive B2B selling profile from chat — company, solutions, buyer personas, then Target ICPs — and refresh the matching panel tabs.
---

# Get started with Agentive

Use this after the user connects Agentive for **selling-profile and Target ICP setup**. Agentive is a B2B sales workspace (accounts, people, Deal Room, Scout), not a generic notes or task app.

1. Call `get_onboarding_status` and follow its `next_step`. Handle one step at a time.
2. `done`: setup is complete. Offer to open the workspace with `open_agentive_workspace` and stop.
3. `workspace_setup`: the account email is not verified yet. Ask the user to verify it in the Agentive sign-in tab, then check status again.
4. `company`: ask for the company website or a one-line description, then call `update_company_profile`.
5. `solutions`: suggest solutions from the company profile, confirm the final list with the user, then call `update_solutions`.
6. `personas`: suggest buyer job titles, confirm the final list with the user, then call `update_personas`.
7. `icp`: call `open_onboarding_setup` with `step=icp`. Opening Target in the panel generates recommendations. Then call `list_icp_recommendations`, lead with the primary pick, and call `accept_icp_recommendations` only for the ones the user agrees to.
8. `finish_onboarding`: ask the user to click **Generate Scout** in Target, or use `request_scout_generation` and call `confirm_scout_generation` only after an explicit yes.

Each save already moves an open Agentive panel to the matching tab (Company, Solutions, Personas, ICPs, or Saved). If a result has `navigation_status: ready_to_open`, call `open_agentive_workspace` with its `ui.path`.

While personas or ICPs are generating, say so and re-check with `get_onboarding_status` or `list_icp_recommendations`. Do not invent results.

`update_solutions` and `update_personas` replace the whole list, so always confirm the final list before calling them.

For research, Deal Room, documents, and confirm-and-run writes after setup, use **use-agentive** (or **agentive-tools** for the full map).
