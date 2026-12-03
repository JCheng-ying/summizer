# Jeff Dean’s Discovery Loop raises $1.2B seed round to accelerate scientific research
https://siliconangle.com/2026/12/02/jeff-deans-discovery-loop-raises-1-2b-seed-round-to-accelerate-scientific-research/

这条融资新闻背后的命题是:"让 AI 自己改进 AI,再用它去做科研"这条递归自我改进(RSI)路线,已经从研究论文里的设想变成了资本愿意用十亿美元级别种子轮去下注的创业方向。如果这条路走通,科研的瓶颈会从"研究员的人数和时间"转移到"能同时跑多少个自动化实验的算力和基础设施"。

文章指出,前 Google 首席科学家 Jeff Dean 领导的 Discovery Loop 宣布完成 12 亿美元种子轮融资,由 Radical Ventures 和 Khosla Ventures 联合领投,Alphabet 以及 200 多位天使投资人参投,其中包括 Geoffrey Hinton、李飞飞和 Yann LeCun。Dean 在 Google 工作二十多年,2011 年联合创办了 Google Brain(Google DeepMind 的前身之一),今年 8 月离开创办这家公司。联合创始人还包括曾任 Google Fellow、参与开发 Spanner 数据库的 Sanjay Ghemawat,以及同样在 Google 担任过高级研究职位的 Oriol Vinyals 和 Quoc Le。

文章提出,Discovery Loop 的路线分两步:第一步是开发一个能够自动开发 AI 模型的软件引擎;第二步是用这些自动生成的模型去加速其他领域的研究,官网列出的方向包括药物研发、能源生产、水净化和网络安全,设想是让 AI 模型并行运行成千上万个研究实验。值得注意的是,公司成立仅三个月,已经自建了三样基础工具:第一是供 AI Agent 存储数据的文件系统;第二是追踪关键文件变更的版本控制工具;第三是优化工作负载硬件利用率的集群调度器。Dean 在博客中称,这些工具让团队完全掌控实验和代码改动如何生成、何时何地运行,并能根据结果自动改进系统,按多项指标衡量人均效率"至少是其他地方的 10 倍";目前已经跑了超过 5000 次自动改进循环,并开始向一小批公司分享早期结果。公司现有 43 名员工,融资将主要用于扩充团队。需要说明的是,"10 倍效率"是公司自述,文章没有给出独立的验证方法。

个人看法:我觉得 Discovery Loop 最有意思的地方不是 12 亿美元这个数字,而是它三个月里先做了什么。一家要"用 AI 加速科学"的公司,最先自研的不是模型,而是文件系统、版本控制和集群调度器——这说明在"让 Agent 自主跑实验"这件事上,真正的瓶颈是实验基础设施,而不是模型能力本身。这和 style_reference 第 6 篇 NVIDIA ENPIRE 的逻辑完全一致:机器人自我改进的瓶颈是环境重置和调度,腾讯 ARGUS 则说明大规模 GPU 集群的监控和调度软件本身就是价值所在。目前来看"AI for Science"大概有三种做法:1. 垂直领域模型,比如 Isomorphic Labs 这类专注药物的公司;2. 用 AI 改进已有的科学模拟或工程设计,比如文章提到的 PhysicsX;3. 先做一个通用的"自动研究引擎",再横向铺到多个学科——Discovery Loop 属于第三种,上限最高,但验证周期也最长。

这篇和此前几篇可以串成一条线:[Import AI 469](2026-08-18-import-ai-469-science-ai-rsi-simulator-and-zuck-s-technological-pessimism.md) 讨论过 AI for Science 和 RSI 的概念,[Noeri 融资 1.1 亿美元做可自我改进的 AI 系统](2026-11-16-noeri-raises-110m-to-help-companies-build-living-ai-systems-that-self-improve-ov.md) 是企业侧的类似尝试,[AI 驱动化学发现](2026-11-30-new-ai-driven-chemistry-discovery-points-the-way-to-alien-science.md) 是科研侧的具体案例;而同一天的 [Qubit Pharmaceuticals 关闭](2026-12-02-qubit-pharmaceuticals-to-close-after-six-years-in-quantum-drug-discovery.md) 则形成了鲜明对照——同样是计算驱动的科研,资本正在明显向"经典 AI + 大规模算力"这条路线集中。

从投资角度先找瓶颈:Discovery Loop 的模式是"成千上万个实验并行",这意味着它的成本结构几乎全部是算力和调度效率,所以 AI板块里受益的层次是:第一层仍然是 GPU 和云算力(NVIDIA、以及作为投资方同时拥有 TPU 和 Google Cloud 的 Alphabet),自动研究循环跑得越多,训练和推理负载就越大;第二层是集群调度、存储和实验管理这一类 AI 基础设施软件,Discovery Loop 自己选择自研,恰恰说明现有工具不够用,这是一个尚未被充分满足的需求;第三层才是最终应用落地的领域,比如药物研发和能源,但这一层距离兑现还太远,目前不足以构成对能源板块的实质利好。另外,Alphabet 作为投资方和前东家出现在这轮融资里,也说明大厂在用"投资"而不是"留人"的方式继续押注核心研究人才。现在还早,公司只有 43 人、尚无公开产品,值得跟踪的信号是它向那一小批企业分享的早期结果会不会转化成公开的合作或付费客户,以及第一个落地的科研领域是哪一个。
