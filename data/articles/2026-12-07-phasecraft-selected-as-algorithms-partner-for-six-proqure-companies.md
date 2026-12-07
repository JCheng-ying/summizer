# Phasecraft Selected as Algorithms Partner for Six ProQure Companies
https://thequantuminsider.com/2026/12/07/phasecraft-algorithms-partner-six-proqure-companies/

(说明:原文是 Phasecraft 的公司新闻稿,"最高 4,300 万倍效率提升"等数据来自公司引用的自家论文,属于特定任务上相对过去量子方法的比较,未经独立验证,也不代表相对经典计算的优势。)

这几天 ProQure 中标稿里反复出现同一个名字,这篇稿子把它说清楚了:量子计算产业里正在长出一个"不押硬件路线"的软件层。它背后的命题是,如果量子硬件最终会像今天的 AI 芯片一样分成好几条路线并存,那么能在所有路线上都跑起来的算法和软件公司,反而可能是确定性最高的一层。

文章指出,Phasecraft 被六家入选 ProQure 第一阶段的硬件公司签为量子算法合作方,分别是 Infleqtion、ORCA Computing、OQC、planqc、Quantum Motion 和 Rigetti,覆盖了中性原子、光量子、超导和硅自旋等多种硬件路线。文章说,ProQure 竞标明确要求投标方建设和评估量子计算软件栈,重点是面向高影响力终端应用的实用算法。Phasecraft 的工作会聚焦近期应用,主要是材料模拟和优化问题,同时为后续阶段的早期容错量子计算机制定这些应用的路线图;它的算法被设计成"硬件自适应",同一套专长可以加强每个合作方的平台。文章还提到,Phasecraft 此前参与过 DARPA 量子基准计划(QBI)的基准和资源估算工作,并且刚和 NQCC 签了企业许可协议,让英国机构通过 NQCC 的 SparQ Access 计划使用它的专有量子软件。

这里"硬件自适应算法"值得解释一下。不同路线的量子计算机在比特连接方式、原生门集合、噪声特征上差别很大:超导比特通常只能和相邻比特直接交互,离子阱和中性原子的连接性更灵活,光量子的门操作又是另一套逻辑。同一个材料模拟问题,要在不同硬件上跑出最好的结果,需要针对每种硬件重新设计线路结构和误差缓解方法。这和 AI 领域里编译器公司的角色有点类似——同一个模型要在 NVIDIA、AMD、TPU 上分别优化,中间那层把"问题"翻译成"硬件能高效执行的指令"的软件,决定了硬件实际能发挥出多少性能。

个人看法:把这周的几篇串起来看,[Rigetti](2026-12-05-rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million.md)、[OQC](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md)、[Infleqtion](2026-12-07-infleqtion-wins-14-million-uk-contract-to-build-1-000-qubit-quantum-computer.md)、[Quantum Motion](2026-12-07-quantum-motion-wins-14-million-uk-contract-for-silicon-quantum-computer.md) 和今天的 [ORCA](2026-12-07-orca-computing-wins-11-8-million-uk-contract-for-photonic-quantum-computer.md) 都把 Phasecraft 列为合作方,而纠错这一层也反复出现 Riverlane。目前来看量子计算的价值链可以拆成三层:1. 硬件整机,路线分散、竞争激烈,赢家还看不清;2. 纠错与控制,Riverlane 这类公司横跨多家硬件;3. 算法与应用,Phasecraft 这类公司横跨多家硬件。后两层的共同特点是"谁赢都要用我",这和 AI 产业里"不管哪个模型胜出,算力基础设施都确定受益"的逻辑是同构的。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,量子计算现在最大的瓶颈之一不是比特数,而是"能拿它干什么"——没有能证明实用价值的应用,政府和企业的采购就难以持续。从这个角度看,解决瓶颈的是能把材料模拟、化学和优化问题落到具体硬件上的算法层。受益的层次会是:第一层是跨路线的算法公司,Phasecraft 是英国的代表,美国有 Classiq、Q-CTRL 这类做软件栈和控制的公司;第二层是能提供可信基准和资源估算的机构,DARPA QBI 和 NQCC 这类第三方评估者实际上在给整个板块定"什么算有用"的标准;第三层才是硬件整机,它们需要算法层帮自己证明价值。不过要注意,Phasecraft 是私营公司,二级市场上很难直接投资这一层,能间接映射的只有那些同时做软件栈的上市量子公司。板块上这篇利好量子计算板块,机制是政府采购明确要求软件栈和实用算法,算法层开始拿到真实的商业合同。

现在还早,"六份合同"的金额都没有披露,很可能每份都不大。值得关注的是 24 个月后各家的独立验证结果里,会不会出现某个材料模拟或优化任务在真实硬件上跑出了接近或超越经典方法的结果——那会是算法层第一次拿出可以对外讲的商业证据。
