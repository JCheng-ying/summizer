# Eaton launches NeoCore medium-voltage solid state transformer system
https://www.datacenterdynamics.com/en/news/eaton-launches-neocore-medium-voltage-solid-state-transformer-system/

(说明:本文主要依据 Eaton 的产品发布信息,产品指标属于厂商披露,未经独立验证。)

这条新闻讨论的是 AI 数据中心供电架构正在发生的一次底层替换:从"电网 → 工频变压器 → 低压交流 → 机柜里多次整流"的传统链路,转向"中压交流直接经电力电子转换成低压直流"的新链路。如果固态变压器(SST)能大规模落地,数据中心配电这一层就会从铜和硅钢片主导的重型设备,变成由功率半导体主导的电子设备,价值链会跟着重新分配。

文章指出,Eaton 正式商业化发布了 NeoCore 中压固态变压器系统,这是它在 2025 年 7 月首次披露在研的产品。NeoCore 额定功率 2MW,属于 15kV 电压等级,可以把中压交流电直接转换成低压交流或直流,支持最高 1500VDC 的负载,包括 800VDC,因此适配 800VDC 数据中心机柜;Eaton 称它是第一款通过 UL Solutions 依据 UL 2877 第六版认证的产品,可室内或室外安装,在北卡罗来纳州 Youngsville 扩建后的工厂生产,同时还在开发 35kV 等级的平台。文章还提到,Eaton 已经和 Infineon 合作,由 Infineon 为其面向亚太的 SST 2.0 平台供应碳化硅(SiC)功率器件;同赛道的还有 ABB、Vertiv 这类老牌电力设备商,以及 DG Matrix、Heron Power 这样的新玩家。

为什么要换掉传统变压器,可以拆成三个层面来看。第一是转换级数,传统链路里交流电要经过工频变压器降压、UPS 的交直交、机柜电源的整流再降压,每一级都有损耗和发热,而 SST 加 800VDC 母线可以省掉其中几级,Eaton 高管的原话就是"减少转换步骤、提高效率"。第二是电流和铜材,同样功率下电压越高电流越小,800VDC 能大幅减少机柜内母排和线缆的铜用量,这对单柜功率走向几百千瓦的 GPU 机柜是硬约束。第三是电网交互,SST 本质上是可编程的电力电子设备,Eaton 宣称它具备故障穿越、AI 负载平滑和协调故障响应的能力——AI 训练负载在同步通信时会出现剧烈的功率尖峰,能在配电侧把它削平,对电网和数据中心都有价值。

个人看法:这一篇和最近几篇可以放在一起看。[Tesla 发布 PowerCore 固态变压器平台](2026-11-19-tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers.md)、[Intersect 和 Heron Power 签下 1.5GW 变压器供应协议](2026-11-17-intersect-signs-1-5gw-transformer-supply-deal-with-heron-power.md)、[上海电气开发面向 AI 数据中心的固态变压器方案](2026-12-14-shanghai-electric-to-develop-solid-state-transformer-solution-for-ai-data-center.md),再加上今天的 [ABB 投资 2 亿美元扩充欧洲配电产能](2026-12-17-abb-to-invest-200m-to-bolster-european-production-capacity-of-critical-power-inf.md),说明 SST 已经从概念进入"老牌巨头+新创公司同时出货"的阶段。[800VDC 入门介绍](2026-12-07-an-introduction-to-800vdc-in-the-data-center.md)里讲的架构,终于有了拿到 UL 认证的商用设备。

先找瓶颈:今天 AI 数据中心卡住的不只是"电从哪来",还有"电怎么进到机柜"——传统变压器交付周期长、机柜功率密度上升导致铜材和转换损耗失控。解决这个瓶颈的层次会是:第一层是 SST 整机厂商,Eaton、ABB、Vertiv、Schneider 以及 Heron Power、DG Matrix 等新玩家,目前看老牌厂商的优势在于认证、产能和客户关系,Eaton 这次的 UL 认证就是一个门槛;第二层是功率半导体,SST 的核心是高压 SiC 器件,Infineon、Wolfspeed、onsemi、STMicro 是确定性更高的受益方,因为不管哪家整机胜出都要用 SiC;第三层是 800VDC 机柜生态,包括机柜电源、直流断路器和母排供应商。这直接利好能源板块里的电力电子环节;AI 板块则是间接受益,因为更高效的配电意味着同样的电网接入能多放 GPU。

不过 SST 仍然是新设备,长期可靠性、成本相比传统变压器的溢价、以及电网公司是否接受它直接接入中压网络,都还没有经过大规模验证,现在下结论为时尚早。值得关注的信号是:Eaton 是否披露首批客户和出货规模,以及 35kV 平台什么时候推出——那决定了 SST 能不能从园区内部走向直接接入输电网。
