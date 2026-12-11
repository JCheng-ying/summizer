# Alice & Bob Selected for Phase 2 of France’s PROQCIMA Programme
https://thequantuminsider.com/2026/12/11/alice-bob-selected-phase-2-france-proqcima/

(说明:这篇是 Alice & Bob 自己发布的新闻稿,属于公司利益相关方的表述,文中关于技术成熟度的描述目前没有第三方独立验证。)

这篇新闻稿背后更大的命题是:各国政府正在把"容错量子计算机"当作一项主权技术来采购,而且采购方式越来越像国防装备项目——设定一个硬性目标,让几家公司同台竞争,按阶段淘汰。如果这种模式成立,量子公司的估值逻辑会慢慢从"讲技术故事拿风投"转向"能不能在政府的阶段性考核里活下来",这对整个量子计算板块的筛选方式是一次重要变化。

文章指出,PROQCIMA 由法国武装部下属的武器装备总署(DGA)和国防创新局(AID)牵头,资金来自"法国 2030"投资计划,目标是在 2032 年前开发出两台可以进入工业化阶段的通用量子计算机原型,每台支持 1000 个逻辑比特。项目被设计成一场十年期的竞赛:前四年结束后保留三家候选,第八年之后只剩两家继续。Alice & Bob 宣布自己是进入第二阶段的三家公司之一(新闻稿没有列出另外两家是谁)。文章提出,第二阶段是"竞争阶段",重点是在硬件上实验验证稳健的量子纠错:第一,直接在硬件的物理门上实现容错纠错;第二,在逻辑比特上演示第一批算法构件。至于第一阶段,文章称它的作用是评估各家路线的技术与工业可行性,Alice & Bob 在这一阶段组装并运行了三台独立的演示机——两台基于 6 比特芯片、一台基于 12 比特芯片——演示了猫比特(cat qubit)逻辑比特的每一个构件,并称优化仍在进行。

这里需要把"逻辑比特构件"说清楚。猫比特是一种超导比特,把信息编码在谐振腔里两个相位相反的相干态上,它的特点是比特翻转错误(bit-flip)会随着平均光子数增加而被指数级压制,这样剩下需要纠的主要只是相位翻转错误(phase-flip),原则上用一维的重复码就够了,而不是像表面码那样在二维上同时纠两类错误。这也是 Alice & Bob 在 [11 月发布的路线图](2026-11-18-alice-bob-s-updated-roadmap-targets-200-logical-qubits-from-3-600-physical-qubit.md)里敢说用 3600 个物理比特做出 200 个逻辑比特的原因——物理比特对逻辑比特的开销比表面码路线低得多。但"演示了每个构件"和"演示了一个完整的、低于阈值且能随码距增大而降低错误率的逻辑比特"是两件事,前者是零件齐了,后者才是真正的里程碑,而第二阶段要考核的恰恰是后者。

个人看法:把最近几篇串起来看,欧洲各国其实已经形成了一种很清晰的"国家队竞赛"格局。英国那边是 [OQC 拿到 PROQURE 合同](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md)、[政府选中 Quantinuum 推进容错量子计算](2026-12-06-uk-government-selects-quantinuum-to-advance-fault-tolerant-quantum-computing.md);法国这边 PROQCIMA 同时挂着不同路线的公司——[Quandela 的光量子](2026-12-01-quandela-announced-140-million-funding-round.md)、[Quobly 的硅自旋](2026-12-08-quobly-raises-additional-25-million-expands-series-a-to-140-million-152-million.md)、Alice & Bob 的猫比特;欧盟层面还有 [Pasqal 牵头的欧洲防务基金项目](2026-11-24-pasqal-leads-european-defence-fund-project-on-fault-tolerant-quantum-computing.md)。目前来看政府的做法有三种:1. 像 PROQCIMA 这样多路线并行、按阶段淘汰,本质是用财政资金替市场先做一轮技术路线筛选;2. 像英国那样按具体测试合同采购,买的是"纠错和算法验证"这项服务;3. 像欧洲防务基金那样组联盟,把多国资源绑到一个牵头方身上。三种方式背后的瓶颈是同一个:谁能最先在真实硬件上做出可扩展的、低于阈值的逻辑比特。

从"先找瓶颈再找解决瓶颈的那一层"来看,利好量子计算板块,但受益的层次要拆开看。第一层是通过阶段考核的硬件公司本身,这次进入第二阶段对 Alice & Bob 来说是一次重要的背书,因为它是由国防采购方按技术指标筛出来的,不是融资新闻;但它目前没有上市,二级市场上没法直接参与,而且第二阶段四年后还要再淘汰一家。第二层是纠错所需的经典侧基础设施,逻辑比特需要实时解码,这就是为什么 [NVIDIA 把纠错解码速度提升近 14 倍](2026-12-01-nvidia-reports-nearly-14-fold-speedup-in-quantum-error-correction-decoding.md)、[Riverlane 这类解码公司能拿到大额融资](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md),以及 Alice & Bob 会 [加入 HPE 牵头的 Quantum Scaling Alliance](2026-12-03-alice-bob-joins-hpe-led-quantum-scaling-alliance.md)——不管最后哪条比特路线胜出,GPU 加速解码和 HPC 集成这一层都会被用到。第三层是超导路线共用的上游,包括稀释制冷机(Bluefors、Oxford Instruments)、低温微波电子学和测控设备(如 Quantum Machines、Qblox、Keysight),猫比特、Transmon 和其他超导方案在这一层的需求是重叠的。

但现在还早。新闻稿对第一阶段成果的描述是"演示了构件、优化仍在进行",并没有给出逻辑错误率随码距下降的具体数字,而且这只是公司自己的说法。值得关注的是第二阶段中途有没有公开的、由 DGA 或第三方确认的纠错实验结果,以及另外两家入选者是谁——这会直接告诉我们法国最终押的是哪几条技术路线。
