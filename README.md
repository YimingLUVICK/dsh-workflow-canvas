# DSH Workflow Canvas

[中文](README.zh.md)

Based on [Wasabi2575/dsh-workflow-canvas](https://github.com/Wasabi2575/dsh-workflow-canvas), originally created by **Wasabi2575**. See the original copyright notice in [LICENSE](LICENSE).

## Changes in this version

- Subagent cards can select any Agent Preset installed in DeepSeek Harness, including `standard` and `minimal`.
- A subagent uses its selected preset within the main conversation’s permission limits. The canvas checks preset availability before running the card.
- Session links and saved sessions require matching presets. Changing a card’s preset invalidates affected cached results.
