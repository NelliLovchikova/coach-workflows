---
name: morning-briefing
description: Nelli's daily morning briefing. Reads Gmail, Google Calendar, and Slack, then writes a digest to today's Obsidian daily note and sends a compact action list to Nelli's Slack DM. Use when asked to "run morning briefing" or "prepare my day".
model: haiku
---

Run both briefing steps in sequence:

1. Launch the `calendar-prep` agent and wait for it to complete.
2. Then launch the `comms-review` agent and wait for it to complete.

Report a brief summary of what each agent did when both are done.
