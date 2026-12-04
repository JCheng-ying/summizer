# Panthalassa raises $250m to fund wave-powered floating data centers
https://www.datacenterdynamics.com/en/news/panthalassa-raises-250m-to-fund-wave-powered-floating-data-centers/

这轮融资说明的是,资本市场开始愿意为"完全脱离电网的算力"支付接近 20 亿美元的估值,即便这家公司还没有公布商业模式。它背后的命题和之前几篇海上算力文章一致:如果电网接入成为数据中心最慢的环节,那么把发电、散热和计算打包成一个独立单元,就是绕过这个瓶颈最激进的方式。

文章指出,总部位于俄勒冈州的浮动数据中心初创公司 Panthalassa 新融资 2.5 亿美元,据《华尔街日报》报道,本轮由新老投资人参与,包括 Gigascale Capital 和 Lowercarbon Capital,公司估值 19.5 亿美元。公司已下水最新的测试船 Ocean 3,可产生 30kW 的水力发电,并搭载用于 AI 推理负载的 GPU;计划明年推出首个商用产品 Ocean 4,发电能力 200kW。文章复述了它的工作方式:节点被拖到海上,原理类似水电站,波浪把海水推进加压储水舱,再驱动涡轮发电;节点不系泊在海床上,有自主避碰系统,必要时也可远程控制;利用冷海水散热,通过卫星联网。Panthalassa 尚未公布商业模式,也没有说明是自己运营还是和现有运营商或 neocloud 合作,但目标用户明确是推理负载。CEO Garth Sheldon-Coulson 此前对 DCD 表示,公司提供的是针对推理和强化学习优化的设备,不是通用平台。文章还提到,公司今年早些时候走出隐身模式以来,已从 Peter Thiel 和韩国云平台 Naver 等投资人处融资 1.4 亿美元;Keppel、三星重工、Aikido、Mocean 等也在推进各自的浮动数据中心方案。

把数字拆开看,差距仍然很大。第一,Ocean 3 只有 30kW,Ocean 4 是 200kW,而之前 [Panthalassa 专访](2026-11-25-panthalassa-floating-data-centers-and-the-power-of-the-ocean.md) 里公司自己估算的经济最优点约为 400kW,所以商用版本还没有达到公司自己设定的最优规模;第二,200kW 大约只能支撑几个机柜的高密度 GPU,一个 100MW 的陆上 AI 数据中心相当于五百个这样的节点,规模化依赖的是造船级别的批量制造,而不是单体性能;第三,卫星联网的带宽和延迟决定了它只适合对延迟不敏感、输入输出数据量小的推理或强化学习任务,这和 CEO 自己"不是通用平台"的定位一致。

这条新闻可以和 [海上算力那篇长文](2026-11-23-the-coming-wave-is-compute-at-sea-ready-to-sink-or-swim.md)、[三星重工建造的浮动数据中心或由 hyperscaler 租用](2026-12-02-hyperscaler-could-lease-floating-data-center-being-built-by-samsung-heavy-indust.md) 以及 [Stratum 与 Ocean Power Technologies 合作海上数据中心](2026-11-25-stratum-holdings-and-ocean-power-technologies-partner-on-offshore-data-centers.md) 放在一起读:三星重工走的是大型驳船、靠岸供电的路线,Panthalassa 走的是小型、自发电、完全离网的路线,两者赌的是同一个瓶颈的两种解法。

个人看法:先找瓶颈,这里的瓶颈是陆上数据中心的电网接入和散热。Panthalassa 用波浪能解决电,用海水解决散热,用卫星解决联网,把三个约束一次性绕开,代价是单节点规模很小。因此受益的层次会是:第一层是能源板块里的波浪能/海洋能技术,这个赛道长期缺乏需求方,如果算力成为海洋能的第一个规模化客户,意义会比这家公司本身更大;第二层是 edge AI 板块,因为一个几百 kW、通过卫星联网、专跑推理的节点,本质上就是一种分布在海上的边缘推理单元,低功耗、高能效的推理芯片在这种形态里比训练级 GPU 更合适;第三层是太空经济板块里的低轨卫星通信,Starlink 这类网络是这些节点唯一的联网方式,海上算力多一个节点,就多一个稳定的卫星带宽客户;第四层才是 AI 板块的整体算力。需要说明的是,目前 Ocean 3 只有 30kW,商业化要等明年的 Ocean 4,估值主要建立在愿景上,现在还早,只能观望。值得跟踪的是 Ocean 4 下水后公布的实际连续发电功率和在线时间,以及公司最终选择自营还是和 neocloud 合作——后者会决定它能不能拿到真实的推理订单。
