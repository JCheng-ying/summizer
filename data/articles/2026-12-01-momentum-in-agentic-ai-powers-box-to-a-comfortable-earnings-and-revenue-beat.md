# Momentum in agentic AI powers Box to a comfortable earnings and revenue beat
https://siliconangle.com/2026/12/01/momentum-in-agentic-ai-powers-box-to-a-comfortable-earnings-and-revenue-beat/

这篇财报新闻背后的命题是今年软件股最大的一个担忧：如果 AI agent 能直接替员工完成工作，员工就不再需要打开传统软件界面，那 SaaS 公司的价值会不会被掏空（所谓"SaaSpocalypse"）。Box 这一季给出的答案是，至少对"存放企业数据的那一层"来说，agent 反而带来了需求。

文章指出，Box 第三财季调整后每股收益 44 美分，营收 3.33 亿美元，同比增长 11%，均高于市场预期的 39 美分和 3.292 亿美元；净利润 3050 万美元，去年同期是 1210 万美元。调整后营业利润率 30.2%（去年同期 28.6%），剩余履约义务（已签约未确认的收入）同比增 15% 至 17 亿美元，经营现金流增 20% 至 8770 万美元。指引方面，下一季预计每股收益 38 美分、营收 3.38 亿美元，全年每股收益 1.58 美元、营收 13 亿美元，均高于分析师一致预期；CFO Dylan Smith 称按固定汇率计算的营收增速已连续六个季度加速。盘后股价涨超 4%。文章提到，Box 的应对方式是把自己重新定位为支撑 agent 工作的"智能内容管理平台"，过去几年推出了几十个让 AI 处理其云端文件的功能；上个月的 BoxWorks 2026 上，它宣布与 Nvidia 合作开发一种新的数据检索引擎，为 agent 提供完成复杂工作所需的业务上下文，并推出用自然语言构建、测试和部署 agent 工作流的 Box Architect。CEO Aaron Levie 的说法是增长"全部由企业 AI 驱动"，agent 已经在做理赔入职流程、企业内容安全等工作，他认为 Box 更像平台，不会面临传统 SaaS 的同样挑战，并称网络安全和数据平台类软件公司其实受益于 AI。

个人看法：先找瓶颈。agent 在企业里真正卡住的地方，很少是模型不够聪明，而是拿不到正确的上下文——合同、理赔材料、内部文档散落在各个系统里，权限复杂，agent 读不到或者读错了就会出错。所以软件公司被 agent 冲击的程度，取决于它站在哪一层：第一种是纯界面和流程层的 SaaS，价值在于"人点按钮"，agent 越强这层越危险；第二种是数据和内容的存放层，比如 Box、Snowflake、Databricks，agent 需要从它们这里取数据，调用量反而上升；第三种是权限和安全层，比如之前写过的 [Okta](2026-12-01-okta-shares-fall-as-soft-fourth-quarter-profit-forecast-overshadows-third-quarte.md)，agent 越多越需要管身份和访问。Box 这季的数据支持第二种判断，但也要看清楚幅度：11% 的营收增长是稳健而不是爆发，虽然增速已连续六个季度加速，但更亮眼的是利润率和剩余履约义务，说明 AI 更多是在"守住并小幅提升"老业务，而不是开出一条全新的高增长曲线。这和 [Microsoft 在 Ignite 上把 Copilot 改造成自主引擎](2026-11-17-at-ignite-2026-microsoft-reinvents-copilot-as-the-autonomous-engine-of-enterpris.md) 是同一个趋势的两面：大平台在做 agent 本身，内容层公司在做 agent 的"数据供给"。

对 AI 板块的意义在于，它给"企业 AI 还没有变成生产力"这种担忧提供了一个小的反例：至少有客户在为 agent 处理文档付钱。分层看，第一层仍然是算力，Box 和 Nvidia 合作的检索引擎本身也需要 GPU 做向量化和推理；第二层是企业数据层（内容管理、数据平台、检索/向量数据库），这是 agent 落地的直接瓶颈所在，受益最确定；第三层才是应用层 SaaS，需要逐家看它是否掌握不可替代的数据，而不是一概而论地看好或看空。

一个季度的超预期还不能说明 SaaSpocalypse 的担忧被解除，Box 也没有单独披露 AI 相关收入有多少。值得跟踪的是后续几个季度 Box 是否开始单独披露 AI 产品的收入或客户数，以及其他内容/数据层公司的财报里能不能看到同样的"agent 拉动"——如果只有 Box 一家，那更可能是它自己执行得好，而不是整个层次在受益。
