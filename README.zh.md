# Skill 索引（Skill Index）

[English](README.md) | 中文

本目录共包含 **95 个独立 skills**（另有指向 `orca-computer-use` 的软链接别名 `computer-use`），按用途分为七大类：**Nature 论文全流程**、**通用学术写作**、**投稿前后质量控制**、**投资研究（AI Berkshire）**、**Caveman / 代码工作流与 Token 压缩**、**工程、自动化与 Orca 编排**，以及**前端设计、可视化、媒体与内容工具**。

> 来源说明：Caveman 系列来自 `JuliusBrussee/caveman`；`find-skills` 来自 `vercel-labs/skills`；`humanizer` 来自 `blader/humanizer`；`code-humanizer` 来自 `LeonardNJU/code-humanizer`；`last30days` 来自 `mvanhorn/last30days-skill`；`ai-image-generation` / `ai-video-generation` 封装了 `inference.sh`（`belt`）CLI；Orca / Magpie 联动工具（`agent-browser`、`agent-desktop*`、`orca-*`、`orchestration`、`hallmark`、`unslop`）链接自本地 Magpie / Orca 库；其余主要为本地 skills。

---

## 📚 1. Nature 论文全流程（Nature Paper Workflow）

> 体量最大的一组，覆盖从文献检索到投稿、同行评审与汇报 PPT 的完整期刊工作流。

| Skill | 用途说明 |
|---|---|
| **nature-academic-search** | 多源文献检索、引文核验、MeSH 检索策略与引文文件管理（`.nbib` / `.ris` / `.bib` 转换）。 |
| **nature-writing** | 从零起草 Nature 风格论文各章节（摘要、引言、方法、讨论、结论等），而非仅做成品润色。 |
| **nature-polishing** | 将中/英文手稿段落润色为 Nature 风格英文；同时处理 LaTeX 排版问题（浮动体溢出、分栏、空白补充材料等）。 |
| **nature-portfolio-playbook** | 在 *Nature* / *Nature Methods* / *Nature Biotechnology* 之间进行选刊定位、契合度评估与政策合规检查。 |
| **nature-citation** | 自动为段落补充引用：拆分长段落、按时间范围检索 Nature/CNS 旗舰期刊，并导出文献管理软件可用格式。 |
| **nature-data** | 编写 Nature 风格的数据可用性声明（Data Availability）、数据仓储方案与 FAIR 元数据核查表。 |
| **figure-planner** | 规划/重构/审计论文插图：为每张图定义单一核心论点、分配子图（panel）角色，并对齐图注与正文。 |
| **nature-figure** | 制作期刊级插图：先定结论，再用 Python/R 绘图，导出符合投稿标准的 SVG / PDF / TIFF。 |
| **latex-rhythm-refiner** | 对 LaTeX 论文文本进行后处理：通过句长与段长变化提升可读性，删除冗余过渡词并完整保留引用与原意。 |
| **nature-reader** | 将论文转换为保留图表位置的中英对照 Markdown 精读文档，而非仅生成摘要。 |
| **rebuttal-response** | 回复期刊或会议审稿意见：生成结构化回复、同步修改正文，并判断何时澄清、补证据、让步或礼貌反驳。 |
| **nature-response** | 起草大修或小修阶段的逐条审稿人回复信（point-by-point response）。 |
| **nature-reviewer** | 从审稿人视角模拟 Nature 风格评审报告：输出 3 份独立审稿意见及交叉综合评议。 |
| **nature-paper2ppt** | 将 Nature 风格论文转化为中文 PPTX 演示文稿，适用于组会、文献汇报或学位答辩。 |

---

## ✍️ 2. 通用学术写作（General Academic Writing）

| Skill | 用途说明 |
|---|---|
| **arxiv-paper-writer** | 使用 IEEEtran 模板与经核验的 BibTeX 引用撰写 arXiv ML/AI 综述论文。 |
| **scientific-writing** | 通用科研论文、摘要、图表说明与参考文献的撰写和修改。 |
| **academic-humanizer** | 优化 AI 辅助学术写作（论文、学位论文、rebuttal）及 NSF/NIH 基金申请书的清晰度与学术语感；匹配论断与证据/可行性，且绝不改动数字、实验结果或引用。 |
| **academic-researcher** | 文献综述、论文总结、方法论对比以及研究空白（research gap）识别。 |
| **academic-presentations** | 根据论文生成学术幻灯片，并支持生成带 TTS 旁白的演示视频。 |
| **conference-paper-writing** | 面向 ML/AI 顶会（NeurIPS / ICML / ICLR / ACL 等）的会议优先写作流程。 |
| **paper-analyzer** | 深度拆解单篇论文，输出核心主张、方法、实验结果、优缺点及关联工作。 |
| **paper-reviewer** | 以期刊审稿人或基金评审专家身份撰写正式评审意见。 |
| **paper-bootstrap** | 初始化新论文项目：搭建标准目录结构、项目记忆与目标期刊/会议默认配置。 |
| **paper-workflow** | 统筹判断各阶段该调用哪个论文 skill，串联从项目初始化、投稿到 rebuttal 的全流程。 |

---

## 🔍 3. 投稿前后质量控制（Pre/Post-Submission Quality Control）

| Skill | 用途说明 |
|---|---|
| **manuscript-optimizer** | 检查论文核心主张、证据链、图表、术语与行文之间是否发生脱节或漂移。 |
| **submission-audit** | 投稿前预检：核查论断支撑度、图表覆盖完整性、术语一致性及期刊合规风险。 |
| **results-analysis** | 分析实验结果、生成可发表的 Results 正文，并将评测输出转化为图表。 |
| **results-section-revision** | 在图表已定稿的前提下重写/打磨 Results 章节，优化段落衔接与论证递进。 |
| **citation-verifier** | 检查引文与参考文献规范性、DOI/PMID 完整性、占位引用及 BibTeX 一致性。 |
| **data-availability** | 为通用学术期刊起草或审计 Data Availability 声明。 |

---

## 💰 4. 投资研究（AI Berkshire）

| Skill | 用途说明 |
|---|---|
| **dyp-ask** | 段永平问答：以他的思维方式进行拆解与思考。 |
| **investment-research** | 巴菲特–芒格–段永平–李录四大师综合投资分析框架。 |
| **investment-team** | 四角色并行投研分析团队框架。 |
| **industry-research** | 产业链全景扫描 + 四大师个股分析框架。 |
| **industry-funnel** | 行业漏斗筛选：从全市场筛选收敛至 3 家优质公司。 |
| **private-company-research** | 未上市公司多 Agent 并行深度研究框架。 |
| **management-deep-dive** | 管理层纵深研究：“买股票就是买人”。 |
| **quality-screen** | 去劣筛选：用 7 项指标快速排除非一流公司。 |
| **financial-data** | 财务数据获取与多源交叉验证规范。 |
| **earnings-review** | 财报精读：基于一手资料进行深度解读。 |
| **earnings-team** | 财报精读团队：四大师并行解读 + 公众号文章产出。 |
| **deep-company-series** | 深度公司系列：用 3–8 篇长文系统拆解一家公司。 |
| **portfolio-review** | 组合管理：从“研究单一公司”升级到“管理投资组合”。 |
| **investment-checklist** | 巴菲特价值投资买入前 Checklist 核对。 |
| **investment-memo-craft** | 兼顾财务严谨性与逆向思考的投资研究报告写作与排版框架。 |
| **wechat-article** | 微信公众号文章：作者–编辑–读者三 Agent 协作创作。 |
| **income-investment** | 收益型投资：分析持续性分红与机会性派息策略。 |
| **news-pulse** | 公司新闻脉搏：股价异动快速归因；4 个并行 Agent 侦察公司事件、监管政策、行业对手与市场情绪，输出事件时间线、主因判断及是否触发投资论文重审。 |
| **thesis-drift** | 投资论文漂移检测：区分基本面事实变化与管理层措辞变化。 |
| **thesis-tracker** | 买入后的投资纪律与跟踪系统。 |

---

## 🪨 5. Caveman / 代码工作流与 Token 压缩

> 来源：`JuliusBrussee/caveman`。核心目标是在保证代码工作流可验证的前提下，压缩输出、节省上下文并降低 Token 成本。

| Skill | 用途说明 |
|---|---|
| **cavecrew** | 将任务委派给 `cavecrew-investigator`（定位代码）、`cavecrew-builder`（1–2 文件修改）或 `cavecrew-reviewer`（diff 审查），以压缩返回值保护主上下文。 |
| **caveman** | 极简高压缩沟通模式，在不损失技术准确性的前提下大幅削减输出 Token；支持 `lite`、`full`、`ultra` 及文言文变体（用于 `/caveman`、`"caveman mode"`、`"less tokens"`）。 |
| **caveman-commit** | 生成压缩至核心意图的 Conventional Commits 提交信息（用于 `/commit` 或 `/caveman-commit`）。 |
| **caveman-compress** | 将 `CLAUDE.md` 或待办清单等记忆文件压缩为 caveman 格式以节省输入 Token，并保留可读备份（`/caveman-compress`）。 |
| **caveman-discover** | 识别并标注仓库中的所有 LLM 工作流，便于 Caveman Cloud 按工作流细分统计开销。 |
| **caveman-evidence-review** | 只读审阅 Caveman Cloud 观测证据：成本、Cave Score、工作流、链路追踪、延迟、错误、路由与节省效果。 |
| **caveman-explore** | 只读仓库探索器：用于冷启动摸底、跨文件大范围定位或直接搜索失败时，仅返回 `path:line` 引用而不污染主上下文。 |
| **caveman-help** | Caveman 模式、skills 与命令速查卡（`/caveman-help`）。 |
| **caveman-learn** | 基于 Caveman learn 报告审阅高耗 Token 瓶颈，经逐条确认后应用降本改造并反馈收益。 |
| **caveman-manage** | 审查 Caveman Cloud 实验生命周期并拦截不安全执行，用于启动、批准、取消、晋升或回滚实验。 |
| **caveman-optimize** | 将 Caveman 优化建议转化为带配对基线评测的候选方案（需显式批准后执行）。 |
| **caveman-review** | 压缩式代码审查：每条发现占一行，精简给出位置、问题与修复建议（`/caveman-review`）。 |
| **caveman-setup** | 将仓库接入 Caveman Cloud 网关以实现无侵入的 LLM 开销可观测性。 |
| **caveman-stats** | 展示当前会话记录的输出/缓存读取 Token 用量与模式归因，或定位宿主原生用量报告（`/caveman-stats`）。 |
| **investigate-first** | 改动代码前先诊断原因不明的故障、偶现问题或性能回退，形成按证据排序的假设。 |
| **lean-build** | 针对容易过度设计的新功能开发，强调复用仓库现有能力、严控范围与明确停止条件。 |
| **migration** | 执行可逆、兼容安全的架构/数据/API/配置/依赖迁移，并要求提供回滚与行为保持证明。 |
| **safe-refactor** | 在不改变行为的前提下重构代码（抽取、合并、迁移归属、清理），重构前后均需验证。 |
| **surgical-patch** | 在最窄责任层修复 Bug 或做小幅行为改动，要求附带回归测试并保持周边行为不变。 |
| **verify-and-stop** | 仅用于验收与收尾证明，确认现有改动满足验收条件且不擅自扩大范围。 |

---

## 🔧 6. 工程、自动化与 Orca 编排（Engineering, Automation & Orca Orchestration）

| Skill | 用途说明 |
|---|---|
| **find-skills** | 当用户询问“怎么实现 X”“有没有做 X 的 skill”或想扩展能力时，协助发现并安装所需 skills。 |
| **agent-browser** | 高效浏览器自动化 CLI（`agent-browser`），基于 CDP 与无障碍树 `@eN` 元素引用；支持网页交互、Electron 桌面应用、Slack 自动化、QA 探索测试及云端沙盒浏览器。 |
| **playwright** | 通过 `playwright-cli` 或封装脚本从终端操控真实浏览器（页面导航、表单填写、快照、截图、数据抓取与 UI 调试）。 |
| **playwright-cli** | 执行浏览器交互自动化、网页测试与 Playwright 测试编写。 |
| **agent-desktop** | 跨平台（macOS / Windows / Linux）桌面 GUI 自动化 CLI（`agent-desktop`），基于原生无障碍树默认无头运行“观察–操作–验证”闭环。 |
| **agent-desktop-macos** | `agent-desktop` 在 macOS 上的配置与排障指南：辅助功能/录屏/自动化（TCC）权限、原生 AX 元素标识、跨 Space/全屏窗口及无头拒止处理。 |
| **orca-cli** | 通过 `orca` CLI 管理 Orca worktree、文件夹上下文、终端、仓库、自动化、worktree 评论、跨 Agent 任务交接（handoff）及 Orca 内置浏览器。 |
| **orca-computer-use** *（别名：`computer-use`）* | 在命令行/API 无法触达时，通过 `orca computer` 在后台驱动本地原生应用窗口或外部浏览器 GUI（无障碍树、点击、输入、菜单、弹窗与截图）。 |
| **orchestration** | 调度并监管多个独立的 Orca worker agent（任务 DAG、问答/决策门控、跨 worktree/分支并发开发，或跨代理如 Codex/Claude 协同评审并返回结果）。 |
| **code-humanizer** | 识别并清理 AI 编程产生结构性坏味道（重复实现已有 helper、宽泛吞异常、投机性抽象层、`_v2` 副本、念经式注释），以测试为基准保持行为不变，或以 Guard 模式在编码时预防。 |
| **pdf** | 阅读、生成或审阅对版式和渲染要求高的 PDF 文件；结合 Poppler 页面渲染视觉检查与 `reportlab`、`pdfplumber`、`pypdf` 等工具处理。 |
| **jupyter-notebook** | 创建、搭建或编辑实验/探索/教程类 Jupyter Notebook（`.ipynb`），优先使用内置模板与 `new_notebook.py`。 |
| **security-best-practices** | 针对特定语言和框架（Python、JavaScript/TypeScript、Go）执行安全最佳实践审计与改进建议（仅在用户明确要求安全审查时触发）。 |
| **security-threat-model** | 基于代码库进行威胁建模，梳理信任边界、核心资产、攻击面、滥用路径与缓解措施，输出简洁的 Markdown 威胁模型。 |
| **gh-fix-ci** | 调试并修复 GitHub Actions 上失败的 PR 检查项：用 `gh` 拉取日志与状态、定位原因并起草修复方案，经明确确认后再实施修复。 |

---

## 🎨 7. 前端设计、可视化、媒体与内容工具（Frontend Design, Visuals, Media & Content Tools）

| Skill | 用途说明 |
|---|---|
| **design-taste-frontend** | `tasteskill v2` 反模板化前端艺术指导 skill：提炼自 247 个精选画廊网站，用脚本抽取设计方向（`draw.mjs`）、在真实浏览器校验无冗余装饰风格（`inspect.mjs`）并通过多宽度截图循环打磨。 |
| **hallmark** | 面向新网页与界面设计，使其看起来“经过设计而非模板生成”；强制执行严格的设计底线（CSS 变量 token、排版/文案规范及 `sloplint.mjs` 校验）。 |
| **impeccable** | 面向网站、后台面板、产品 UI 与原生 iOS/Android 界面的全周期 UI/UX 工艺 skill；区分 `Persuade / Operate / Read / Experience` 四种模式，涵盖 `DESIGN.md`、布局、字体、色彩、动效、无障碍与审计打磨。 |
| **answer-me-with-html** | 将复杂原理、调用链、多维对比或故障诊断从扩展 Markdown 草稿通过内置 `am` CLI 渲染为单页可视化 HTML 讲解页（并支持生成讲解视频）。 |
| **ai-image-generation** | 通过 `inference.sh`（`belt`）CLI 调用 50+ AI 图像模型（GPT-Image-2.6、FLUX、Gemini、Grok、Seedream、Reve 等），支持文生图、图生图、局部重绘、LoRA 与超分放大。 |
| **ai-video-generation** | 通过 `inference.sh`（`belt`）CLI 调用 40+ AI 视频模型（Veo 3.1、Seedance 2.5、Kling v4、Runway Gen-4.5、Wan 2.7、Grok 等），支持文生视频、图生视频、参考视频、对口型、数字人及音频生成。 |
| **humanizer** | 基于维基百科“Signs of AI writing”，改写充满 AI 腔调的文本（消除刻意对仗、一句式升华、套路三段式、滥用破折号、空洞拔高等），在不改原意的前提下恢复自然人话。 |
| **unslop** | 对文本进行 AI 写作模式审计或去味改写（`rewrite`、`cleanup`、`teach`、`mimic`），支持采集样本建立个人文风档案并按评分量表校验质量。 |
| **last30days** | 调研任意主题最近 30 天的真实社区讨论，聚合 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub 与网页内容（附带健康检查）。 |
| **bottleneck-hunter** | AI Berkshire skill：供应链瓶颈猎手，AI 驱动的全球产业链瓶颈套利分析。 |

---

## 📌 快速选用指南（Quick Selection Guide）

- **写 Nature 系列期刊论文** -> 用 `paper-workflow` 统筹，按阶段调用 `nature-*` 系列。
- **写顶会论文 / 通用科研写作** -> `conference-paper-writing`、`scientific-writing`、`academic-humanizer`、`academic-researcher`、`academic-presentations`、`arxiv-paper-writer`。
- **投稿前质量把关** -> `submission-audit`、`manuscript-optimizer`、`citation-verifier`、`data-availability`、`results-analysis`、`results-section-revision`。
- **投研选股 / 财报精读 / 组合管理** -> `investment-research` 系列（AI Berkshire 框架）。
- **省 Token / 压缩代码流程 / 冷启动探库** -> `caveman` 系列；代码审查用 `caveman-review`，提交用 `caveman-commit`，压缩记忆文件用 `caveman-compress`，统计用 `caveman-stats`，探库用 `caveman-explore` 或 `cavecrew`。
- **工程开发、浏览器/桌面自动化与 Orca 多 Agent 协作** -> `agent-browser`、`playwright`、`playwright-cli`、`agent-desktop`、`agent-desktop-macos`、`orca-cli`、`orca-computer-use`（`computer-use`）、`orchestration`、`code-humanizer`、`pdf`、`jupyter-notebook`、`security-*`、`gh-fix-ci`。
- **前端 UI 设计、可视化讲解页与 AI 生图/视频** -> `design-taste-frontend`、`hallmark`、`impeccable`、`answer-me-with-html`、`ai-image-generation`、`ai-video-generation`。
- **文本去 AI 味、近期舆情调研或找新 skill** -> `humanizer`、`unslop`、`last30days`、`find-skills`。
- **拿不准用哪个** -> 先用 `find-skills`。

---

总计：**95 个独立 skills**（另有指向 `orca-computer-use` 的软链接别名 `computer-use`）。
