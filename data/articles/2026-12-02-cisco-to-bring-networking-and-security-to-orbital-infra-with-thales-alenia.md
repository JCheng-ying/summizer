# Cisco to bring networking and security to orbital infra with Thales Alenia
https://www.datacenterdynamics.com/en/news/cisco-to-bring-networking-and-security-to-orbital-infra-with-thales-alenia/

这篇新闻篇幅不长,但它补上了轨道数据中心这条产业链里一直被忽略的一层:网络和安全。过去几周读到的轨道算力新闻大多在讲"芯片怎么上天、电怎么供、热怎么散",而 Cisco 加入进来,意味着有人开始认真考虑另一个问题——太空里的算力怎么接进企业现有的网络、怎么被同一套安全策略管起来。如果轨道算力只是一个孤岛,它的价值会很有限;能不能和地面网络无缝融合,才决定它能不能变成真正的基础设施。

文章指出,Cisco 和 Thales Alenia Space 本周签署了一份谅解备忘录(MoU),共同开发能够与"组织今天所依赖的网络"相连接的实用型在轨计算基础设施,目标是在 2030 年代初实现完整运行能力。除了网络能力,Cisco 还希望把它的安全和遥测(telemetry)能力延伸到这个项目里。Cisco 的 Guru Shenoy 的说法是"AI 的能力取决于连接它的网络",要把"安全的 AI fabric 延伸到地球之外";Thales Alenia Space 则强调这是一项以欧洲为中心的计划,要为欧洲提供一个"安全的数字平台",朝"有韧性的欧洲太空计算生态"迈出一步。文章还把这件事放在更大的背景里:SpaceX 希望部署多达一百万颗用于数据中心的卫星,本周 [NVIDIA 与 SpaceX 发布了面向轨道数据中心的全栈平台 Space Computing](2026-12-01-nvidia-and-spacex-collaborate-on-orbital-data-center-compute-platform-dubbed-spa.md),而 Cisco 的投资部门本身也是轨道数据中心公司 Starcloud 的投资方之一,Starcloud 计划建设一个 88,000 颗卫星的轨道计算星座。

需要说明的是,这只是一份 MoU,原文没有披露任何金额、技术规格或具体的卫星部署计划,"2030 年代初完整运行"也只是一个目标,所以这篇的信息量主要在于"谁在站队",而不是"做成了什么"。

个人看法:回到 [style_reference 第一篇](../../style_reference.md) 的拆法,地球上的数据中心有四大系统——计算、电力、散热、基础设施(含通信光纤)。轨道数据中心同样要补齐这四块,而通信这一块在太空里会拆成两层:一层是星间和星地的物理传输,比如 [Kepler 的光学中继网络](2026-11-30-satellite-developer-kepler-raises-430m-in-funding.md) 用激光链路做"太空里的互联网";另一层是 Cisco 想做的,也就是路由、安全策略、身份和遥测这些"网络操作系统"层面的东西,让太空里的算力节点在企业 IT 眼里看起来和地面机房一样可管理。目前来看欧洲的轨道算力有三类玩家在形成分工:1. 卫星平台和系统集成方,比如 Thales Alenia Space、Airbus;2. 新创的轨道云服务商,比如 [OwlO Cloud](2026-11-13-owlo-cloud-emerges-from-stealth-promising-european-scalable-orbital-compute-ai.md);3. 从地面延伸过来的 IT 巨头,Cisco 是第一个公开下场的网络厂商。这和 [Thales Alenia Space 推进欧洲量子卫星通信项目](2026-11-30-thales-alenia-space-advances-europe-s-quantum-satellite-communications-project.md) 也是一条线:欧洲在太空基础设施上反复强调"主权"和"安全",这背后的驱动力更多是政策和防务需求,而不是纯商业回报。

投资角度先找瓶颈:轨道算力当下卡住的瓶颈依次是发射成本、散热和供电、在轨维护,网络和安全并不是最紧的那个约束——所以 Cisco 这步更像是提前卡位,而不是在解决眼下最卡的那一环。受益的层次会是:第一层仍然是发射和卫星平台,SpaceX、Rocket Lab 以及 Thales Alenia Space 的母公司 Thales 和 Leonardo,没有它们其他都无从谈起;第二层是星间光通信和光学终端,这是数据能否实时回传的物理基础;第三层才是 Cisco 这样的网络和安全软件层,它的价值要等到轨道节点数量真正起来、需要统一管理的时候才会兑现。所以这篇利好太空经济板块,机制是"地面 IT 巨头把轨道算力纳入路线图,说明产业链在从硬件向服务层延伸";对 AI板块也有一点间接关系,因为 Cisco 讲的是"AI fabric"的延伸,但目前分量很小。从 edge AI 的角度看,Thales Alenia Space 提到的"space-based edge computing"其实就是在轨边缘计算,和 Kepler 给中继卫星装 Jetson Orin 是同一个方向,可以算一个 edge AI板块的弱信号。

现在还早,MoU 到真正部署中间隔着好几年,而且太空板块的估值最近波动很大,只能观望。值得关注的是这份 MoU 会不会在一两年内变成具体的在轨演示任务,以及 Cisco 会不会把 Starcloud 这类被投公司也拉进同一个架构里——如果网络厂商开始在不同的轨道算力平台之间充当"标准层",那才说明这一层真的有独立价值。
