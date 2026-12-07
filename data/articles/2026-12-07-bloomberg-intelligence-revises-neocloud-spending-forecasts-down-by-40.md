# Bloomberg Intelligence revises neocloud spending forecasts down by 40%
https://www.datacenterdynamics.com/en/news/bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40/

这篇文章是 AI 基础设施投资叙事里一个需要认真对待的利空信号。过去两年市场默认的逻辑是"AI 需求无限,只要建得出算力就卖得掉",而这篇文章说明,真正限制算力扩张的已经不是需求,而是资金、审批和电力这三样"地面上的东西"。如果这个判断成立,那么 AI 基础设施的增长曲线就不会是一条平滑的指数线,而会被融资周期和地方政治切成一段一段的。

文章指出,Bloomberg Intelligence 把 2027 到 2030 年 neocloud 的支出预测下调到 7,548 亿美元,之前的预测是 1.27 万亿美元,降幅约 40%。neocloud 指的是专门提供高性能 GPU 用于训练和推理的专业云厂商,比如 CoreWeave、Nebius、Nscale 和 IREN,这个预测也包括为 AI 交付高性能计算基础设施的数据中心开发商的支出。Bloomberg 给出的原因是融资、审批和建设三方面的困难。

文章把这些困难拆得很具体。第一是政治和审批,美国反对数据中心的声音越来越大,最近的中期选举里一批反数据中心的候选人当选,多地在考虑数据中心禁建令,连弗吉尼亚这种传统上友好的地区也开始阻止新设施、研究它们对本地的影响。第二是电力,开发商能不能拿到足够的电力去支撑预测中的需求,以及数据中心过度用电对普通居民电价的外溢影响,都在被质疑。第三是财务结构,文章说 neocloud 普遍花得比赚得多,严重依赖以资产为抵押的债务,推高了净负债和利息成本;以 Nebius 为例,它第三季度收入 9.808 亿美元、同比增加 1.461 亿美元,超过预期,但今年的支出提高到 270 亿美元,并预计 2027 年达到 400 亿美元。第四是客户集中度,neocloud 的收入高度依赖租给超大规模云厂商以及 Anthropic、OpenAI 这类 AI 公司,而这些客户开始收紧,有报道说 Microsoft 正在远离高风险项目,并在考虑是否继续签新的 neocloud 合同。

第五个因素是 Nvidia。文章指出,Nvidia 是 AI 基础设施支出的风向标,它的股价大幅波动(比如最近围绕 CEO 黄仁勋的丑闻)会带着 neocloud 股票同向波动;Nvidia 还投资 neocloud、为它们的贷款兜底、承诺购买它们的算力。但 Nvidia 在第三季度财报电话会上表示,今后会要求 neocloud 先落实融资、部署好基础设施并获得 Nvidia 批准,采购承诺才会生效。文章最后说,过去几个月 neocloud 股票被大幅抛售,12 月有部分反弹,而 Gartner 预测到 2030 年 80% 的 neocloud 将不再独立运营。

个人看法:这篇几乎是把过去一个月写过的几篇串成了一个结论。[Nebius 的 400 亿美元支出计划](2026-11-12-nebius-tests-the-neocloud-playbook-with-40-billion-in-planned-spending.md)当时就让人担心收入能不能追上支出;[Nvidia 收紧对 neocloud 的融资支持](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md)意味着最大的"隐性担保人"开始抽身;[CoreWeave 转向客户预付款和更短合同](2026-11-11-coreweave-turns-to-customer-prepayments-shorter-contracts-to-fund-ai-growth.md)说明债务融资已经不够用了;[AI 数据中心越来越难建](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md)则是审批和电力这一侧的压力。现在 Bloomberg 把这些压力量化成了一个 40% 的下调幅度。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,这里有一个需要分清的地方:下调的是"neocloud 能花出去的钱",而不是"AI 对算力的需求"。文章自己也说 AI 基础设施需求依然很高。所以瓶颈不在需求侧,而在供给侧的三个具体环节:资本成本、并网电力和地方审批。由此推下去,受益和受损的层次是这样的:第一层,受损最直接的是高杠杆、客户集中、没有自有电力的独立 neocloud,Gartner 说的"80% 不再独立运营"大概率意味着被收购或合并,而不是算力消失;第二层,相对受益的是资产负债表强的超大规模云厂商(Microsoft、Alphabet、Amazon、Meta),它们可以在 neocloud 估值下跌时以更低的价格接手算力或者整家公司,融资成本也远低于 neocloud;第三层,真正掌握瓶颈的是"已经拿到电和审批的那一方"——手里有并网容量的电力公司、有现成场址和电力合同的数据中心开发商、以及能绕开电网排队的现场发电和储能供应商(燃气轮机的 GE Vernova、燃料电池的 Bloom Energy 这一类),它们的议价能力反而会上升;第四层,Nvidia 本身,短期内来自 neocloud 的订单可能放缓,但它把采购承诺和融资落地绑定,本身就是在保护自己的资产负债表。

板块上,这篇对 AI 板块是偏利空的信号,机制是 AI 基础设施里杠杆最高的那一层开始收缩,资本市场对 AI 回报的怀疑会通过 neocloud 的融资成本传导到整个算力扩张节奏上;但它不改变"算力基础设施长期受益"的大判断,只是提醒这条路会比预期更颠簸。对能源板块则是一个"瓶颈确认"的信号,机制是电力和审批被明确列为下调原因,意味着谁能解决数据中心的电力接入,谁就拿到了产业链里最稀缺的那一环。这和之前读过的 AI × Energy 的主线是一致的。

还要注意文章本身的局限:它报道的是一家研究机构修正后的预测,不是实际支出数据,而且 7,548 亿美元仍然是一个非常大的数字。值得关注的是接下来几个季度 neocloud 的实际融资情况,尤其是有没有出现第一起大型 neocloud 被超大规模厂商收购的案例,以及 Microsoft 关于是否继续签新 neocloud 合同的报道会不会被证实——这两件事会告诉我们这次收缩是"出清"还是"降温"。
