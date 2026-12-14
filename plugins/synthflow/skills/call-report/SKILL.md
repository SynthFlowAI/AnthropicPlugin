---
name: call-report
description: Build a call-volume and outcome report for a Synthflow agent, workspace, or agency — counts, durations, statuses, end-call reasons, call reasons from information extractors, transfer and booking results, and trends over a period. Use this whenever the user wants a daily, weekly, or monthly report, a call-reason breakdown, KPIs for a customer, an operations dashboard dataset, or numbers like "how many calls did we get", "what are people calling about", or "what share of calls were transferred". For a quality audit of individual calls, use call-review; for one specific call, diagnose-call.
---

# Call Report

## Purpose

Turn a period of calls into accurate numbers and a short narrative: volume, outcomes, durations, why people called, and what happened as a result. The output is a report a customer or manager can read, with every number traceable to how it was counted.

`call-review` answers "what's going wrong on these calls?". This skill answers "what happened across these calls?". Use both together when a report should include quality findings.

## Tools this uses

- **`get_call_analytics`** — counts by status, duration metrics, sentiment, end-call reasons, and a daily breakdown. Filters: `model_id`, `type_of_call`, `call_mode` (`production`/`test`), `from_date`/`to_date`. Window up to **120 days**; without dates it covers the last 7 days. Cheapest source; start here.
- **`list_calls`** — individual calls with filters: `model_id`, `call_status`, `type_of_call`, `from_date`/`to_date`, `duration_min`/`duration_max`, `end_call_reason`, `labels`, `call_mode` (`production`/`test`), `exclude_simulations` (default true). `page_size` max 50.
  - **31-day window.** Without `from_date`/`to_date` it returns only the **last 7 days**, and a window longer than **31 days** is cut to the first 31 days after `from_date`, without an error. For a longer period, split it into chunks of at most 31 days and pass explicit `from_date` and `to_date` for each chunk. `list_calls_by_extractor_result` has the same window.
  - **Fan-out limits.** With `workspace_ids: ["*"]` or several workspaces, one response queries at most 25 workspaces and returns at most 200 calls. Check `workspaces_scope_truncated`, `items_truncated` and `workspaces_failed` on every response, as described under "Complete call sets" below.
- **`get_call_details_batch`** — transcripts, timelines, and executed actions for **up to 25 calls per request**.
- **`list_calls_by_extractor_result`** — calls whose information-extractor result matches a value. It has **no `call_mode` or simulation filter**, so its results include test and simulation calls.
- **`get_agent_actions`**, **`get_call_details`** — find the exact extractor names and fields before filtering on them.
- **`list_agents`**, **`list_subaccounts`** — scope.

## Step 0 — Pin the scope

Confirm, without re-asking what the user already said:

1. **Scope.** One agent (`model_id`), one workspace, or an agency. For an agency-wide report, pass `workspace_ids: ["*"]` to `get_call_analytics` and `list_calls` instead of looping per subaccount.
2. **Period and timezone.** Exact `from_date` and `to_date` in ISO-8601. "Last month" means the full calendar month. Ask which timezone the customer reports in if days or months must line up with theirs; otherwise state that you used UTC.
3. **Call set.** Default to **production calls only**, and state all of this in the report:
   - **Mode.** By default, pass `call_mode: "production"` to `get_call_analytics` and to every `list_calls` call. If the user asks for test calls only, pass `call_mode: "test"`. Leave `call_mode` out only when they ask for production and test calls together. Use that same requested mode everywhere this skill says `call_mode`.
   - **Simulations.** `get_call_analytics` can't exclude them, so its totals may include simulation calls. Exclude them in the call-level steps, where `list_calls` takes `exclude_simulations: true`.
   - **Extractor results.** `list_calls_by_extractor_result` can't filter by mode or simulation, so restrict its results to the requested call set as Step 2 describes.
4. **Questions the report must answer.** Volume and outcomes are the default. Ask whether they also want call reasons, transfer results, booking results, or a comparison with the previous period.

## Step 1 — Headline numbers from analytics

Call `get_call_analytics` for the period with explicit `from_date`/`to_date` and the requested `call_mode` (split into ≤120-day windows if needed). Use it for totals, status breakdown, duration stats, end-call reasons, sentiment, and the daily series.

With `workspace_ids: ["*"]`, results come back **per workspace, not merged**, for at most 25 workspaces. If `workspaces_scope_truncated` is true, get the full list with `list_subaccounts` and call again for the rest in explicit `workspace_ids` groups of at most 25. Retry any workspace in `workspaces_failed`. Sum counts yourself. Don't add up averages or percentages across workspaces — recompute them from the counts, or report them per workspace.

If the user only needs headline numbers, stop here and report. Don't fetch individual calls you don't need.

## Step 2 — Breakdowns that need individual calls

Only when the question needs per-call data:

**Call reasons and other extractor values.** Information extractors store a value per call. To count calls by that value:

1. Look up the exact extractor `name` and the `question.identifier` under its `return_value` — from `get_agent_actions`, or from one sample call's `executed_actions` via `get_call_details`. Don't guess them; they're exact keys, not display labels.
2. Collect the call set: page through `list_calls` with the requested `call_mode` (`"production"` by default) and `exclude_simulations: true`, and the same scope (`model_id`, `workspace_ids`) and 31-day date chunks you'll use below, and keep every `call_id`. Follow "Complete call sets" below.
3. Call `list_calls_by_extractor_result` once per value (for example each choice of a single-choice extractor), with the same scope and date chunks, paging through all results. The value's type must match what's stored (boolean, string, or number).
4. **Count only results whose `call_id` is in the production call set** (or, when the user asked for test calls, the call set of the requested mode). `list_calls_by_extractor_result` returns test and simulation calls too, and its `total` counts them; don't report that `total` as the number of production calls.
5. Calls in the call set with no matching value for the extractor are their own bucket ("not captured"): the call set's count minus the matched calls. Report it — a large one usually means the extractor or the prompt isn't working. If the call set is incomplete (see "Complete call sets"), leave this bucket out.

If the production call set is too large to page through (thousands of calls) and the user doesn't want to wait, you may report the extractor counts without the cross-check, but then label every one of them "may include test and simulation calls" in the table and in the method notes, and leave out the "not captured" bucket, since you have no matching denominator.

**Transfers, bookings, and other action outcomes.** These live in each call's executed actions:

1. Page through `list_calls` for the period (`page_size: 50`, `call_mode: "production"` or the requested mode, `exclude_simulations: true`) in 31-day chunks to collect call ids, following "Complete call sets" below.
2. Fetch details with `get_call_details_batch`, 25 ids at a time. Check `failed_call_ids` and `call_ids_truncated` on every response and retry or report the missing ones — a short result isn't a complete one.
3. Count from `executed_actions`: action triggered, succeeded, failed.

**Complete call sets.** Both call sets above must be complete before you count from them:

- **Dates.** One pass per chunk of at most 31 days, each with explicit `from_date` and `to_date`, covering the whole period with no gaps.
- **Pages.** Within a chunk, keep paging until a page returns fewer results than the page size. With several workspaces, paging is per workspace: a combined page shorter than `page_size` doesn't mean every workspace is exhausted.
- **`items_truncated: true`** — the response dropped calls past 200, and later pages can't bring them back. Retry that chunk and page with fewer workspaces at once: explicit `workspace_ids` in groups of at most 4 (4 × 50 can't pass 200), or one workspace at a time.
- **`workspaces_scope_truncated: true`** — only the first 25 workspaces were queried. Get the full list with `list_subaccounts` and query the rest with explicit `workspace_ids`.
- **`workspaces_failed`** — retry those workspaces.
- **De-duplicate** call ids across chunks, pages and workspaces.

If you can't recover everything, don't present the counts as complete. Label them incomplete in the table and the method notes, and say what was left out: which workspaces, dates or how many calls.

For large periods (more than a few hundred calls), tell the user how many calls you'll fetch before you start. Offer a sample instead of the full set if it's in the thousands, and label sampled numbers as estimates.

## Step 3 — Check the numbers

Before reporting:

- **De-duplicate by `call_id`**, especially when pages or workspaces overlap.
- **Reconcile totals.** The count of calls you fetched should match the analytics total for the same filters. If it doesn't, say by how much and why (simulations, test calls, date boundaries, failed fetches).
- **Separate non-conversations.** Report no-answer, busy, voicemail, and very short calls (under about 5 seconds) separately, so they don't skew outcome rates.
- **Every percentage has its denominator.** "42% transferred (126 of 300 connected calls)".

## Step 4 — Report

Lead with a short summary, then tables:

1. **Summary:** scope, period and timezone, call set (production only unless the user asked for test calls; analytics totals may include simulations, call-level counts exclude them; say whether call-reason counts were checked against the production call set or may include test and simulation calls), total calls, connected calls, and the 2–3 most important findings.
2. **Volume and outcomes:** by status, with counts and percentages. Add the previous period alongside when a comparison was requested.
3. **Duration:** average and median for connected calls; flag a long tail if there is one.
4. **Call reasons** (if requested): one row per extractor value, including "not captured", counted over the requested call set only (production by default). If you skipped the cross-check, label the table "may include test and simulation calls".
5. **Action outcomes** (if requested): transfers and bookings — attempted, succeeded, failed.
6. **Daily or weekly trend:** a compact table, or offer a chart.
7. **Method notes:** filters used (including `call_mode` and the date chunks), anything excluded, any sampled or estimated numbers, any calls that failed to fetch, and any workspaces, dates or calls left out of an incomplete call set.

Offer a CSV-style table if the user wants to paste the data elsewhere.

## Rules

- **Don't invent metrics.** If no tool exposes a number (for example cost or latency), say so instead of estimating.
- **Analytics first.** Only fetch individual calls for the breakdowns that need them.
- **Complete or labelled.** Cover the period in 31-day chunks, page to the end, and check the truncation flags; otherwise label the number as a sample or as incomplete.
- **Show your denominators.** No percentage without its count.
- **Read-only.** This skill never changes agents or actions. If the numbers point at a problem, suggest `call-review` to investigate specific calls, or `safe-agent-change` to fix the agent.
