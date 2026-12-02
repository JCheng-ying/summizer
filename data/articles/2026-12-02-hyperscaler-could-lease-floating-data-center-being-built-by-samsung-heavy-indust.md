# Hyperscaler could lease floating data center being built by Samsung Heavy Industries and Mousterian
https://www.datacenterdynamics.com/en/news/hyperscaler-could-lease-floating-data-center-being-built-by-samsung-heavy-industries-and-mousterian/

这条消息篇幅不长,但它是之前 [海上算力那篇长文](2026-11-23-the-coming-wave-is-compute-at-sea-ready-to-sink-or-swim.md) 里"用驳船换时间"这一类方案第一次出现明确的潜在客户。如果一家美国超大规模云厂商真的签下漂浮数据中心的租约,意味着这类方案从"船厂和开发商的设想"进入了"买方愿意为上线速度付费"的阶段。

文章指出,三星重工未来业务部门负责人、执行副总裁 Kim Kyung-hee 对彭博表示,漂浮数据中心的设计工作已经完成,一旦和最终用户签约,就会开始建造两座漂浮设施,每座 50MW。它们将停泊在得克萨斯州的一条河上,开发商 Mousterian(M3)正在和一家美国超大规模云厂商洽谈。Kim 还提到,三星重工已经单独拜访了 OpenAI、Anthropic、Nvidia 和 Google 等公司,了解它们对漂浮数据中心的需求,并强调最重要的是尽早把超大规模客户的要求纳入设计。三星重工此前的目标是 2028 年第二季度推出漂浮数据中心。需要注意的是,目前只是"正在洽谈",合同尚未签署,建造以签约为前提,而且文章没有披露这家云厂商是谁。

文章也交代了 M3 的背景:总部在休斯顿,由 Nautilus 的前员工创立,Nautilus 曾在 2022 年于加州斯托克顿的一艘驳船上建造并运营漂浮数据中心。M3 的 CEO Min Suh 此前说,公司正和一家私营电厂运营商合作,把美国的八个电厂场址改造用于数据中心;由于大多数电厂都靠近水源,漂浮数据中心被视为快速上线算力的一种方式。他的原话很能说明这门生意的定位:这些场址需要整治,陆上数据中心需要时间交付,漂浮产品可以很快部署,但长期看 M3 预计只有 20% 的 IT 容量是漂浮的,80% 在陆上。文章最后列出了全球其他漂浮数据中心项目,包括 Keppel、Panthalassa、Aikido、Mocean 等,其中一些利用波浪能为服务器供电。

个人看法:按"先找瓶颈"的思路,这里卡住的瓶颈非常具体,不是 GPU,也不是电力总量,而是并网时间。电厂本身有电、有并网点、有冷却水,缺的是能马上放服务器的建筑;M3 的方案就是把建筑换成船,让算力在陆上园区建好之前先接上电厂。这和 [PJM 想把并网时间压到 12 个月那篇](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md)、以及 [SpaceX 在 Starbase 用 Bloom 燃料电池那篇](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md) 解决的是同一个问题,只是手段不同:一个改规则,一个自带发电,一个直接搬到电源旁边。选址在得克萨斯也不意外,之前几篇 [Giga Energy 的 Hunt County 项目](2026-11-18-giga-energy-secures-1bn-lease-for-60mw-data-center-in-hunt-county-texas.md)、[Texas 环保监管恢复数据中心许可](2026-11-18-texas-environmental-regulator-resumes-data-center-permitting-following-ercot-rev.md) 都说明得州是当下算力抢电最激烈的地方。

受益的层次我会这样看。第一层是能源板块里的存量电厂资产,也就是拥有临水电厂场址的独立发电商,漂浮数据中心本质上是让它们的并网容量提前变现,这是这篇文章里最直接的机制,和 [Panthalassa 那篇](2026-11-25-panthalassa-floating-data-centers-and-the-power-of-the-ocean.md) 自带波浪能的方案不同,M3 不改变能源结构,风险也更低;第二层是船舶和海工制造,三星重工把造船能力延伸到数据中心外壳,这是船厂在 LNG 船、海工平台之外的一条新订单线,如果这种模式跑通,HD 现代、韩华海洋等同行也有能力跟进,值得注意的是三星集团此前还被报道 [在谈收购冷却公司 Modine](2026-11-13-samsung-in-talks-to-acquire-data-center-cooling-company-modine-manufacturing-rep.md),集团层面在数据中心基础设施上的布局正在变多;第三层是 AI 板块的基础设施,两座 50MW 设施里装的仍然是 GPU、网络和液冷系统,Nvidia、Vertiv 这类公司不管算力放在陆上还是船上都是确定性受益方,漂浮只是改变了交付形态。三星重工拜访的名单里同时有 OpenAI、Anthropic、Nvidia 和 Google,也侧面说明头部 AI 公司对"更快拿到电"的需求已经急迫到愿意考虑非常规方案。

但这条消息离落地还有距离:合同未签、客户未公开,2028 年的目标也只是计划。值得跟踪的信号是这家云厂商的租约是否正式签署、具体租期和价格,以及 Keppel 那个已经预租出去的 25MW 项目能否先按期上线——谁先证明漂浮算力能稳定运行,谁就决定这 20% 的漂浮份额到底是真需求还是过渡噱头。
