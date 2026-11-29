<p align="center">
  <img src="assets/portfolio-banner.png" width="100%" alt="Nipitpon Phumchoedchan. Engineering portfolio in software, AI tools, and robotics.">
</p>

<p align="center">
  <a href="#ai-tools">AI Tools</a> &nbsp;·&nbsp; <a href="#robotics">Robotics</a>
</p>

I build software and engineering prototypes. This portfolio brings together tools I’ve built for AI-assisted development and experiments in robot control, with demos and results you can inspect.

## AI Tools

### Shared Brain

A local project-memory tool that lets Claude Code and Codex pick up the same work across sessions. It stores project decisions in SQLite and exposes them through MCP.

**Demo result:** Claude Code saved one QA rule for a fictional project. A fresh Codex session retrieved the same record ID and turned the rule into a three-step test checklist.

[![Shared Brain live activity with a new lesson recorded for Paper Kite](assets/shared-brain-learning.png)](docs/shared-brain-demo.md#learning-activity-and-graph)

[![Shared Brain’s 3D graph with connected Paper Kite topic and learned-lesson nodes](assets/shared-brain-graph.png)](docs/shared-brain-demo.md#learning-activity-and-graph)

A separate run in the Shared Brain UI records a new lesson and links related topics. The synthetic graph grows from **3 to 6 nodes** and **2 to 6 links**.

[See the learning activity and graph](docs/shared-brain-demo.md#learning-activity-and-graph) · [View the assistant handoff](docs/shared-brain-demo.md#assistant-handoff)

## Robotics

<p>
  <a href="#microduck-drop-landing-lab"><img src="assets/microduck-drop.jpg" width="30%" alt="Microduck drop landing comparison. Fixed stance falls while adaptive landing stays upright."></a>
  <a href="#microduck-height-lab"><img src="assets/microduck-height.jpg" width="30%" alt="Microduck balancing on a 60 mm platform after jumping."></a>
  <a href="#humanoid-sim--unitree-g1"><img src="assets/humanoid.jpg" width="30%" alt="Unitree G1 walking along a marked centerline during push recovery."></a>
</p>

### Microduck Drop Landing Lab

Can a small biped land after being released off-axis? I tested three controllers across **27 matched MuJoCo trials**. Adaptive landing passed **23/27**, compared with **9/27** for fixed stance and **9/27** for impact cushioning.

[Watch the side-by-side demo](https://github.com/Nipitpon-Phumchoedchan/microduck-drop-landing#readme) · [See the results matrix](https://github.com/Nipitpon-Phumchoedchan/microduck-drop-landing/blob/main/media/landing-matrix.png)

### Microduck Height Lab

How high can the same robot jump onto a box and settle on both feet? The height-tuned controller reached **60 mm** in the tested conditions, up from **21 mm** with fixed settings. At 60 mm it passed all **6** small fore-aft starting offsets.

[Watch the 60 mm jump](https://github.com/Nipitpon-Phumchoedchan/microduck-height-lab#readme) · [See the height comparison](https://github.com/Nipitpon-Phumchoedchan/microduck-height-lab/blob/main/media/height-comparison.png)

### Humanoid Sim / Unitree G1

Can a walking humanoid recover its path after a lateral push? In **24 matched MuJoCo scenarios**, the predictive controller passed **20/24**, position feedback passed **19/24**, and the nominal gait passed **2/24**. In the demo, the predictive controller finishes **3.2 cm** from the centerline after a **260 N** push.

[Watch the Push Recovery Lab demo](https://cdn.jsdelivr.net/gh/Nipitpon-Phumchoedchan/humanoid-sim@b9aa0544f725fdfdd7a06419a0676b9bc0b596a0/docs/media/push-recovery.mp4) · [Read the experiment and results](https://github.com/Nipitpon-Phumchoedchan/humanoid-sim#push-recovery-lab)
