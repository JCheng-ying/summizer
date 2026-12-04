# Cognition raises $3B+ in funding for its Devin vibe coding platform
https://siliconangle.com/2026/12/03/cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform/

这篇文章表面上是一笔大额融资，背后其实是 AI 编程这条赛道正在分化的一个信号：同一天里，一边是 [vibe-coding 创业公司转向广告找增长](2026-12-03-vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom.md)，前几天还有 [Rocket 这样的 Lovable/Replit 对手直接关停](2026-11-29-rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down.md)；另一边是面向企业开发者的 Cognition 在三个月内连续两轮数十亿美元融资。如果这种分化成立，AI 编程的价值不会均匀地落在所有"用 AI 写代码"的公司身上，而是集中在能控制推理成本、能接住企业复杂项目的少数几家。

文章指出，Cognition 宣布完成超过 30 亿美元融资，估值 780 亿美元，由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures 和 Avenir 领投，距离上一轮数十亿美元融资只隔了三个月。公司称这三个月里年化经常性收入（ARR）增加了 5 亿美元，达到 14 亿美元。需要说明的是，ARR 和下面提到的模型表现都是公司自己的说法，文章没有给出独立核实。

产品层面，Devin 能开发新功能、修复已有代码的 bug、把遗留代码翻译成现代编程语言，也能自动化由多个编程任务组成的复杂项目；Cognition 还提供配置模板，把 Devin 扩展到项目管理甚至订办公室餐饮这类非编程任务。我觉得真正值得拆开看的是三个技术选择。第一是自研模型：部分功能由 SWE-2.1 驱动，这是在 7 月发布的开源大模型 Kimi K3 基础上升级来的，Cognition 称它在部分编程任务上胜过 GPT-6.2 Sol 这类前沿模型。训练上，文章提到研究人员用来打磨模型能力的训练过程叫 rollout，Cognition 自己开发了一个算法让 rollout 的时长保持一致，使训练流程更有效，并用大量长周期（long-horizon）任务训练来提升输出质量。第二是成本控制：名为 Fusion 的功能让前沿大模型负责规划任务怎么做，再交给更小、更便宜的模型执行，最后由前沿模型检查错误再展示给用户——本质上是"贵模型做规划和验收、便宜模型干活"的分层推理。第三是多 agent 拆分：上个月推出的 Devin Bots 能把复杂编程任务切成小块分给不同 agent，并检查它们的 bug，还会在重要的项目决策上主动征求开发者意见。

这三点放在一起看，和之前写过的几篇逻辑是连着的。用开源权重模型做底座再自己后训练，和 [开源权重模型成为 AI 最热门方向](2026-11-25-open-weight-models-are-the-hottest-thing-in-ai-are-they-right-for-you.md) 那篇说的成本驱动完全一致：agent 工作流把推理成本推高之后，谁能少付前沿模型的 token 钱，谁的毛利就更好看。而长周期任务训练和多 agent 协同，又在回应之前 Stroop Test 那篇提出的老问题——Transformer 缺乏长时间保持目标的能力，所以行业在外面加 Planner、Supervisor 这一层管理结构。

资金用途上，文章指出 Cognition 会把这轮资金用于加强 Devin Bots，并招聘开发者提升 Devin 的网络安全能力——公司披露约五分之一的用户会话涉及网络安全工作。它还可能用部分资金做收购，最近刚收购了 Corridor，一家帮软件团队修复代码漏洞的 AI 工具开发商。

个人看法：先找瓶颈。AI 编程这一层当下卡住的不是"模型会不会写代码"，而是两个更具体的问题：第一是单位经济，agent 一次任务消耗的 token 远多于聊天，直接转售前沿模型 API 的公司毛利被上游吃掉，这也是 [OpenAI 切断又恢复 Cursor 访问](2026-12-02-openai-reverses-cursor-cutoff-after-new-deal-with-spacex.md) 那件事暴露出来的依赖风险；第二是企业复杂项目的可靠性，也就是 [agentic coding 让企业软件交付接受考验](2026-12-01-agentic-coding-puts-enterprise-software-delivery-to-the-test.md) 里说的，生成代码容易，把它安全地交付进生产系统难。Cognition 的打法刚好对着这两个瓶颈：自研模型加 Fusion 分层推理是在解决第一个，Devin Bots 的拆分和检查、再加安全方向的投入和收购 Corridor，是在解决第二个。所以我会把它和靠广告、靠营销冲量的 vibe-coding 平台分开看，它更接近"解决瓶颈的那一层"，而后者更多是蹭了 AI 编程的概念。

落到板块上，这篇主要利好 AI 板块，受益的层次会是：第一层仍然是算力基础设施，长周期任务训练、rollout 和多 agent 并行推理都是重度 GPU 消耗，NVIDIA 以及 CoreWeave 这类 AI 云依旧是确定性受益方（[theCUBE 那篇](2026-11-25-three-insights-you-may-have-missed-from-thecube-s-coverage-of-the-fully-connecte.md)里 Cognition 的研究负责人就在强调大规模训练里 99.99% 可靠性的重要性）；第二层是开源权重模型的提供方和生态，Moonshot AI 的 Kimi K3 被拿来当商业产品底座，说明开源模型正在变成应用公司的"上游原材料"，这对前沿闭源模型厂商的 API 定价权是一种压力；第三层是 AI 安全，五分之一会话是安全工作、再加上收购 Corridor，呼应同一天写的 [Aikido 和 Method 的融资](2026-12-03-cyber-bonanza-application-security-firm-aikido-raises-370m-at-4b-as-method-raise.md)，"AI 写代码 + AI 修漏洞"正在合并成一个市场。

不过 780 亿美元估值对 14 亿美元 ARR 已经是五十多倍，三个月一轮的节奏本身也说明一级市场在用很激进的方式定价这条赛道，这和之前几篇里提到的资金情绪风险是同一个问题。现在还早，值得关注的是两个后续信号：一是 Cognition 下一次披露 ARR 时增速能不能维持，二是 SWE-2.1 这类基于开源底座的自研模型，能否在第三方编程基准上被独立验证确实追平前沿模型——如果能，AI 编程应用层的毛利结构会被重写。
