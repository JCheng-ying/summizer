# Amazon partners with Vistra and X-energy on 960MW SMR project at Beaver Valley nuclear plant in Pennsylvania
https://www.datacenterdynamics.com/en/news/amazon-partners-with-vistra-and-x-energy-on-960mw-smr-project-at-beaver-valley-nuclear-plant-in-pennsylvania/

这条新闻背后的命题是:超大规模云厂商在电力上的打法已经从"买绿电证书"变成了"同时锁定存量核电和增量核电",而且增量核电的落地路径正在收敛到一个很具体的模式,就是把小型模块化反应堆(SMR)建在已有核电站的厂址上。如果这个模式跑通,SMR 商业化最大的几个不确定性(选址、审批、人员、电网接入)会被一次性削掉一大块。

文章指出,Amazon 与独立发电商 Vistra、SMR 公司 X-energy 合作,在 Vistra 位于宾夕法尼亚州西部 Shippingport 的 Beaver Valley 核电站推进一个 960MW 的新项目,由 12 台 X-energy 的 Xe-100 SMR 组成,资金由 Amazon 和 Vistra 提供,属于 Amazon 与 X-energy 在 2039 年前为美国电网新增 5GW 核电容量的合作计划的一部分。此前双方已经在华盛顿州和印第安纳州各宣布了一个 960MW 的 SMR 电站,和当地公用事业公司合作,电力供给当地电网和 Amazon 的数据中心。这次 Amazon 承诺在电站投运后成为第一个客户,并会在项目完成可行性研究后签署长期购电协议,但三家公司都没有给出完工时间表。

技术上,文章介绍 Xe-100 是一种球床式高温气冷堆,用氦气作冷却剂,燃料是台球大小的燃料球,每个燃料球里有数千个铀燃料颗粒。X-energy 声称这种燃料加氦冷却的设计不需要主动安全系统或人工干预就能防止堆芯熔毁,所以可以建在靠近城市的地方。这和今天主流的压水堆是两条完全不同的路线:压水堆靠水来冷却和慢化,安全依赖泵、阀门这些主动系统;而高温气冷堆把安全性"写进燃料本身",这是它在审批和选址上最大的卖点,当然也意味着燃料供应链(TRISO 燃料)会成为新的约束。

更值得注意的是同时签下的另一笔交易:Amazon 和 Vistra 签了一份 20 年的购电协议,包下现有 Beaver Valley 核电站几乎全部的 1.9GW 容量。这座电站由两台西屋的压水堆组成,总容量 1.872GW,分别于 1976 年和 1987 年投运,许可证分别到 2036 年和 2047 年。文章还提到,Meta 此前已经和 Vistra 签了 20 年 PPA,获取 Beaver Valley 通过增容(uprate)新增的 140MW,是 Meta 横跨三座核电站共 2.6GW 大单的一部分;Amazon 此前也和 Talen Energy、Constellation Energy 签过现有核电站的长期 PPA。X-energy 这边,就在上周刚刚宣布和 Tract 合作探索两个 960MW 的 SMR 项目,为 Tract 在美国西部的数据中心园区供电。

个人看法:把这篇和前几天的 [Tract 与 X-energy 合作两座 960MW SMR](2026-12-17-tract-partners-with-x-energy-to-explore-construction-of-two-960mw-smr-projects-t.md)、[德州 PUCT 批准 AWS 在 Vistra Comanche Peak 核电站的 1.2GW 购电协议](2026-12-14-puct-signs-off-on-1-2gw-aws-power-deal-at-vistra-s-comanche-peak-nuclear-plant-i.md)放在一起看,可以看出一个清晰的框架,目前科技巨头锁定核电大概有三种方式:1.包下存量核电站的发电量,见效最快,但存量有限,而且会挤占电网上其他用户,监管压力会越来越大;2.给存量电站做增容,也就是 Meta 那 140MW 的路子,规模不大但审批相对简单;3.在已有核电站厂址上建 SMR,这是唯一能真正"新增"电力的路线,但时间最长、风险最大。Amazon 这次在同一个厂址上把第 1 和第 3 种一起做了,本质是用存量电量换取 Vistra 在增量项目上的配合,也是一种"用短期确定性给长期不确定性背书"的做法。

先找瓶颈:AI 数据中心今天卡住的不是 GPU 而是电,而在电这一层,真正稀缺的是"7x24 小时、零碳、能接进 PJM 这种紧张电网"的电力。在这个瓶颈上,受益的层次会是:第一层是拥有存量核电资产的独立发电商,Vistra、Constellation、Talen 这几家,存量核电在未来十年都是最稀缺的资产,而且 Vistra 已经在德州和宾州两头都跟 AWS 绑定;第二层是 SMR 技术公司和它的燃料链,X-energy 背后的燃料球(TRISO)制造、氦气回路设备,以及同赛道的 NuScale、Kairos Power、Oklo 等,这一层是能源板块里弹性最大、但兑现最晚的部分,要警惕的是这篇文章里没有任何时间表,"可行性研究完成后再签 PPA"说明现在离真正开工还有很长距离;第三层是核电站运维和设备,西屋这类给存量堆延寿、增容的公司,以及电网侧的变压器和输电设备;第四层仍然是 AI板块的算力基础设施本身,电力约束一旦有了解法,数据中心扩张的节奏就有了底,这层的确定性前面很多篇都反复说过。

所以这条新闻主要利好能源板块,通过"超大规模客户提供长期购电承诺 → 降低核电项目融资风险"这个机制;对 AI板块是间接利好,因为它缓解的是数据中心扩张最硬的约束。但还是要克制,SMR 在美国至今没有一座商业化运行的电站,12 台 Xe-100 的项目目前只是一个合作意向。值得跟踪的信号是 X-energy 和 Amazon 在华盛顿州的那个项目什么时候拿到 NRC 的建设许可,那会是整个 5GW 计划能不能按时兑现的第一个硬节点。
