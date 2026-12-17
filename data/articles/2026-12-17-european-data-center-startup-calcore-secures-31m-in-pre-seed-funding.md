# European data center startup Calcore secures €31m in pre-seed funding
https://www.datacenterdynamics.com/en/news/european-data-center-startup-calcore-secures-31m-in-pre-seed-funding/

这篇文章讲的是一家刚成立的欧洲数据中心创业公司拿到 3100 万欧元早期融资,但它的商业模式本身就是对一个问题的回答:如果欧洲 AI 算力最大的瓶颈是电网接入,那么最快的办法可能不是排队等电网,而是直接去电已经存在的地方建算力。也就是把"先建数据中心再找电"倒过来,变成"先找电再建数据中心"。

文章指出,Calcore 自称"能源优先"(energy-first)的 AI 数据中心平台,在欧洲建设和运营"AI 工厂"。这轮 3100 万欧元(标题写 pre-seed,正文写 seed round)由风投 Serena 和投资公司 Impala 领投,Cleo Ventures、Crucible Capital、OVNI Capital、P3A、Climate Club 和天使投资人跟投。它的做法是把预制模块化数据中心和现有电力接口结合,或者在现场自建电厂。选址目标有几类:第一是和正在开发新能源枢纽的发电商合作;第二是改造已退役或在运电厂旁边的棕地;第三是利用率不足的电网接入点、闲置工业用地;第四是目前被弃电(curtailed)的可再生能源出力。文章称这种做法最快 18 个月就能上线容量,参考设计支持 150kW 机柜密度,采用闭环的直接芯片液冷。目前官网列出两个法国项目:诺曼底 NRD#1,2027 年四季度提供 22MW;吉伦特 GRD#1,2028 年一季度提供 15MW。长期目标是欧洲 800MW,包括法国四个站点在 2028–2030 年提供 500MW,以及芬兰一个站点从 2028 年起提供 350MW。资金将用于支持其到 2027 年的项目储备开发。

投资方的背景也值得注意。文章提到 Impala 是法国企业家 Jacques Veyrat 的控股公司,二十多年来投资了 Direct Energie、Neoen、TagEnergy 等欧洲能源基础设施公司;Veyrat 的说法是"同样的电厂、电网接入和工业用地,现在拿来给 AI 用"。这句话其实点明了 Calcore 的本质:它更像一家拿能源资产做 AI 生意的能源开发商,而不是传统意义上的数据中心公司。

需要说明的是,这些容量目标和 18 个月上线的说法都是公司和投资方的口径,目前还只是规划,未经独立验证;两个已列出的法国项目加起来只有 37MW,和 800MW 的目标之间差距很大。

个人看法:这和之前那篇[欧洲 AI 雄心正撞上电力瓶颈](2026-11-01-europe-s-ai-ambitions-are-hitting-a-power-bottleneck.md)是同一个问题的不同侧面,也和 [Orrön Energy 拿到 2.1GW 数据中心电网接入许可](2026-12-01-european-energy-firm-orr-n-energy-secures-2-1gw-of-grid-connection-offers-for-da.md)的逻辑一致——在欧洲,电网接入许可本身已经变成了稀缺资产。目前来看,绕开电网瓶颈有三种方式:1. 拿到已有的电网接入点(Orrön 的路线,以及 Calcore 说的闲置接入点和棕地电厂);2. 现场自建电源(美国更常见,比如之前的燃气"bridge-to-grid"项目);3. 把算力搬到弃电的可再生能源旁边,吃掉原本卖不出去的电。Calcore 等于三种都想做,再配上 [Fluidstack Blackbird](2026-11-25-fluidstack-launches-modular-data-center-product-blackbird.md) 那类预制模块化设计来压缩建设周期。

先找瓶颈:这篇文章的瓶颈很明确,是电力接入的时间,而不是 GPU 或资本。所以受益的层次会是:第一层是手里有电网接入点和电厂资产的一方,包括持有退役电厂场址的公用事业公司(法国的 EDF、Engie)和 Neoen 这类可再生能源开发商——它们的接入点和弃电资产可以重新定价;第二层是预制模块化数据中心和液冷设备,150kW 机柜密度意味着直接芯片液冷是必需品,Vertiv、Schneider Electric 这类公司会受益;第三层仍然是 GPU,NVIDIA 是默认背景。对应板块,利好能源板块(弃电和闲置接入点被 AI 负荷重新激活,电力资产价值上升)和 AI 板块(欧洲本地推理/训练容量增加,"主权算力"叙事继续获得资金)。

不过现在还早,3100 万欧元对于 800MW 的数据中心来说只是前期开发费,真正的建设资金还远没有到位,只能观望。值得关注的是诺曼底那 22MW 能不能在 2027 年四季度按时上线——如果 18 个月交付的说法被第一个项目验证,"能源优先"这种模式在欧洲会被更多人复制。
