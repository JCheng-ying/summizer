# Iren launches cloud service in Canada
https://www.datacenterdynamics.com/en/news/iren-launches-cloud-service-in-canada/

这条新闻的核心不是 Iren 在加拿大又上线了一批 GPU，而是一家比特币矿企出身的公司，开始从"卖电和机柜"往"卖托管好的算力集群"这一层爬。如果这个转型成立，从矿企转过来的 neocloud 竞争的就不只是谁手里电多、地多，而是谁能把 GPU 从上架到跑起客户的第一个工作负载这段路径缩到最短，也就是软件和运维能力开始变成护城河。

文章指出，Iren 在 X 上宣布，其首批托管服务容量已经在不列颠哥伦比亚省的 Mackenzie 园区上线并交付给一位客户，部署包括 Nvidia B300 GPU 和通过 Iren AI Cloud 提供的托管 Kubernetes 集群。联合创始人兼联席 CEO Daniel Roberts 说，这是 Iren 第一次在自家基础设施上为客户部署 Kubernetes 集群，交付前用 k0rdent AI 完成了配置和测试，之后由 Iren 团队代为管理；他还提到"借助内部的 Mirantis 团队"，公司补上了从数据中心、GPU 一直到客户工作负载的整栈管理能力。Mirantis 联合创始人兼 CEO Alex Freedland 则说，AI 客户希望硬件一上架集群就能上线并跑出性能，很多客户在要求提前接入，k0rdent AI 是他们"从裸金属到模型"的平台，用一个控制面完成从 GPU 调试到客户首个负载的全过程。

基础设施层面，文章提到 Mackenzie 园区规划总容量 80MW，占地 11 英亩，通过 Iren 自有的现场变电站直接接入 BC Hydro 电网。公司 11 月称已有 100MW 在线，并声称拥有超过 5GW 的已锁定电力和 3 万英亩土地。最近一个季度营收 2.28 亿美元，环比增长 66%，其中 AI 云贡献 2 亿美元，环比增长 182%。Iren 成立于 2019 年，在加拿大和美国有加密挖矿和 AI 站点，GPU 规模约 2.3 万块，Microsoft 是其主要客户；站点分布在德州（Childress、Sweetwater）、俄克拉荷马（Kiowa）和不列颠哥伦比亚（Mackenzie、Prince George、Canal Flats）。公司最近收购了西班牙数据中心开发商 Nostrum，进入欧洲，同时也在澳大利亚开发项目。

个人看法：这和之前读到的 [Sato Technologies 拿下 neocloud 客户 Datum](2026-11-25-cryptominer-sato-technologies-secures-neocloud-datum-as-customer-for-canadian-da.md) 是同一条线索，加拿大矿企手里的水电和变电站正在被重新定价为 AI 资产；而今天 [GPUs in Greenhouses](2026-12-18-gpus-in-greenhouses.md) 里的 Digital Energy 也是从挖矿起家，说明"挖矿时代抢便宜电的经验"在 AI 时代变成了一种通用能力。但 Iren 这条新闻多了一层：AI 云收入一个季度涨了 182%，已经占到总营收的绝大部分，它其实已经不是矿企了。结合 [AI 数据中心越来越难建、neocloud 承压](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md) 和 [Bloomberg Intelligence 把 neocloud 支出预测下调 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md) 来看，neocloud 现在卡住的瓶颈有两个：一是电力和建设速度，二是客户集中度和价格竞争，裸 GPU 租赁越来越像大宗商品。Iren 的应对方式也正好对着这两个瓶颈：前者靠 5GW 已锁定电力和自有变电站，后者靠往上加一层托管 Kubernetes，把产品从"租卡"变成"交付可用的集群"。

受益的层次会是：第一层是 Nvidia，B300 在这里依然是标准配置；第二层是电力，Iren 自己持有变电站、直连 BC Hydro，这类低价水电区域的电力和电网设备会继续被 AI 需求重估，这是能源板块的逻辑；第三层是编排和运维软件，k0rdent AI 这种"metal-to-model"控制面，和之前腾讯 ARGUS 这类 GPU 集群监控系统一样，说明 GPU 数量之外，调度、配置、自动诊断软件正在成为 AI 基础设施里越来越值钱的一层，这是 AI板块里基础设施软件的逻辑；第四层才是 Iren 本身（IREN），它的估值要看 AI 云收入能不能摆脱对 Microsoft 的依赖。但现在只是第一个托管集群交付给一位客户，还早；值得关注的是 Mackenzie 80MW 的后续租约里，托管服务的占比和单价能否高于裸 GPU 租赁，以及 Nostrum 带来的欧洲项目能否拿到电网接入。
