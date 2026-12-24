# Humain signs deals for AI data center power infrastructure
https://www.datacenterdynamics.com/en/news/humain-signs-deals-for-ai-data-center-power-infrastructure/

这条新闻背后的命题是:即使是资金充足、土地充足、又有国家支持的 AI 项目,最后还是要等变电站。Humain 这次的办法是不等了,先用移动变电站把电接上。它说明在算力竞赛里,电力设备的交付周期已经可以决定一个国家级项目什么时候开业。

文章指出,Humain 与 Saudi Energy 的两家子公司 Solutions Valley Company 和 Saudi Electricity Project Development Company 签约,在永久变电站完工之前,为数据中心的初期运行供电。合同内容包括六座高压移动变电站及其接入输电网,以及配电网络的建设,还有工程、安装、运维和项目监督,金额没有披露。CEO Tareq Amin 对 Asharq Bloomberg 表示,第一个 AI 园区面积相当于曼哈顿的三分之一,计划 2027 年第一季度启用,目前进入测试和准备阶段,客户包括 Amazon、SpaceXSI(原文写法)和 Luma。公司正在沙特开发七个大型 AI 园区,有望提供总计 250MW 的带电土地,分阶段投运。此外它还在开发一个 2.7 万亿参数的主权语言模型,并准备推出主权计算平台 Humain Node。

Amin 的一个说法很能概括它的战略:要像 Aramco 出口石油那样,让沙特成为全球最大的 AI token 出口国。

个人看法:石油的类比有一半成立。沙特的优势是能源便宜,把电变成 token 再通过光纤卖出去,确实比运输能源本身更轻。但石油储量在自己地下,而 token 的关键原料 GPU 要从美国买,还受出口许可约束,所以沙特在这条链上更像炼油厂,而不是油田。从客户名单看,Amazon 和 Luma 都是美国公司,这倒符合"出口"的定义,不过文章没有说明它们各自承诺了多少容量。

再看规模。上个月 [Humain 融资 6.67 亿美元](2026-11-13-humain-raises-667m-for-ai-buildout-in-saudi-arabia.md) 那篇里,花在变电站和并网上的钱比花在 GPU 上的还多,当时我判断真正的瓶颈是并网的建设周期,这次的移动变电站正好印证了这一点。250MW 相对 1GW 的长期目标仍然只是一部分,而且原文说的是"带电土地",并不等于 250MW 的 GPU 已经到位。目前来看抢时间供电有三种方式:1. 现场燃气发电,绕开电网;2. 自带储能,换取更快的并网,也就是今天 [The 100-hour threshold](2026-12-23-the-100-hour-threshold.md) 里讲的模式;3. 移动变电站,电网有电,只是缺最后一段变压设备。第三种最简单,但前提是电网本身有余量,这是沙特比美国很多地区有利的地方。

投资角度,瓶颈是高压变电设备的交付速度。受益的层次会是:第一层在 **能源板块**,是能快速交付移动变电站、变压器和高压开关的厂商,Hitachi Energy、Siemens Energy、GE Vernova 以及中东本地的电气设备商都在这个位置,文章没有说明设备由谁供应;第二层同样在能源板块,是负责电网接入和运维的 Saudi Energy 体系;第三层在 **AI板块**,Humain 如果能在一季度如期开业,会带来 GPU、网络和冷却的后续采购,NVIDIA、AMD 是背景性的受益方。[Pasqal 与 Humain 的量子合作](2026-12-17-pasqal-and-humain-plan-quantum-computing-integration-into-humain-cloud.md) 也要等云平台真正上线才有意义。

这份合同方向是利好,但没有金额,临时供电也说明永久设施落后于开业计划。值得关注的是第一个园区能否在一季度真正有客户负载跑起来,以及永久变电站什么时候接替这六座移动变电站。
