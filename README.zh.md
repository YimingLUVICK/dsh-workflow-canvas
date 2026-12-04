# DSH Workflow Canvas

[English](README.md)

本仓库基于 [Wasabi2575/dsh-workflow-canvas](https://github.com/Wasabi2575/dsh-workflow-canvas)，原作者为 **Wasabi2575**。原版权声明见 [LICENSE](LICENSE)。

## 本仓库的修改

- 子代理卡片可选择 DeepSeek Harness 中已安装的 Agent Preset，包括内置的 `standard` 和 `minimal`。
- 子代理按选中的预设运行，同时遵守主对话的权限限制。运行前会检查预设是否可用。
- 会话连线和历史会话复用要求预设一致。修改卡片的预设会使受影响的缓存结果失效。
