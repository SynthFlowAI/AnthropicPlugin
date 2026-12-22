---
name: safe-agent-change
description: Edit, publish or roll back a live Synthflow voice agent safely — record a baseline, save a draft, review the diff, publish only on approval, verify, and roll back if needed. Use this whenever the user wants to change an agent's prompt, greeting, voice, LLM, transcriber or any other setting, publish a draft, or undo a change, e.g. "update the prompt", "change the voice", "fix the agent", "publish the draft", "push this live", "roll back the agent" or "undo the last change". To create or change an action, use build-action; to change many agents at once, agency-audit.
---

# Safe Agent Change

## Purpose

Change a live agent without breaking what already works. Every edit goes through the same loop:

**baseline → draft → diff → approval → publish → verify** (→ rollback if verify fails)

Some changes skip the draft: a few agent settings, such as the name and phone number, and attaching or detaching actions and knowledge bases go live as soon as they're saved, so each needs its own approval (see Step 2).

Agents that skip steps in this loop are where most production incidents start: attached actions silently lost on republish, a prompt from one agent written over another, a failed update retried on top of a draft that had in fact been saved, or a draft published that changed more than the user asked for.

## Tools this uses

- **`get_current_workspace`**, **`list_subaccounts`** — confirm which workspace the agent lives in.
- **`list_agents`**, **`search_agents_by_prompt`** — find the agent when the user hasn't given a `model_id`.
- **`get_agent`** — the live agent's settings and prompt (not the draft's).
- **`get_agent_actions`** — the actions attached to the agent: slug, name, action type, attachment type and `input_variables_mapping` for each. It doesn't return trigger conditions.
- **`list_agent_versions`** — published versions and any existing draft.
- **`update_agent`** — saves most changes as a **draft**, but the fields listed under "Fields that go live at once" below apply to the live agent immediately.
- **`get_agent_version_diff`** — what the draft changes compared to live: each changed field with its full old and new value.
- **`publish_agent_draft`** — makes the draft live.
- **`attach_action_to_agent`**, **`detach_action_from_agent`**, **`attach_knowledge_base_to_agent`**, **`detach_knowledge_base_from_agent`** — change the **live agent immediately**, not the draft. See "Attachments go live at once" below.
- **`rollback_agent_version`** — restores a previously published version.
- **`list_voices`** — required before any voice change.

Show every diff to the user yourself, in the chat.

## Step 0 — Pin the target

1. **Workspace.** If the agent may live in a subaccount, call `list_subaccounts` and pass that subaccount's `workspace_id` on every call below. Never guess or reuse a `workspace_id` from elsewhere — tools reject any workspace that isn't the current one or one of its subaccounts.
2. **Agent.** Resolve the exact `model_id`. If the user named an agent, use `list_agents` (or `search_agents_by_prompt`) and confirm the match when more than one agent could fit. Never guess.
3. **Environment.** If the user keeps separate dev/test and production agents, confirm which one this change is for. Default to the test agent when one exists and the user hasn't said otherwise.

## Step 1 — Record a baseline

Before changing anything, capture and keep in the conversation:

- `get_agent` — the live prompt and the settings you're about to touch.
- `get_agent_actions` — every attached action: slug, name, action type, attachment type and input-variable mapping. Trigger conditions aren't in this result; don't claim to have recorded them.
- `list_agent_versions` — the version marked `is_current=true` (your rollback target) and whether a **draft already exists**.

**If a draft already exists,** stop and tell the user. Run `get_agent_version_diff` to show what it contains, and keep that result. Someone may have unpublished work in progress — your update would land on top of it, and publishing would ship their changes too. Ask whether to build on it or start from live; don't publish someone else's draft without them saying so.

**No tool discards a draft.** None of these MCP tools can delete or reset a draft, and `rollback_agent_version` can't target the current version, so it can't clear one either. If the user wants to start from live while a draft exists, tell them the choice:

- Discard the draft in the Synthflow app first, then come back and run Step 1 again, or
- Go ahead anyway, knowing `update_agent` builds on the existing draft, and publishing ships that draft's changes along with theirs.

Don't claim to have reset the draft, and don't try to fake it by sending the live values back through `update_agent`.

## Step 2 — Save the draft

Call `update_agent` with **only the fields that change**. Every field in `update_data` is optional; anything you leave out is left alone.

### Fields that go live at once

These `update_data` fields are not versioned. `update_agent` writes them to the **live agent immediately**, with no draft, no diff and no publish step, and `rollback_agent_version` doesn't undo them:

- `agent_name`
- `phone_number` (this also reconfigures the number's SIP trunk), `attached_phone_numbers`, `phone_number_sid`
- `sip_domain`, `sip_outbound_trunk_id`, `sip_twilio_trunk_username`, `sip_twilio_trunk_password`, `use_amd_from_telephony_provider`
- `rate_limit_per_minute`, `is_consent_enabled`, `memory_store_id`
- `widget_allowed_domains` (once domain checks are switched on, the chat and call widgets may stop loading on any website left out; today nothing reads it)
- `vector_database_use_generation`, `vector_database_generation_system_prompt`
- `image_url`, `is_public`, `is_template`, `widget_id`, `success_message`, `error_message`, `feature_flags`, `pricing_plan_ids`, `json_test_flow_designer`, `is_loading`

If the change includes any of them:

1. Tell the user, before calling `update_agent`, which of these fields you'll send, the old and new value of each, and that they take effect on live calls straight away.
2. Send them only after the user explicitly approves that live change. Approval of the draft, or of the change as a whole, doesn't cover it.
3. Send them in their own `update_agent` call, separate from the draft fields, so a draft edit never carries a live change along with it.
4. Read them back with `get_agent` afterwards. They won't appear in `get_agent_version_diff`.

### Attachments go live at once

`attach_action_to_agent`, `detach_action_from_agent`, `attach_knowledge_base_to_agent` and `detach_knowledge_base_from_agent` don't touch the draft's review loop. Each one changes the **live agent immediately** and saves a new published version. If a draft exists, it takes the same change, so publishing it later doesn't undo it. There's no diff to review and no publish step. Treat them like the fields above:

1. Before calling one, tell the user which action or knowledge base you'll attach or detach, on which agent (and, for an action, its attachment type), and that live calls change straight away.
2. Call it only after the user explicitly approves that live change. Approval of a draft, or of the change as a whole, doesn't cover it. If the tool's description says the server asks the user to confirm, the server's prompt is that approval: tell the user what will happen first, then call it with `confirmed` left out.
3. Check the tool result. If the user declined or cancelled the server's confirmation, nothing changed: say so. If the call returned an error, don't assume either way, and don't retry on your own: read the attachments back with `get_agent_actions` or `get_agent_knowledge_base` and tell the user what the live agent has now. Otherwise read the result back with `get_agent_actions` or `get_agent_knowledge_base`. A detached action re-attached later loses its trigger condition and input-variable mapping; pass its old `input_variables_mapping` when you re-attach it to restore the mapping. Fixed values (`hardcoded_value`) show as `***REDACTED***` and can't be carried over a detach: ask the user for them again.

Rules for the draft payload:

- **Prompt edits:** start from the prompt the draft will build on, apply the edit, and send the whole result — `update_agent` replaces the draft's prompt with what you send.
  - Building on an existing draft (Step 1): if that draft's `get_agent_version_diff` shows a `prompt` change, start from its `new_value`, which is the draft's full prompt. Starting from `get_agent` there would throw away the unpublished prompt edits. If the draft doesn't change the prompt, start from `get_agent`.
  - No draft (including after the user discarded it in the Synthflow app): start from the prompt `get_agent` returned for **this same `model_id`** in Step 1.
  - Never send a prompt taken from another agent, a local file that might be stale, or an earlier read from before someone else changed it.
- **Voice changes:** call `list_voices` first, then send all six voice fields together: `voice_id`, `voice_name`, `voice_accent`, `voice_language_code`, `voice_preview_url`, `voice_is_recommended`. Sending only `voice_id` leaves the agent's voice settings inconsistent.
- **Don't send `action_bindings`.** Neither tool returns the attached actions' trigger conditions, so you can't build a complete list, and a list without them would lose them. To change which actions are attached, use `attach_action_to_agent` or `detach_action_from_agent`. They change the live agent at once, not the draft, so follow "Attachments go live at once" above. To change an attached action's input-variable mapping, call `attach_action_to_agent` again with the same `action_slug` and `attachment_type` and the full new `input_variables_mapping`: it replaces the whole mapping, so start from the one `get_agent_actions` returned, and it goes live at once like any attach. Changing a trigger condition isn't possible with these tools: point the user to the Synthflow dashboard.
- **Known publish-time constraints**, so the draft doesn't fail later:
  - `synthesizer_fallback_provider` must differ from `voice_provider`.
  - `transcriber_endpointing` must be `100` or `300`.

**If `update_agent` returns an error, do not retry blindly.** Some errors are returned after the draft was in fact saved. Run `get_agent_version_diff` first:

- The diff shows your change → the draft was saved. Continue to Step 3.
- The diff is empty or unchanged → the update didn't apply. Read the error, fix the payload (usually a validation problem with one field), and try once more with a smaller change. If it fails again, stop and report the exact error to the user.

## Step 3 — Review the diff

**No draft?** If the change was only fields that go live at once or attachments (for example renaming the agent with `agent_name`), no draft was saved. Skip this step and Step 4. First check each tool result: if a call returned an error, or the server's confirmation prompt was declined or cancelled, that change didn't happen — report that nothing changed for it, and don't call it again without the user asking. For the calls that succeeded, verify the change with `get_agent` and `get_agent_actions` (Step 5, items 2 and 3), and report it as applied live, with no draft and no publish, only once the read-back shows it.

Call `get_agent_version_diff` with no `version_id` (it defaults to the draft compared with live). Show the user every changed field.

Check before asking for approval:

- **Only the intended fields changed.** Flag anything else — including fields the platform normalised (for example a `null` becoming a default value) — and say whether it matters.
- **Attached actions are intact.** If the diff has no `attached_actions` change, the draft leaves every attachment as it is live, including trigger conditions and input-variable mappings. If it does, its old and new values list each attachment with its `action_id`, attachment type, trigger condition and input-variable mapping: check that only the attachments the user asked to change differ. If any other attachment is removed or altered, stop. Don't publish. Tell the user, and start the draft again from live. Re-attaching a dropped action with `attach_action_to_agent` changes the live agent at once, so it needs its own approval (see "Attachments go live at once").
- **Prompt changes match the request.** For prompt edits, quote the changed lines, not the whole prompt.

For a non-trivial prompt change, offer to run the `prompt-review` skill on the new prompt, or the `regression-test` skill against a test copy of the agent (made with `clone_agent`), before publishing.

## Step 4 — Publish on explicit approval

Call `publish_agent_draft` **only after the user has seen the diff and said yes** in this conversation. A request to "make the change" is not approval to publish — the draft is the change; publishing is a separate decision.

Pass a short `description` saying what changed and why (for example "Ask for confirmation before booking; fixes double bookings"). It shows up in the version history.

If publishing fails, report the exact error. Common causes are the constraints listed in Step 2.

## Step 5 — Verify the published state

Publishing succeeding isn't the same as the agent being right. Verify:

1. `list_agent_versions` — a new version is `is_current=true` and no draft remains.
2. `get_agent` — the changed fields hold the new values.
3. `get_agent_actions` — compare with the Step 1 baseline (slug, name, action type, attachment type, input-variable mapping), minus any action the user asked to remove. **Every other action that was attached before is still attached**, with the same mapping, and the removed ones are gone. This result can't show trigger conditions; for those, rely on the Step 3 diff, and say so in the report.

If an action the user didn't ask to remove went missing, tell the user straight away, and offer either to roll back, or to re-attach it with `attach_action_to_agent`, which goes live at once and needs its own approval (see "Attachments go live at once"). Re-attaching restores its input-variable mapping only if you pass the baseline's `input_variables_mapping` (fixed values excepted: ask the user for those again), and never restores its trigger condition: tell the user to restore that in the Synthflow dashboard, or roll back instead.

Suggest a test call or simulation to confirm behaviour, especially for prompt and voice changes.

## Rolling back

Use this when verification fails, or when the user asks to undo a change. Always in this order:

0. **Baseline.** If you didn't run Step 1 in this conversation (the user only asked to roll back), record it now: `get_agent_actions` for every attached action (slug, name, action type, attachment type), and `get_agent` for the live settings.
1. `list_agent_versions` — call it **fresh**, even if you listed versions earlier. Copy `version_id` values verbatim from this output.
2. `get_agent_version_diff` with `version_id` = the target version and `compare_with` = the row with `is_current=true`. Show the user what will change. In the same message, if step 1 showed a draft, warn the user that rolling back **clears that draft** and its unpublished changes are lost; the user must see this before they approve.
3. `rollback_agent_version` with the target `version_id`. If its description says the server asks the user to confirm, call it without asking in the chat first: the server's prompt is the confirmation. Otherwise call it **only after the user confirms** in the chat. If the confirmation was declined or cancelled, or the call returned an error, nothing was rolled back: say so, and skip the verification below.

Rollback creates a new version, doesn't delete history, and clears any existing draft. You can't roll back to the version that's already current.

After rolling back, verify it as in Step 5, but against the rollback: `list_agent_versions` shows a new current version and no draft; `get_agent` holds the target version's values for the fields the step 2 diff showed; and `get_agent_actions` matches the baseline, changed only by the attachments the step 2 diff showed changing.

## Report

End with a short summary:

- Agent and workspace changed.
- What changed (fields, and the key prompt lines).
- Published version number, or "draft saved, not published".
- Any fields or attachments that went live at once, outside the draft.
- Verification result: actions intact yes/no (by name and attachment type), fields confirmed yes/no.
- The version to roll back to if needed.

## Rules

- **Draft first, always.** Never publish without showing the diff. `update_agent` saves a draft, except for the fields that go live at once (Step 2), which need their own explicit approval before you send them. Attaching or detaching actions and knowledge bases always goes live at once and needs the same approval.
- **Explicit approval to publish.** Approval to edit isn't approval to publish.
- **One agent at a time.** When changing several agents, run the full loop for each one. Use a bulk change only when the user explicitly asks for one: follow the bulk-change steps under "Fixing gaps" in `agency-audit`.
- **Preserve what you didn't touch.** Attached actions, voice settings, and anything else outside the request must come through unchanged — check it, don't assume it.
- **Never invent IDs.** `model_id`, `workspace_id`, and `version_id` come from a fresh tool result, never from memory or guesswork.
- **Stop and report rather than improvise.** If a tool can't do what's needed (for example, editing a Flow Designer graph node by node), say so and point the user to the Synthflow dashboard rather than working around it.
