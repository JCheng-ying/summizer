# Elon Musk denies claims that SpaceX is co-designing in-house AI chip with Broadcom
https://www.datacenterdynamics.com/en/news/elon-musk-denies-claims-that-spacex-is-co-designing-in-house-ai-chip-with-broadcom/

这条新闻本身是一则"否认",但它背后的命题值得认真对待:当一家公司的算力需求大到一定程度,它迟早要面对"继续买 NVIDIA GPU,还是自己定制 ASIC"的选择。Google、Meta、OpenAI 都已经走上了定制芯片的路,而 SpaceX 如果也跟进,意味着定制加速器会从"几家超大规模云厂商的专属玩法"变成"所有千亿级算力买家的标配"。

文章指出,Reuters 援引两位知情人士报道称,SpaceX 正与 Broadcom 合作设计一款自研 AI 芯片,计划在 2028 年年中投产,部署在 SpaceX 的地面设施,而不是它一直在宣传的轨道数据中心;芯片由 TSMC 代工,不在 SpaceX 规划中的 TeraFab 生产。对此 Musk 的回应只有一句"不是真的"。SpaceX 和 Broadcom 没有回应 Reuters,TSMC 拒绝评论。所以就目前能确认的事实而言,这是一条被当事人否认、但另两方都没有表态的传闻,不能当成已经发生的合作来看。

文章同时给出了两个背景。第一是 SpaceX 自己的制造野心:它计划投资 168 亿美元在德州 Grimes County 建 TeraFab,Musk 在 2026 年 8 月声称完全建成后制造空间超过 1 亿平方英尺。第二是 Broadcom 定制 XPU 业务的体量:它从 2014 年起就和超大规模云厂商合作做定制 ASIC,去年披露 AI 相关订单积压约 730 亿美元、签下了五个 XPU 客户;它为 Google 制造 TPU 已超过十年并锁定了后续几代,和 OpenAI 签了联合开发定制 AI 硬件的协议,也在参与 Meta 的 MTIA,ByteDance 据报道也在和它合作。

把这两个背景放在一起,就能理解为什么这条传闻有可信的土壤。一颗定制 AI 芯片真正需要的不是"设计能力"这一个东西,而是四个环节:第一是架构定义,知道自己的模型和负载长什么样,这一点 SpaceX 有 Grok 和 Colossus 集群的经验;第二是物理设计与 IP,包括 SerDes、HBM 接口、封装方案,这恰恰是 Broadcom 卖给 Google 和 Meta 的核心价值;第三是先进制程代工,今天只有 TSMC 能稳定量产;第四是先进封装和 HBM 供应。TeraFab 即使建成,短期内也解决不了第三和第四个环节,所以"Broadcom 设计 + TSMC 代工"在逻辑上反而比"全部自产"更现实。

个人看法:Musk 否认的到底是"没有在和 Broadcom 合作",还是"没有在做自研芯片",还是"时间表不对",一句话里看不出来,所以我不会把这条当作 Broadcom 新增了第六个客户。但这件事和之前几篇可以串成一条线:[Musk 希望年底前在 TeraFab 装 100 台 ASML EUV 光刻机](2026-12-03-elon-musk-wants-100-asml-euv-lithography-machines-at-texas-terafab-by-end-of-dec.md)、[SpaceX 为轨道数据中心定制 NVIDIA Vera Rubin 机柜 Kessel](2026-11-12-spacex-developing-custom-nvidia-vera-rubin-rack-dubbed-kessel-for-its-orbital-da.md)、[Apollo 和高盛牵头 440 亿美元 SpaceX GPU 融资](2026-11-23-apollo-and-goldman-sachs-lead-44bn-spacex-gpu-financing-deal.md)——SpaceX 现在同时押注"买 NVIDIA"和"自己造晶圆厂",中间缺的恰好就是"定制 ASIC"这一层,所以传闻不管真假,方向上是合理的。

先找瓶颈:对千亿级算力买家来说,今天卡住的是 GPU 的单位推理成本和供给议价权,而不是有没有芯片可买。解决这个瓶颈的那一层是定制加速器设计服务商和先进制程代工,所以受益的层次会是:第一层是 Broadcom 和 Marvell 这类定制 ASIC 设计伙伴,[Broadcom 上一季 AI 芯片销售大增](2026-12-09-it-s-business-as-usual-for-broadcom-as-ai-chip-sales-surge-245-driving-another-e.md)已经说明这条线的需求在兑现;第二层是 TSMC 以及 CoWoS 先进封装、HBM 供应商(SK hynix、Micron);第三层才是 SpaceX 自己——自研芯片 2028 年才投产,即使成真,对它的估值逻辑也是远期期权。对 AI 板块整体是中性偏利好:不管 SpaceX 最终买 NVIDIA 还是自研,算力基础设施的总投入都在增加;对太空经济板块影响很小,因为传闻里的芯片明确是给地面设施用的,不是轨道数据中心。

现在还只是一条被否认的报道,只能观望。值得关注的信号是:Broadcom 下一次财报会不会披露新增 XPU 客户,以及 TeraFab 的设备采购是否出现针对 AI 逻辑芯片的先进制程规划。
