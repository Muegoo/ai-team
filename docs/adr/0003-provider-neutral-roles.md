# ADR 0003: Define roles by position, not provider

- Status: accepted
- Date: 2026-12-28
- Decision: the same rules apply in Claude, Codex, and Gemini sessions. The agent in the session the user opened is the controller; it may execute the work itself or delegate it. Models are matched to the difficulty and risk of the task. This replaces the earlier limits (Codex Astra/Sol as the only controllers, Codex Terra/Luna as the only executors, Gemini for web search and work-log records only).
- Reason: the owner uses all three tools, and the earlier limits barred two of them from ordinary development work.
- Consequences: authorization and data boundaries are unchanged. `scripts/lessons.py` accepts a reviewer label from any of the three providers. Labels remain supplied metadata, not proof of identity.
