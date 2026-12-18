# Morgan Stanley to invest up to $600m in AI data center developer Colovore
https://www.datacenterdynamics.com/en/news/morgan-stanley-to-invest-up-to-600m-in-ai-data-center-developer-colovore/

这笔投资背后的命题是：在 neocloud 融资环境收紧、市场开始质疑 AI 基础设施支出的时候，机构资本并没有离开数据中心，而是在换一种方式进入——从押注"谁能拿到最多 GPU"转向押注"谁能拿到电力、土地并建出能服务企业客户的高密度机房"。如果这个判断成立，那么 AI 基础设施的资金会越来越像传统基础设施投资：分阶段投入、偏好有信用的租户、看重资产寿命，而不是看重算力规模的故事。

文章指出，Morgan Stanley Investment Management 将通过其私募基础设施投资平台 Morgan Stanley Infrastructure Partners（MSIP）向 AI 数据中心开发商 Colovore 投资最多 6 亿美元，用于土地收购、电力基础设施和数据中心开发。这是一笔优先股（preferred equity）承诺，会随着 Colovore 在美国多个市场扩张分阶段提取，包括里诺、芝加哥、奥斯汀和达拉斯-沃斯堡。Colovore 成立于 2013 年，为投资级的企业 AI 客户开发和运营数据中心，2014 年在圣克拉拉开设了第一个液冷数据中心；今年 9 月它申请在达拉斯-沃斯堡开发新设施，后续项目还计划布局德州奥斯汀、弗吉尼亚、新泽西、伊利诺伊、佐治亚、加州和华盛顿州。MSIP 管理约 160 亿美元资产，覆盖交通、数字、能源转型以及水和废弃物等行业。

两位高管的表态分别对应了这笔交易的两个逻辑。第一是客户结构，Colovore CEO Jeff Springborn 说企业客户需要靠近其数据和用户的高密度容量，而且一份数据中心租约可能比好几代硬件都长，所以他们设计的机房让客户可以在原有系统旁边直接加装新设备。第二是电力稀缺，MSIP 美洲负责人 Chris Ortega 说 AI 的快速增长正在推动对专业数据中心基础设施前所未有的需求，"尤其是在电力获取日益受限的市场"。

个人看法：先找瓶颈。这篇文章里卡住的东西很明确，资金用途的排序就是答案：土地、电力基础设施、数据中心开发——GPU 根本不在清单里。这和 [AI data centers are becoming harder to build](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md) 里"土地、电力、机房外壳三者齐备才有优势"的判断完全一致。同时它也和 [Bloomberg Intelligence 下调 neocloud 支出预测](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md) 那篇形成一个有意思的对照：那篇说 neocloud 的风险在于靠资产抵押借债、客户高度集中在超大规模云厂商和几家 AI 实验室；而 Colovore 的定位刚好避开了这两点——客户是"投资级企业"，资金是分阶段提取的优先股而不是一次性举债。也就是说，资本不是在撤离 AI 基础设施，而是在挑选风险结构更像传统不动产的那一类。同一天的 [Sangrix 增发转型](2026-12-18-sangrix-enters-into-36-3m-in-securities-purchase-agreements-to-fund-ai-pivot.md) 则是另一端：没有电力、没有客户、靠稀释股东买服务器。两条新闻放在一起看，资金在往瓶颈资产集中的方向很清楚。

受益的层次会是：第一层是能源板块里解决"电力受限市场"接入问题的一层，包括变电站、开关设备和电力电子（Eaton、Schneider Electric、Vertiv 这类公司），以及在德州、伊利诺伊、佐治亚等地负责并网的电力公司；第二层是液冷和高密度机柜相关的热管理供应链，Colovore 从 2014 年就以液冷机房起家，"让新设备和旧系统并存"的设计意味着机房的供电和冷却余量要按未来几代硬件预留；第三层仍然是 AI 板块的算力本身，企业客户最终搬进这些机房的还是 Nvidia、AMD 的 GPU 服务器，但这篇文章并没有说明具体客户和设备，所以这一层只是默认背景。这笔交易因此同时挂在能源板块和 AI 板块上：前者通过电力基础设施和并网这一机制直接受益，后者则是需求端的确认——企业级 AI 推理和训练需要靠近数据的高密度容量。需要克制的是，6 亿美元是"最多"金额，分阶段提取，实际落地多少取决于各个市场的项目推进；值得跟踪的是达拉斯-沃斯堡等项目能否按期拿到电力和许可，以及 Colovore 是否披露具体的企业客户，这比融资额本身更能说明企业 AI 需求是否真的在落地。
