# Power requirements for AI data center in Maritsa, Bulgaria, rise to 1.05GW
https://www.datacenterdynamics.com/en/news/power-requirements-for-ai-data-center-in-maritsa-bulgaria-rise-to-105gw/

这条新闻的意义不在保加利亚本身，而在于它说明吉瓦级 AI 园区正在从美国、北欧这些传统热点向电力和审批更宽松的欧洲边缘市场外溢。一个全国只有 31 座数据中心的国家，突然出现一个规划 1.05GW 的单一园区，这种体量对当地电网来说几乎是结构性冲击。

文章指出，位于保加利亚南部普罗夫迪夫附近、Maritsa 和 Rakovski 两个市镇交界的 Stryama 工业园区，将建设一个名为"Titan"的数据中心园区，总电力容量 1.05GW。建设分两期：第一期是一座 120MW 接入负荷的设施，投资 30 亿欧元（约 32.6 亿美元）；第二期再建三栋楼，需要额外 930MW，成本未定，由一座新建的 400kV 变电站支撑。园区占地约 124 英亩，开发方是保加利亚公司 Industrial Zone Stryama，项目预计在未来几周内由德国数字基础设施开发商 Brinell Compute 正式收购，最终运营方尚未公布。备用电源方面，园区计划配备 196 台柴油发电机和数量未知的锂电池；冷却采用闭式混合系统，每年需水 88,600 立方米，取自井水；园区旁还规划了一个包含太阳能板、电池储能和热泵的可再生能源中心。值得注意的是，保加利亚环境和水利部的地方执法机构已经裁定，两期工程都不需要做环境影响评估。文章还交代了时间线：2026 年 1 月 Brinell Compute 与保加利亚政府签署了谅解备忘录，7 月公司确认了建设计划。需要说明的是，这些细节来自当地媒体 Capital 的报道，DCD 向 Brinell Compute 求证时尚未得到回复。

个人看法：这篇正好可以和今天另一篇 [ERCOT 推迟德州并网研究结果](2026-12-18-ercot-pushes-texas-data-center-grid-connection-study-results-back-to-october-202.md) 对照着看。德州的问题是需求太多，电网要花两年做研究和规划；保加利亚这边则是政府主动招商，连环评都免了。这和 [挪威](2026-11-09-norway-halts-grid-connection-applications-for-new-data-centers.md)、[瑞典](2026-12-04-sweden-s-grid-operator-pauses-large-load-connection-decisions-as-data-center-dem.md) 收紧并网形成反差，说明在北欧和西欧并网越来越难的情况下，资本会向东南欧这类"电网还有空余、政府愿意配合"的市场迁移。之前写过的 [SpaceX 有意在保加利亚建数据中心](2026-11-20-spacex-expresses-interest-in-building-data-centers-in-bulgaria.md) 也是同一个大背景下的信号，保加利亚政府显然在把数据中心作为产业政策来推。

但从"先找瓶颈"的角度看，这个项目真正的瓶颈很清楚：第一期 120MW 大概率可以靠现有电网解决，但第二期 930MW 完全取决于那座新的 400kV 变电站和背后的输电能力，以及这么大的负荷能否被一个小国电网消化；其次是运营方和客户都没公布，30 亿欧元只对应第一期，第二期成本"未定"，说明这更像是一个先拿土地和电力指标、再找租户的"powered land"开发项目，和之前写过的 [PowerBridge 在德州的吉瓦级 powered land 园区](2026-11-13-powerbridge-breaks-ground-on-gigawatt-scale-powered-land-campus-in-texas.md) 是类似的商业模式。所以受益的层次会是：第一层是能源板块里的输变电设备，400kV 变电站、高压变压器和开关设备（Siemens Energy、Hitachi Energy、ABB 这类欧洲电网设备商）是任何一期落地都绕不开的；第二层是备用电源和储能，196 台柴油发电机本身就是一笔可观的订单（Caterpillar、Cummins、Rolls-Royce 旗下 mtu 都是这个市场的主要供应商），加上配套的锂电池和园区旁的可再生能源中心；第三层才是 AI 板块，只有当运营方和租户确定、GPU 真正装进去，AI 算力这一层才会兑现。因此这篇主要挂能源板块，对 AI 板块是一个偏弱但方向明确的利好信号，说明欧洲 AI 算力的供给正在寻找新的落脚点。

现在信息还停留在地方媒体的规划文件层面，开发商未回应，运营方未公开，柴油发电机的环保问题在免环评的情况下也可能在后续引发争议。值得关注的是 Brinell Compute 收购完成后是否宣布锚定租户，以及保加利亚输电运营商对 400kV 变电站的建设时间表，这两个信号出来之前只能当作规划看待。
