# Korea's KT looks to convert 3,500 telephone exchanges into AI Edge sites
https://www.datacenterdynamics.com/en/news/koreas-kt-looks-to-convert-3500-telephone-exchanges-into-ai-edge-sites/

这条新闻背后的命题是:AI 推理要下沉到离用户多近,取决于谁手里有"已经通了电和光纤"的物理站点。电信运营商因为铜缆退网而空出来的局端机房,正在从一笔待处置的不动产,变成 edge AI 时代最现成的一张节点网。

文章指出,韩国电信运营商 KT 计划把全国约 3,500 个电话交换局(也就是 central offices)改造成 AI Edge 节点。KT 网络基础设施研究高级副总裁 Lee Won-yeol 在仁川的 6G Vision Fest 2026 上说,这些交换局已经具备供电和光纤网络,可以把 AI 计算放到离客户很近的地方。他的理由是:AI 和 6G 应用需要低延迟响应,如果所有数据都回传到中心数据中心,会给网络造成压力;6G 网络的角色是让机器人、自动驾驶汽车、AI 眼镜等设备无缝获得 AI 服务,同时也要用 AI 提升网络本身的性能和运营效率。完整的改造方案还没公布,据报道 KT 会在具备电力和光网络的交换局里以模块化单元安装电源、冷却系统和设备,明年开始试点验证。6G 预计 2030 年商用,KT 计划 2027 年开始 6G 网络演示,并且已经在做机器人和空中出租车相关的用例。

文章也交代了背景:和全球许多老牌运营商一样,KT 正在随光纤替代而退役大量铜缆网络,交换局越来越闲置,运营商可以选择再利用或者出售这批不动产。有的运营商直接退出,把市中心站点拿去改建住宅;Telefónica、Ziply 等则在升级改造为边缘托管设施。KT 的数据中心子公司在江南、石村、南九老、松亭、大田、天安、庆北、加山、龙山、木洞(两处)和盆唐运营设施,清罗还有一个在建;KT Cloud 还将从 Keppel 租用安山的一座 60MW 数据中心。

这和之前写过的 [Nvidia looks to tap Brightspeed central offices for inference network](2026-11-09-nvidia-looks-to-tap-brightspeed-central-offices-for-inference-network-report.md) 几乎是同一个故事的两个版本:在美国,是 Nvidia 主动找上 Brightspeed 的母公司,想把约 130 栋老机房改成推理节点;在韩国,则是运营商 KT 自己牵头,规模是 3,500 个站点。区别在于,Brightspeed 那篇里提到老机房功率密度低、原本不按交流电设计、改造工作量大,而 KT 这次的说法是"模块化单元"加装电源和冷却,本质上是用预制化方式绕开老建筑本身的限制。

个人看法:先找瓶颈。edge AI 的瓶颈从来不是"有没有推理芯片",而是第一,站点——离用户几公里以内、有电有光纤、能合法放设备的物理空间;第二,电力和冷却——老机房原本是给低功耗交换设备设计的,哪怕放风冷推理机柜也要扩容;第三,需求——机器人、自动驾驶和 AI 眼镜这些真正需要毫秒级响应的终端,今天的规模还远不足以填满 3,500 个节点。KT 解决的是第一个瓶颈,而且是以存量资产的方式解决,这对 edge AI 板块是直接利好,因为它证明了运营商愿意把边缘节点当成一门 AI 生意而不是单纯的网络成本。受益的层次会是:第一层是模块化电源和冷却设备,包括 Vertiv、Schneider Electric、Eaton 这类做预制化电力和热管理单元的公司,因为"把模块塞进老机房"正是它们的产品形态;第二层是适合低功率密度站点的推理硬件,风冷、低功耗的推理加速卡和边缘服务器比高密度液冷 GPU 机柜更适合这种场景,和之前 [Stalled data center buildouts send inference chips hunting for space in telco and colo sites](2026-11-18-stalled-data-center-buildouts-send-inference-chips-hunting-for-space-in-telco-an.md) 里 SambaNova 讲的"风冷推理塞进老机房"逻辑一致;第三层是 6G 和无线接入设备,Samsung、Ericsson、Nokia 这些做 AI-RAN 的厂商会因为"网络本身也要用 AI"而受益;第四层才是机器人板块,KT 点名了机器人和自动驾驶作为 6G 边缘 AI 的目标终端,但这是远期需求,低延迟边缘算力是机器人大规模联网部署的必要条件之一,而不是今天的订单。

现在还早,KT 连完整方案都还没公布,试点要明年才开始,6G 商用更是 2030 年的事。值得跟踪的是明年试点阶段 KT 选择了哪家的推理硬件和模块化设备,以及首批改造站点的功率规模——如果单站只有几十千瓦,它更像 CDN 式的轻量推理缓存;如果能做到数百千瓦,才说明运营商真正把边缘节点当成算力资产在投。
