# Network visibility startup NetBox Labs nabs $85M investment backed by tech giants
https://siliconangle.com/2026/12/14/network-visibility-startup-netbox-labs-nabs-85m-investment-backed-by-tech-giants/

这条融资新闻的金额不算大,但它指向的是 AI 基础设施里一个很少被单独拿出来讨论的环节:当数据中心的网络从几十台交换机变成跨多个园区、成千上万个光模块和线卡的复杂系统时,"知道自己的网络里到底有什么、它们怎么连在一起"本身就变成了一个瓶颈。如果这件事成立,AI 基础设施的软件层就不只是调度 GPU 的编排软件,还包括给物理网络建立"账本"的那一层。

文章指出,做数据中心网络管理开源软件的 NetBox Labs 完成了 8500 万美元 C 轮融资,由 Databricks 的投资方 Lead Edge Capital 领投,Cisco、IBM、Grafana Labs 和 Schneider Electric 的风投部门跟投。距离上一轮融资大约 18 个月,公司称这段时间客户数翻倍、年化经常性收入(ARR)增长接近 400%,但没有披露具体数字;它还称全球"领先的" neocloud 里有 90% 在用它的软件。这些增长数据都来自公司自己,未经独立验证,ARR 的绝对规模也不知道,所以"增长 400%"更多说明方向而不是体量。

文章对产品的描述可以拆成三层。第一是资产清单:企业一般用 CMDB(配置管理数据库,原文写作 CMBD)记录服务器、数据库等 IT 资产,NetBox 做的是类似的事,但专门针对网络基础设施,不仅记录交换机本身,还记录机箱交换机上可插拔的线卡、网线、风扇、电源这些辅助部件。第二是拓扑关系:它把多个数据中心和办公室之间的连接画成一张地图,点进某个站点能看到里面有哪些网络设备、配置如何、彼此怎样交互;软件层面还会列出每台设备关联的 VPN 链路和安全规则,用户可以用 Python 自定义新的对象类别。第三是变更管理:付费版(SaaS 形式的 NetBox Cloud 和跑在 Kubernetes 上的本地版 NetBox Enterprise)会在硬件升级或新站点接入时自动刷新网络地图,并标出违反公司内部策略、可能增加宕机风险的变更;此外还附带一个查询网络组件的聊天机器人、一个检测技术问题的可观测性引擎,以及一个管理设备采购订单的工具。CEO Kris Beevers 的说法是,团队跟不上 AI 带来的"patchpocalypse"(补丁/变更洪水),需要一个"记录系统"来描绘这些越来越复杂、越来越分散的网络。

用一个熟悉的类比:GPU 集群里调度器管的是"算力怎么分配",而 NetBox 这类工具管的是"物理世界里有哪些东西、接在哪里",更像是网络版的资产负债表。之前读到的腾讯 ARGUS 监控上万块 GPU 这类系统,前提都是你得先有一份准确的设备和连接清单,否则监控到异常也定位不到是哪根线、哪块线卡出了问题。

个人看法:这篇和之前几篇放在一起看,线索很一致。[Arista 创纪录的季度说明网络已经成为 AI 的核心](2026-11-05-arista-s-record-quarter-shows-the-network-has-become-central-to-ai.md),[网络设备交期拉长到 18 个月](2026-11-30-ai-data-centers-force-network-operators-to-wait-up-to-18-months-for-equipment.md),[neocloud 的竞争正在从 GPU 数量转向平台能力](2026-11-19-agentic-ai-pushes-the-neocloud-race-beyond-gpu-counts-toward-global-platforms.md)——网络硬件越贵、越难买、越分散,"管好已有的每一块线卡和每一根光纤"的价值就越高。我觉得 AI 数据中心网络的瓶颈目前有三个层次:1. 硬件供给,光模块、DWDM、交换机买不到;2. 工程交付,能装能调的人不够;3. 运维可见性,设备规模膨胀之后人已经没法靠表格和记忆管理网络。NetBox 解决的是第三层,而 90% neocloud 在用这个说法(如果属实)说明这层瓶颈在 neocloud 身上最先暴露,因为它们扩张最快、站点最多、往往又是从零开始建网络。

从投资角度,这篇主要落在 AI 板块,按"先找瓶颈再找解决瓶颈的那一层"的思路,受益的层次会是:第一层仍然是网络硬件本身,Cisco、Arista 以及上游的光器件厂商,设备越多越复杂,软件管理需求才越大,硬件是需求源头;第二层是网络运维和可观测性软件,NetBox 这类"记录系统"加上 Grafana 这类可观测性工具,解决的是规模膨胀后的管理瓶颈,这一层值得注意的是战略投资方的组合——Cisco(网络设备)、Schneider Electric(电源与散热)、IBM 和 Grafana(运维与可观测性)同时下注,说明数据中心里"网络 + 电力 + 运维"正在被当成同一套基础设施来管理;第三层才是 neocloud 和企业客户,它们是这层软件的买方而不是受益方。至于能源板块,Schneider 的参投更像是把网络资产数据和电源、散热资产数据打通的战略布局(和[Schneider 扩产 CDU](2026-11-25-schneider-electric-doubles-cdu-manufacturing-capacity-at-factory-in-conselve-ita.md)是同一个公司在不同层面卡位),但原文没有说双方有任何产品整合,这里只能算推测,暂不挂能源板块。

现在还早,NetBox 是一家开源起家、靠付费版变现的公司,开源用户多不等于付费转化高,ARR 绝对值也没有披露。值得跟踪的信号是:后续 Cisco 或 Schneider 会不会把 NetBox 集成进自己的管理产品,以及 neocloud 扩张放缓(之前 [Bloomberg Intelligence 把 neocloud 支出预测下调 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md))之后,这类软件的增长能不能从 neocloud 转移到传统企业数据中心。
