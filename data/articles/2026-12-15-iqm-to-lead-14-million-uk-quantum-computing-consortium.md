# IQM to Lead £14 Million UK Quantum Computing Consortium
https://thequantuminsider.com/2026/12/15/iqm-lead-14-million-uk-quantum-consortium/

(说明:原文是 IQM 的公司新闻稿,利益相关,"全球超导量子计算机领导者"等表述属于公司自述,未经独立验证。)

这篇文章是英国 ProQure 计划第一阶段的又一个中标者,但它和前面几篇有一个结构上的不同:之前 [Aegiq](2026-12-05-aegiq-secures-14-million-contract-to-develop-quantum-computer-for-uk.md)、[OQC](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md)、[Quantinuum](2026-12-06-uk-government-selects-quantinuum-to-advance-fault-tolerant-quantum-computing.md) 基本都是一家公司拿一份合同,而 IQM 这一份是以联合体的形式拿下的,而且联合体里的成员几乎就是一张超导量子计算机的"拆解图"。它背后的命题是:量子计算机从实验室原型走向可交付产品时,真正难的已经不是某一个量子比特做得多好,而是整条技术栈能不能被一群专业公司分工拼起来——如果这种拼法成立,量子计算的价值链会越来越像今天的 AI 服务器,而不是一家公司包办一切。

文章指出,IQM 被选中领导 ProQure 第一阶段下的 FabriQ 联合体,第一阶段合同总额约 1400 万英镑(含增值税),按各成员实际承担的工作量分配,合同期两年。联合体要交付的是一台可编程的 150 量子比特超导量子计算测试平台,能够探索量子纠错,基于 IQM 自己的处理器架构和纠错码方案,部署在英国国家超算中心 EPCC,由英国国家量子计算中心(NQCC)做独立评估。第一阶段表现好的项目可以申请第二阶段合同,单个最高 7500 万英镑(含增值税)。此外 IQM 计划 2027 年在爱丁堡建一个专注于量子纠错的研发中心,先招一批技术专家。

真正值得细看的是分工。文章列出的成员可以拆成五层:第一是量子处理器本身,由 IQM 负责;第二是控制电子学,由 Zurich Instruments 提供控制电子设备并负责集成,SemiQon 贡献低温电子学;第三是纠错,Riverlane 提供纠错技术,爱丁堡大学负责 QLDPC 码的工程实现;第四是经典算力集成,HPE 负责把 HPC 和量子处理器打通,EPCC 负责测试平台的托管和运行,并把它接进自己的超算基础设施;第五是应用,QMatter 用它的"量子压缩"技术做生命科学和材料科学方向,QMill 做抗量子密码和工业优化方向。换句话说,一台"能做纠错实验的量子计算机",在这份合同里被拆成了芯片、低温与控制电子、解码与纠错码、超算集成、应用软件五个环节,每一个环节都由专门的公司或机构承担。

这里面 QLDPC 码值得多说一句。传统的表面码(surface code)要用大量物理比特去保护一个逻辑比特,而 QLDPC(量子低密度奇偶校验码)的思路是用更少的物理比特编码更多逻辑比特,代价是需要比二维近邻更复杂的连接方式,对芯片布线和解码器都提出了更高要求。所以由 IBM 这类厂商推动的这条路线,真正的瓶颈往往落在硬件连接性和实时解码上,这也解释了为什么联合体里既有做码的爱丁堡大学,又有做解码的 Riverlane,还要把 HPE 和超算中心拉进来。

文章里英国商务大臣和 Innovate UK 的表态也值得注意。Innovate UK 执行主席的说法是,这是"战略采购":不等市场自己出现,而是用采购的力量去创造一个市场。这和 [英国 1.4 亿英镑支持 11 家公司](2026-12-05-uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers.md) 那篇的判断是一致的:量子公司未来几年最重要的收入和技术背书,很大一部分来自这种带验收门槛的政府订单。

个人看法:先找瓶颈。今天超导路线卡住的地方,已经不是"能不能做出 100 多个比特",而是三件事:第一是纠错能不能在真实硬件上实时跑起来,这需要解码器足够快;第二是规模扩大后控制线路和低温电子学的布线、发热问题;第三是量子处理器如何和经典 HPC 协同,因为纠错解码本身就需要大量经典算力。FabriQ 联合体的分工几乎就是对着这三个瓶颈配的,所以真正受益的层次会是:第一层仍然是量子处理器厂商本身,IQM 这类有自己晶圆厂的公司拿到了一个可以在独立评估下证明纠错能力的平台,和之前写的 [IQM 在赫尔辛基增发 8250 万欧元](2026-12-08-iqm-raises-eur-82-5-million-in-first-nasdaq-helsinki-share-offering.md) 连起来看,融资和政府订单在同一个月落地,对它的现金跑道是正面信号;第二层是纠错与解码,Riverlane 刚刚 [完成 1.4 亿美元 D 轮](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md),它在 OQC、IQM 等多条硬件路线上都占了位置,有点像"量子计算里的卖铲人";第三层是控制电子与低温电子学,Zurich Instruments、SemiQon,以及原文没有提到但同在这条链上的 Quantum Machines、Qblox、Bluefors 这类公司,无论哪家芯片胜出,它们都卖得出去;第四层是经典 HPC 与 GPU,HPE 在这里负责量子-HPC 集成,和 [Alice & Bob 加入 HPE 牵头的量子扩展联盟](2026-12-03-alice-bob-joins-hpe-led-quantum-scaling-alliance.md) 是同一个方向,再加上 [NVIDIA 把纠错解码提速近 14 倍](2026-12-01-nvidia-reports-nearly-14-fold-speedup-in-quantum-error-correction-decoding.md) 那篇,能看出纠错越往前走,对经典算力的依赖反而越重,所以这也间接利好 AI 板块的算力基础设施层,而不仅仅是量子计算板块。

但也要克制。1400 万英镑由九个成员按工作量分,落到任何一家头上的金额都不大,它的意义主要在于技术背书和进入第二阶段的门票,而不是收入本身。结合 [量子公司可能在 2030 到 2033 年面临资金缺口](2026-12-14-of-runways-and-roadmaps-quantum-computing-companies-could-face-funding-gap-betwe.md) 那篇来看,这类政府采购能不能真正接上商业收入,还要再观察。值得跟踪的信号是两年后 NQCC 的独立评估结果,以及 FabriQ 能否拿到最高 7500 万英镑的第二阶段合同——如果第二阶段的名单开始明显收窄,哪条路线、哪种分工模式留下来,会比今天的中标新闻更说明问题。
