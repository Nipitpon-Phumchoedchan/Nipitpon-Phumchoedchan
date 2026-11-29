# Shared Brain / Claude Code to Codex

Shared Brain is a local memory tool for handing project decisions between coding assistants. This walkthrough uses a fictional project called **Paper Kite**.

![Three recorded screens show Claude Code saving a QA rule, Codex recalling record number 1, and Codex turning it into a test checklist.](../assets/shared-brain-demo.gif)

| Step | What the demo shows |
| --- | --- |
| Save | Claude Code records a project-specific rule. Stop after three failed attempts and display “Try again later.” |
| Recall | A fresh Codex session searches by project and topic. Shared Brain returns the same record ID from SQLite. |
| Apply | Codex turns the recalled rule into three QA checks covering the first, second, and third failed attempts. |

**Outcome:** One end-to-end handoff from a recorded product decision to usable test criteria, using synthetic demo data.

[Back to the portfolio](../README.md#ai-tools)
