---
name: build-knowledge-base
description: Turn a website, document, FAQ or pasted content into a Synthflow knowledge base an agent can search during calls — reuse or create the knowledge base, split the content into well-named items, attach it with search instructions, and check the agent answers from it. Use this whenever the user wants to give an agent knowledge, load their website or FAQ, add product or policy information, or fix an agent that doesn't know an answer it should, e.g. "add my website to the agent", "create a knowledge base", "upload our FAQ" or "the agent should know our prices". If one call went wrong for another reason, use diagnose-call.
---

# Build Knowledge Base

## Purpose

Give an agent the facts it needs, in a form it can find during a call. The loop:

**reuse or create → gather sources → plan items → add items → attach → check retrieval → report**

A knowledge base (KB) is searched while the call runs: the agent looks up passages that match what the caller said. Small, focused, clearly named items are found more reliably than one large dump, so most of the work is in planning the items.

## Tools this uses

- **`list_knowledge_bases`**, **`get_knowledge_base`**, **`get_knowledge_base_item`** — existing KBs, their items, and one item's text (cut at 8,000 characters).
- **`get_agent_knowledge_base`** — the KB attached to an agent now, its `search_instructions`, and its items.
- **`fetch_url`** — read a public web page as text. Long pages are cut at 8,000 characters, ending in `[truncated]`. JSON responses (`content_type: "json"`) are cut at the same length with no marker.
- **`create_knowledge_base`** — `name`, optional `default_search_instructions`.
- **`add_knowledge_base_item`** — `slug`, `type`, `name`, and `text` (for `type: "text"`) or `link` (for `type: "link"`). Those are the only two types. The item is searchable as soon as the call returns.
- **`delete_knowledge_base_items`** — `slug`, `item_slugs`, `confirmed`. Cannot be undone.
- **`attach_knowledge_base_to_agent`** — `model_id`, `slug`, optional `search_instructions`, `confirmed`. Changes the **live agent immediately** and saves a new version; it doesn't go through a draft.
- **`detach_knowledge_base_from_agent`** — `model_id`, `confirmed`. Also live at once.
- **`get_agent`**, **`list_agents`** — the agent and its prompt.
- **`execute_simulation_suite`**, **`get_simulation_session`**, **`start_test_call`**, **`get_call_details`** — check that the agent answers from the KB.

`add_knowledge_base_files` doesn't work over MCP: it needs attachment ids that only exist in Synthflow's in-app assistant. To add PDFs, Word files and other documents, ask the user to upload them to the KB on the Knowledge Base page in the Synthflow app, or to paste the text so you can add it as `text` items.

- **Confirmation:** if a tool's description says the server asks the user to confirm the call, don't ask in the chat first: call the tool and leave `confirmed` out, and the server shows the user the change and asks once. Otherwise confirm in the chat: state the change, get the user's explicit yes, then call the tool with `confirmed: true`.
- **Secrets and personal data:** never put API keys, passwords, internal-only links, or callers' personal data (names, phone numbers, account details) in a KB. Anything in it can be read out to any caller.

## How the agent uses a knowledge base on a call

Knowing this decides how to write the items and the search instructions:

- **It's a tool call, made only when needed.** The KB isn't loaded into the agent's prompt. During a call the agent's LLM has a `search_knowledge_base` tool and decides, turn by turn, whether to call it. It calls it when the caller's request matches the KB's **search instructions**, which are sent to the LLM as the tool's use condition. With empty search instructions the tool isn't offered at all, so the agent never searches.
- **Never on the greeting or an idle reminder.** The first message and "are you still there?" reminders don't search.
- **It searches, then answers.** The LLM writes a short search query from the conversation, the KB returns the closest passages, and the agent answers from them. The caller's exact words don't have to match the item text, but the passage has to say the fact plainly.
- **There's a stall while it searches.** The agent says a short lead-in straight away ("Let me look that up for you"), and a second "still looking" line if the search takes more than a few seconds. Searching adds a pause to that turn, so search instructions should cover questions that need the KB, not every turn.

## What can't be done over MCP

Say so when the user asks for one of these, and point them to the Knowledge Base page in the Synthflow app:

- **Editing an item in place.** There's no update tool. To change an item, add the corrected version as a new item, then delete the old one with `delete_knowledge_base_items` (see Step 3).
- **Renaming a KB or changing its default search instructions, or the retrieval threshold and result count.** Per-agent search instructions can be set when attaching (Step 4).
- **Uploading files**, and crawling a whole website in one go. Add pages one by one as `link` items instead.

## Step 0 — Pin the target

1. **Workspace.** If the agent is in a subaccount, `list_subaccounts` and pass its `workspace_id` on every call. The KB and the agent must be in the same workspace, or attaching fails.
2. **Agent.** Resolve the exact `model_id` with `list_agents`. Never guess.
3. **What the agent should answer.** Ask for 3–5 example questions callers ask. They drive the plan in Step 2 and the check in Step 5.

## Step 1 — Reuse or create

1. `get_agent_knowledge_base` for the agent. **An agent has one KB at a time**, and attaching another replaces it. If one is attached, the default is to add to it rather than create a new one. Show the user its items.
2. If none is attached, `list_knowledge_bases` with a search term. An existing KB may be the right one to reuse.
3. Only if nothing fits, and after the user says yes to the name and search instructions, `create_knowledge_base` with a clear `name` (company and topic, e.g. "Acme Dental — services and policies") and `default_search_instructions` saying when to search it (e.g. "Search when the caller asks about services, prices, opening hours, or insurance").

**A reused KB may be shared**, whether it's the attached one or one from the list. MCP can't list which agents use a KB, so warn the user: every item added to it reaches live calls as soon as it's added, for every agent that uses it. They can check which agents use it in the Synthflow app.

## Step 2 — Gather the content and plan the items

**Sources:**

- **Public web pages:** decide per page.
  - A page with stable, mostly relevant content: add it as a `link` item. Synthflow indexes that one page; it doesn't follow links from it.
  - A page with a lot of navigation, ads or unrelated text, or one you need to split by topic: read it with `fetch_url` and add the relevant parts as `text` items. `fetch_url` cuts long pages at 8,000 characters, so check for `[truncated]` and don't present a cut page as complete. A JSON response is cut with no marker: if its `content` is 8,000 characters long, treat it as cut.
  - Pages behind a login can't be fetched; ask the user to paste the content.
- **Documents:** the user uploads them in the Synthflow app, or pastes the text. Uploaded files are read as plain text and cut into passages of about 450 tokens: there's no OCR, so scanned pages and photos give the agent nothing to find, and tables come out as jumbled text. Prefer pasting the content, or a clean text or text-based PDF version of it.
- **Pasted content:** add it as `text` items.

**Plan, and show the plan before adding anything:**

- **One topic per item.** Opening hours, pricing, returns policy, each service — separate items. A caller's question should match one item well.
- **Sensible size.** A few paragraphs to a page or two per item. Split long content by heading.
- **Clear names.** The `name` says what the item covers: "Pricing — monthly plans", not "Page 3" or "FAQ".
- **Self-contained text.** Each item makes sense on its own: repeat the product or service name instead of "it" or "the above".
- **Spoken-friendly facts.** Keep exact prices, hours, addresses and numbers; drop navigation text, cookie banners and marketing filler.
- **Text, not tables or images.** Write table rows out as sentences ("The Basic plan costs $29 a month and includes 500 minutes"), and describe what an image or chart shows in words. The search only sees text, and a row of numbers out of its table can't answer a question.
- **No duplicates.** Compare with the KB's existing items (`get_knowledge_base`); update rather than add a second version of the same topic.
- **Nothing that shouldn't be said to a caller** (see Secrets and personal data above).

List the planned items (name, type, one-line summary, source). Unless you created the KB in Step 1, treat it as live: an added item changes what callers hear on live calls straight away, so get the user's explicit yes to the list before any `add_knowledge_base_item`, however few the items.

## Step 3 — Add the items

Call `add_knowledge_base_item` once per item, with the KB's `slug`.

- `type: "text"` with `name` and `text`, or `type: "link"` with `name` and `link`.
- Check each result. If one fails (for example a link that isn't public), report it and carry on with the rest.
- **Replacing an item:** add the new version first, and delete the old one with `delete_knowledge_base_items` only once the new one shows up in `get_knowledge_base`. If adding it failed, keep the old item and report it. Deleting can't be undone. If its description says the server asks the user to confirm, name the items you'll delete and call it with `confirmed` left out. Otherwise list the items, get the user's yes, and call it with `confirmed: true`.

Then `get_knowledge_base` to confirm every planned item is there.

## Step 4 — Attach to the agent

Skip this if the KB was already attached in Step 1 and its search instructions still fit.

1. Tell the user that attaching changes the live agent straight away, with no draft to review or publish, and that it **replaces** any KB the agent has now (name it).
2. Write `search_instructions` for this agent: when to search, in terms of what callers ask (e.g. "Search when the caller asks about prices, opening hours, services, or insurance. Don't search for booking requests."). They're the only thing that makes the agent search, so they can't be empty. Leave them out only if the KB's default search instructions already fit this agent.
3. Confirm the attach: if `attach_knowledge_base_to_agent`'s description says the server asks the user, call it with `confirmed` left out. Otherwise tell the user which KB you'll attach to which agent, get a yes, and call it with `confirmed: true`.
4. Check the result: if the user declined or cancelled the server's confirmation, or the call returned an error, nothing changed. Otherwise read it back with `get_agent_knowledge_base`.

Re-attaching the same KB to change its search instructions also resets the agent's retrieval threshold and result count to the KB's defaults. Tell the user if they had tuned those in the app.

If the agent's prompt should mention the KB (for example "If you don't find the answer, offer to take a message"), make that change through `safe-agent-change`. Don't tell the prompt to "use the knowledge base": the search instructions decide when it searches (see `prompt-review`).

## Step 5 — Check retrieval

Ask the example questions from Step 0 and check the answers match the KB:

- **Simulation** (no phone call): a small suite with one case per example question, and success criteria like "The agent states the Saturday opening hours as 9am to 1pm." See `regression-test`.
- **Test call:** `start_test_call` to the user's own number (ask for it), then `get_call_details` for the transcript.

For each question whose answer is in the KB, the agent must give the right fact. "I don't know" counts as a failed check, the same as a wrong or invented answer. Saying it doesn't know is only right for a question the KB doesn't cover. A failed check usually means the item is missing, too broad, or named vaguely, or the search instructions don't cover that kind of question: fix the item (Step 3) or the instructions (Step 4) and check again.

## Step 6 — Report

- KB name and slug, new or reused, and the agents known to use it (MCP can't list them all).
- Items added (name, type, source), items replaced or removed, and any that failed.
- Attachment: to which agent, with which search instructions, and which KB it replaced, if any.
- Retrieval check: each example question with pass or fail and the evidence (simulation result or transcript line).
- What the user still needs to do in the app (file uploads, KB settings), if anything.

## Rules

- **Reuse before creating.** One KB per agent; extend the attached one unless there's a reason not to.
- **Plan before adding.** Show the items before you create them. On a KB you didn't just create, get an explicit yes before adding any item: it's live at once.
- **Attaching is live and replaces.** Name the KB it replaces and get approval for the live change.
- **Confirm once.** When the tool's description says the server asks the user, leave `confirmed` out and don't also ask in the chat; otherwise get an explicit yes in the chat before `confirmed: true`.
- **Nothing private in a KB.** Callers can hear anything in it.
- **Don't invent facts.** Only add what a source or the user gave you; flag gaps instead of filling them.
- **Say what you can't do.** File uploads, editing items in place, and KB settings need the Synthflow app.
