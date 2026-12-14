---
name: call-review
description: Review a batch of an agent's calls — by default the last 100, or a period the user names — read the transcripts, and report the problems with evidence. Use this whenever the user wants a call-quality audit, a QA pass over recent calls, a "what's going wrong with this agent" review, or to find failed, unresolved, dropped or otherwise problematic calls, e.g. "review my calls", "QA last week's calls", "find bad calls" or "audit recent calls". For counts and KPIs, use call-report; for one specific call, diagnose-call; across subaccounts, agency-audit.
---

# Call Review

## Purpose

Pull a batch of recent calls for one agent, inspect them, and surface the problems — so issues are caught in review instead of live on customer calls. Default batch size is the **last 100 calls**.

## Tools this uses

- **`list_calls`** — get the batch of recent calls for the agent. Without `from_date`/`to_date` it returns only the **last 7 days**, and it cuts any window longer than **31 days** to 31 days, so always pass explicit dates (see Step 1).
- **`get_call_details_batch`** — transcript, outcome, duration, and metadata for **up to 25 calls per request**. Check `failed_call_ids` and `call_ids_truncated` on every response.
- **`get_call_details`** — the same for one call, for a retry or a single follow-up.
- **`get_call_analytics`** — aggregate metrics for the agent over the dates the batch spans. They count every call in those dates, not only the batch, so they're context for triage, not the batch's rates. One request covers at most **120 days**.
- **`list_agents`** — identify the agent when the user hasn't named one.

Recordings can't be played over MCP. When call details include a recording URL, share it so the user can listen — don't assert audio-only findings from the transcript (see Rules).

## Before starting

Confirm these things. If the user already gave them, don't re-ask — proceed.

1. **Which agent.** If not named, use `list_agents` and ask the user to pick. Never guess. If the agent is in a subaccount, `list_subaccounts` and pass its `workspace_id` on every call below.
2. **Batch size and window.** Default: the last 100 calls, however far back they go, up to the 180-day limit in Step 1. Honor any override ("last 50", "yesterday", "this week").
3. **Call set.** Production calls by default: pass `call_mode: "production"` to every `list_calls` request and the same `call_mode` to `get_call_analytics`. Production means "not a test call"; leaving `call_mode` out also includes test calls made from the dashboard. Use `call_mode: "test"` only if the user asks for test calls.
4. **Custom failure list (optional).** Ask whether this agent has known failure types to check specifically. If yes, take them as the agent-specific checklist (see "Agent-specific failures" below). If none, run generic checks only.

State any assumption you make rather than asking a second clarifying round.

## Step 1 — Pull the batch

Use `list_calls` for the chosen agent with `call_mode: "production"` (or the mode from "Before starting"), always with explicit `from_date` and `to_date`. A "last N calls" batch has no user-given dates, so walk back in 31-day chunks:

1. Start with the chunk ending now: `to_date` = now, `from_date` = 31 days earlier.
2. Within a chunk, request `page_size: 50` and page from `page: 1` until a page returns fewer than 50 calls or you've reached the chunk's `total`.
3. If you still have fewer calls than the batch size, move to the previous 31-day chunk (its `to_date` is the last chunk's `from_date`) and repeat.
4. Stop when you have the batch size (default 100; keep the most recent ones), or after **6 chunks (about 180 days)**. Say in the report how far back you looked.

When the user gave a window ("yesterday", "this week"), use it as the dates, split into 31-day chunks if it's longer. For each call, note: call ID, timestamp, duration, direction, and outcome/status if available.

Drop and count separately any calls that are not real conversations: no-connects, voicemail, and calls under ~5 seconds. Report how many were excluded and why — don't let them dilute the problem rates.

If the calls found within the limit are fewer than the batch size, review what exists and say so, with the dates searched.

## Step 2 — Triage cheaply first

Before inspecting individual calls, use `get_call_analytics` for the batch's agent (`model_id`), the same `call_mode` as `list_calls`, and the dates the batch spans (explicit `from_date`/`to_date`; without them it covers only the last 7 days) to get the lay of the land.

One `get_call_analytics` request covers at most **120 days**, and a batch can span about 180 days (Step 1). When the batch spans more than 120 days, split its dates into windows of at most 120 days (for example, the most recent 120 days, then the rest) and make one request per window. Don't merge the windows' averages or percentages into one figure; report them per window, or recompute them from the counts.

These numbers cover every call in those dates, not only the batch, so treat them as context, never as the batch's rates: outcome/resolution rates, average and tail durations, and any built-in sentiment or success metric. Use them to prioritize which calls to open in Step 3 — don't read all 100 in full when the analytics already point at the failing slice.

## Step 3 — Inspect calls and flag problems

Fetch the prioritized calls with `get_call_details_batch`, up to 25 call ids per request, rather than one by one. On every response, check `failed_call_ids` (calls that couldn't be fetched, with the error) and `call_ids_truncated` (more than 25 ids were sent, so only the first 25 came back); retry or re-request the missing calls, and count any you can't fetch as not inspected. Keep count of which calls you inspected this way: problems in calls you didn't open are never seen, so every rate and count in the report is over the inspected calls only.

Check every call against the generic problem checklist, plus the agent-specific list if one was given.

### Generic problem checklist

Flag any call exhibiting:

- **Unresolved / failed outcome** — the caller's goal was not met, or the call ended without resolution.
- **Repetition** — agent re-asks for information the caller already gave.
- **Premature interruption / barge-in** — agent cuts the caller off, especially during slow or grouped delivery (numbers, addresses).
- **Mid-call dropout** — agent stops responding or goes silent mid-conversation.
- **High latency** — long gaps before the agent responds (audio-only; flag for the user to verify against recordings).
- **Caller frustration or confusion** — escalating tone, repeated "what?", "that's not what I said", caller giving up.
- **Wrong or hallucinated output** — agent states a fact, price, or outcome that is incorrect or unsupported.
- **Mispronunciation** — names, domain terms, numbers read wrong by TTS (audio-only; flag for user verification).
- **Disengagement / early hangup** — caller drops before the goal is reached.
- **Compliance / over-disclosure** — agent shares information before verifying identity, or collects data it shouldn't. **Flag these prominently — they are the highest-severity finding regardless of frequency.**
- **Off-the-rails behavior** — agent goes outside its role, loops, or contradicts itself.

### Agent-specific failures

If the user provided a custom list, check each call against it as well. (Example: order numbers captured with a digit missing, or re-asking for a date the caller already gave.) Treat these with the same rigor as the generic checks and report them as their own category.

## Step 4 — Report

Lead with the table, then the summary. Keep it scannable.

Render a markdown table with one row per flagged call:

| Call ID | Time | Duration | Problem(s) | Severity | Evidence |
|---|---|---|---|---|---|

- **Severity:** Critical (compliance/over-disclosure, wrong outcome on a consequential action, agent off the rails) · High (unresolved goal, dropout, repeated interruption) · Medium (latency, repetition, mild confusion) · Low (mispronunciation, minor polish).
- **Evidence:** a short transcript quote or a recording link with timestamp — not a paraphrase. Make it checkable.

Then a short written summary:

- Batch reviewed: N calls (X excluded as no-connect/voicemail/too-short). Of the real calls, M were inspected in full; the others were only triaged through analytics.
- Problem rate: how many of the M inspected calls had at least one flagged issue — state that denominator, and don't present it as a rate for the whole batch.
- Top 3 problem types by frequency among the inspected calls, each with a count.
- Any Critical findings, called out first by name.
- One or two concrete recommendations (prompt, action, voice, or routing changes) tied to the most common or most severe issues.

## Rules

- **Evidence over assertion.** Every flagged problem cites a transcript quote or a recording link. If you can't point to evidence, don't flag it.
- **Don't invent metrics.** If `get_call_analytics` doesn't expose a metric (e.g. latency), say so rather than estimating.
- **Audio-only issues need the recording.** Latency, interruption, dropout, and mispronunciation can't be judged from a transcript, and recordings can't be played over MCP — report transcript-level signals as "suspected", link the recordings, and ask the user to spot-check before treating them as confirmed.
- **Surface compliance issues first** even if they appear once.
- **Don't auto-fix.** This playbook reviews and reports. After the report, ask the user whether they want help fixing the top issues (prompt edit, action change, etc.).
- **Keep it to the batch.** Don't generalize to "the agent always…" from 100 calls — report what this batch shows.

## After the report

Ask the user whether they want you to draft fixes for the top one or two issues (see the `prompt-review` skill for prompt changes), or run a simulation to reproduce a specific failure before changing anything.
