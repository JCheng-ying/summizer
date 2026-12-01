# Classiq and Diraq Partner on Fault-Tolerant Silicon Quantum Computing
https://thequantuminsider.com/2026/12/01/classiq-diraq-fault-tolerant-silicon-quantum-computing/

(说明:原文是两家公司的联合新闻稿,所称"更高效、需要更少资源的容错路径"属于公司自述,没有给出具体资源估算数字,未经独立验证。)

这篇合作新闻背后的命题是:当量子计算从"能不能做出几个好比特"走向"能不能跑一个容错应用",软件和硬件之间多出来的那几层——逻辑比特映射、路由、调度、资源估算——会成为新的瓶颈,也会成为新的价值点。这和经典计算里编译器、EDA 工具在芯片产业中的位置很像。

文章指出,Classiq 将把自己的全栈量子软件和容错编译能力,和 Diraq 的硅基自旋量子比特架构对齐。分工很清楚:Classiq 提供从应用设计、电路综合、优化到容错编译的软件;Diraq 提供硬件架构、比特连通性、比特移动特性和硬件相关的错误模型。初期工作集中在表面码(surface code)纠错和格点手术(lattice surgery)操作上,也就是把逻辑程序映射到能代表 Diraq 硬件的连通性模型上。

这里需要解释一下为什么这件事有技术含量。容错量子计算在应用和物理硬件之间加了好几层:第一,逻辑程序要先翻译成受保护的操作;第二,要映射到具体的逻辑比特位置;第三,逻辑比特之间的相互作用需要按机器的架构做路由和调度;第四,还要同时算清楚错误率和物理资源消耗。文章提出,Diraq 的硅基平台特别适合做这件事,因为它可以通过在硅阵列里移动电子自旋来实现可重构的比特连通性,也就是同一颗处理器可以支持不同的逻辑路由策略,而不需要为每种方案换一颗芯片。Classiq 新推出的 Fault Tolerance Engine 正是把优化后的逻辑程序翻译成执行计划(逻辑比特放哪、交互怎么路由、怎么调度、需要多少物理资源)。用 GPT 时代的类比,Classiq 想做的有点像 CUDA + 编译器这一层:开发者描述高层算法结构,由软件自动生成针对具体硬件约束优化过的执行方案,而不是手工处理几百万、几十亿条门操作。

个人看法:这篇可以和之前的两篇 Diraq 文章串起来看——[Diraq Deploys Silicon Spin Quantum Computer Inside a Commercial Data Center](2026-11-09-diraq-deploys-silicon-spin-quantum-computer-inside-a-commercial-data-center.md) 讲的是硬件进数据中心,[Diraq Finalizes $38 Million CHIPS R&D Award with U.S. Department of Commerce](2026-11-24-diraq-finalizes-38-million-chips-r-d-award-with-u-s-department-of-commerce.md) 讲的是政府资金和半导体产线,而这篇补上的是软件栈。硅基路线的核心卖点是"复用 CMOS 产线做规模化",但规模化之后真正卡住的是"几百万物理比特怎么被调度成有用的逻辑计算",所以软硬协同设计(co-design)是硅基路线必须补的一课。同样的逻辑也出现在今天的 [Q-CTRL Expands Fire Opal Into Fault-Tolerant Quantum Computing](2026-12-01-q-ctrl-expands-fire-opal-into-fault-tolerant-quantum-computing.md) 里:量子软件公司都在往"容错编译"这一层挤。

从量子计算板块的投资角度,先找瓶颈:目前瓶颈是"逻辑比特的资源开销太大,没人说得清一个有用应用到底需要多少物理比特、跑多久"。解决这个瓶颈的那一层,是资源估算和容错编译软件,它的好处是硬件路线中立——不管最后是超导、离子阱还是硅基胜出,都需要这一层。所以第一层受益的是 Classiq、Q-CTRL 这类软件公司(多为私有);第二层是能和软件深度绑定、把资源需求算清楚从而更容易拿到客户和资金的硬件公司,比如 Diraq;第三层仍然是半导体代工和低温电子学供应商,因为硅基路线最终要靠 CMOS 级别的工艺和低温控制芯片落地。公开市场上能对应的标的有限,这条新闻对量子计算板块是方向性的小利好。

不过合作目前还只是"用架构模型做仿真分析",没有真实硬件上的容错演示。值得跟踪的信号是:双方会不会公开一份针对具体应用(比如化学模拟或密码分析)的资源估算报告,给出在 Diraq 架构上需要多少物理比特、运行多长时间,那才是这类 co-design 合作真正有说服力的产出。
