# ORCA Computing Wins £11.8 Million UK Contract for Photonic Quantum Computer
https://thequantuminsider.com/2026/12/07/orca-computing-11-8-million-uk-contract-photonic-quantum-computer/

(说明:原文是 ORCA Computing 的公司新闻稿,"首创""突破性"等表述以及"12 套系统已部署在全球数据中心"属于公司自述,未经独立验证。)

这是 ProQure 第一阶段中标名单里又一家公司公布细节,但它触及的是光量子路线最根本的一个物理难题:光子彼此之间几乎不发生相互作用。这既是光量子计算的优点,也是它的死穴——优点是光子不容易受环境干扰、可以在室温光纤里传输,天然适合放进数据中心和做网络连接;死穴是量子计算必须有两比特门,也就是让两个量子比特发生受控的相互作用,而光子"不互相理睬",要实现两比特门就得绕很大的弯。如果这个问题能在硬件层面被解决,光量子路线的规模化成本曲线就会大幅改善。

文章指出,ORCA 通过 Innovate UK 执行的 ProQure 计划拿到了 1,180 万英镑合同,用来建造名为 Omura 的系统,这是一台非线性、通用型光量子计算机,将托管在牛津郡 Harwell 的英国国家量子计算中心(NQCC)。项目为期 24 个月,从 2026 年 12 月开始,要开发并演示通往可扩展、容错系统路线图背后的关键组件和系统架构。技术核心在于"非线性":文章说,过去光量子计算做两比特门非常耗资源,而 Omura 会用一种非线性技术让光子直接发生相互作用,使量子门能够按需工作、所需组件大幅减少。这里需要解释一下背景——目前主流的光量子方案大多依赖"线性光学 + 测量",也就是用分束器、相位器和光子探测器,通过测量结果来间接实现门操作,这种门是概率性的,成功率不高,所以需要大量冗余光子和组件来"凑"出一个可靠的门;非线性介质则可以让一个光子的存在改变另一个光子的相位,从而实现确定性的相互作用,这正是 ORCA CEO Richard Murray 说的"Omura 改变了这一点"的含义。

文章还提到 ProQure 的结构:第一阶段 24 个月用于研发,并对技术做独立验证;第一阶段成功的项目可以竞标第二阶段最高 7,500 万英镑的合同。ORCA 这次的合作方包括 NQCC(托管)、爱丁堡大学 EPCC(高性能计算集成)、Riverlane(量子纠错)、Phasecraft(量子算法)和 JIJ(优化软件)。这个联合体的拆法和其他中标者很像:第一是硬件本身,第二是和经典 HPC 的集成,第三是纠错,第四是算法和应用软件,等于把一台量子计算机真正可用所需要的整个软件栈都拉了进来。

个人看法:这一周写过的 ProQure 中标者已经覆盖了几乎所有路线——[Aegiq](2026-12-05-aegiq-secures-14-million-contract-to-develop-quantum-computer-for-uk.md) 同样是光量子,[Infleqtion](2026-12-07-infleqtion-wins-14-million-uk-contract-to-build-1-000-qubit-quantum-computer.md) 是中性原子,[Quantum Motion](2026-12-07-quantum-motion-wins-14-million-uk-contract-for-silicon-quantum-computer.md) 和 [Diraq](2026-12-05-diraq-expands-into-uk-with-14-million-quantum-computing-contract.md) 是硅自旋,[OQC](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md) 和 [Rigetti](2026-12-05-rigetti-wins-uk-quantum-computing-contract-worth-up-to-8-4-million.md) 是超导,[IonQ](2026-12-05-ionq-selected-for-uk-s-proqure-national-quantum-computing-program.md) 是离子阱。英国政府的思路很清楚,Innovate UK 执行主席在稿子里直接说这是"用采购去创造市场",而不是等市场自己出现。从投资角度看,这种多路线并行的采购意味着英国暂时不押单一路线,第二阶段 7,500 万英镑的合同才是真正的筛选点。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,光量子路线卡住的具体瓶颈就是确定性的两比特门,其次是光子源和探测器的效率(光子损耗会直接变成错误)。受益的层次会是:第一层是能拿出确定性光子门的整机公司,ORCA 和 PsiQuantum、Xanadu、Quandela 这些光量子公司走的是不同技术方案,谁先在独立测试平台上证明门保真度谁就有先发优势;第二层是集成光子学的供应链,包括低损耗光波导、单光子探测器和非线性光学材料,这条链和 AI 数据中心正在用的硅光、共封装光学(Coherent、Lumentum 这类公司所在的层)在工艺上有相当多重叠,光量子规模化会和 AI 光互联共享一部分制造能力;第三层是跨路线的软件和纠错层,Riverlane 和 Phasecraft 在多个联合体里同时出现,不押硬件路线。板块上这篇利好量子计算板块,机制是政府采购资金直接投向了光量子最核心的技术瓶颈;同时稿子强调光量子"天然适合数据中心",间接和 AI 基础设施的光互联供应链有联系,但这只是我自己的延展,目前还谈不上对 AI 板块的实质影响。

现在还在非常早的阶段,"非线性光子门"在实验室里有很多方案,但能否做成低损耗、可量产的集成器件是另一回事。值得关注的是 24 个月后 NQCC 的独立验证报告里,Omura 的两比特门保真度和成功率到底是多少,以及 ORCA 能不能进入第二阶段的竞标名单。
