# Rigetti Wins UK Quantum Computing Contract Worth Up to £8.4 Million
https://thequantuminsider.com/2026/12/05/rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million/

(说明:原文是 Rigetti 的公司新闻稿,"行业最大的多芯片量子计算机""经过验证的扩展路线"等表述属于公司自述,未经独立验证。)

这份合同背后的命题是:超导路线的 chiplet 扩展方案,能不能在一个由第三方组织、有多家伙伴参与的测试平台上被证明可以通往"百万次可靠量子操作"。对 Rigetti 这样收入还很小的上市公司来说,政府订单的意义一直更多是技术背书而不是收入,这一单也不例外。它和今天写的 [ProQure 总公告](2026-12-05-uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers.md) 是同一个计划。

文章指出,Rigetti 的全资子公司 Rigetti UK 入选 ProQure 第一阶段,合同金额最高 840 万英镑,为期两年。Rigetti 将交付一台全栈 108 量子比特系统,由公司和项目伙伴作为测试平台,用来研究超导量子计算机规模化的关键难题;项目的一个核心目标,是为在英国交付一台 MegaQuOp 级系统(能执行一百万次可靠量子操作)建立一条经过验证的路径。系统基于 Rigetti 的 chiplet 架构,也就是其 Cepheus-1-108Q 的基础。文章还提到,Rigetti 此前已在 NQCC 部署了第一台可运行的量子计算机,最近升级为 36 比特的 Cepheus 级系统。

这一单真正值得拆开看的是伙伴分工,文章列出了六家,本质上覆盖了超导量子计算机从底层到应用的几个关键环节:第一是低温,Quantum Design Oxford 研究更大规模系统的制冷扩展问题;第二是纠错,Riverlane 用其 QEC 技术 Deltaflow 支持实时纠错实验,爱丁堡大学研究开销更低的纠错方案;第三是测评,国家物理实验室(NPL)负责性能分析、基准测试和噪声建模;第四是校准,Logos Research 用 AI 工具探索校准算法设计;第五是应用,Phasecraft 开发面向材料和凝聚态物理的量子模拟工作流。也就是说,Rigetti 只负责"芯片和整机",其他每一层都交给了专门的公司。

个人看法:在 [Rigetti 三季报那篇](2026-11-11-rigetti-reports-q3-2026-results-and-updates-quantum-computing-roadmap.md) 里我写过,Rigetti 的扩展路线是把更多 chiplet 塞进同一台稀释制冷机,而不是像 IBM 那样多台制冷机互联,所以它的共同瓶颈落在低温和读出电子上。这次伙伴里专门有一家做"制冷扩展",正好印证了这一点。另一个有意思的细节是 Riverlane:在 [Riverlane 1.4 亿美元 D 轮](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md) 里 Rigetti 是参投方,现在两家又在 ProQure 里合作,OQC 和 Diraq 的 ProQure 项目同样带上了 Riverlane——纠错这一层越来越像"不管谁赢都要用"的铲子。

先找瓶颈。超导路线目前卡住的不是比特数量,108 比特已经有了,而是从"有很多比特"到"能连续执行一百万次可靠操作"之间的距离,这段距离由保真度、纠错开销、校准漂移和制冷功率共同决定。谁在解决这些具体瓶颈,谁就是真正受益的那一层:第一层是纠错和解码,Riverlane 这类公司以及提供实时解码算力的 GPU/FPGA 厂商;第二层是低温和测控,稀释制冷机厂商(比如 Bluefors、Oxford Instruments)和读出电子供应商,比特数每往上走一步,它们的需求就成倍增加;第三层是测评和基准,NPL 这种独立机构的角色会越来越重要,因为"百万次可靠操作"这种指标只有第三方测出来才有说服力。整机厂商 Rigetti 本身反而处在风险最集中的位置,它要证明 chiplet 路线可行,但收益要等到第二阶段甚至 2030 年后的采购才能兑现。

板块上,这篇利好量子计算板块,机制是政府采购把超导 chiplet 路线放进了一个有独立测评的平台,同时给纠错、低温、测控这些横向供应商带来了明确的项目需求。但 840 万英镑相对 Rigetti 三季报披露的近 5 亿美元现金并不大,收入影响有限,对股价更多是情绪层面的。现在还早,值得跟踪的是两年后这台 108 比特测试平台公布的实时纠错实验结果,以及 Rigetti 能否进入单笔最高 7,500 万英镑的第二阶段。
