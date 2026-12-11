# CDC plans 480MW data center campus outside Melbourne, Australia
https://www.datacenterdynamics.com/en/news/cdc-plans-480mw-data-center-campus-outside-melbourne-australia/

这篇短新闻背后的命题是:数据中心选址的第一原则,正在从"离用户近、离光纤近"变成"离高压变电站近"。当一个园区的规模做到数百兆瓦,决定它能不能落地的已经不是土地价格,而是附近有没有现成的输电容量可以接。

文章指出,澳大利亚数据中心运营商 CDC 计划在维多利亚州 Geelong 附近的 Moorabool 建设一个 480MW 的园区,包含两栋单层建筑,在 Ballan Road 一块 40 公顷的地块上分阶段建设,采用闭环冷却以减少用水。这块地目前是农业用地,但 CDC 的选址理由写得很直白:它紧邻现有输电设施,包括 AusNet Services 的 Moorabool 变电站(Moorabool Terminal Station),公司称这对"支撑这种规模的数据中心至关重要";高压输电线本来就从地块上穿过,而且这块地"不被认为是高产农田"。文章还提到,项目最初由 HyperDC 提出并完成前期开发和规划工作,9 月由 HyperDC 向州政府递交方案,之后被 CDC 收购。附近还有 300MW 的 Victorian Big Battery,由 HMC Capital 支持的 Illuma 建设,共 210 台 Tesla Megapack。CDC 成立于 2007 年,由投资公司 Infratil 支持,目前在悉尼、堪培拉、墨尔本和新西兰奥克兰有近 20 个在运营和在建站点,在运营和开发中的容量超过 600MW(其中新西兰 70MW),到 2034 年的后续开发管线还有 1.6GW。

把这几个细节拆开看,这个选址其实同时满足了三个条件:第一是电力接入,变电站就在旁边,高压线直接过境,省掉了最慢、最不确定的那段并网排队;第二是储能邻近,Victorian Big Battery 就在附近,虽然原文没有说 CDC 和这个电池项目有任何合作,但它说明这个节点本来就是维州电网里被重点加固的位置;第三是社会许可层面的预先防御,"闭环冷却减少用水""不是高产农田"这两句话,显然是在回应社区对数据中心占地和耗水的担忧。

个人看法:这篇要和 [Three data center developments in Australia change course after community backlash](2026-11-13-three-data-center-developments-in-australia-change-course-after-community-backla.md) 连起来看。那篇里三个澳大利亚项目分别在城市扎堆、综合开发夹带、远郊能源枢纽三种模式上碰了壁,其中 Tungkillo 那个 1.2GW 的项目恰恰也是"贴着输电网选址",却在第一轮社区沟通上就暂停了。CDC 这次同样选了远郊、贴变电站的模式,区别在于它把用水和农地这两个最容易引发反对的点提前写进了说明。能不能顺利拿到审批,要看接下来维州的规划流程,目前只是"计划"阶段。它也呼应了之前墨尔本那篇(AI reshapes global energy systems)的判断——数据中心必须和电网容量同步规划,而不是建好再找电——这次是一个具体的落地案例。另外,和 [Australia's Queensland delays assessment of proposed 1.4GW Anthropic data center](2026-12-03-australia-s-queensland-delays-assessment-of-proposed-1-4gw-anthropic-data-center.md) 对比,澳大利亚吉瓦级项目的审批节奏明显在放慢,所以 1.6GW 的管线要按"计划"而不是"确定产能"来理解。

按先找瓶颈的方法看,这个项目卡住的不是资金(CDC 有 Infratil 背书,还能直接收购别人前期做好的项目),也不是 GPU,而是可用的输电接入点和社区许可。所以受益的层次会是:第一层是拥有现成变电站和输电走廊的电网公司,比如这里的 AusNet Services,稀缺的不是电,而是"已经建好、有余量的接入点",这一层挂在能源板块上;第二层是电网侧储能,像 Victorian Big Battery 这样的项目说明维州正在用大型电池来稳定电网,Tesla Megapack、Fluence 这类储能系统供应商会随数据中心负荷增加而受益,同样属于能源板块;第三层是数据中心内部的电力和散热设备,闭环冷却意味着更依赖机械制冷和液冷,Vertiv、Schneider Electric 这类厂商是确定性参与方,这是我的延展,原文没有提到供应商;第四层才是落到 AI 板块的算力本身,480MW 园区最终装的是谁的芯片、给哪家云厂商用,原文没有说,不宜过度推断。

现在还只是一个提交到规划阶段的方案,离开工和通电还早。值得跟踪的信号是维州政府对这个项目的审批时间,以及 CDC 会不会公布锚定租户——如果是某家超大规模云厂商签约,那这 480MW 才真正从"土地储备"变成 AI 算力。
