# Riverlane Raises $140 Million in Series D Funding
https://thequantuminsider.com/2026/11/30/riverlane-raises-140-million-series-d-funding/

(说明:原文是 Riverlane 的公司新闻稿,其中"行业最准确""最多提升 10,000 倍无错量子操作""路线图加速 3–5 年"等指标均为公司自述,未经独立验证。)

这笔融资背后的命题是:量子计算的价值链里,有没有一层是"不管哪条硬件路线胜出都需要"的?在 AI 里,这一层是 GPU 和数据中心;Riverlane 和它的投资人押注,在量子计算里这一层是实时量子纠错(QEC)。如果这个判断成立,量子板块的投资就不必赌超导、离子阱、中性原子还是硅自旋谁赢,而可以押注"铲子"。

文章指出,Riverlane 完成 1.4 亿美元 D 轮融资,估值超过 12 亿美元。领投方是 Planet First Partners,Nvidia 和 AMD Ventures 作为战略投资方参与,量子计算公司 Rigetti Computing 也参投,财务投资人包括 Fidelity International、Ten Eleven Ventures、Railpen、Liberty Global 和 Future Planet Capital,老股东 Cambridge Innovation Capital、ETF Partners、Paeonia Group 跟投。资金用途是推进 QEC 硬件 Deltaflow 和软件 Deltakit,扩张美国和亚太业务,扩充 QEC 人才团队。

技术上,文章把 Riverlane 的纠错系统拆成三个性能变量:第一是准确率,即从同样的物理比特里榨出尽可能多的可靠量子操作(QuOps);第二是吞吐,要跟上最快量子比特的数据速率,每一轮解码在 1 微秒以内;第三是延迟,每个纠错周期要足够快才能连续运行,Riverlane 硬件的延迟在 20 微秒以内。这里需要解释一下为什么纠错是"实时"的难题:量子比特会持续出错,纠错系统必须不断读取辅助比特的测量结果(syndrome),在下一轮错误累积之前解码出"哪里错了"并反馈修正,如果解码速度跟不上数据产生速度,就会出现越积越多的积压,整台机器就不能持续运行。这本质上是一个经典计算的实时信号处理问题,所以 Nvidia 和 AMD 会参与——Nvidia 量子业务负责人在文中说,Riverlane 与 Nvidia 的合作把一项关键纠错任务从几分钟缩短到几秒,会显著缩短构建"量子-GPU 超级计算机"的时间线。合作方方面,文章列出 IQM、Diraq、Infleqtion、Alice & Bob、Oxford Quantum Circuits、Pasqal、Quantinuum 和 Rigetti 等硬件公司,HPC 合作方包括 HPE、AMD、橡树岭国家实验室、劳伦斯伯克利国家实验室和英国国家量子计算中心(NQCC)。文章还引用 McKinsey 的数据,称到 2035 年量子计算可能创造 1.3 万亿到 2.7 万亿美元经济价值,并提到领先路线图把容错量子计算的目标定在 2028–29 年。

个人看法:这件事和之前读到的几篇是连着的。[Alice & Bob 的路线图](2026-11-18-alice-bob-s-updated-roadmap-targets-200-logical-qubits-from-3-600-physical-qubit.md)讲的是用 3,600 个物理比特换 200 个逻辑比特,[Pasqal 牵头的欧洲防务容错项目](2026-11-24-pasqal-leads-european-defence-fund-project-on-fault-tolerant-quantum-computing.md)、[ORNL、IBM 和 AMD 的量子协同设计平台](2026-11-05-oak-ridge-national-laboratory-ibm-and-amd-launch-new-co-design-platform-for-quan.md)也都在说同一件事:量子计算从"比特数竞赛"进入了"逻辑比特竞赛",而逻辑比特的成本由纠错决定。目前来看纠错这一层有三种做法:1. 硬件公司自研纠错栈(IBM、Google 这类垂直整合的大厂);2. 独立的第三方纠错层,也就是 Riverlane;3. 从硬件物理层面减少纠错开销,比如 Alice & Bob 的猫比特。Riverlane 的商业风险在于,一旦某家硬件公司做大,它会倾向于把纠错收回自研,所以"和大多数硬件公司合作"既是优势也是隐患。

投资角度,先找瓶颈:量子板块当下的瓶颈不是物理比特数量,而是把物理比特变成可用逻辑比特的实时纠错能力,以及支撑纠错的经典算力。受益的层次第一层是纠错本身,Riverlane 未上市,但 Rigetti 作为投资方和合作方可以视为一个间接观察点;第二层是纠错背后的经典计算,也就是 Nvidia(CUDA-Q、NVQLink 一类量子-GPU 互联)和 AMD(FPGA 和 HPC),这次两家同时战略入股,说明它们把量子纠错当成 GPU/FPGA 的新增量,这一点同时利好 AI板块的算力层;第三层是控制电子学和低温系统,比如 Quantum Machines、Qblox 和稀释制冷机厂商 Bluefors,纠错要求的微秒级反馈会推高对低延迟控制硬件的需求。对量子计算板块是明确的利好信号——12 亿美元估值说明资本愿意为"中间层"付溢价。但容错量子计算 2028–29 年的时间表还没有被任何一家公司兑现,现阶段仍然是押注。值得关注的是 Riverlane 有没有公布与某家硬件公司的逻辑比特量产级部署,以及 Nvidia 在量子纠错上会不会推出自己的标准化产品——后者会直接决定第三方纠错层的定价空间。
