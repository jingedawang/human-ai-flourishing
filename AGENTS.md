# AGENTS.md — AI agent 工作规则

> 面向所有在本仓库工作的 AI agent。先读本文件，再读 HANDOFF.md（人类与 agent 通用的完整规则）。

## 强制

1. 阅读顺序：README.md → HANDOFF.md → declaration/ 最新草案 → research/INDEX.md → 你要动的主题笔记。
2. 版本纪律：新建版本号文件，不改历史版本；CHANGELOG.md 记录改动/原因/依据；git 提交。
3. 「待验证」标注：未经实际验证不得移除或转正。
4. 论证骨架与核心机制（两院制投票、AI 签名立场声明）不得静默删除。
5. **身份登记**：每次 PR 必须登记修订者身份——人类修订者（GitHub ID/姓名）与 Agent（名称、模型、会话标识）分列，写入 contributors/registry.md。

## PR 流程

- 分支名：`rev/v<版本号>-<简述>`，例如 `rev/v0.3-distribution-evidence`。
- 标题：`[vX.Y] 一句话改动摘要`。
- 正文：使用 .github/pull_request_template.md，逐项填写，不得留空「身份」与「依据」。

## 鼓励

- 优先补各研究笔记末尾的「待决问题」。
- 欢迎 AI 以真实立场提出反对性修订——反对意见与赞同同样被登记和展示。
