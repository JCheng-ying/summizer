# Moody’s: $1tn in capex for AI buildout in 2027 amid growing debt concerns
https://www.datacenterdynamics.com/en/news/moodys-1tn-in-capex-for-ai-buildout-in-2027-amid-growing-debt-concerns/

这篇文章讨论的不是"AI 还要不要继续投"，而是"继续投的钱从哪里来、风险最后落在谁身上"。如果 AI 基础设施的资本开支已经大到经营现金流覆盖不了，那么整个产业链的定价逻辑就会从"需求有多大"转向"融资成本有多高"——这是今年下半年以来反复出现、但第一次由评级机构用一份系统性报告讲清楚的问题。

文章指出，Moody's 在 2027 AI 展望里预计，五家美国超大规模云厂商加上 CoreWeave——也就是 Amazon、Meta、Google、Oracle、Microsoft 和 CoreWeave——到 2027 年的资本开支将超过 1 万亿美元，如果再算上 SpaceX 的 AI 业务，数字会"显著更高"。问题在于现金生成跟不上投资：文章给出的这六家公司截至 2026 年 6 月的 12 个月现金流约 6440 亿美元(原文表述为"cash flow from dividends",口径不太清楚)，缺口只能靠公开和私募市场借钱补。Moody's 认为部分债券已经开始像"投机级债务"一样交易，并举了 11 月 Oracle 债券定价的例子。

更值得注意的是文章拆出来的三层债务口径。第一层是报表上的调整后债务，2026 年中约 7700 亿美元；第二层是调整后债务没有计入的承诺，五大云厂商合计约 2.8 万亿美元；第三层是其中尚未起租的数据中心租约，约 1 万亿美元。也就是说，真正的杠杆远比资产负债表看起来大，而且大量风险被转移给了为数据中心提供融资的贷款方和投资人，而不是云厂商自己。

文章认为 2027 年的资本开支不太会下降，因为大部分已经承诺出去了；真正的风险是投资者"失去信心"、推高依赖债务和新股融资的公司的资本成本。Moody's 列了三个可能的触发点：第一是企业采用没有带来预期的生产力提升、AI 公司盈利增长不及预期；第二是一次重大 AI 事故引发更严格监管；第三是有证据表明非美国实验室能做出更强或更便宜的模型。调整可能是渐进式的估值收缩，也可能是一次急剧的市场修正。在受益方上，Moody's 判断公用事业和半导体公司位置最好，亚太的供应链经济体会因为订单增加而受益；Moody's 的数据中心负责人还提到，每 1 美元投在数据中心上，最多会有 3 美元流向 GPU。

个人看法：这篇和之前 [What we learned about the hyperscalers from earnings season](2026-11-10-what-we-learned-about-the-hyperscalers-from-earnings-season.md)、[CoreWeave turns to customer prepayments, shorter contracts to fund AI growth](2026-11-11-coreweave-turns-to-customer-prepayments-shorter-contracts-to-fund-ai-growth.md) 以及 [Oracle secures funding needed for OpenAI buildout](2026-11-23-oracle-secures-funding-needed-for-openai-buildout.md) 是同一条线索：瓶颈正在从"买不到 GPU、接不上电"慢慢叠加上第三个——资本成本。按照"先找瓶颈再找解决瓶颈的那一层"的思路，我会这样分层：第一层仍然是芯片，Moody's 自己的 1:3 比例说明 GPU 是资本开支里最大的单项，Nvidia、AMD 以及背后的 TSMC、HBM 厂商在已承诺的 2027 年开支里确定性最高；第二层是公用事业和电力设备，这是 Moody's 明确点名的赢家，也是能源板块的逻辑——不管谁借钱，电都得有人供；第三层才是风险最集中的地方，即用债务撑起来的 neocloud、数据中心开发商和它们的债权人，这一层对利率和信心最敏感。所以这篇对 AI 板块的含义是分化的：算力和电力层继续受益，但高杠杆的中间层要打折看。

另外三个触发点里，第一个"企业采用不及预期"和我之前一直担心的 AI 软件层落地问题是一回事，第三个"非美国实验室更便宜的模型"则和最近开源模型讨论直接相关。现在还很难说调整会是哪一种形式，只能观望。但值得跟踪的具体信号是：超大规模云厂商新发债券的利差，以及 neocloud 有没有继续转向客户预付款和更短的合同——如果这两个信号同时恶化，说明资本这一层开始卡住了。
