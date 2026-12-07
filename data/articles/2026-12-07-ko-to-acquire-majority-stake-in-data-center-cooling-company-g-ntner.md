# Koç to acquire majority stake in data center cooling company Güntner
https://www.datacenterdynamics.com/en/news/ko%C3%A7-to-acquire-majority-stake-in-data-center-cooling-company-g%C3%BCntner/

这条新闻背后的命题是:数据中心散热的稀缺性正在从"液冷"扩散到"把热量最终排出去的那一端",而且水资源开始成为和电力并列的约束。买方不是 IT 公司,也不是传统的暖通巨头,而是一家土耳其综合性工业集团,说明散热资产已经被当成一种值得长期持有的工业基础设施来定价。

文章指出,Koç Holding 计划收购德国冷却公司 Güntner Group 75% 的股权,交易对 Güntner 的估值为 16.85 亿欧元(约 18 亿美元),原股东 A-HEAT 保留 25%。Güntner 成立于 1931 年,产品包括干冷器、空冷器、冷凝器、气体冷却器和混合式冷却器,原本主要服务商业和工业制冷市场,随着数据中心快速增长扩大了这块业务。它在巴西、印度尼西亚、匈牙利、墨西哥和罗马尼亚有制造基地,员工接近 7,000 人,预计 2026 财年收入约 9.2 亿欧元,同比增长超过 30%。Koç CEO Levent Çakıroğlu 的说法是,AI 发展的速度在加速基础设施需求,而考虑到数据中心不断增长的冷却需求和全球日益加剧的水资源压力,干冷系统的战略重要性更加明显。交易需要股东和监管审批,预计 2027 年上半年完成。

把这几个数字放在一起看:16.85 亿欧元对应约 9.2 亿欧元收入,估值不到 2 倍收入,和之前 ABB 收购 Ziehl-Abegg 的倍数相近;但 Güntner 的收入增速超过 30%,高于一般工业部件公司。这里要拆清楚干冷器在数据中心里的位置:液冷解决的是热量从芯片到冷却液的那一段,而冷却液里的热量最终还是要排到外部环境里去,这一端的方案大致有三种——第一是蒸发式冷却塔,效率高但耗水;第二是带压缩机的冷水机组,耗电;第三是干冷器,靠风机和换热盘管直接把热量排给空气,几乎不耗水,但在高温气候下效率受限。AI 机柜的回水温度越来越高(液冷系统常常可以在较高水温下运行),恰好让干冷器能在更多时间里不依赖压缩机工作,这也是 Koç 把"水资源压力"和"干冷"连在一起讲的原因。

个人看法:这已经是散热领域连续第几笔大型并购了。之前写过 [ABB 收购风机公司 Ziehl-Abegg](2026-11-24-abb-to-acquire-cooling-fan-company-ziehl-abegg-for-2-65bn.md)、[Samsung 洽购 Modine](2026-11-13-samsung-in-talks-to-acquire-data-center-cooling-company-modine-manufacturing-rep.md)、[Mitsubishi Chemical 投资 ZutaCore](2026-12-03-mitsubishi-chemical-invests-in-data-center-cooling-firm-zutacore.md) 和 [Munters 收购冷机优化软件公司 Exergenics](2026-12-03-munters-acquires-chiller-optimization-software-provider-exergenics.md)。如果按散热链条从里到外排,这几笔恰好覆盖了不同层:芯片级液冷(ZutaCore)、系统级换热(Modine)、风机电机(Ziehl-Abegg)、冷机控制软件(Exergenics),以及这次的末端排热(Güntner)。买方也很有意思:没有一家是纯 AI 公司,都是电气、半导体、化工或综合工业集团,说明这些买方判断的是"散热需求是长期的",而不是押注某一条 AI 技术路线。另外,水资源这一点和之前 [三个不可比较的数据中心用水数字](2026-11-23-three-water-numbers-none-of-them-comparable.md) 那篇能接上:社区对数据中心的反对越来越集中在用水上,干冷这种"不耗水"的方案在许可和公众关系上本身就是一种优势。

投资角度先找瓶颈:这里的瓶颈有两个,一是散热产能(Güntner 30% 的增速说明需求不缺),二是水资源和许可。那么受益的层次是:第一层是末端排热和换热设备商,干冷器、混合冷却器厂商的资产价值被这笔交易抬高,原文未提及但 Vertiv、Johnson Controls、Carrier 这类做全套热管理的公司也在这一层,挂能源板块(散热是数据中心仅次于计算的能耗大头);第二层是风机、电机和控制系统这些部件,干冷器本质上是"大量风机加换热盘管",风机电机的需求会跟着上去,这和 Ziehl-Abegg 那笔是同一逻辑;第三层才是 AI板块,散热供给扩张降低了高密度 AI 机柜部署的节奏风险,但这一层是间接受益。需要说明的是,原文没有拆分 Güntner 收入里数据中心占多少,它的大部分业务仍是商业和工业制冷,所以不能把整笔交易都当成 AI 交易。

交易要到 2027 年上半年才完成。值得跟踪的是 Koç 完成收购后会不会披露 Güntner 数据中心业务的占比和产能扩张计划,以及散热领域会不会出现第一笔由 hyperscaler 或 GPU 厂商直接发起的并购——那会意味着散热已经被视为算力的一部分,而不只是配套。
