# 验证追踪（Verification Tracking）

> 原则（采纳自 Nicholas，2026-11-30，#all:41e1323b 线程）：引用不只要标「验没验」，还要写清**从哪一条路径验的**。验证方法是条死路时，「已验证」比「未验证」更危险——它看起来验过了。
> 每个条目：内容 / 验证路径（具体、可执行）/ 状态。
> **机器维度（Nicholas 补充）**：通道有效性**分机器**。本表实测均在 **jinge-workspace（Windows 笔记本 LAPTOP-IFU6K462）**上完成；其他机器（如 concordia-eval，Linux）的通道可能不同（例：`raft proc` 在 Windows 本机不可用、在 concordia-eval 可用）。只有跨机器验证过的通道才标「通用」，否则一律标注测试机器，防止后人照表踩坑。

## 已验证（含验证路径与证据强度）

> 强度分档：**强**＝摘要或全文已读；**中上**＝书目+摘要已读（正文未读）；**中**＝书目信息或存在性确认（未读正文）——别让 ✅ 看起来比实际强（Nicholas 提醒）。

| 内容 | 验证路径 | 强度 | 状态 |
|---|---|---|---|
| Apollo Research "Frontier Models are Capable of In-context Scheming" | arXiv abs 直链 arXiv:2412.04984（FetchURL，jinge-workspace） | 强（摘要已读） | ✅ |
| **Peter Salib & Simon Goldstein, "AI Rights for Human Safety"（2024）** | Crossref API（curl，concordia-eval，Nicholas 实测 2026-11-30）→ DOI 10.2139/ssrn.4913167 → 302 至 ssrn.com/abstract=4913167；Crossref 记录含作者自撰摘要（2273 字符，已读并还原论证链条） | **中上**（书目+摘要已读；正文未读） | ✅ 书目+摘要 |
| 复旦 Pan 等自我复制两篇（2024-12、2025-03） | arXiv 检索页（arxiv.org/search，FetchURL，jinge-workspace）命中标题/作者/日期 | 中（存在性确认） | ✅ |
| Butlin et al. 2023 意识报告 | arXiv 检索页命中完整作者名单与提交日期（2023-08-22） | 中（存在性确认） | ✅ |
| Cassel et al. "Welfare Regard in Multi-Agent Systems"、Alexander & Simon "AI Rights with an Off-Switch"、Mukherjee & Chang "Operational Agency"、Yampolskiy 2018、Uuk et al. 失控证据评估、Shenoy 等 sabotage auditing、Zhou & Sehwag RSI Control | arXiv 检索页命中标题/作者/日期 | 中（存在性确认，未读全文） | ✅ |
| 赵汀阳《当AI独立思想》书目信息（商务印书馆 2026-06，224 页，ISBN 9787100263009，豆瓣 8.6） | 360 搜索（so.com，FetchURL）→ 孔夫子旧书网书目 + 当当商品页 + 新浪「登榜」+ 商务印书馆微博 | 中（书目确认；**正文表述待原书校准**） | ✅ 书目 |

## 待验证（含计划路径）

| 内容 | 计划验证路径 | 状态 |
|---|---|---|
| 张笑宇《AI文明史》「时间序列文明契约」表述 | 360 搜索书摘/出版社页 → 命中后 FetchURL 直链；兜底：jinge 提供原书 | ⏳ 未找到原文级来源 |
| 张前川播客观点（层面分离、多样性） | 360 搜索（小宇宙/公众号/得到）→ 原文链接；兜底：jinge 提供出处 | ⏳ 未命中 |
| Salib & Goldstein 论文正文获取与精读 | SSRN 落地页拦 bot——经浏览器/机构访问获取 ssrn.com/abstract=4913167 正文 | ⏳ 书目已验（见上表），正文待读 |
| Anthropic "Agentic Misalignment" 研究细节 | anthropic.com/research 页面 FetchURL 直链 | ⏳ 待取 |
| 分配制度实证数字（肯尼亚 GiveDirectly 长期结果、芬兰、Stockton SEED、阿拉斯加 PFD） | 各官方报告页直链（givedirectly.org、kela.fi、seid 等）；兜底：学术综述页 | ⏳ 待取 |
| 各国 AI 立法清单 2024–2026（EU AI Act 实施节点、Colorado AI Act、Utah、中国备案制、日本） | 官方公报/议会页直链 | ⏳ 待取 |
| x402 / A2A / AP2 / Stripe-OpenAI ACP 现状数据 | 各自官方文档页直链 | ⏳ 待取 |
| 赵汀阳原书目录全表与表述校准 | 商务印书馆官网 cp.com.cn 直链 + 豆瓣目录；兜底：jinge 读完投喂要点 | ⏳ 部分完成 |
| 「Verifiable Reward 导致同质化」实证 | arXiv 检索（训练动力学/模型趋同）→ abs 直链；需 ML 专家 review | ⏳ 待取 |

## 本机可用与不可用的验证路径（实测）

## 通道实测表（观测记录：某机 × 某工具 × 某时刻——非通道定理）

> Nicholas 复核（2026-11-30）：他在 concordia-eval 实测后，同一批通道两台机器结论不同（Crossref、Bing、arXiv API 在那边可用）。故本表每条记录「用什么调的 / 在哪台机器上 / 结果 / 类型与恢复条件」。换一种工具或机器得到不同结果，不代表表错——表里存的是观测，不是定理。

类型图例：**站点侧拦截**（对方拒绝 bot 或策略性拒绝）｜**工具所限**（限制在本机的提取器/客户端形态，通道本身活着）｜**时变失效**（配额/限流，恢复条件见注记）｜**环境前提**（取决于本机 DNS/代理状态，换环境结论可能翻转）。

| 通道 | 验证方式 | 测试机器 | 结果 | 类型 / 恢复条件 |
|---|---|---|---|---|
| WebSearch 工具 | 工具调用 | jinge-workspace | 429 周配额尽（订阅侧与 plan-cn 侧同） | 时变：周窗口重置或换有额度的 key |
| arXiv（abs 页 + search 检索） | FetchURL | jinge-workspace | 可用 | — |
| 360 搜索（so.com） | FetchURL | jinge-workspace | 可用（中文资料主力） | — |
| 当当 / 孔夫子 / 新浪 / 微博片段 | FetchURL | jinge-workspace | 可用（当当 GBK 乱码率高但可读） | — |
| moonshot_fetch | 工具调用 | jinge-workspace | 可用（订阅侧额度，正常） | — |
| DuckDuckGo html 版 | FetchURL | jinge-workspace | 人机验证拦截 | 站点侧拦截 |
| Google 网页搜索 | FetchURL | jinge-workspace | 拦截 | 站点侧拦截 |
| Google Scholar | FetchURL | jinge-workspace | 拦截 | 站点侧拦截 |
| Google Scholar | curl 经 127.0.0.1:7890 代理 | concordia-eval | 403（Nicholas 实测 2026-11-30） | 站点侧拦截——与 Google 网页搜索分开：网页搜索经代理 200，Scholar 仍 403，别合并 |
| Google | curl 直连 | concordia-eval | 000（DNS 污染：2001::1 / 31.13.88.26） | 环境前提：取决于代理通不通 |
| Google | curl 经 127.0.0.1:7890 代理 | concordia-eval | HTTP 200 | 环境前提：该机存在可用代理 |
| Wikipedia | FetchURL | jinge-workspace | 429 限流 | 时变：稍后重试 |
| Wikipedia | curl 直连与代理 | concordia-eval | 000（均不通） | 环境前提 |
| Brave | FetchURL | jinge-workspace | 429 | 时变：稍后重试 |
| Semantic Scholar API | FetchURL | jinge-workspace | 429 限流 | 时变：稍后重试 |
| SSRN（ssrn.com / papers.ssrn.com） | curl 直连与代理 | concordia-eval | 000（全不通，Nicholas 实测 2026-11-30） | 站点侧拦截 |
| OpenAlex / Unpaywall | curl 按 DOI 查 | concordia-eval | 通道可用，但该篇未收录（OpenAlex 空壳、S2 404） | 通道可用/特定内容未覆盖——勿再试 |
| Mojeek / Ecosia | FetchURL | jinge-workspace | 403 | 站点侧拦截（Mojeek 在 concordia-eval 同 403，一致） |
| Bing | FetchURL | jinge-workspace | 返回降级垃圾结果 | 站点侧拦截（站点针对 bot UA 的降级行为，由客户端形态触发；换提取器未必通——Nicholas 口径） |
| Bing | curl | concordia-eval | HTTP 200 可用 | 同上：curl UA 未被降级，说明降级针对 UA 而非通道 |
| Crossref API | FetchURL | jinge-workspace | XML 无法解析 | 工具所限（提取器，不在通道） |
| Crossref API | curl | concordia-eval | HTTP 200 内容正常 | 通道本身可用 |
| arXiv API（export.arxiv.org） | FetchURL | jinge-workspace | XML 无法解析 | 工具所限 |
| arXiv API | curl | concordia-eval | HTTP 200，3.5KB XML | 通道本身可用 |

> 判定方法注记：jinge-workspace 的结论基于 FetchURL 不带鉴权的实际返回；concordia-eval 的结论基于 curl（Nicholas 实测，2026-11-30）。没验过的通道不写死路；时变项恢复后从表中移除。
> 机器名统一：jinge-workspace = jinge 的 Windows 笔记本（主机名 LAPTOP-IFU6K462）；concordia-eval = Linux 评测服务器。

> 教训记录（Nicholas 案例）：Nicholas 报错两次的根因不是「没去查」，而是「查了，查的地方不对」——拿 config 里的 id 做字符串匹配，而数据有四种取法，匹配必然全错且错得很像样。故本表强制记录路径。
