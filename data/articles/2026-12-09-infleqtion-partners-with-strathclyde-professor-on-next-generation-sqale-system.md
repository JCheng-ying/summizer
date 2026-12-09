# Infleqtion Partners with Strathclyde Professor on Next-Generation Sqale System
https://thequantuminsider.com/2026/12/09/infleqtion-strathclyde-professor-next-generation-sqale-system/

(说明:原文是 Infleqtion 的公司新闻稿,"中性原子量子计算全球领导者"等表述属于公司自述,未经独立验证。)

这篇是两天前 [Infleqtion 拿下 1,400 万英镑 ProQure 合同](2026-12-07-infleqtion-wins-14-million-uk-contract-to-build-1-000-qubit-quantum-computer.md) 的后续,信息量不大,但它点出了中性原子路线下一阶段真正要攻的东西:不是再多放几百个原子,而是把对每一个原子的控制做得更精确。

文章指出,Infleqtion(NYSE: INFQ)宣布与斯特拉斯克莱德大学的 Jonathan Pritchard 教授合作,参与下一代 Sqale 中性原子量子计算平台的研发。Pritchard 2015 年在斯特拉斯克莱德建立了中性原子量子计算组,目前在国家量子计算中心(NQCC)和英国皇家工程院支持下做量子纠错研究。他将和此前向 Harwell 的 NQCC 交付英国第一台可运行 100 比特量子计算机的 Infleqtion 团队一起工作,起点就是 Infleqtion 在 Innovate UK 通过 ProQure 授予的 1,400 万英镑第一阶段合同下正在建造的系统。Infleqtion 英国总经理 Colin Sullivan 的说法是,合作重点是让单个量子比特的控制更精确,并把控制上的突破更快用进下一代 Sqale。文章还提到,随着研发推进,Infleqtion 计划和早期用户一起挑选要在新机器上测试的问题,最早的测试之一是看这台系统能多准确地预测可用于太阳能电池和显示器的材料性质。

需要说明的是,前一篇已经写到 Pritchard 是 Infleqtion 的顾问、他的团队负责为平台扩展开发激光模块,所以这次并不是一个全新的合作方,更像是把已有的分工以"合作伙伴"的形式正式公布。

个人看法:中性原子平台的"精确控制"拆开来看其实是三件事:第一是激光本身,每个原子都靠聚焦光镊囚禁、靠激光脉冲做门操作,激光的功率稳定性、相位噪声和指向精度直接决定单比特和双比特门的保真度;第二是寻址,阵列越大,要在不干扰邻近原子的前提下单独操作某一个原子就越难,这需要声光偏转器、空间光调制器这类光学器件;第三是测量和纠错,前一篇说的"双物种"方案就是为了在计算中途测量辅助比特时不打扰数据比特。按"先找瓶颈"的方法,中性原子的比特数已经不是主要约束,控制精度和纠错速度才是,所以这篇真正对应的受益层还是激光与光学器件(Coherent、IPG Photonics 等),以及纠错解码层(Riverlane、提供 GPU 解码的 NVIDIA),整机商 Infleqtion 则和 QuEra、Pasqal、Atom Computing 在同一赛道竞争。和这几天写的 [OQC](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md)、[Phasecraft](2026-12-07-phasecraft-selected-as-algorithms-partner-for-six-proqure-companies.md) 那几篇放在一起看,英国 ProQure 正在把高校课题组、算法公司和整机商绑进同一个交付周期里,这对量子计算板块是政府订单驱动的利好。至于"预测太阳能电池材料性质"这个应用,它和能源板块的联系目前还只是方向性的,离实际影响材料研发还很远,不值得单独当成能源板块的信号。

现在仍是第一阶段的早期,值得跟踪的信号是 Infleqtion 下一次公布的双比特门保真度和逻辑错误率,比起合作名单,这类数字更能说明"更精确的控制"有没有落地。
