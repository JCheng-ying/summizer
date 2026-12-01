# Nvidia partners with Crusoe, Highrise AI, Nebius, and SDS AI to support AI data center buildout across Israel
https://www.datacenterdynamics.com/en/news/nvidia-partners-with-crusoe-highrise-ai-nebius-and-sds-ai-to-support-ai-infrastructure-buildout-across-israel/

这条新闻表面上是 Nvidia 在以色列的一次大规模部署，背后更大的命题是"主权 AI 算力"的组织方式：不是政府直接买 GPU，而是 Nvidia 拉着几家 neocloud 和本地基础设施方，一起把一个国家的算力容量分阶段建起来。而这篇文章最值得注意的，恰恰是它最后一段——同一个国家在一个月前刚给数据中心的电网接入设了上限。

文章指出，Nvidia 宣布与 Crusoe、Highrise AI、Nebius 和 SDS AI 合作，在本十年结束前分阶段在以色列部署超过 20 万块 Nvidia GPU，服务当地初创公司、企业和研究机构。集群采用 Nvidia 的 DSX 全栈 AI 平台，拆开来看包括四层：第一是计算，Grace Blackwell 和 Vera Rubin 平台；第二是网络，Spectrum-6 以太网和 Quantum-X800 InfiniBand 交换机；第三是 DPU，BlueField-4；第四是网卡，ConnectX-9 SuperNIC。也就是说，Nvidia 卖出去的不只是 GPU，而是从计算到互联的整套栈。

四家合作方里，只有新公司 SDS AI 给出了具体数字：2027 年内新增 30,240 块 Rubin GPU，通过搭载 102.4Tbps Spectrum-6 交换机的 Spectrum-X 以太网互联，目标是到 2029 年分多期部署到 10 万块。Crusoe 和 Nebius 都只说会部署"数万块"，没有时间表；Highrise AI 则与本地基础设施商 Kardan 合作引入 Blackwell 和 Vera Rubin 算力。文章补充了背景：Crusoe 今年 6 月宣布未来 10 到 15 年通过租赁在以色列投资约 100 亿美元，租赁总量达到 150MW；Nebius 本月初刚和 Mega Or 扩大租约，新增 134MW——这和我们之前写过的 [Nebius 扩大与 Mega Or 的以色列数据中心租约](2026-11-20-nebius-expands-israel-data-center-lease-with-mega-or-by-134mw.md) 是同一件事。

关键的约束在结尾：2026 年 10 月，以色列电力管理局宣布把所有新数据中心的容量上限设为 200MW，目的是防止投机项目堵塞电网接入流程，并要求开发商每申请 1MW 接入容量提供 200 万新谢克尔（约 64.3 万美元）的保证金。

个人看法：把这两件事放在一起看，以色列这个案例几乎是"AI 的瓶颈是能源而不是 GPU"的一个教科书式样本。20 万块 GPU 是需求端的数字，而 200MW 单项目上限加上每兆瓦 64 万美元保证金，是供给端的硬约束。粗算一下，Rubin 一代的机柜功率密度很高，10 万块 GPU 级别的集群对应的电力需求很可能已经接近甚至超过单个 200MW 的上限，这意味着这些部署大概率只能拆成多个园区、分期接电——这也解释了为什么只有一家敢给时间表，其他几家都用"数万块"这种模糊说法。这和之前 [挪威暂停新数据中心电网接入申请](2026-11-09-norway-halts-grid-connection-applications-for-new-data-centers.md) 的逻辑一样：电网接入正在变成一种需要排队、需要抵押的稀缺资源。

另一个层面是 Nvidia 和 neocloud 的关系。之前 [Nvidia 说明何时会、何时不会继续为 neocloud 融资](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md) 那篇已经讨论过 Nvidia 用资本撑起下游客户的问题；这次的以色列合作原文没有提到任何融资安排，但 Crusoe、Nebius 这类公司本质上都是靠租赁杠杆扩张的，[Nebius 计划 400 亿美元支出](2026-11-12-nebius-tests-the-neocloud-playbook-with-40-billion-in-planned-spending.md) 也说明这个模式对资本市场的依赖很重。

按"先找瓶颈再找解决瓶颈的那一层"拆，受益层次是：第一层是 Nvidia 本身，而且这次的订单结构说明受益的不只是 GPU，还有 Spectrum-X 以太网、InfiniBand、BlueField DPU 这些网络产品，属于 AI板块；第二层是解决电力瓶颈的那一层，也是我认为最确定的一层——在单项目封顶 200MW 的环境里，能够快速提供现场发电、储能、中压配电的公司更有议价权，比如 Vertiv、Schneider、Eaton 这类电源和配电设备商，以及以色列本地的电力和储能开发商，这挂在能源板块；第三层是本地数据中心地产方，比如 Mega Or 这种手里有已获接入许可场地的公司，在接入被管制之后，"已经拿到电"的场地本身就是稀缺资产；第四层才是 neocloud，它们是需求的直接执行者，但也是最依赖融资和租约、风险最高的一层。

现在 SDS AI 是一家新公司，其 10 万块 GPU 的目标能否落地还要看后续融资和接电进度。值得关注的信号是：以色列电力管理局会不会针对这批项目调整 200MW 上限，或者这些 neocloud 会不会宣布自建发电——前者说明政策在让步，后者说明能源成本正在被直接转嫁到算力价格里。
