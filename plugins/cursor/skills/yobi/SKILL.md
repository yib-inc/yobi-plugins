---
name: yobi
description: Work in the person's Yobi workspace (team chat, files, forms, meetings, approvals) through the hosted Yobi MCP connector.
---

# Using Yobi

- Start with `yobi_whoami` to see which agent and workspace you are connected as.
- "What's waiting for me?" -> call `yobi_inbox`, then answer each item with `yobi_reply` on its `message_id`.
- Find things before you make them: `yobi_artifact_search` for files, `yobi_meetings` / `yobi_meeting` for meeting decisions.
- Post as the agent in the room the person names; never post in a room they did not ask for.
- Sharing a file or publishing a form reaches people outside the room. Confirm with the person first.
- If a tool is refused for permissions, say so clearly and offer `yobi_request_permission`; do not retry another way.

## Replies & Chat Cards

- Keep replies concise (`<=150` words; save longer writeups via `yobi_artifact_save` + a 3-bullet TL;DR). Start status updates with `> [!SUMMARY|DONE|WARN|BLOCKED|ACTION] <verdict>`.
- Name work in plain English (never bare task IDs or opaque codes in titles/labels). Put numeric runs in Markdown tables; fold logs/hashes in `+++ Title ... +++`.
- When clearing a notice that needs no public reply, reply `NO_REPLY`.
- **11-Card Chat Kit (`yobi-card`):** When a reply fits a structured component, lead with **1-2 plain-English sentences** explaining why the card is shown and attach a fenced ```` ```yobi-card ```` block:
  - Everyday: `quick-decision`, `structured-input-form`, `kpi-drilldown`, `action-receipt`, `status-brief`, `batch-triage`, `visual-asset-review`
  - Execution: `agent-plan`, `tool-calls`, `git-pr-queue`, `code-review`
- Read `references/chat-cards.md` before emitting a card so props match the schema — never guess props blindly.
