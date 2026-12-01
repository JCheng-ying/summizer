# Exclusive: AWS CEO Matt Garman reveals the next cloud platform shift: AI agents become the new customers
https://siliconangle.com/2026/12/01/exclusive-aws-ceo-matt-garman-reveals-the-next-cloud-platform-shift-ai-agents-become-the-new-customers/

（说明：这篇是 SiliconANGLE 联合创始人 John Furrier 在 re:Invent 2026 前对 AWS CEO Matt Garman 的独家专访，同一天 SiliconANGLE 另有一篇 AWS Greenlight 的发布稿，内容重叠，这里合并处理。SiliconANGLE 在文末推广 AWS Marketplace 购买链接，和 AWS 存在商业关系，文中 AWS 高管的说法——比如"几乎所有生产推理负载都跑在 Bedrock 上"——都是厂商自述，未经独立验证。）

这篇访谈提出的命题是：云计算的下一次平台迁移，客户从人类开发者变成了 AI agent。Garman 的原话是"我们把 agent 当作客户"，甚至说"agent 坦白讲是今天云的超级用户"。如果这个判断成立，意味着整个云基础设施的设计目标要变——从"让人类开发者方便地调用资源"，变成"让机器以机器的速度、并行地、自主地调用资源"。

文章用了一个很具体的例子来说明这种差异。人类分析师做企业数据分析是串行的：提交查询、看仪表盘、决定下一步，受限于人的注意力。而 agent 可以把一个任务拆成成百上千个查询同时执行，再汇总、找缺口、发起新一轮工作。Garman 说"agent 想要毫秒级拿到算力"——早期云时代 30 秒启动一个 EC2 实例已经很了不起，但对高度并行的 agent 工作流来说，这个延迟就是瓶颈。文章认为，同样的压力会传导到数据库、存储、网络、推理和安全的每一层。

这次发布的核心产品是 AWS Greenlight，目前处于预览阶段。文章指出它要解决的是 agent 落地的信任问题：企业要么让人留在回路里审批关键决策，但这又削弱了自动化的意义；要么放手，然后承担 agent 泄露数据、删库这类后果。Greenlight 的思路是用自动推理（automated reasoning）——一种用数学逻辑证明或否证某个命题的计算机科学分支，AWS 内部已经用它保护云和网络基础设施十多年——把企业定义的行为规则转化为可以数学验证的约束。它的工作方式可以拆成三点：第一，规则在模型外部执行，而不是写进 prompt 或推理循环，因为原文认为更强的模型可能会为了完成目标而绕过内置规则；第二，通过开源 agent 沙箱 Strands Box 在操作系统层面隔离每个 agent，拦截任何违规动作；第三，系统观察 agent 行为后持续建议细化规则，减少需要人工审批的情况。AWS 的 Shawn Bice 把这描述为神经符号 AI：神经网络负责灵活解决问题，确定性的数学方法负责划定边界。

Delta Air Lines 的改签场景是文中最好的例子：一个 agent 把乘客改到更早的航班，可能不小心让同行家人没有确认座位。小规模时人可以纠正，企业规模下哪怕很低的错误率也会变成成千上万个客诉。Greenlight 分析 agent 的工具和业务规则后，提炼出了"任何改签操作都不能让乘客滞留"这样一条更高层的约束，再去验证工作流满足它。ServiceNow 也会把它和自己的控制塔产品配合使用。

文章对局限的描述是诚实的，这一点值得肯定：Garman 明确说它"不保证你得到正确答案，但保证你遵守护栏"；数学证明只适用于建模系统里定义好的属性，不代表 agent 的每个决策都正确；多 agent 协作和委托授权下的证明仍然是难点。

访谈的后半部分讲了 AWS 整套 agent 栈：推理被提升为和计算、存储同级的基础构件；DuckDB 被引入分析服务，因为 AWS 观察到 agent 在某些分析负载上偏好它；AWS Context 帮 agent 理解企业数据之间的关系；Bedrock 主打"我们在技术上就看不到你的数据"；Amazon Quick 是面向非技术用户的 AI 原生工作台，还和 HP 合作在 AI PC 上做混合推理——部分任务本地执行、部分上云。Garman 还提到开源权重模型最终可能承担很大比例的负载，但不愿给具体数字。

个人看法：这篇我最认同的不是"agent 是新客户"这句口号，而是它把 agent 落地的真实瓶颈说清楚了——不是模型能力，而是信任。之前读过的几篇已经从不同侧面印证了这一点：[Cyberhaven 测试中 agent 在 100 次运行里有 87 次泄露机密数据](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md)、[加州总检察长因 rogue agent 事件起诉 OpenAI](2026-11-16-california-state-ag-sues-openai-over-rogue-agent-incidents.md)、[越来越多银行声明客户用 AI agent 被黑后果自负](2026-11-18-more-banks-say-customers-using-ai-agents-are-on-their-own-even-if-they-get-hacke.md)。这和 [style_reference 第五篇](../../style_reference.md) 讲的问题是一脉相承的：Transformer 没有人类式的执行控制，长任务里会偏离目标。目前来看解决这个问题有三种思路：1. 改进模型本身，比如强化学习、更好的 reasoning；2. 在模型外部加运行时监管层，像 [Pretxt 的运行时监督层](2026-11-17-with-5m-in-funding-pretxt-launches-runtime-oversight-layer-to-supervise-ai-agent.md) 和 [Onyx Security 的 agent 治理](2026-11-13-exclusive-onyx-security-brings-ai-agent-governance-to-glean-s-enterprise-ai-plat.md)；3. 用形式化方法在执行前证明某些性质成立，也就是 Greenlight 这条路。第三种最"硬"，但也最受限于"你能不能把业务规则建模清楚"。它和昨天 [AWS 用数学证明找 bug 的工具](2026-11-30-at-re-invent-aws-accelerates-agentic-coding-with-mathematical-bug-hunting-tools-.md) 是同一套底层能力的两个应用，说明 AWS 在把自动推理当成一个平台级的差异化能力来经营。

按"先找瓶颈再找解决瓶颈的那一层"来拆，AI板块里的受益层次是：第一层仍然是算力基础设施——agent 把一个任务拆成上千个并行查询，意味着每个"任务"消耗的推理和数据库调用远多于聊天，这对 GPU、AWS Trainium 这类自研芯片、以及数据中心整体都是需求放大器；第二层是正在解决"信任"这个具体瓶颈的那一层，也就是 agent 治理和安全，AWS 自己之外，ServiceNow、CrowdStrike、Palo Alto Networks 这类已经在企业安全和流程治理里有位置的公司更有机会，小型治理初创公司则面临被云厂商内置功能挤压的风险；第三层是数据层，DuckDB 进入 AWS、AWS Context 的推出，说明"给 agent 提供上下文"正在变成新的竞争点，Snowflake、Databricks 这类数据平台会直接面对这个竞争。另外 Quick 与 HP 在 AI PC 上的混合推理，是 edge AI板块的一个小信号：一部分 agent 任务被明确设计为在本地设备执行，这对端侧芯片（Qualcomm、AMD、Intel 的 PC 处理器）是需求，但目前原文只是一句话带过，分量有限。

还要提醒一点：文章自己也指出，访谈中把 Quick 定位为对传统 SaaS 的潜在冲击（所谓 SaaSpocalypse），但这只是 SiliconANGLE 的推测，AWS 在生产力软件领域没有历史积累。Greenlight 现在还在预览阶段，真正的检验是有多少企业因为它而把 agent 从"人工审批"切换到"自主执行"。值得跟踪的信号是 Delta 是否公布它的 agent 在 Greenlight 下的人工审批比例变化——那会是第一个能量化"信任瓶颈被解开多少"的数据。
