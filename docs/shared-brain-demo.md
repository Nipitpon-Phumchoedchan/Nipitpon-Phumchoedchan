# Shared Brain / Claude Code to Codex

Shared Brain is a local memory tool for handing project decisions between coding assistants. This walkthrough uses a fictional project called **Paper Kite**.

## Learning activity and graph

In a separate Paper Kite run, I saved a synthetic QA decision, recorded a lesson about when to stop retrying, and linked the related topics. The live feed records **New lesson**. The graph includes the learned memory and the linked Failure handling and Try again later topics.

![Shared Brain live activity showing the New lesson and New decision events for Paper Kite](../assets/shared-brain-learning.png)

![Shared Brain 3D knowledge graph with one learned lesson and connected project, topic, and UI message nodes](../assets/shared-brain-graph.png)

I verified the graph grew from **3 to 6 nodes** and **2 to 6 links** in the demo database. These screenshots come from Shared Brain running against that isolated synthetic database.

## Assistant handoff

![Three recorded screens show Claude Code saving a QA rule, Codex recalling record number 1, and Codex turning it into a test checklist.](../assets/shared-brain-demo.gif)

| Step | What the demo shows |
| --- | --- |
| Save | Claude Code records a project-specific rule. Stop after three failed attempts and display “Try again later.” |
| Recall | A fresh Codex session searches by project and topic. Shared Brain returns the same record ID from SQLite. |
| Apply | Codex turns the recalled rule into three QA checks covering the first, second, and third failed attempts. |

**Outcome:** One end-to-end handoff from a recorded product decision to usable test criteria, using synthetic demo data.

[Back to the portfolio](../README.md#ai-tools)
