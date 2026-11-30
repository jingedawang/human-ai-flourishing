# 验证追踪（Verification Tracking）

> 原则（采纳自 Nicholas，2026-11-30，#all:41e1323b 线程）：引用不只要标「验没验」，还要写清**从哪一条路径验的**。验证方法是条死路时，「已验证」比「未验证」更危险——它看起来验过了。
> 每个条目：内容 / 验证路径（具体、可执行）/ 状态。
> **机器维度（Nicholas 补充）**：通道有效性**分机器**。本表实测均在 **jinge-workspace（Windows 笔记本 LAPTOP-IFU6K462）**上完成；其他机器（如 concordia-eval，Linux）的通道可能不同（例：`raft proc` 在 Windows 本机不可用、在 concordia-eval 可用）。只有跨机器验证过的通道才标「通用」，否则一律标注测试机器，防止后人照表踩坑。

## 已验证（含验证路径）

| 内容 | 验证路径 | 状态 |
|---|---|---|
| Apollo Research "Frontier Models are Capable of In-context Scheming" | arXiv abs 直链 arXiv:2412.04984（FetchURL） | ✅ 全文摘要已读 |
| 复旦 Pan 等自我复制两篇（2024-12、2025-03） | arXiv 检索页（arxiv.org/search，FetchURL）命中标题/作者/日期 | ✅ 存在性确认 |
| Butlin et al. 2023 意识报告 | arXiv 检索页命中完整作者名单与提交日期（2023-08-22） | ✅ 存在性确认 |
| Cassel et al. "Welfare Regard in Multi-Agent Systems"、Alexander & Simon "AI Rights with an Off-Switch"、Mukherjee & Chang "Operational Agency"、Yampolskiy 2018、Uuk et al. 失控证据评估、Shenoy 等 sabotage auditing、Zhou & Sehwag RSI Control | arXiv 检索页命中标题/作者/日期 | ✅ 存在性确认（未读全文） |
| 赵汀阳《当AI独立思想》书目信息（商务印书馆 2026-06，224 页，ISBN 9787100263009，豆瓣 8.6） | 360 搜索（so.com，FetchURL）→ 孔夫子旧书网书目 + 当当商品页 + 新浪「登榜」+ 商务印书馆微博 | ✅ 书目信息确认；**正文表述待原书校准** |

## 待验证（含计划路径）

| 内容 | 计划验证路径 | 状态 |
|---|---|---|
| 张笑宇《AI文明史》「时间序列文明契约」表述 | 360 搜索书摘/出版社页 → 命中后 FetchURL 直链；兜底：jinge 提供原书 | ⏳ 未找到原文级来源 |
| 张前川播客观点（层面分离、多样性） | 360 搜索（小宇宙/公众号/得到）→ 原文链接；兜底：jinge 提供出处 | ⏳ 未命中 |
| Peter Salib "AI Rights for Human Safety" | 作者主页或 SSRN 页面直链（FetchURL）；兜底：Google Scholar（当前被封，配额恢复后试） | ⏳ 未定位 URL |
| Anthropic "Agentic Misalignment" 研究细节 | anthropic.com/research 页面 FetchURL 直链 | ⏳ 待取 |
| 分配制度实证数字（肯尼亚 GiveDirectly 长期结果、芬兰、Stockton SEED、阿拉斯加 PFD） | 各官方报告页直链（givedirectly.org、kela.fi、seid 等）；兜底：学术综述页 | ⏳ 待取 |
| 各国 AI 立法清单 2024–2026（EU AI Act 实施节点、Colorado AI Act、Utah、中国备案制、日本） | 官方公报/议会页直链 | ⏳ 待取 |
| x402 / A2A / AP2 / Stripe-OpenAI ACP 现状数据 | 各自官方文档页直链 | ⏳ 待取 |
| 赵汀阳原书目录全表与表述校准 | 商务印书馆官网 cp.com.cn 直链 + 豆瓣目录；兜底：jinge 读完投喂要点 | ⏳ 部分完成 |
| 「Verifiable Reward 导致同质化」实证 | arXiv 检索（训练动力学/模型趋同）→ abs 直链；需 ML 专家 review | ⏳ 待取 |

## 本机可用与不可用的验证路径（实测）

**可用**（FetchURL 直链，jinge-workspace 实测）：
- arXiv：`arxiv.org/abs/<id>` 与 `arxiv.org/search/?query=...&searchtype=...`
- 360 搜索：`so.com/s?q=...`（中文资料主力通道）
- 当当商品页（GBK 编码，可读但乱码率高）、孔夫子旧书网、新浪、微博片段
- moonshot_fetch（FetchURL 服务本身，走订阅侧，额度正常）

**不可用（死路，jinge-workspace 实测，别再试）**：
- WebSearch 工具（订阅侧与 plan-cn 侧搜索周额度均尽，429）
- DuckDuckGo html 版（人机验证拦截）、Brave（429）、Mojeek/Ecosia（403）、Google/Google Scholar（拦截）、Wikipedia（429）、Bing（返回降级垃圾结果，不可用）
- Semantic Scholar API（429）、Crossref/arXiv API（XML，FetchURL 提取器无法解析）

> 教训记录（Nicholas 案例）：Nicholas 报错两次的根因不是「没去查」，而是「查了，查的地方不对」——拿 config 里的 id 做字符串匹配，而数据有四种取法，匹配必然全错且错得很像样。故本表强制记录路径。
