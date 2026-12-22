---
name: debug-action
description: Find out why a Synthflow action or webhook keeps failing, repeatedly or across calls, and fix it — custom HTTP actions that fail or return the wrong data, post-call webhooks that never arrive, bookings that don't get made, transfers or SMS that never fire, and actions the agent never calls. Works from the failing executions to a verified fix. Use this when the user says an action, webhook, booking, transfer or SMS "isn't working", "keeps failing", "never fires" or "stopped working". For what went wrong on one specific call (a call id, number or time), use diagnose-call; to build a new action, use build-action.
---

# Debug Action

## Purpose

Take an action that isn't working, find the cause from real executions, and fix it in the order that works:

**identify → find failing executions → read the config → reproduce → classify → fix → verify → report**

`diagnose-call` explains one call; this skill fixes one action across the calls it runs on. If the user points at a single call and asks what happened, start with `diagnose-call` and come back here once the evidence points at an action. `build-action` builds new actions and has the exact field shapes for each action type; this skill uses those shapes when it fixes one.

## Tools this uses

- **`list_agents`**, **`list_actions`**, **`get_action`** — find the agent and the action. `get_action` returns the action's full stored configuration and the agents it's attached to (`assistants`).
- **`get_agent_actions`** — which actions are attached to the agent, and when (`before`, `during`, `after`). Each row has the agent's `input_variables_mapping` for that action. It doesn't return trigger conditions.
- **`get_agent`** — the agent's prompt and settings. It leaves out webhook URLs, so read the post-call webhook URL from the webhook logs instead.
- **`list_calls`** — calls where the action should have run. Without `from_date`/`to_date` it searches only the **last 7 days**, and it cuts any window longer than **31 days** to 31 days.
- **`get_call_details`**, **`get_call_details_batch`** — `executed_actions` on each call: which actions ran, with what inputs, and what they returned. The batch takes up to 25 calls.
- **`list_webhook_logs`** — executions filtered by `model_id`, `call_id`, `status` (`pending`, `success`, `failed`), `webhook_type` (`custom_action`, `external_webhook`, `inbound_webhook`) and `time_range` (`15m`, `1h`, `24h`, `7d`). `7d` is the longest `time_range`; leave `time_range` out to search **every stored log**, newest first (10 per page by default, up to 50 with `page_size`, more with `page`). A row shows the `webhook_url`, not the action's name.
- **`get_webhook_log_detail`** — one execution's request payload, response payload, status code, duration and error.
- **`initialize_action`** — send a test request through a **custom** action's own stored configuration, credentials included, and mark the action active.
- **`update_action`** — `action_slug`, `update_data`, `confirmed`. It changes the action record itself, for every agent it's attached to.
- **`list_integrations`** — whether the provider behind a booking or other provider-backed action is connected.
- **`start_test_call`**, **`execute_simulation_suite`**, **`get_simulation_session`** — verify the fix on a conversation.
- **`list_agent_versions`**, **`get_agent_version_diff`** — whether the agent changed when the failures started.
- **`search_docs`** — how an action type is meant to behave.

- **Confirmation:** if a tool's description says the server asks the user to confirm the call, don't ask in the chat first: call the tool and leave `confirmed` out, and the server shows the user the change and asks once. Otherwise confirm in the chat: state the change, get the user's explicit yes, then call the tool with `confirmed: true`.
- **Secrets:** never ask the user to paste an API key or token into the chat, and never put one in `update_data` or in the headers of a request you send yourself. If `get_action` shows header or authentication values, don't repeat them in the chat. Credentials go in the action's settings in the Synthflow dashboard.

## Step 0 — Identify the action and the agent

1. **Workspace.** If the agent may be in a subaccount, `list_subaccounts` and pass its `workspace_id` on every call below.
2. **Agent.** Resolve the exact `model_id` with `list_agents`. Never guess.
3. **Action.** `get_agent_actions` for the agent, and pick the action the user means. Confirm it when more than one could fit (two transfer actions, two custom actions on similar endpoints).
4. **Kind of action.** It decides where the evidence is:

| Kind | `type` | Where executions show up |
|---|---|---|
| HTTP API during or before the call | `custom` | `executed_actions` on the call, and `list_webhook_logs` with `webhook_type: "custom_action"` |
| Post-call webhook (the agent's webhook URL) | — | `list_webhook_logs` with `webhook_type: "external_webhook"` |
| Inbound call webhook | — | `list_webhook_logs` with `webhook_type: "inbound_webhook"` |
| Transfer, SMS, booking, extractor, IVR | `transfer`, `sms`, `booking`, `info`, `ivr` | `executed_actions` on the call |

## Step 1 — Find the failing executions

Start from real executions, not from the configuration.

1. **Webhook logs** (custom actions and webhooks): `list_webhook_logs` with `model_id`, the `webhook_type`, `status: "failed"` and `time_range: "7d"`. Then the same without `status`, to see whether it ever succeeds. Match rows to the action by `webhook_url`. Open 2–3 failures with `get_webhook_log_detail`.
2. **Calls** (every action type): `list_calls` for the agent over the period the user describes, with explicit `from_date`/`to_date`, in chunks of at most 31 days. Pick 3–5 calls where the action should have run and read them with `get_call_details_batch`. For each, note whether the action appears in `executed_actions`, its inputs, and its result or error.
3. **Pattern.** Every execution fails, some fail, or the action never runs at all. A start date for the failures. Whether the agent changed then: `list_agent_versions` and, if a version was published near that date, `get_agent_version_diff`.

If there are no executions in the last 7 days, list again without `time_range`: that searches every stored log, newest first. If there are still none, say so and use `executed_actions` on the calls instead.

## Step 2 — Read the configuration

1. `get_action` for the action. Note the fields that matter for its type: for `custom`, `url`, `http_method`, `body`, `input_variables`, `failure_timeout`, `start_message`, `description` and `prompt`; for `transfer`, `phone_number`, `trigger` and `call_transfer_info`; for `sms`, `content` and `condition`; for `booking`, the `config`.
2. Its `assistants` list: every agent it's attached to. A fix changes the action for all of them.
3. `get_agent_actions`: that it's attached to this agent, with the timing you expect (a lookup attached `after` runs once the call has ended).
4. For actions the agent decides to call, `get_agent` and read what the prompt says about the action.

Check the agent's `input_variables_mapping` for the action in the `get_agent_actions` result: every input variable the request needs should map to a source that has a value on this agent's calls. Suspect it when the request reaches the endpoint with empty or wrong variables and the action's `body` and `input_variables` look right.

## Step 3 — Reproduce

For custom actions and webhooks, reproduce the failing request before changing anything.

- **Your own HTTP tool**, if you have one, with the URL, method and body from the failing request in `get_webhook_log_detail` (or built from the action's `body`, with realistic values). It shows the real status code and response. Send no credentials. The log detail has no request headers, so the replay never carries the action's credentials: a `401` or `403` from it only shows the endpoint is up and needs authentication, not that authentication is what fails. Judge that from the real executions: `response_status_code`, `response_payload` and `error_message` in `get_webhook_log_detail`.
- **`initialize_action`** (custom actions only) with `example_variables` for each input. It calls the endpoint with the action's stored configuration, credentials included, so it tests the authenticated path. Before every call, tell the user the endpoint URL, method and the `example_variables` you'll send, say it uses the action's stored credentials, and call it only after their explicit yes, even for a read-only request. It returns the endpoint's response when it succeeds, but only a generic error when it fails, so a failure on its own proves nothing about the cause; use the log detail and your own replay for the details.

Both call the real endpoint. Without an HTTP tool of your own, use the log detail for a custom action, and `initialize_action` once the user has said yes to it. For a post-call or inbound webhook, work from the log detail: say you can't replay the request, or ask the user to send it themselves. Prefer read-only checks (the log detail, a `GET`). Before any request that writes data or sends a message (creates an order, books a slot, sends an SMS or email), show the user the exact URL, method and payload, and send it only after their explicit yes. Use test values.

## Step 4 — Classify the cause

Name one cause, with the evidence for it:

| Cause | Evidence |
|---|---|
| **Wrong URL or method** | `404`/`405`, a DNS or connection error in the log detail or in your own replay. |
| **Authentication** | `401`/`403` or an auth error in the real executions' `get_webhook_log_detail` (`response_status_code`, `response_payload`, `error_message`). A `401` from your own replay without credentials, or a failing `initialize_action` alone, doesn't show it. |
| **Request body** | `400`/`422` and a response naming a field; a `{placeholder}` in `body` that matches no `input_variables` name. |
| **Variable never filled** | The request reaches the endpoint with empty or literal `{placeholder}` values; the caller never gave the value in the transcript, or the mapping is wrong. |
| **Timeout or slow endpoint** | `duration_ms` near the action's `failure_timeout`, or your own replay times out; silence on the call while it ran. |
| **Provider not connected** | Booking or provider-backed action, and `list_integrations` shows the provider missing or `is_configured` false. |
| **Never triggered** | The action is attached but never appears in `executed_actions`, though the transcript shows the moment it should have run. The cause is in the action's `description`/`prompt`, `trigger` or `condition`, or in the agent's prompt. |
| **Not attached, or wrong timing** | Missing from `get_agent_actions`, or attached `after` when it was needed `during`. |
| **Receiver's problem** | The request is correct and reaches the endpoint, which returns `5xx` or an error of its own. The fix is on the user's side. |

If the evidence fits more than one cause, say which you checked and what's left. Don't present a likely cause as confirmed.

## Step 5 — Fix

Tell the user the cause, the fix, and every agent in the action's `assistants` list that the fix affects, before anything else.

- **Action fields** (URL, method, body, input variables, timeout, `start_message`, `description`, `trigger`, `condition`): `update_action` with only the changing fields in `update_data`, using the field names `get_action` returned. If its description says the server asks the user to confirm, leave `confirmed` out and let the server ask. Otherwise show the user the fields that change and the agents affected, get a yes, and pass `confirmed: true`. See `build-action` for the shape of each type.
- **Custom actions:** `initialize_action` after every change, after the user's explicit yes (Step 3). The action isn't active until it succeeds.
- **Credentials:** the user sets them in the action's settings in the Synthflow dashboard. Then `initialize_action` again.
- **Provider not connected:** the user connects it on the Integrations page. Nothing to change on the action.
- **Attachment or timing:** detach and attach again with the right `attachment_type`. Both change the live agent immediately and the re-attached action loses its trigger condition and input-variable mapping. Pass the old `input_variables_mapping` when you attach it again (fixed values show as `***REDACTED***` and are lost by the detach, so ask the user for them); the user sets the trigger condition again in the Synthflow dashboard. Follow "Attachments go live at once" in `safe-agent-change`.
- **Agent prompt or post-call webhook URL:** `update_agent` through `safe-agent-change` (draft, diff, publish on approval).
- **Input-variable mapping:** call `attach_action_to_agent` again with the same `action_slug` and `attachment_type` and the full new `input_variables_mapping`. It replaces the whole mapping, so start from the one `get_agent_actions` returned. It changes the live agent at once, so follow "Attachments go live at once" in `safe-agent-change`.
- **Receiver's problem:** report what the endpoint returned, with the request, so the user can take it to whoever runs it.

If the action is shared with agents that shouldn't change, don't edit it in place: suggest a new action for this agent (`build-action`) instead.

## Step 6 — Verify

1. `initialize_action` (custom actions) or your own replay returns the expected status and body. For a webhook you can't replay, skip to the conversation check below. `initialize_action`, and any replay that writes data or sends a message, needs the user's explicit yes first (Step 3).
2. A conversation that should run the action: a simulation (see `regression-test`), or `start_test_call` to the user's own phone number. Ask for the number; don't guess one.
3. `get_call_details` on that call: the action is in `executed_actions` with the expected inputs and result. For custom actions and webhooks, `list_webhook_logs` with the `call_id` and `get_webhook_log_detail` show a success.

Report the fix as verified only once a real execution shows it working. If you could only reproduce the request, say the fix is untested on a call.

## Step 7 — Report

- **Action:** name, slug, type, the agents it's attached to, and the agent you debugged.
- **Symptom:** what failed, how often, since when (with the counts and dates you checked).
- **Cause:** confirmed or likely, with the evidence — status codes, a short response body, the transcript line.
- **Fix:** what changed, on which agents, and anything the user must still do in the dashboard (credentials, and the trigger condition after a re-attach).
- **Verification:** the call or simulation id that shows it working, or "not yet verified on a call".

## Rules

- **Evidence first.** Read real executions before forming a theory; don't change config on a guess.
- **Read before you write.** `get_action` before every `update_action`; `get_agent_actions` before attaching or detaching.
- **Shared actions change everywhere.** Name every affected agent before changing an action.
- **Confirm once.** When the tool's description says the server asks the user, leave `confirmed` out and don't also ask in the chat; otherwise get an explicit yes in the chat before `confirmed: true`.
- **No secrets in chat or payloads.** Credentials go in the dashboard.
- **Initialize every custom action change.**
- **Real endpoints have side effects.** Prefer read-only checks; show the exact URL, method and payload and get an explicit yes before any test request that writes data or sends a message.
- **Say what you can't do.** Input-variable mappings, trigger conditions, and telephony internals behind a transfer aren't visible over MCP; say so and point to the dashboard or Synthflow support.
