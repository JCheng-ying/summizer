# Oracle thumbs its nose at AI bears, says its ‘fully funded’ through 2030 for its AI build out
https://techcrunch.com/2026/12/14/oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai-build-out/

这篇和今天早些时候写的 [Oracle 云收入大涨 80% 那篇](2026-12-14-oracle-s-cloud-revenue-jumps-80-helping-it-to-another-solid-earnings-beat.md) 是同一份财报,收入、利润、RPO 这些数字不再重复。它值得单独写,是因为它把财报里另一半问题拆开了:Oracle 说自己"到 2030 年资金全部到位",那这些钱到底从哪儿来?答案是,有相当一部分不是 Oracle 自己的钱,而是客户和供应商的钱。如果这种模式成立,AI 基础设施建设的风险就不再集中在某一家云厂商的资产负债表上,而是摊到了整条产业链上;反过来,一旦某个环节出问题,风险也会沿着同一条链传回来。

文章指出,Oracle 确认它在 2027 到 2030 财年的投资周期内"资金完全到位",不包括现有债务的再融资,同时宣布德州 Abilene 的吉瓦级 AI 数据中心园区提前建成。背景是,Oracle 在 2025 年初与 OpenAI、软银一起宣布了 5000 亿美元的 AI 基础设施投资计划,随后又传出来自 OpenAI 的 3000 亿美元合同,股价一度大涨,但对 OpenAI 偿付能力的担忧、对 AI 基础设施是否过度建设的质疑,加上美国选民对数据中心越来越强烈的反感,已经让股价把涨幅全部吐了回去,目前仍在 52 周低点附近。Oracle 甚至在 11 月 20 日专门在 X 上发声明,说已经为 OpenAI 的建设拿到所需资金。

文章把 Oracle 的融资拆成了几块。第一是直接融资:今年早些时候额外募集了 200 亿美元,债务和股权各占一半,目的是不再挤占数据库和 SaaS 业务产生的现金。第二是客户预付款:Oracle 预计通过 400 亿美元的合同客户预付款,推迟约 1100 亿美元的前期现金支出。第三是客户自带硬件:客户同意提供价值 450 亿美元的自有硬件。第四是供应商融资:Oracle 拿到了 250 亿美元的供应商融资,CFO Hilary Maxson 说其中一笔 157 亿美元的承诺授信会在 10-Q 里披露,但没有说出这家供应商是谁。文章的总结很直接:Oracle 正在依靠客户和供应商来为它的 AI 基础设施建设融资。即便如此,本季自由现金流仍为负 244 亿美元,公司维持 2027 财年 900 亿到 950 亿美元的资本开支指引,其中净现金支出约 700 亿美元。联席 CEO Clay Magouyrk 则说,他们从一开始就没有天真到以为所有大型站点都会一帆风顺,策略本身就是建立在"会出问题、然后管理问题"的前提上。

个人看法:这四块里我觉得最值得琢磨的是后两块。客户自带硬件,意味着 Oracle 在一部分容量上其实只提供场地、电力、散热和运维,GPU 的资产风险留在客户自己身上,这让 Oracle 的角色更像一个"带电的数据中心房东",而不是完整意义上的云厂商。供应商融资则是 [Anthropic IPO 那篇讲的 AI 循环融资](2026-11-19-anthropic-s-ipo-puts-ai-s-circular-financing-boom-to-the-test.md) 的又一个样本:卖设备的人借钱给买设备的人,让订单能落地。157 亿美元这个规模,能拿出来的供应商范围其实很小,原文没点名,我也不猜是谁,但这和 [Nvidia 澄清何时继续为 neocloud 融资](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md)、[Nvidia 考虑为 Nscale 做担保](2026-11-01-nvidia-weighs-playing-the-cosigner-for-nscale-s-ai-data-center-in-west-virginia.md) 是同一类现象——上游供应商在用自己的资产负债表撑下游需求。所以 10-Q 披露出来的供应商名字会是一个很具体的跟踪点。

按"先找瓶颈再找解决瓶颈的那一层"来看,这篇文章说明的瓶颈不是需求,也不再只是 Oracle 一家的现金,而是整个链条的融资承受力。受益和风险的层次大致是:第一层是 **AI 板块** 的算力供应商,短期看订单被客户预付款和供应商融资托住了,GPU 和服务器的出货是确定的,但供应商融资本质上是把应收账款风险留在自己账上,一旦 OpenAI 这类最终用户付款能力出问题,风险会传回芯片和服务器厂商;第二层是 **能源板块**,不管 GPU 是 Oracle 买的还是客户自带的,电力接入、变电、燃气发电和液冷都必须由数据中心这一方建好,Abilene 提前完工、全年 900 亿美元以上的资本开支指引,说明这一层是融资结构怎么变都绕不开的硬支出,确定性反而比算力层更高。结合 [Moody's 对 2027 年 1 万亿美元 AI 资本开支和债务的担忧](2026-12-01-moody-s-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns.md) 和 [OpenAI 收入放缓的报道](2026-12-12-openai-reportedly-sees-major-revenue-slowdown.md),我倾向于认为这套安排降低的是 Oracle 自己的破产风险,而不是整个 AI 建设周期的风险。

现在还只能观望,股价在 52 周低点附近,说明市场也是这个态度。值得关注的是 10-Q 里那笔 157 亿美元授信的供应商身份和条款,以及接下来几个季度客户预付款能不能按计划兑现——如果预付款开始缩水,那会比 RPO 的波动更早说明问题。
