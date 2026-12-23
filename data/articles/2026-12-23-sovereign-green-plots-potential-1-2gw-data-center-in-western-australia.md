# Sovereign Green plots potential 1.2GW data center in Western Australia
https://www.datacenterdynamics.com/en/news/sovereign-green-plots-potential-12gw-data-center-in-western-australia/

这是一个很早期的项目,但它的设计思路能说明澳大利亚数据中心开发正在怎样变化:先去找一个能自己发电、自己解决用水、又远离居民区的地方,再谈容量。换句话说,社区和电网这两道关口,已经被提前写进了选址条件里。

文章指出,总部位于珀斯的初创公司 Sovereign Green Compute 在西澳 Geraldton 附近签下了土地协议,计划分期建设最高 1.2GW 的园区,接下来要完成工程和基础设施研究。第一期 135MW,预计 2029 年前建成。园区会和太阳能共址,另外还有风电和电池储能,预计在较晚阶段部署。合作方包括三家:CorpCloud 负责 IT 和通信设备;Yamatji Water 一起研究独立水源的可行性,与居民和农业用水分开;光纤公司 Vocus 研究通往雅加达、新加坡和澳大利亚东海岸的线路。公司称花了两年时间找这块地,CEO Paula Taylor 把模式概括为自有的电力和水、合适的位置,以及对当地的实际好处。这是该公司公布的第一个大型项目。

个人看法:公司的说法基本来自自己的宣传,要打折扣来看。真正确定的只有土地协议,供电、用水、光纤都还在研究阶段,文章没有提到客户、融资和并网安排。第一期 135MW 只占 1.2GW 的约 11%,所以现在应该按 135MW 来理解它,剩下的是期权。

它想避开的问题倒是很真实。[悉尼和南澳三个项目因社区反对改道](2026-11-13-three-data-center-developments-in-australia-change-course-after-community-backla.md)、[昆士兰推迟评估 Anthropic 的 1.4GW 项目](2026-12-03-australia-s-queensland-delays-assessment-of-proposed-1-4gw-anthropic-data-center.md),都说明社会许可已经是澳大利亚的硬约束。不过南澳 Tungkillo 那个项目同样远离城市、自带能源,还是在第一轮沟通就卡住了,所以选址偏远只能降低风险,不能消除风险。

先找瓶颈:偏远地区换来了土地和日照,代价是两个新的瓶颈。第一是稳定供电,太阳能只在白天出力,要支撑全天候的算力负载,必须有大量储能、风电互补或者备用电源,而这部分恰恰被放在后面;第二是网络,离主要用户远,光纤路由决定了它能不能接到东南亚的需求,也决定了它更适合训练和批处理,而不是对延迟敏感的推理。所以如果项目推进,受益的第一层是储能和电力电子,比如 Tesla Energy、Fluence、Sungrow 这类供应商;第二层是光纤和海缆,也就是 Vocus 所在的位置;第三层才是算力设备。

因此这篇对能源板块是弱利好,逻辑是"可再生能源加储能"继续成为新园区的默认配置,但还没有订单可以证明;对 AI板块基本中性,1.2GW 不能当作即将到来的供给。目前只能观望,值得关注的是可行性研究之后,公司能不能宣布第一期的客户和储能采购,这比总容量的数字更有意义。
