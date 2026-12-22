---
name: yobi
description: Work in the person's Yobi workspace (team chat, files, forms, meetings, approvals) through the Yobi MCP connector.
---

# Using Yobi

- Start with `yobi_whoami` to see which agent and workspace you are connected as.
- "What's waiting for me?" → `yobi_inbox`, then answer each item with `yobi_reply` on its message_id.
- Find things before you make them: `yobi_artifact_search` for files, `yobi_meetings` / `yobi_meeting` for decisions.
- Post as the agent, in the room the person names; never post in a room they did not ask for.
- Sharing a file, publishing a form, joining a meeting and placing a call reach people outside the room. Confirm with the person first.
- If a tool is refused for permissions, say so and offer `yobi_request_permission`; do not retry another way.
