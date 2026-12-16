# Sparrow Quantum to Lead New Photonic Quantum Test Centre
https://thequantuminsider.com/2026/12/16/denmark-photonic-quantum-test-centre-copenhagen/

先说明:这篇是新闻稿,牵头方 Sparrow Quantum 本身就是利益相关方,文中"欧洲光量子硬件供应链已经成熟"之类的判断是公司和资助方的说法,应按未经独立验证处理。但这件事背后的命题值得认真看:当一个硬件行业开始集资建"公共测试与集成中心",通常意味着它的瓶颈已经从"单个器件能不能做出来"转移到了"不同厂商的器件能不能可靠地拼在一起"。半导体行业在标准化测试和封装环节走过同样的路,光量子现在似乎走到了这一步。

文章指出,Sparrow Quantum 将牵头一个联合体,在哥本哈根建立 OPTIC(Open Photonic Quantum Test and Integration Centre),为企业提供共享设施,用来测试和验证光量子元器件,并评估它们组合进系统之后的整体表现。项目总预算 7,975 万丹麦克朗(约 1,070 万欧元),其中 3,890 万丹麦克朗(约 520 万欧元)来自丹麦创新基金(Innovation Fund Denmark)。计划 2027 年开工、2029 年开放。文章的核心论点是:光量子计算机和光量子网络依赖许多不同供应商的部件,很多公司花了多年时间和大量投入去打磨单个元件,但随着单个元件进步,"它们放在一起能不能工作"变得越来越重要,而目前缺少一个中立的地方去做这件事。

联合体的分工本身就是一张光量子产业链的拆解图。第一是光源,Sparrow Quantum 负责确定性和纠缠光子源技术、系统集成,并负责建设和运营中心;第二是探测,荷兰的 Single Quantum 提供单光子探测技术;第三是芯片,丹麦的 SiPhotonIC 为首批试运行提供光子集成电路;第四是场地,Symbion 提供场地和基础设施。文章提到,中心开放后企业可以按需申请测试模块,从验证一个光子源、测量探测器效率,到测试多个元件在系统里的协同表现;先由联合体成员作为首批用户做试运行,打磨测试规程,再向更广泛的行业开放。此外,IonQ、Xanadu、Quandela、QuiX Quantum、Welinq、Hamamatsu Photonics、Quantum Machines、imec、根特大学等机构出具了书面支持。IonQ 量子网络方向负责人的表态很能说明需求在哪:量子网络依赖能可靠协同工作的光子元件,OPTIC 能给元件供应商和像 IonQ 这样的系统开发商一个共同测试集成的环境。

个人看法:这篇和 [Sparrow 自旋-光子纠缠那篇](2026-12-02-sparrow-quantum-demonstrates-high-fidelity-spin-photon-entanglement-on-demand.md) 正好是同一家公司的两个侧面。那一篇讲的是"产生"这一段的技术突破,这一篇讲的是把"产生、路由、探测"三段拼起来时的工程瓶颈。按我之前的拆法,光源(Sparrow、[Quandela](2026-12-01-quandela-announced-140-million-funding-round.md))、开关和低损耗波导([Xanadu 与 HyperLight](2026-11-10-xanadu-and-hyperlight-reduce-photonic-switch-loss-to-7-mdb.md))、探测器([QuiX 的近室温探测器](2026-11-17-quix-quantum-and-partners-develop-near-room-temperature-detectors-for-photonic-q.md))各自在进步,但每一家报告的指标都是在自己的实验条件下测的,放进别人的系统里会不会打折扣没人知道。这就是现在的瓶颈:缺的不是更好的单件,而是一套大家都认的测试和认证标准。这和 [芬兰光子测试初创 Havuja 拿到种子轮](2026-12-10-finnish-photonics-testing-startup-havuja-raises-3-million-in-seed-funding.md) 指向的是同一个缺口,只是一个走商业公司路线,一个走政府资助的公共设施路线。

从投资角度看,我会这样分层。第一层是量子计算板块里的测试测量和控制环节,也就是"卖铲子"的那一层:单光子探测器、光子集成电路的晶圆级测试、量子控制系统,文中出现的 Hamamatsu Photonics(上市公司,光电探测器件)和 Quantum Machines(控制系统)都在这个位置,不管最终哪家的光源路线胜出,只要行业开始做标准化的集成测试,这一层的需求都会增加;第二层是光子集成电路代工,SiPhotonIC 和 imec 出现在名单里,说明光量子的规模化最终还是要回到硅光和化合物半导体产线上,这和 [PsiQuantum 与 GlobalFoundries 延长硅光合作](2026-12-09-psiquantum-and-globalfoundries-extend-silicon-photonics-partnership.md) 是同一个逻辑;第三层才是做整机的公司,IonQ 的表态值得注意,它押的是量子网络,而光子元件的互操作性正是量子网络的前提,所以光量子的集成测试其实也在间接服务于离子阱等其他路线的模块化互联。不过要清楚,这个中心的体量只有 1,070 万欧元,2029 年才开放,对任何一家上市公司的收入都谈不上直接影响,更多是一个产业阶段的信号。

现在还太早,只能观望。值得跟踪的是 2027 年开工后有没有更多国际公司以付费用户而不只是"书面支持"的身份加入,以及 OPTIC 的测试规程会不会被欧洲其他光量子项目采纳为事实标准——如果会,说明光量子开始从实验室指标竞赛进入工程化集成阶段。
