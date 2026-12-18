# Perplexity moves into vibe coding with its rival to Claude Code and Cursor
https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/

这条新闻表面上是又一家公司做了个编程 agent,但它背后的命题是:AI 应用层正在发生一次收敛——无论起点是搜索、聊天还是 IDE,最后大家都在往同一个地方挤,也就是"能长时间自主干活、按 token 计费的 agent 工作台",而编程是目前唯一被证明用户愿意为此大规模付费的场景。如果这个判断成立,应用层公司之间的差异会越来越少地来自模型本身,越来越多地来自编排、迁移成本和分发渠道。

文章指出,Perplexity 推出了 Perplexity for Engineering,一个可以跨本地开发环境、远程机器和云端运行的编程 agent,今天起在 Mac 应用和 macOS/Linux 的命令行工具上对 Pro、Max 和 Enterprise 订阅用户开放,Windows 和浏览器版本随后推出。文章把它定位为对 Cursor、Anthropic 的 Claude Code 和 OpenAI 的 Codex 的正面竞争,但 Perplexity 的切入方式不是让开发者从零开始,而是允许直接导入原有工具里的 SSH 配置、MCP(Model Context Protocol)服务器和 skills——也就是把"迁移成本"这道墙主动拆掉。

产品结构可以拆成三层。第一是 Connected Devices,把开发者的笔记本、工作站以及远程 Linux 或 GPU 服务器直接接到 Mac 应用和 CLI 上,会话中途可以切换前沿模型,也可以让两个模型配对,一个写代码、另一个做审查。第二是 Teammates,也就是持久化的自主 agent,负责异步执行长时间任务,开发者合上电脑任务仍继续,进度可以通过网页或 Slack 在手机上查看;面向大组织还有 Shared Projects,多个同事和多个 Teammates 在同一个带实时仓库状态的工作区里协作。第三是底层重写过的 Code Mode agent 框架,工程、分析和运营团队可以在同一个与模型无关的预算下共享组织级 skills。

文章引用的性能数据全部来自 Perplexity 自己:Perplexity CLI 在 Artificial Analysis Coding Agent Index v2.1 上以 60.2 分排名第一,该指数综合了 FrontierCode-AA 2.0、Terminal-Bench 4.1 和 SWE-Atlas-QnA-AA,而取得这个成绩的默认配置是 Gemini 4 Carbon(high)写代码,Claude Opus 5.5(max)做监督审查。CEO Aravind Srinivas 在 X 上表示,公司刻意等到内部开发者普遍采用后才发布,到 12 月第一周公司 80% 的 pull request 由这个工具创建;过去三个月合并的 PR 数量增加到 3.7 倍,安全事件减少 11%,代码回滚率下降超过 55%。需要说明的是,这些都是公司发布在社交媒体上的自报数据,基准成绩和内部效率指标都未经独立验证,而且"PR 数量增加 3.7 倍"衡量的是产出量,不直接等于交付价值。

最值得玩味的是那个默认配置。Perplexity 拿来跟 Claude Code 和 Codex 竞争的产品,核心引擎恰恰是 Google 和 Anthropic 的模型——它同时是这两家的客户和竞争对手。这说明 Perplexity 押注的不是"自己有更好的模型",而是"编排比单一模型更有价值":一个模型写、另一个模型审,本质上和 GAN 里生成器与判别器、或者软件工程里的 code review 是同一个思路,用两个错误模式不同的模型互相校验来降低单模型的系统性偏差。

个人看法:把这篇和最近几篇连起来看,编程 agent 赛道的格局大概可以分成三类玩家:1. 模型厂商自己下场做工具(Anthropic 的 Claude Code、OpenAI 的 Codex),优势是模型和产品一体、成本最低,劣势是天然只用自家模型;2. 独立的 IDE/agent 公司(Cursor,以及[刚融了 30 亿美元的 Cognition](2026-12-03-cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform.md)),靠产品体验吃饭,但上游模型供应随时可能被卡——[12 月 2 日 OpenAI 一度切断又恢复对 Cursor 的供应](2026-12-02-openai-reverses-cursor-cutoff-after-new-deal-with-spacex.md)就是这个风险的真实演示;3. 像 Perplexity 这样从别的入口转过来的"模型无关编排层",卖点是跨模型、跨设备和组织级预算管理。第三类在卖点上最灵活,但在成本结构上最被动:它的毛利取决于上游 Google 和 Anthropic 的 API 定价,而这两家恰好是它的直接竞品。这和 [12 月 14 日那篇 Perplexity 以 350 亿美元估值融资](2026-12-14-perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia.md)里提到的企业 agent 转型是同一条线,当时 CEO 披露 74% 的 token 已经是 agent 任务,编程 agent 就是把这个比例继续推高的那块拼图。另外,能在合上电脑后继续跑、还能连远程 GPU 服务器的持久化 agent,权限面也随之放大,[12 月 15 日那篇针对编程 agent 的新型网络攻击](2026-12-15-a-new-kind-of-cyberattack-is-targeting-coding-agents.md)讨论的正是这个攻击面。

从投资角度,这篇落在 AI 板块。按"先找瓶颈"的思路,编程 agent 现在卡住的不是"会不会写代码",而是两件事:第一是长任务的推理成本,一个异步运行几个小时、还要配一个 max 档位审查模型的任务,token 消耗是普通问答的几十上百倍;第二是企业愿不愿意把仓库、服务器和凭证交给 agent,也就是安全与治理。因此受益的层次会是:第一层仍然是推理算力,Nvidia 和各家云厂商,双模型配对这种设计把每个任务的推理量直接翻倍;第二层是前沿模型厂商,Google(Alphabet)和 Anthropic 在这里不管 Perplexity 赢还是输都能收到 API 收入,在编程场景里它们更像卖铲子的一方;第三层是 agent 安全与权限管理、代码审查这些"让企业敢用"的中间层;第四层才是 Perplexity、Cursor 这类编排和应用层,竞争最激烈、迁移成本又被主动拆掉,护城河最薄。现在还早,自报的基准第一名很快会被下一个版本刷新,值得跟踪的是 Perplexity 后续会不会披露编程产品的付费用户或企业采用数据,以及上游模型厂商会不会像 OpenAI 对 Cursor 那样,对这种"用我的模型和我竞争"的客户调整供应条件。
