# AWS buys 150 acres for data center project in Aurora, Colorado
https://www.datacenterdynamics.com/en/news/aws-buys-150-acres-for-data-center-project-in-aurora-colorado/

这条新闻本身很短,但放在 Aurora 这个地方就有意思了:在一个刚刚通过数据中心暂停令(moratorium)的城市里,超大规模云厂商还在继续拿地。这说明对 AI 基础设施来说,土地和"可以合法动工的土地"正在变成一种和电力一样稀缺的资源。

文章指出,Amazon 旗下负责数据中心项目和交易的子公司 Amazon Data Services,以 7865 万美元在 Aurora 东 56 大道西南角买下三块地,共约 150 英亩,原业主是 JAGreen Development,目前还没有公布任何具体的数据中心方案。关键细节是,这块地位于 Aurora 最近通过的暂停令范围之外——暂停令持续到 2027 年 9 月 30 日,覆盖 Powhaton Road 和 70 号州际公路以西、以南直到市界的区域。文章还提到,Vantage 在暂停令和社区反对下退出了在该区域的 Trident 项目,那个项目原本规划 86 万平方英尺、500MW(IT 容量 334MW),会是科罗拉多州最大的数据中心;本月早些时候,Microsoft 也提议在 Aurora 的 260 英亩土地上建四栋数据中心,每栋 38.5 万平方英尺。AWS 目前在丹佛运营一个 Local Zone。

这几件事串起来其实是一条完整的线索:[Vantage 因暂停令放弃 Trident](2026-11-24-vantage-drops-plans-for-trident-data-center-after-colorado-s-aurora-city-passes-.md) → [Microsoft 提议在 Aurora 建园区](2026-12-04-microsoft-proposes-data-center-campus-in-aurora-colorado.md) → 现在 AWS 在暂停区外买地。暂停令并没有让需求消失,只是把需求挤到了暂停令边界之外。

个人看法:和之前几篇关于暂停令的文章——[堪萨斯州 Ottawa 的十年暂停令](2026-11-11-10-year-data-center-moratorium-approved-in-ottawa-kansas.md)、[弗吉尼亚 Loudoun County 的 12 个月暂停令](2026-11-18-virginia-s-loudoun-county-officially-adopts-12-month-moratorium-on-data-center-d.md)、[Hawley 提出的联邦层面暂停令法案](2026-12-09-senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republi.md)——放在一起看,数据中心的瓶颈正在从"买不到 GPU"变成"拿不到能动工的地和能接上的电"。这和风格参考里那篇讲 AI × Energy 的文章逻辑一致:限制 AI 的已经不只是芯片,而是土地、电力、水和社区许可。

按这个瓶颈去找受益方,目前来看有三层:第一层是已经手里握着"合规土地 + 电网接入"的一方,资产负债表够大的超大规模云厂商(Amazon、Microsoft)可以提前囤地,反而是依赖单一项目的开发商(比如这次的 Vantage)最容易被暂停令打断,这会让行业进一步向巨头集中;第二层是电力与电网设备,无论园区落在哪里,都要变电站、输电、变压器,Eaton、Schneider、Vertiv、GE Vernova 这类公司不受具体选址影响;第三层是能缓解社区反对的技术,比如低耗水的液冷/闭环冷却和现场发电,因为社区反对的理由通常就是耗水、噪声和电价。这利好 AI 板块的基础设施层(AWS 的资本开支没有因为地方阻力而放缓),也利好能源板块,因为每一次选址都意味着新的电力需求和电网投资。

但这块地目前没有任何项目细节,7865 万美元对 AWS 来说也只是零头,不宜过度解读。值得关注的是 Aurora 暂停令在 2027 年 9 月到期前后,当地会不会出台更严格的永久分区规则,以及 AWS 是否会公布这块地的电力规划——如果暂停令边界之外的地也开始被限制,那就说明这种"绕道拿地"的空间在收窄。
