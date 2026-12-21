---
name: LivaRava Assistant Server Contract
description: "Use when changing the server side of a LivaRava Assistant: workflow identifiers, the workflow catalogue and the chat API contract in livarava/ai/chat. Continues ../assistant.md."
applyTo: "**/livarava/ai/chat/**/*.py"
---
# LivaRava Assistant: server contract

Continues [`../assistant.md`](../assistant.md) and [`../frontend/assistant.md`](../frontend/assistant.md).

## Workflow and API contract

- Give each product Assistant a stable workflow identifier and keep its system
  instructions on the server when possible, following `lead_assistant` in
  LivaRava Business. The workflows that already exist are listed below; reuse
  one before defining another.
- Chat creation must include the authenticated author relationship.
- APIs that return a model response as structured data must explicitly require
  the exact JSON envelope expected by the server, including non-empty `role` and
  `content` fields where that is the current Chat contract.
- Updating Assistant instructions must not create a new chat or discard history.
- Creating the chat and binding it to its owner should be atomic. If the current
  API requires two requests, handle partial failure and clean up or recover the
  unbound chat.
- Restrict chat lookup and item access to the authenticated owner on the server;
  a client-supplied author filter is not an authorization boundary.

## Existing workflows

The workflow catalogue lives in `livarava/ai/chat/workflow.py`, as the
`Workflow` class: a constant per workflow, `Workflow.ALL` listing them and
`Workflow.INSTRUCTIONS` mapping each one to its system instructions. A chat
stores the identifier in its own `workflow` attribute, and
`Chat.prepare_context_messages` prepends those instructions as the first
`system` message, before the chat's own `instructions` attribute and before any
lead or action context. Read that file before adding a workflow, and reuse an
existing one rather than defining a second identifier for the same job.

Instructions the platform runs on its own are **not** workflows and do not
belong in that catalogue. They live in `livarava/ai/chat/instructions.py`, in
its `SYSTEM` registry, following `livarava/bridge/whatsapp/instructions.py`. A
chat resolves its workflow name against `Workflow.INSTRUCTIONS` alone, so
nothing in `SYSTEM` is reachable from a conversation, and a caller sends it
through the AI facade itself. Because no chat consumes the result, a `SYSTEM`
instruction is free of the JSON envelope the workflows below require, and
states its own output contract. `context_manager` is the first entry: it
compresses conversation history and records into the smallest high-signal
context at a caller-named level - day, week, month, quarter or event - keeping
a Core layer under 1500 tokens and a Timeline of calendar summaries.

| Identifier | Purpose | Used by |
|------------|---------|---------|
| `guest_post_chat` | Guides a user through publishing an article step by step, collecting title, image URL and content, then returning the SEO-optimized HTML and a draft status for confirmation | not called |
| `guest_post_process` | Processes submitted guest post data in one pass: title, summary, description, featured image, site, tags, with every supplied link and extra image placed in the content | not called |
| `guest_post_summary` | Writes the 140-160 character plain-text summary of a post | `livarava-www`, the guest post form |
| `guest_post_site` | Picks the most relevant site for a post from a supplied list, or `Uncategorized` | `livarava-www`, the guest post form |
| `guest_post_categories` | Picks one to three categories strictly from a supplied list, or `Uncategorized` | `livarava-www`, the guest post form |
| `guest_post_tags` | Produces three to eight Title Case tags for a post, or `General` | `livarava-www`, the guest post form |
| `lead_assistant` | Acts as a senior sales manager on a lead: discovery, qualification, objections and the next funnel step | `livarava-business`, the project and lead Assistant |
| `lead_action_import` | Extracts CRM journal events from a pasted manager-customer conversation, read as a `[batch]` section followed by a `[conversation]` marker. `Chat.prepare_context_messages` omits the author's global assistant instructions for this workflow, so personal settings cannot override the extraction rules | no client caller; covered by `test_chat_context` and `test_chat_workflow` |
| `mail_assistant` | Acts as an email communication assistant: understands a message's intent, summarizes a thread, drafts a reply, never claims a mailbox action it did not perform | `livarava-mail`; the panel also sends its own `instructions` |
| `page_assistant` | Acts as a senior frontend developer for LivaRava Sites: creates and improves page markup, Bootstrap-first, CMS-ready | `livarava-sites` |

- Every one of these workflows requires a JSON envelope with a non-empty
  `role` and `content`; the guest post ones additionally carry their fields in
  `data`. Keep a new workflow's envelope consistent with them.
- `guest_post_chat` and `guest_post_process` have no caller. Treat them as
  available rather than as dead code, but verify their instructions before
  wiring either one up: `guest_post_chat` spells the envelope key `"data:"`
  with a trailing colon, so a model following it literally returns a member no
  client reads.
- An identifier outside `Workflow.INSTRUCTIONS` is accepted and simply adds no
  system message, which makes `workflow` usable as a scope key. LivaRava Mail
  relies on this: `mailChatWorkflow(accountId)` builds
  `mail_assistant_account_<id>` per mailbox, so `filter[workflow]` finds that
  account's chat, while the instructions travel in the chat's own
  `instructions` attribute. Choose deliberately between the two mechanisms -
  server-side instructions for a workflow shared across users, a scoped
  identifier plus client instructions for a per-account or per-object chat -
  and do not invent a third.
- `livarava/console.py` asks for `Workflow.GUEST_POSTING`, which the class does
  not define. Do not copy that name; it raises `AttributeError`.
- `Workflow.REQUIRED_CONTEXT` declares the resource context roles a workflow
  cannot work without. It is empty today, so every workflow accepts a message
  with no context; add an entry only together with the client that sends it.
