# What is the right size for AI in the UK?
https://www.datacenterdynamics.com/en/analysis/what-is-the-right-size-for-ai-in-the-uk/

这篇文章讨论的其实是一个比"英国能不能抢到 AI 数据中心"更大的命题:当电力成为 AI 基础设施的硬约束时,一个国家的数据中心产业不一定要和美国比谁的园区更大,而是可以在"训练"和"推理"这两种负载之间重新选位置。如果推理负载真的成为 AI 算力需求的主体,那么数据中心的最优尺寸可能会从 GW 级巨型园区,回落到贴近用户和企业的 5–30MW 中型设施,这会改变整条产业链上谁受益。

文章指出,英国过去凭借伦敦的金融中心地位一直是全球数据中心枢纽,政府也明确支持 AI 和数据中心建设(2025 年 1 月推出 AI Growth Zones,目前已公布苏格兰北拉纳克郡、南北威尔士、牛津郡和东北部 North Tyneside 五个区域,提供财政激励和优先接电)。但英国同时面对三个阻碍:第一是能源价格高;第二是电网老化;第三是地方层面居民和地方政府对数据中心的反对越来越强。前 Redbus、Telecity CEO、现任新运营商 Stellanor 非执行董事长 Michael Tobin 的判断很直接:英国在 100–300MW 级别的设施上"大概已经输了",输给了美国和亚洲,因为英国无法在单一地点拿到大量电力。他认为英国真正的机会是成为推理领域的"超级领先者",做 5–30MW 的高度本地化部署。

文章梳理了英国现状:超大规模云厂商都在扩张,但没有一家承诺类似大西洋对岸那种 GW 级园区;据 DCD 所知,QTS 在诺森伯兰的园区是英国唯一已经动工的 GW 级项目。今年夏天伦敦、肯特、埃塞克斯等地虽然公布了多个 100MW+ 项目,但能落地多少仍是未知数。neocloud 方面,CoreWeave 已在 Digital Realty 和 Global Switch 的设施里上线并承诺在英投资 25 亿英镑;Nebius 已在 Ark 的 Longcross Park 上线,并将与 Microsoft 一起入驻 Vantage 在威尔士纽波特附近的园区,同时租用 Kao Data 的 Harlow 园区;而 OpenAI 已经退出了原本计划在 Nscale 设施里的英国 Stargate 项目,之后被传与 Stack 在伦敦合作。

文章接着给出了两个"旧设施改造做推理"的具体案例。第一是 Stellanor,背后是 DWS,用从 Colt Technology Services 收购的遗留设施起家,旗舰是伦敦 Angel 区 Goswell Road 的 London North:最高 20MW,主要风冷,单机柜密度一般不超过 15kW,做了 50 万英镑的冷机和 UPS 更换,利用率约 60%,客户以金融服务为主,据称正在洽谈需要液冷的 200kW 部署。Stellanor 和 DWS 还收购了 Redcentric 的 8 个数据中心(合计 41MW),以及半导体公司 Imagination 在 Hemel Hempstead 的一处设施(售后回租)。但 Tobin 也坦承这些资产大多无法扩容,未来还是要靠新建。第二是 Gravity Edge,背后是 BlackRock 和 Digital Gravity Partners,接手了 Farnborough 附近一处前 Nokia 仓库改建、曾属 Merrill Lynch 和 Bank of America 的数据中心:15–20MW 可部署容量,Bank of America 仍租用两个机房到至少 2032 年;剩下的 West Hall 计划 2027 年一季度上线 12MW,采用液冷、可承载 Nvidia GB300,East Hall 计划 2027 年三季度上线 10MW;另有 1.3MW 屋顶光伏,并在研究最多 6.5MW 的固体氧化物燃料电池燃气发电。Digital Realty 英国总经理 Seamus Dunne 也同意欧洲基本错过了训练集群,但认为可以在利兹、曼彻斯特、格拉斯哥、爱丁堡等商业中心"建下一层价值",不过他更倾向新建而不是大规模改造旧设施。

个人看法:这篇文章和之前那篇 [Britain is hosting the AI boom, not owning it](2026-11-22-britain-is-hosting-the-ai-boom-not-owning-it.md) 以及 [Ofgem 统计英国并网排队 75.8GW、仅 1.7GW 在建](2026-12-10-ofgem-uk-data-center-queue-totals-75-8gw-with-only-1-7gw-under-construction.md) 是同一条线索:英国的瓶颈不是资金也不是需求,而是单点电力。先找瓶颈,这里的瓶颈非常明确,就是"在一个地点拿到几百兆瓦电"这件事在英国基本做不到;那么解决瓶颈的那一层就不是建更大的园区,而是把负载拆小、分散到已经有电力接入的旧设施里。这和 [推理已占 AI 负载三分之二](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md)、[推理服务器缩小以适配企业现有风冷机柜](2026-11-19-ai-inference-servers-shrink-to-fit-the-air-cooled-racks-enterprises-already-run.md) 那几篇的方向是一致的。

我觉得目前有三种解决"电力不足但要做 AI"的方式:1.像英国这样把推理拆成 5–30MW 的分布式部署,用现有并网容量换时间;2.像 Gravity Edge 一样在场内自建发电(光伏、燃料电池),绕开电网排队;3.干脆放弃本地训练,只做 AI 的"使用国"而不是"开发国",Digital Gravity Partners 的 Johnsen 自己也承认这是悲观情景。

投资角度,受益的层次会是:第一层仍然是推理芯片和服务器,不管设施大小都需要 NVIDIA、AMD 这类 GPU,以及更适配中型机房的推理卡;第二层是改造型的散热与电源,也就是把 15kW 风冷机柜升级到能跑 GB300 的液冷和后门换热器、更换 UPS 和冷机,这一层 Vertiv、Schneider Electric 这类公司更直接受益,利好AI板块里的基础设施部分;第三层是场内发电和储能,燃料电池(比如 Bloom Energy 这类固体氧化物路线)和屋顶光伏,这是利好能源板块的,因为它本质上是在帮数据中心绕开电网瓶颈;第四层是区域性、贴近企业的推理部署本身,这和 edge AI 板块的逻辑有重叠——文章里"旧设施成为新的 edge"、BT 退出电话交换局的讨论,都是把算力往用户侧推。但要注意,这一层的运营商(Stellanor、Gravity Edge)大多是私募资产,而且 Tobin 自己承认旧资产不可扩容,规模天花板很低。

现在还早,文章里大部分新建项目都还停留在规划阶段,西厅的液冷设计甚至还没定稿。但值得关注的是 Gravity Edge West Hall 能否在 2027 年一季度按时上线并签下 GB300 客户,以及 Stellanor 那笔 200kW 液冷部署是否落地——这两个信号能说明"英国做中型推理节点"到底是真实需求还是一种无奈的叙事。
