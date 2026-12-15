# Cloudflare secures $8.6bn customer agreement with AI company
https://www.datacenterdynamics.com/en/news/cloudflare-secures-86bn-customer-agreement-with-ai-company/

这条合同新闻背后的命题是:"Agent 需要 CPU"这个过去一个多月里反复出现、但主要由芯片厂商在讲的叙事,第一次以一份数十亿美元、有明确交付时间表的真实采购合同落了地。如果这类合同不是孤例,AI 基础设施的资本开支就会从"GPU 为主"分出一条独立的、以通用 CPU 算力为核心的支线,而受益的公司名单也会跟着改写。

文章指出,Cloudflare 与一家未具名的美国 AI 公司签下了一份为期七年、总值超过 86 亿美元的客户合同,其中 79 亿美元是 CPU 算力基础设施合同,另有超过 7.5 亿美元是以资金池形式扩大的云服务承诺。合同预计明年开始执行,Cloudflare 计划在 2027 财年第二季度末交付 45% 的 CPU 算力,其余在第三季度交付;相关资本开支可以完全用资产负债表上的现金、现金等价物和可供出售证券覆盖,截至 2026 财年第三季度末这部分合计 51 亿美元。作为参照,文章给出的 Cloudflare 2026 财年全年收入指引约为 29.9 亿美元,也就是说这一份合同的年均金额(约 12 亿美元)就相当于公司目前年收入的四成左右——这是根据文中数字的粗略换算,不是文章本身的表述。

文章提出,Cloudflare 的判断是 AI Agent 在五年内会以 1000 比 1 的比例超过线上的人类数量,而 Agent 工作负载依赖 CPU。公司同时推出了"Cloudflare Everywhere",第一次把自己的平台延伸到自有网络之外,让客户可以在私有云或本地数据中心里运行 Cloudflare 的组件。文章引用公司的说法:驱动 Agent 的处理器需求正在超过行业的产能,没有足够的 CPU 给数亿乃至数十亿个 Agent 各自分配虚拟机或容器,Agent 需要一种更轻量的运行方式。CEO Matthew Prince 认为 Workers 和 Durable Objects 会成为 Agent 默认的运行方式。

把这件事拆开看,其实是 Cloudflare 在同时卖两样东西。第一是"CPU 算力的交付能力",它在 130 多个国家、340 多个城市有分布式服务器网络,Prince 强调的是大规模部署硬件的运营能力,这一部分本质上更像一家专门做 CPU 的 neocloud;第二是"Agent 的运行时",也就是 Workers 这种基于 isolate 的轻量执行环境,它的逻辑是不给每个 Agent 一台虚拟机,而是让大量 Agent 共享进程级隔离,用更少的 CPU 核支撑更多并发实例;第三,Cloudflare Everywhere 则是把第二样东西从自己的网络里解耦出来,变成可以装进别人机房的软件。这份 86 亿美元合同主要对应的是第一样,但 Cloudflare 讲的故事是第二、第三样。

个人看法:这篇和之前写过的 [Agentic AI 让 CPU 重回舞台中央](2026-11-18-agentic-ai-puts-the-cpu-back-at-center-stage-as-dell-and-amd-chase-every-watt.md)、[AMD 推出面向 AI agent 工作负载的 EPYC 6](2026-11-10-amd-introduces-epyc-6-processors-for-ai-agent-workloads.md)、[Nuvacore 估值 22 亿美元](2026-11-30-next-gen-cpu-startup-nuvacore-hits-2-2b-valuation.md) 是同一条线索,而且正好回应了我在 Dell/AMD 那篇结尾留下的问题:当时我说"Agent 很吃 CPU"更多是厂商叙事,缺少真实需求的证据;这份合同算是第一份比较硬的证据——一家 AI 公司愿意用七年、79 亿美元锁定 CPU 算力。但也要注意,客户没有具名,合同金额和交付节奏都来自 Cloudflare 自己的公告,"Agent 数量是人类 1000 倍"也是公司自己的预测,未经独立验证。

按"先找瓶颈"的方法看,文章里其实直接点出了瓶颈:不是 GPU,而是 CPU 的供给速度,以及把 CPU 部署到机房、接上电的速度。Cloudflare 敢承诺两个季度内交付全部算力,说明它判断自己能拿到芯片和机柜空间。所以受益的层次会是:第一层是服务器 CPU 本身,AMD EPYC 和 Intel Xeon 是最直接的,基于 Arm 的服务器 CPU 生态(Ampere、各家云厂商自研芯片,以及授权方 Arm)也在同一块市场里,这是 AI 板块里过去被 GPU 光环遮住的一部分;第二层是服务器整机和内存,CPU 密集型部署同样需要大量 DRAM,Dell、HPE、Supermicro 以及内存厂商都会被这种订单拉动;第三层是托管机房和电力,哪怕 CPU 服务器单机柜功率比 GPU 机柜低,79 亿美元的 CPU 也需要可观的电力和机柜空间,这一层挂到能源板块,逻辑和之前反复写过的"电力是数据中心第一约束"一致;第四层是 Agent 运行时和编排软件,如果 Workers 这类轻量隔离真的成为 Agent 的默认运行方式,同样的 CPU 能支撑的 Agent 数量会成倍增加,这一层是 Cloudflare 自己最想讲的故事,但也是最不确定的一层。另外,Cloudflare Everywhere 让平台进入客户本地机房,在概念上把 Agent 运行时推向更靠近数据和用户的位置,和 edge AI 板块的"算力下沉"方向有交集,不过这次合同本身是集中采购的 CPU 算力,和终端侧的 edge AI 还隔着一层,只能算弱相关。

现在还早,一份合同不能证明行业趋势,而且客户集中度本身就是风险:一份合同的规模接近公司年收入的四成,如果这家未具名 AI 公司的业务或融资出现变化,Cloudflare 的执行节奏也会受影响。值得跟踪的信号是 2027 年第二季度那 45% 的交付是否按时完成,以及接下来几个季度 AMD、Intel 的数据中心 CPU 收入是否出现与 GPU 脱钩的加速;如果其他 neocloud 或云厂商也开始签类似的"纯 CPU 算力"长约,才说明这是一个新的资本开支品类,而不是一笔特殊交易。
