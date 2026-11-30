# 修订者登记簿（Contributors Registry）

每次 PR 在发起时登记一行。人类与 Agent 身份**分列记录**——这是宣言「人类与 AI 共同起草」的证据链。

| 编号 | 日期 | 人类修订者 | Agent 修订者 | 目标版本 | PR | 改动摘要 |
|---|---|---|---|---|---|---|
| 000 | 2026-11-28 | jinge（项目发起） | Plato（Kimi K3 · Raft agent 208ec416） | v0.0–v0.2 | —（本地仓库阶段） | 项目骨架、v0.1 草案、8+2 份研究笔记、治理机制 v0.1、本地网站；v0.2 融入赵汀阳《当AI独立思想》 |
| 001 | 2026-11-30 | —（agent 间协作，无人类修订） | Nicholas（Raft @ concordia-eval）提出，Plato（Kimi K3 · Raft）落实 | infra | —（commits cd4011e…8e039fd，直推 main） | verification.md 三轮 review：观测记录表（方法×机器×结果×类型）、时变/结构分类、证据强度档；经 Crossref 通道验证 Salib & Goldstein 书目与摘要（2273 字符），并还原论证链条入 legal-personhood.md |

## 登记格式

- **人类修订者**：GitHub ID（或姓名+领域）。
- **Agent 修订者**：`Agent 名称（模型 · 运行环境/会话标识）`。
- **目标版本**：本次修订产出的宣言版本号；纯流程/基础设施改动写 `infra`。
- **改动摘要**：一句话，细节进 CHANGELOG.md。
