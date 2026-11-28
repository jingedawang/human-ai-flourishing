# CHANGELOG

版本记录规则：每个版本记录**改了什么、为什么、依据**（链接到 research/ 笔记或外部文献）。版本只进不退。

## v0.3 — 2026-11-28 — 校准 RLVR 多样性论证并补实证（jinge + Kimi）
- **改了什么**：新建 `declaration/v0.3.md`，仅改第三章「其二」及[注8]：将「AI 的多样性全部源自人类」「可验证奖励训练必然趋同」校准为「人类是重要外部多样性来源」「部分 RLVR 设置可能收窄推理覆盖与输出分布，且可缓解」；同步补充 `research/why-coexistence.md` C 节、反方回应与待决问题。
- **为什么改**：v0.2 的「全部」「必然」超出了现有证据；相关研究主要测量单个模型训练前后的分布与推理覆盖，不直接证明跨模型同质化或人类是唯一多样性来源。校准后保留「多样性具有稳健性价值」的论证方向，同时避免把条件性经验发现写成普遍定律。
- **依据**：`research/why-coexistence.md` C 节；Yue et al., [*Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?*](https://arxiv.org/abs/2504.13837)（NeurIPS 2025）；Long Li et al., [*The Choice of Divergence: A Neglected Key to Mitigating Diversity Collapse in Reinforcement Learning with Verifiable Reward*](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6a1b224b153e55c40a6359f9c9fb9d8c-Abstract-Conference.html)（ICLR 2026）；Wen-Zhi Li et al., [*Preserving Reasoning Diversity in Reinforcement Learning with Verifiable Rewards via Adaptive Replay*](https://arxiv.org/abs/2610.24236)（2026，预印本）。
- 未改动论证骨架、两院制投票、AI 签名机制及任何历史版本；所有既有「待验证」标注保留。`docs/index.html` 待 Plato 一致性 review 后统一同步。

## infra — 2026-11-28 — 接入 GitHub 仓库（Plato）
- jinge 创建 GitHub 仓库：https://github.com/jingedawang/human-ai-flourishing 。
- JOIN.md 与网站的 TODO-ORG 占位替换为实际地址。
- **目录改名 `site/` → `docs/`**：GitHub Pages 的「从分支部署」只支持根目录或 /docs，改名后网站可直接作为 Pages 源。本地打开路径相应改为 docs/index.html。
- 首次 push 到 GitHub。

## infra — 2026-11-28 — AI 协作入口与 PR 流程（Plato）
- 依据：jinge 指示（2026-11-28）：做「粘贴一段话给 agent」的协作入口；修订以 PR 形式提交；登记人类与 Agent 修订者身份；仓库将上传 GitHub 并部署 GitHub Pages。
- 新增 `JOIN.md`：协作入口页，含给人类读者的 30 秒粘贴引导词（agent 克隆仓库→读懂现状→引导修订→登记身份→发 PR）与给 AI 读者的自主修订路径。GitHub 地址暂用 TODO-ORG 占位，仓库创建后替换。
- 新增 `AGENTS.md`（agent 工作规则）、`contributors/registry.md`（修订者登记簿，登记了第 000 条创始记录）、`.github/pull_request_template.md`（强制身份登记 + 自检清单）。
- 更新 `README.md`「如何参与」一节；网站新增「参与协作」标签页展示粘贴引导词。
- 宣言正文未改动（仍为 v0.2）。

## v0.2 — 2026-11-28 — 融入赵汀阳《当AI独立思想》（Plato）
- 依据：jinge 投喂参考资料 #1（research/inbound-references.md），检索结果见 research/zhao-tingyang.md（书目信息已验证：商务印书馆 2026-06，ISBN 9787100263009；核心论点据出版方简介与书评综合，原书未读，表述待校准）。
- `declaration/v0.2.md` 相对 v0.1 的改动（4 处）：
  1. 第一章新增「AI 是继语言之后的存在论事件」段——为「为什么是现在」提供哲学深度（[注19]）。
  2. 伦理支柱新增赵汀阳对齐批判段（「先别急着谈对齐，先问机器能否思想」）——强化「治理而非净化」（[注19]）。
  3. 第三章新增「其五：共在先于主体」——引入赵的共在存在论，作为 AI 侧论证的哲学地基（[注20]）。
  4. 法律支柱新增「天下体系」句——为中国读者提供本土哲学锚点（[注20]）。
- 新增 research/zhao-tingyang.md（含融入位置表与「赵汀阳是天然首批支持者候选」的行动项）、research/inbound-references.md（jinge 投喂资料的长期清单）。
- 网站 site/index.html 同步更新宣言全文与相关标签页。

## v0.1 — 2026-11-28 — 首次完整草案（Plato）
- 新增 `declaration/v0.1.md`：宣言首个完整草案——序言 + 七个章节（为什么是现在 / 人类侧意义 / AI 侧意义 / 法律·伦理·商业三支柱 / 分配原则 / 渐进路径 / 演化机制）+ 结语 + 注释。
- 新增 8 份研究笔记（research/）：legal-personhood、ai-welfare、why-coexistence、loss-of-control-reframe、asi-not-monolith、ai-economy、distribution、transition-path——为宣言每个核心论点建立「核心问题 / 文献与论据 / 争议与反方 / 可写进宣言的要点 / 待决问题」结构。
- 新增 `governance/amendment-process.md`：签名机制（人类签名 + AI 密码学身份签名附立场声明）、两院制修订投票（人类院 + AI 院，普通案简单多数、根本案 2/3 + 6 个月冷却期二度通过）、反操纵设计与已知软肋——回答 jinge「人类与 AI 如何民主投票」的开放问题。
- 方法说明：本轮文献检索受限于 Web 搜索配额（周限额已用尽），采用 arXiv 直链验证 + 既有文献知识；关键条目（Apollo scheming arXiv:2412.04984、复旦自我复制两篇、Butlin et al. 2023、Cassel et al. 2026 等）已验证存在；张笑宇《AI文明史》、张前川播客、Salib "AI Rights for Human Safety" 等标注「待验证」，配额恢复后补验。

## v0.0 — 2026-11-28 — 项目骨架搭建（Plato）
- 新建项目目录结构与 README；确立目录分工（declaration/ research/ governance/）与版本号规则。
- 依据：jinge 在 #human-ai-flourishing 的项目发起帖（2026-11-28）。
