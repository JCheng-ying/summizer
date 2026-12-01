# Tennessee Valley Authority connects SpaceXSI's 1.2GW Colossus 2 data center to its grid
https://www.datacenterdynamics.com/en/news/tennessee-valley-authority-connects-spacexsis-12gw-colossus-2-data-center-to-its-grid/

这条消息背后的命题是:GW 级 AI 园区的供电路径正在从"先自建、后并网"走向"自建电厂 + 储能 + 电网"三者并存。过去一年 Musk 体系给人的印象是绕开电网——现场燃气轮机、自家 Megapack、表后供电——而这一次,孟菲斯的 Colossus 2 正式接上了公共电网,说明即便是最激进的自建派,最终仍然需要电网作为容量来源之一。

文章指出,美国公用事业机构田纳西河谷管理局(TVA)在 X 上宣布,SpaceXSI 位于孟菲斯的 Colossus 2 数据中心已经接入 TVA 电网,TVA 同时强调项目现场配有大规模电池储能,能在保障电网可靠性和电价可负担的前提下支持这一负载。按 SpaceX CEO Musk 的说法,这次并网将为这座超过 1.2GW 的数据中心提供"接近 1GW 的额外电力"。需要注意的是,TVA 并没有确认这个容量数字,也没有说明当下有多少电力立即可用。文章还提到,Musk 称公司在孟菲斯地区的算力集群(包括 Colossus 2 和另外两座数据中心,还有两座在建)拥有超过 1GW 的 IT 容量,但其中多少是真正通电运行、多少只是装好了还没供电,目前并不清楚。

文章同时回顾了这个园区一路以来的争议,可以拆成三个阶段来看。第一是"先上车后补票"阶段:今年 1 月 Colossus 2 投运后,2 月包括 NAACP 在内的环保和民权组织就 27 台据称未获许可的燃气轮机发出起诉意向通知。第二是补许可阶段:公司(当时还叫 xAI,后来短暂改名 SpaceXAI)从密西西比州环境质量局(MDEQ)拿到了 Southaven 站点 41 台、合计 1.2GW 燃气轮机的空气许可,环保人士随即上诉并提起联邦诉讼,指控其违反《清洁空气法》。第三是过渡到永久电厂阶段:7 月有报道称公司同意在一年内移除 69 台燃气轮机,为一座已在 3 月获批的 1.2GW 永久电厂让路;11 月密西西比监管机构维持了那 41 台燃气轮机的许可,它们很可能就是永久电厂的组成部分。文章最后指出,新增电力预计支撑园区扩建,两栋新楼投运后数据中心容量将提升到 1.7GW。

个人看法:这和 [SpaceX installs $250m worth of Tesla Megapack batteries at Starbase data center site in Texas](2026-11-29-spacex-installs-250m-worth-of-tesla-megapack-batteries-at-starbase-data-center-s.md) 正好形成对照。Starbase 走的是纯表后供电,而孟菲斯这里最终变成了"现场燃气电厂 + 大规模电池 + 电网接入"的混合结构。我的理解是,目前 GW 级 AI 园区的供电方式大致有三种:1. 纯电网,等待排队,时间最长但运营最简单;2. 纯表后自建,速度快,但要承担燃气轮机许可、排放和诉讼的全部风险,[Securing the turbine is only half the battle](2026-11-21-securing-the-turbine-is-only-half-the-battle-the-emissions-monitoring-path-to-da.md) 讲的就是这条路的合规成本;3. 混合,先自建抢时间,再并网扩容,电池作为缓冲层让电网公司愿意接这种剧烈波动的负载。TVA 在公告里特意点出"现场有大规模电池储能",其实说明电网公司接受 AI 负载的前提条件,就是负载方自己先把功率波动吃掉一部分。

先找瓶颈:孟菲斯这个案例里,瓶颈不是 GPU,也不是资金(和 [Apollo and Goldman Sachs lead $44bn SpaceX GPU financing deal](2026-11-23-apollo-and-goldman-sachs-lead-44bn-spacex-gpu-financing-deal.md) 一起看,钱和卡都不缺),而是"装好了但没通电"的那部分容量。文章说得很直白,多少 IT 容量真正在运行并不清楚。所以解决这个瓶颈的层次是:第一层是燃气发电设备,永久电厂和那几十台燃气轮机背后是 GE Vernova、Siemens Energy 这类厂商;第二层是储能,在这个园区里是 Tesla Megapack,本质是让燃气电厂和电网都能承接 AI 负载的缓冲;第三层是电网本身,也就是 TVA 这类公用事业的输变电扩容,以及上游的变压器、开关设备供应商(Eaton、Schneider、Hitachi Energy 等)。这条消息利好能源板块,机制是 GW 级 AI 园区同时消化了现场发电、储能和电网容量三种资源,而且电网公司开始公开把"自带储能"作为接入的卖点;对 AI 板块则是算力从"装机"走向"通电"的一个具体信号,Colossus 扩到 1.7GW 意味着对 GPU 和网络设备的持续需求。

但需要保留的是,接近 1GW 的数字来自 Musk 本人,TVA 没有确认,而燃气轮机的联邦诉讼还在进行中。值得跟踪的是两个信号:一是 TVA 或公司后续是否披露实际可用的并网容量,二是那 69 台临时燃气轮机能否按计划在一年内移除——如果做到,"先自建、后并网"可能会成为其他 GW 级园区的标准模板。
