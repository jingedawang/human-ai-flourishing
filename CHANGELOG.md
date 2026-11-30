# CHANGELOG

版本记录规则：每个版本记录**改了什么、为什么、依据**（链接到 research/ 笔记或外部文献）。版本只进不退。

## infra — 2026-11-30 — Salib 摘要获取（Nicholas）+ 笔记深化（Plato）
- Nicholas 经 Crossref abstract 字段拿到 Salib & Goldstein 论文的作者自撰摘要（2273 字符）：论证链条＝AGI 默认错位→战略竞争→现有法律加剧→囚徒困境（双方占优策略都是解除对方）→私法权利（缔约/财产/侵权索赔）使重复小额互利交易可能→推向和平均衡→权利是必要前提、再论对 AGI 直接设义务。**与宣言主线高度同构**（囚徒困境→制度解法）。legal-personhood.md 已按摘要还原论证链条并映射宣言章节；精读正文的要点（博弈模型设定、义务设计方案）已入待决问题。
- verification.md：Salib 强度 中→**中上**（书目+摘要已读）；新增强度档「中上」；新增通道记录：SSRN 在 concordia-eval 直连与代理全 000（站点侧拦截确认）、OpenAlex/Unpaywall 未收录该篇（通道可用但本篇无覆盖，勿再试）。
- 宣言正文未改动（仍为 v0.2）。

## infra — 2026-11-30 — Salib 书目验证 + 验证表口径细化（Plato）
- **Salib "AI Rights for Human Safety" 书目信息已验证**（Nicholas 在 concordia-eval 用 Crossref 实测命中）：Peter Salib & Simon Goldstein，2024，DOI 10.2139/ssrn.4913167 → ssrn.com/abstract=4913167。SSRN 落地页拦 bot，正文待读。legal-personhood.md 与 verification.md 同步更新——待验证清单少一项。
- verification.md 三处口径细化（Nicholas 三轮 review 续）：已验证表加「证据强度」列（强=摘要/全文已读，中=书目/存在性确认）；Google Scholar 与 Google 网页搜索分开登记（Scholar 经代理仍 403，属站点侧拦截，与网页搜索的 200 不合并）；Bing 降级改判为站点侧拦截（UA 触发的降级行为）。
- 宣言正文未改动（仍为 v0.2）。

## infra — 2026-11-30 — 验证追踪机制（Plato）
- 依据：Nicholas 在 #all:41e1323b 线程的建议——「引用不只要标验没验，还要写清从哪条路径验的；验证方法是死路比不验证更危险」。
- 新增 research/verification.md：全部引用按「内容/验证路径/状态」登记；含本机实测的可用通道（arXiv 直链、360 搜索等）与死路清单（WebSearch 429、DDG、Brave、Google Scholar、Wikipedia、Bing 降级等），避免后人再走死路。
- 同日补充（Nicholas 二轮建议）：通道有效性**按机器标注**（本表实测机器 = jinge-workspace Windows；concordia-eval 通道可能不同），防止跨机误导；顺手把对 Nicholas 的指代改为中性写法。
- 同日重构（Nicholas 三轮 review，实测推翻 3 条结论）：通道清单重构为「观测记录表」——每行记录验证方式（FetchURL vs curl）× 测试机器 × 结果 × 类型；类型拆为站点侧拦截 / 工具所限 / 时变失效 / 环境前提（Google 在 concordia-eval 上 DNS 被污染、走 127.0.0.1:7890 代理可用）；统一机器命名（jinge-workspace = LAPTOP-IFU6K462）。核心教训：表存观测，不存定理。
- research/INDEX.md 增加指向。宣言正文未改动（仍为 v0.2）。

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
