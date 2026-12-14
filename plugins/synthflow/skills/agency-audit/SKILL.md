---
name: agency-audit
description: Audit the agents across a Synthflow agency's subaccounts — check every location or client has the agents it needs (inbound agent on a number, the right language, voice and LLM, the expected actions and KB, no forgotten drafts), check call health, and report the gaps in one table. Read-only by default. Use it to check, compare or inventory agents across subaccounts, or find which subaccount owns an agent or number, e.g. "check all my subaccounts". Also use it to apply one change to many agents across subaccounts, e.g. "update every agent" or "set all German agents to …". For call numbers only, use call-report; for one agent, safe-agent-change.
---

# Agency Audit

## Purpose

Agencies run the same kind of agent for many clients, one subaccount each. Drift creeps in: a location without an inbound number, one agent left on an old prompt or voice, a booking action missing, a draft nobody published. This skill finds those gaps across every subaccount and reports them in one table:

**scope → inventory → check each agent → call health → report → (fix, only on approval)**

It's read-only. Fixes go through `safe-agent-change`, one agent at a time, unless the user explicitly approves a bulk change.

## Tools this uses

- **`get_current_workspace`**, **`list_subaccounts`** — the agency and its subaccounts (`workspace_id`, `name`, `email`). `list_subaccounts` pages up to 100 at a time; page until you have `total`.
- **`list_agents`** — agents matching a `filter`. Put `workspace_ids: ["*"]` inside `filter` to cover the agency and every subaccount in one call. Each row has `model_id`, `agent_name`, `agent_type`, `phone_number` and `workspace_id`; `total` is the full count. Filters such as `{agent_type: ["inbound"]}`, `{language_contains: "de"}`, `{excluded_voice_id: [...]}` or `{llm_contains: "4o"}` find outliers without opening each agent. `page_size` max 100.
- **`search_agents_by_prompt`** — agents whose prompt contains (or, with `mode: "not_contains"`, doesn't contain) a piece of text, across every workspace the user can access unless you pass `workspace_ids`.
- **`get_agent`** — one agent's full settings: language, voice, LLM, phone number, working hours.
- **`get_agent_actions`**, **`get_agent_knowledge_base`** — what's attached to one agent.
- **`list_agent_versions`** — whether an agent has an unpublished draft (`is_draft`).
- **`list_phone_numbers`** — numbers, with `workspace_ids: ["*"]` for the whole agency. It doesn't say which agent a number is on: match numbers to agents by the `phone_number` on `list_agents` rows.
- **`get_call_analytics`** — call counts, statuses and end-call reasons, per workspace with `workspace_ids: ["*"]`, or for one agent with `model_id`. Window up to **120 days**; without dates it covers the last 7 days.
- **`list_calls`** — individual calls, when analytics isn't enough. Without `from_date`/`to_date` it searches only the **last 7 days**, and it cuts any window longer than **31 days** to 31 days.
- **`batch_update_agents_by_filter`** — only for an approved bulk fix (see "Fixing gaps").

Every per-agent tool (`get_agent`, `get_agent_actions`, `get_agent_knowledge_base`, `list_agent_versions`) needs the agent's subaccount `workspace_id`, taken from the `list_agents` row. Never guess or reuse one from another agent.

- **Confirmation:** if a tool's description says the server asks the user to confirm the call, don't ask in the chat first: call the tool and leave `confirmed` out, and the server shows the user the change and asks once. Otherwise confirm in the chat: state the change, get the user's explicit yes, then call the tool with `confirmed: true`.

## Step 0 — Scope and the standard

1. **Agency.** `get_current_workspace` to confirm you're in the agency workspace, then `list_subaccounts`, paging to the end. If there are no subaccounts, say so: this skill is for agencies.
2. **Which subaccounts.** All of them by default. If the user names some ("the Berlin shops"), match them by `name` and confirm the list.
3. **The standard.** Ask what every subaccount should have, without re-asking what the user already said. For example: one inbound agent with a phone number; language `de-DE`; a given voice and LLM; a booking action and a transfer action attached; a KB attached; nothing left in draft. If the user doesn't know, offer to infer it from the most common setup and flag the outliers, and say that's what you did.

## Step 1 — Inventory the agents

1. `list_agents` with `filter: {workspace_ids: ["*"]}` for an agency-wide audit, or the confirmed subaccounts' IDs (`workspace_ids: ["<id>", ...]`) when the user picked some in Step 0, and `page_size: 100`, paging until you have `total` rows. Narrow with filters when the standard allows it (e.g. `agent_type: ["inbound"]`).
2. Group the rows by `workspace_id` and label each group with the subaccount `name`.
3. **Subaccounts with no agents at all** don't appear in these rows: compare against the subaccounts in scope (all of `list_subaccounts` for an agency-wide audit, or only the ones the user picked) and add them to the report.
4. To find a specific agent ("the Hamburg shop's agent"), match on `agent_name` or subaccount `name`, or search the prompt with `search_agents_by_prompt` for the location's name or address. Confirm the match when more than one could fit.

For a large agency (hundreds of agents), say how many agents you'll check in detail before Step 2, and offer to check a sample or only the filtered outliers.

## Step 2 — Check each agent against the standard

Use cheap checks first, and open individual agents only where needed.

**From the inventory rows, no extra calls:**

- **Has an inbound agent:** at least one row with `agent_type` `inbound` per subaccount.
- **Inbound agent has a number:** `phone_number` is set on it.
- **Numbers without an agent:** `list_phone_numbers` with the same `workspace_ids` as Step 1 (`["*"]` only for an agency-wide audit), paging to the end; any number that no agent row has as its `phone_number` may be unused, or pooled on an agent, which these tools don't show. Report it as "not the main number of any agent", not as unused.

**With filters, one call per check:** `list_agents` with the standard as a filter and `page_size: 1` to count matches, then the opposite filter to list the outliers. For example `{workspace_ids: ["*"], agent_type: ["inbound"], excluded_language: ["de-DE"]}`. Filter values must match stored values exactly: read one agent with `get_agent` first to see them (`voice_id` is an id, not a voice name). An agent with no value in that field matches neither the filter nor its `excluded_` opposite, so check that the two counts add up to the total.

**Prompt drift:** `search_agents_by_prompt` with a phrase every current prompt should contain, and `mode: "not_contains"`, lists the agents on an older prompt. Pass `workspace_ids` to keep it to the subaccounts in scope.

**Per agent, only for the agents in scope of the standard:**

- `get_agent_actions` — the expected actions are attached (by name and `attachment_type`). It can't show trigger conditions or input-variable mappings; say so if the standard includes them.
- `get_agent_knowledge_base` — the expected KB is attached, or any KB if the standard only says "has a KB".
- `list_agent_versions` — a row with `is_draft` true means unpublished changes. Report it; don't publish it.
- `get_agent` — settings the filters couldn't settle, such as working hours or greeting.

## Step 3 — Recent call health

`get_call_analytics` with the same scope as Step 1 (`workspace_ids: ["*"]`, or the confirmed subaccounts' IDs), `call_mode: "production"` and explicit `from_date`/`to_date` (default: the last 7 days; at most 120 days per request). Results come back **per workspace, not merged**. `get_call_analytics` can't exclude simulation calls (only `list_calls` takes `exclude_simulations`), so its totals may include them: say so in the report.

- Check `workspaces_scope_truncated` and `workspaces_failed` on every response. One request covers at most 25 workspaces: if `workspaces_scope_truncated` is true, call again for the rest with explicit `workspace_ids` in groups of at most 25. Retry the workspaces in `workspaces_failed`. If you can't recover them, label those subaccounts "call health unknown".
- Flag subaccounts with **no production calls** in the period (an inbound agent that never rings may have a number problem). Because analytics may count simulations, base this flag on `list_calls` for that subaccount with `call_mode: "production"`, `exclude_simulations: true`, the same dates and `page_size: 1`, not on the analytics count. Also flag a high share of `failed`, `busy` or `no_answer`, or an end-call reason that stands out.
- For one agent's numbers, call `get_call_analytics` with its `model_id` and `workspace_id`.

If you need individual calls (`list_calls` with the same `workspace_ids` as Step 1), check `items_truncated`, `workspaces_scope_truncated` and `workspaces_failed` on every response as the `call-report` skill describes, and pass explicit dates in chunks of at most 31 days. To dig into why calls fail, hand over to `call-review` or `diagnose-call`.

## Step 4 — Report

Lead with one table, one row per subaccount (or per agent if the user asked about agents):

| Subaccount | Agent | Type | Number | Language / voice / LLM | Actions | KB | Draft | Calls (period) | Gaps |
|---|---|---|---|---|---|---|---|---|---|

- **Gaps:** each difference from the standard, in a few words ("no inbound agent", "voice differs", "booking action missing", "unpublished draft", "no calls in 7 days").
- Mark anything you couldn't check ("not checked — sample", "call health unknown") rather than leaving it blank.

Then a short summary:

- Scope: how many subaccounts and agents, the standard used, and whether it came from the user or was inferred.
- Call set: production calls only; the analytics totals may include simulation calls.
- How many subaccounts fully match, and the most common gaps with counts.
- Anything left out: subaccounts that failed, agents not checked in detail, truncated results.
- Suggested fixes, in order of impact.

## Fixing gaps

Only after the report, and only what the user asks for.

- **One agent at a time (default):** use `safe-agent-change` for each agent — baseline, draft, diff, publish on approval. Pass that agent's subaccount `workspace_id`. Attaching actions or a KB goes live at once and needs its own approval, as `safe-agent-change` describes under "Attachments go live at once".
- **Bulk change:** `batch_update_agents_by_filter` changes every matching agent in one go, **skips versioning** (no draft, no diff, no per-agent rollback) and goes live at once. Use it only when the user explicitly asks for a bulk change and approves it after seeing what it does:
  1. Run `list_agents` with the exact same `filter` first, and show the user the matching agents and the count.
  2. Tell the user the field, the new value, the filter, and that it can't be rolled back per agent.
  3. If its description says the server asks the user to confirm, call it with `confirmed` left out. Otherwise get the user's yes and call it with `confirmed: true` and the same filter.
  4. If it returns `updated_count: 0`, say no agents matched and ask before changing the scope.
  5. Read a few agents back with `get_agent` and compare each changed field with the requested value. Check `llm` in particular: a workspace limited to the Synthflow LLM gets that instead, with no error. Report the stored value, not the requested one.
- **Can't be fixed over MCP:** cloning an agent, with its actions and KB, into another subaccount, moving agents or numbers between subaccounts, and editing action trigger conditions or input-variable mappings. Point the user to the Synthflow app.

## Rules

- **Read-only by default.** Report first; change nothing without an explicit request.
- **Never guess a `workspace_id` or `model_id`.** Take them from `list_subaccounts` and `list_agents` rows.
- **Complete or labelled.** Page every list to its `total`, check the truncation flags, and mark anything you didn't check.
- **Per-workspace numbers.** Don't add up averages or percentages across subaccounts; recompute from counts or report them per subaccount.
- **One agent at a time for fixes**, unless the user explicitly approves a bulk change and has seen which agents it hits.
- **Confirm once.** When the tool's description says the server asks the user, leave `confirmed` out and don't also ask in the chat; otherwise get an explicit yes in the chat before `confirmed: true`.
