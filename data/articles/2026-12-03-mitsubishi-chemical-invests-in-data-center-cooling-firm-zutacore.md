# Mitsubishi Chemical invests in data center cooling firm ZutaCore
https://www.datacenterdynamics.com/en/news/mitsubishi-chemical-invests-in-data-center-cooling-firm-zutacore/

这则融资新闻本身金额未披露,但它背后的命题值得单独写一下:数据中心散热正在从"设备问题"变成"材料问题"。当一家化工材料公司开始投资两相液冷企业,说明散热这条链上的竞争已经往上游延伸到了冷却液、导热材料、密封材料这一层。

文章指出,三菱化学通过旗下企业风投 Diamond Edge Ventures 投资了 ZutaCore,这笔投资属于 ZutaCore C 轮融资的第二次交割。ZutaCore 做的是无水、直接到芯片(direct-to-chip)的两相液冷:冷却液在冷板上吸热沸腾,变成气相后再冷凝回液相,利用相变潜热带走热量,比单纯依靠热传导的单相液冷效率更高。文章提到,双方希望把三菱化学的材料技术和 ZutaCore 的冷却技术结合,开发新的热管理方案。Diamond Edge Ventures 的 CEO 表示,热管理正在成为 AI 基础设施的关键瓶颈之一,处理器功耗越高,对两相冷却的需求就越大。ZutaCore 的既有投资方包括台湾的 Wiwynn 和暖通企业 Carrier,今年早些时候三菱电机、Carrier Ventures 和三星电子也参与了 1 亿美元的 C 轮。

需要说明的是,文中"两相冷却需求正在增加"这类判断来自投资方和被投公司自身的表态,属于利益相关方说法,本身未经独立验证。

把两相液冷这条链拆开看,大致有四层:第一是冷板和机柜级硬件,也就是 ZutaCore 本身所在的位置;第二是冷却介质,两相系统依赖低沸点的介电冷却液,这一层恰恰是化工公司的主场;第三是热界面和结构材料,芯片和冷板之间的导热材料、管路的密封和耐腐蚀材料;第四是整机和数据中心集成,也就是 Wiwynn 这类服务器 ODM 和 Carrier 这类暖通厂商。三菱化学的入局,对应的是第二和第三层。

个人看法:这条线和之前几篇放在一起看会比较清晰。[Chemours 发布两款两相液冷冷却液](2026-11-05-chemours-releases-two-fluids-for-two-phase-liquid-cooling.md)是化工公司直接下场做冷却介质;[ZutaCore 在 SC26 发布 Z-O](2026-11-16-sponsored-zutacore-unveils-z-o-at-sc26-zero-h-o-near-zero-cooling-energy.md)是同一家公司在推自己的产品(那篇是赞助内容);[三星洽购 Modine](2026-11-13-samsung-in-talks-to-acquire-data-center-cooling-company-modine-manufacturing-rep.md)和 [ABB 收购风扇公司 Ziehl-Abegg](2026-11-24-abb-to-acquire-cooling-fan-company-ziehl-abegg-for-2-65bn.md)则是工业巨头用并购补全散热能力。几件事合起来说明,散热的瓶颈已经被产业界普遍认可,资本在从不同方向往里挤。按照"先找瓶颈,再找解决瓶颈的那一层"的思路,当 GPU 功耗继续上升、单相液冷逼近极限时,真正受益的是能提供相变介质和配套材料的那一层,比如 Chemours、3M 退出后留下空间的氟化液供应商、Honeywell 这类制冷剂厂商,以及三菱化学这样的材料公司;而整机层面 Vertiv、Schneider 依然是确定性的集成方。但两相冷却也有自己的约束,氟化冷却液面临 PFAS 监管压力,这正是材料公司能否给出替代配方的关键。

板块上主要挂在 AI 板块和能源板块:AI 板块是因为散热直接决定了高功耗 GPU 能否满载运行;能源板块是因为两相冷却的核心卖点之一是降低冷却能耗,在电力成为数据中心头号约束的背景下,省下来的冷却功耗等于多出来的算力功耗。现在还早,ZutaCore 仍是一家未上市的创业公司,值得跟踪的信号是三菱化学是否在之后推出专门面向两相冷却的介质或材料产品,以及 ZutaCore 是否拿到超大规模云厂商的量产订单。
