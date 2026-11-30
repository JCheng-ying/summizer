# SK ecoplant and Hyosung Heavy Industries sign MoU to develop power systems for AI data centers
https://www.datacenterdynamics.com/en/news/south-koreas/

这条新闻背后的命题是:AI 数据中心的供电架构正在从交流配电向 800V 直流(800VDC)切换,而这次切换不是一家公司能完成的——它要求电力设备制造商和数据中心设计方从一开始就一起做方案。韩国两家能源基础设施公司的这份合作备忘录,是这个趋势在亚洲供应链上的又一个落点。

文章指出,SK 集团旗下的工程总包(EPC)公司 SK ecoplant 与晓星集团子公司 Hyosung Heavy Industries(HHI)签署了不具约束力的谅解备忘录,把 SK 在数据中心电力设计上的经验和 HHI 的电力设备研发与制造能力结合起来。合作覆盖 800VDC 配电技术,双方会评估不同的电力系统配置和设备集成方案,做技术评估和示范项目,然后推向商用。SK ecoplant 的发言人说,电力技术和数据中心设计的紧密结合,是实现为 AI 数据中心优化的下一代电力系统的关键。文章还补充:HHI 1962 年成立,做输配电、变压器、建筑和可再生能源;本月早些时候它刚和 SK Telecom 签了另一份 MoU,合作吉瓦级 AI 数据中心,包括供应 345kV 变电站核心设备、测试 800VDC 配电以及共同推进新项目。SK ecoplant 1977 年成立,最知名的项目是和 Amazon 在蔚山合作的 103MW 数据中心,一期预计明年底通电。

这里需要解释一下为什么是 800VDC。传统数据中心从电网接入中高压交流电,经过变压器降压、UPS、再在机柜里的电源模块转成服务器用的低压直流,每一级转换都有损耗,而且低电压意味着大电流、粗铜排。AI 机柜的功率密度已经从十几千瓦走向几百千瓦甚至兆瓦级,如果还用 54V 之类的低压直流配电,铜排的重量和损耗都会变得不可接受;把配电电压提高到 800V 直流,同样功率下电流大幅下降,减少铜用量和转换级数。所以 800VDC 不只是换一种电源,而是要重新设计从变电站到机柜的整条电力链路。

个人看法:这和之前读到的几篇是一条线:[Tesla 推出面向数据中心的 PowerCore 固态变压器平台](2026-11-19-tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers.md)、[Intersect 和 Heron Power 签 1.5GW 变压器供应协议](2026-11-17-intersect-signs-1-5gw-transformer-supply-deal-with-heron-power.md),还有那篇[从机柜到数据大厅走向 800VDC 的赞助文章](2026-11-24-sponsored-from-rack-to-data-hall-the-practical-path-to-800vdc.md)。目前来看 800VDC 的推进有三种组织方式:1. 芯片和系统厂商定标准(Nvidia 主导的 800VDC 机柜架构),设备商跟进;2. 电力设备商自己做整套方案,比如 Tesla、Vertiv、施耐德;3. 像 SK ecoplant + HHI 这样,EPC 总包和设备制造商结成联盟,用"设计 + 制造"一体化去拿整个园区的项目。第三种在韩国特别自然,因为 SK 集团本身既有数据中心需求(SK Telecom、SK Hynix 的客户关系),又有工程能力。需要注意的是,这只是一份不具约束力的 MoU,没有金额、没有项目、没有时间表。

投资角度,先找瓶颈:AI 数据中心当下的电力瓶颈有两层,一是电网接入,二是园区内部配电效率;800VDC 解决的是第二层。受益的层次第一层是高压直流配电设备和电力电子,包括固态变压器、直流断路器、SiC/GaN 功率器件,对应 Infineon、Wolfspeed 这类功率半导体以及 HHI、Vertiv、伊顿、施耐德这类设备商,这是能源板块里最直接的一层;第二层是变压器和变电站设备,HHI 的 345kV 变电站设备、LS Electric、HD Hyundai Electric 这类韩国电力设备厂在全球变压器短缺中已经是受益方;第三层是把这些集成起来的 EPC,也就是 SK ecoplant 这样的角色。对能源板块是偏利好的信号,同时间接利好 AI板块的基础设施交付能力。但 MoU 阶段的东西变数很大,值得跟踪的是双方的示范项目在哪个园区落地、规模多大,以及 SK Telecom 的吉瓦级项目是否真的选用了 800VDC 架构。
