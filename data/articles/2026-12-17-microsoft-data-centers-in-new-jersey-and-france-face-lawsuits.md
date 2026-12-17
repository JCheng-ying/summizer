# Microsoft data centers in New Jersey and France face lawsuits
https://www.datacenterdynamics.com/en/news/microsoft-data-centers-in-new-jersey-and-france-face-lawsuits/

这篇文章表面上是两起地方诉讼,但它反映的是 AI 数据中心建设正在从"电力够不够"进一步走到"社区和环境能不能接受"的阶段。过去讨论 AI 基础设施瓶颈时,大家先想到 GPU,再想到电网接入;现在越来越多的约束来自法律和许可层面——噪声、柴油发电机、用水、用电总量、土地规划变更。这些约束不会让 AI 需求消失,但会改变项目的时间表和成本结构,也会改变哪种供电方案更容易落地。

文章指出,第一起诉讼在美国新泽西州 Vineland:三位居民于 12 月 2 日对 Nebius、Microsoft 和 DataOne 提起集体诉讼,指控为 Microsoft 服务的数据中心园区噪声扰民。原文提到,这个园区从 2025 年底开始运行燃气发电机,数量持续增加,到 2026 年 6 月有 62 台在运行,计划以后用永久燃料电池替代;居民描述的噪声包括高频尖啸、持续的引擎轰鸣、低频隆隆声,甚至能感觉到震动,被比作喷气发动机。原告要求经济赔偿和降噪整改。这个项目由 DataOne 为 Nebius 开发,而 Nebius 是在一笔价值 174 亿美元的 GPU 算力协议下为 Microsoft 提供服务,园区规划容量 300MW,首批 100MW 在 2025 年夏天交付。Microsoft 方面的回应是希望供应商和合作伙伴遵守所有适用的法律法规。

第二起在法国 Mulhouse,靠近德国边境。文章指出,环保组织 Alsace Nature 和农民工会 Confédération Paysanne 向 Nancy 的法院提起了两项法律挑战:第一项针对 Haut-Rhin 省 10 月 15 日发放的环境许可,第二项针对 Mulhouse Alsace 都市区 10 月 12 日修改地方城市规划以允许项目推进的决定,另外还计划针对建筑许可提起第三项挑战。争议核心是用水和用电,Alsace Nature 称该数据中心每年将消耗 1,533 GWh 电力,现场有 111 台柴油发电机。这个项目是 Microsoft 2024 年 5 月宣布的在法国 40 亿欧元投资的一部分,计划 2029 年才开工。

把这两件事拆开看,其实对应的是数据中心面临的两类不同风险:第一类是运营中的风险,Vineland 的问题出在"先用现场燃气发电机顶上、以后再换燃料电池"这种过渡性供电方案上,电网接入来不及,就用现场发电解决,而现场发电恰恰带来了噪声和排放;第二类是开工前的许可风险,Mulhouse 还没动工,但环境许可和规划变更本身就成了被挑战的对象。前者影响的是已经在运行的收入,后者影响的是项目能不能按期交付。

个人看法:这篇文章和最近一系列文章串起来是一条很清晰的线索——[Loudoun County 通过 12 个月数据中心暂停令](2026-11-18-virginia-s-loudoun-county-officially-adopts-12-month-moratorium-on-data-center-d.md)、[Hawley 提出联邦层面的数据中心暂停法案](2026-12-09-senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republi.md)、[米兰当地活动人士要求取消数据中心](2026-12-15-local-activists-call-for-cancellation-of-data-center-near-milan-italy.md),再到今天这两起诉讼。瓶颈正在从"有没有电"变成"以什么方式供电、社区能不能接受"。按照"先找瓶颈、再找解决瓶颈那一层"的思路,受益的层次会是:第一层是能替代现场燃气/柴油发电机、且噪声和排放更低的现场供电方案,比如 Vineland 本身计划切换的燃料电池,这和之前 [NTT Data 与 Bloom Energy 的 900MW 燃料电池协议](2026-11-08-ntt-data-signs-900mw-fuel-cell-supply-deal-with-bloom-energy.md)是同一条逻辑,Bloom Energy 这类公司是直接解决者;第二层是电网侧的加速接入和柔性接入,接电越早,越不需要用临时发电机过渡;第三层是降噪、液冷(减少冷却塔和风扇噪声)、闭环水冷等环境工程,Vertiv、Schneider 这类公司会受益于许可门槛提高。反过来,对 Nebius 这类靠快速上线容量来兑现大合同的 neocloud 来说,这是一个需要留意的风险点——和之前 [neocloud 建设越来越难](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md)那篇的判断一致。所以我会把这篇挂在能源板块(利好低噪低排放的现场供电与柔性并网方案),以及 AI 板块(对算力交付节奏是偏利空的约束信号,但不改变需求本身)。

现在单起诉讼的结果还很难判断,集体诉讼往往以和解、整改告终,不会让项目停掉。但值得关注的是 Vineland 园区从燃气发电机切换到燃料电池的实际进度,以及法国这类许可挑战是否开始在欧洲其他 Microsoft 项目上复制——如果变成常态,数据中心的选址逻辑会进一步向电网和社区阻力更小的地区倾斜。
