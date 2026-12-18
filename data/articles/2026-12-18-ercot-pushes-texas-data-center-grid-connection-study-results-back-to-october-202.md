# ERCOT pushes Texas data center grid connection study results back to October 2027
https://www.datacenterdynamics.com/en/news/ercot-pushes-texas-data-center-grid-connection-study-results-back-to-october-2027/

这条新闻表面上只是一个时间表推迟六个月，但它背后的命题是：在美国最"愿意给数据中心接电"的德州，并网这一步本身已经变成了以年计算的排队过程。如果连 ERCOT 这样以开放、快速著称的电网都要把大负荷并网的研究结果推到 2027 年 10 月，那么 AI 数据中心的真实交付节奏，越来越不是由 GPU 出货决定，而是由电网规划周期决定。

文章指出，ERCOT 在 12 月 17 日与德州公用事业委员会（PUCT）的公开会议上提出，Batch Zero 大负荷并网研究将在 2027 年 4 月到 10 月之间进行，结果预计 2027 年 10 月 8 日发布，比原来 4 月 9 日公布容量分配的期限推迟约六个月，为此 ERCOT 预计在 2 月申请监管豁免。按照新时间表，开发商要在 2027 年 12 月 7 日前做出合同和资金承诺才能保住分到的容量，最终的输电发展规划要到 2028 年 3 月才公布。这里的背景是：ERCOT 在 2026 年 6 月获批，把 75MW 以上负荷从"逐个项目审查"改为"批量研究"，但随后州长 Greg Abbott 要求 ERCOT 先对申请并网的数据中心项目做一次真实性和社区影响的全面审查，新流程因此被搁置。

文章给出的几组数字值得拆开看。第一是需求池的规模：ERCOT 当时跟踪约 474GW 的大负荷并网申请，其中九成是数据中心或加密货币挖矿。第二是审查的筛选结果：本月初公布的初步结果取消了 18 个项目、合计 11.2GW 峰值负荷的资格，放行 234 个项目、合计 155.6GW；加上 110 个已经通电的项目，共有 344 个大负荷、180.1GW 的申请容量进入 Batch Zero。第三是与电网现状的对比：ERCOT 此前预测到 2032 年数据中心总峰值需求可能达到 184GW，大约是 2026 年 7 月创下的 91GW 历史纪录的两倍。也就是说，从 474GW 的"申请泡沫"到 180GW 的"合格队列"，审查确实挤掉了大量投机申请，但剩下的部分依然是现有电网峰值的两倍左右，这才是需要多花半年做研究的根本原因。

文章还补充了水资源的数据：在 232 个报告了数据的数据中心里，89% 计划使用闭环冷却，只有 8 个设施打算用开放式蒸发冷却；规划中的数据中心每年合计用水约 44 亿加仑（167 亿升），约占德州用水总量的 0.1%，但有 104 个设施（占项目的 24%）没有填报数值。ERCOT 也提醒，省水是有代价的，闭环冷却需要消耗更多电力。此外约 160 家开发商同意在 2027 年 2 月公开社区影响评估资料，包括项目所有权、申请容量、通电日期、现场发电容量和燃料来源、取水和废水、施工时间表、就业和噪声等。

个人看法：这篇和之前几篇德州的文章可以串成一条完整的线索。[ERCOT 预测德州电力需求可能在 2032 年翻倍](2026-12-11-ercot-projects-texas-power-demand-could-double-by-2032-driven-by-data-centers.md) 讲的是需求侧的量级，[ERCOT 要求数据中心自愿披露能耗和用水](2026-12-08-ercot-asks-texas-data-centers-to-voluntarily-disclose-energy-and-water-use-ahead.md) 和 [德州环境监管机构在 ERCOT 审查后恢复数据中心许可](2026-11-18-texas-environmental-regulator-resumes-data-center-permitting-following-ercot-rev.md) 讲的是监管侧的门槛，这一篇则把时间成本具体化了：开发商要到 2027 年底才能锁定容量，输电规划要到 2028 年 3 月，真正的输电线路建设还要在那之后。和 [挪威暂停新数据中心并网申请](2026-11-09-norway-halts-grid-connection-applications-for-new-data-centers.md)、[瑞典电网运营商暂停大负荷并网决定](2026-12-04-sweden-s-grid-operator-pauses-large-load-connection-decisions-as-data-center-dem.md) 类似，"排队—审查—批量研究"正在成为全球大负荷并网的通用模式，只是德州的体量最大。

按"先找瓶颈，再找解决瓶颈的那一层"来拆，这里的瓶颈非常明确：不是 GPU，也不是土地，而是电网的研究、规划和输电建设周期。由此受益的层次会是：第一层是能绕开并网排队的现场发电和"bridge-to-grid"方案，这和之前写过的 [Vistra、Diamondback 和 Helix 的 486MW bridge-to-grid 合资](2026-12-02-vistra-diamondback-and-helix-form-jv-to-develop-486mw-bridge-to-grid-power-solut.md)、[SpaceX 在 Starbase 部署 Bloom 燃料电池](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md) 是同一个逻辑，燃气轮机（GE Vernova、Siemens Energy）、燃料电池（Bloom Energy）和往复式发电机组都在这一层；第二层是输电和变电设备，最终输电规划落地后，变压器、高压开关和输电工程承包商（比如 Quanta Services）会有一轮确定性很高的订单，只是时间要往后挪到 2028 年以后；第三层是电网规划和并网研究的软件与咨询，ERCOT 研究周期本身就是瓶颈，任何能把潮流计算和并网研究做得更快的工具都有价值，这和 [美国能源部资助 AI 驱动的并网技术](2026-12-16-us-doe-awards-19-1m-in-funding-to-advance-ai-powered-grid-interconnection-techno.md) 呼应。因此这篇主要挂能源板块，利好的是现场发电、输配电设备和并网软件；对 AI 板块则是一个偏中性甚至略偏负面的信号，因为它意味着德州新增 AI 算力的上线时间会进一步后延，已经拿到电力的数据中心资产会变得更稀缺，但新项目的兑现节奏要打折扣。

另一个细节是闭环冷却会增加耗电。ERCOT 把这点专门拿出来说，说明水和电之间的权衡已经进入监管视野，液冷和高效热管理（Vertiv、Schneider 这一层）会同时受到"省水"和"省电"两个方向的压力和需求。

现在还早，180GW 的队列里最后有多少真正签约、真正建成，要等 2027 年 12 月的资金承诺节点才能看清。值得关注的是 2027 年 2 月那批公开的社区影响评估资料：现场发电容量和燃料来源这一栏，会直接告诉我们有多少开发商已经不打算等电网了。
