# Infleqtion Wins £14 Million UK Contract to Build 1,000-Qubit Quantum Computer
https://thequantuminsider.com/2026/12/07/uk-awards-infleqtion-14-million-contract-1000-qubit-quantum-computer/

(说明:原文是 Infleqtion 的公司新闻稿,"全球量子计算领导者"等表述和技术指标属于公司自述,未经独立验证。)

和今天的 [Quantum Motion 中标稿](2026-12-07-quantum-motion-wins-14-million-uk-contract-for-silicon-quantum-computer.md)一样,这也是英国 ProQure 第一阶段的一份 1,400 万英镑合同,但它讲的是另一条路线:中性原子。放在一起读,这篇背后的命题是,量子计算的竞争正在从"谁的物理比特多"转向"谁能最快把物理比特变成可纠错的逻辑比特"。原文里最关键的词不是"1,000 比特",而是"双物种"和"更快的纠错"。

文章指出,Infleqtion(NYSE: INFQ)获得 Innovate UK 约 1,400 万英镑(约 1,820 万美元)的第一阶段合同,要在英国建造下一代 Sqale 中性原子量子计算机,设计目标是 1,000 个物理比特,并率先采用"双物种"(dual-species)方案来实现更快的纠错。所谓双物种,是在同一个阵列里用两种不同的原子:一种用来存储计算数据,另一种专门用作辅助比特去测量错误,两者对激光的响应频率不同,测量辅助比特时不容易干扰数据比特,这正是在计算运行中途反复做纠错测量所需要的能力。文章还提到几个背景:Infleqtion 已经向 NQCC 交付了英国第一台有 100 个物理比特的可运行量子计算机,这次是同一个英国团队建造它的继任者;Sqale 也用在日本的 Shunkai 量子计算机里;NVIDIA 选择 Sqale 作为其加速量子研究中心(NVAQC)的第一台中性原子计算机,和 NVIDIA GPU 搭配使用;它还签约在伊利诺伊量子与微电子园区部署 Sqale,计划 2027 年交付。技术进展方面,2024 年 Infleqtion 用逻辑比特和 NVIDIA CUDA-Q 模拟材料中电子的行为,2026 年 9 月宣布用 80 个物理比特纠缠了 30 个逻辑比特。

这份合同的分工很具体。第一是硬件扩展:Infleqtion 的顾问、斯特拉斯克莱德大学的 Jonathan Pritchard 团队开发激光模块,帮助中性原子平台扩展规模;第二是纠错:爱丁堡大学量子软件实验室的 Joschka Roffe 和 Riverlane 合作开发新的纠错方法,Riverlane 会把它的实时纠错系统 Deltaflow 和 Sqale 的控制系统集成,做到在计算运行时检测、解码和纠正错误;第三是应用:斯特拉斯克莱德的 Viv Kendon 和国家物理实验室(NPL)的 Ivan Rungger 与 Phasecraft 合作做材料科学应用;第四是和经典算力的连接:EPCC 的 Oliver Brown 研究如何把这台机器接入现有的高性能计算机。文章还提到,Infleqtion 今年早些时候宣布在牛津科技园建量子创新中心,扩大英国研发和制造产能;后续能否拿到 ProQure 的后续开发合同,取决于它能否达到技术和商业要求,而整个项目的结果将影响英国 2030 年以后最高 10 亿英镑的大规模量子计算机采购。

个人看法:这篇最值得关注的是 Riverlane。之前写过 [Riverlane 完成 1.4 亿美元 D 轮融资](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md),在 [英国 ProQure 总公告那篇](2026-12-05-uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers.md)里我也把它列为"不需要押对路线的横向供应商"。今天这篇又一次证实了这个判断:纠错解码这一层正在变成各家硬件商都绕不开的公共基础设施。另一个线索是 NVIDIA——它在 Infleqtion 的叙事里出现了三次(NVAQC、CUDA-Q、ProQure 合作伙伴),和之前写的 [NVIDIA 量子纠错解码提速近 14 倍](2026-12-01-nvidia-reports-nearly-14-fold-speedup-in-quantum-error-correction-decoding.md)、[Quantinuum 实时 GPU 解码](2026-12-02-quantinuum-demonstrates-real-time-gpu-decoding-during-quantum-computation.md) 连起来看,NVIDIA 的策略很明确:不造量子芯片,但让所有量子计算机都通过 GPU 做解码和混合计算。

先找瓶颈:中性原子路线的比特数量已经不是主要瓶颈(几百到上千个原子阵列已经有多家做到),真正的瓶颈是纠错的速度——中性原子的门操作和测量比超导慢,纠错循环一慢,逻辑比特就撑不了深度计算。双物种方案和 Riverlane 的实时解码都是对着这个瓶颈去的。所以受益的层次会是:第一层是能把纠错循环真正跑快的整机商,Infleqtion 和 [QuEra](2026-11-23-quera-joins-12-million-doe-project-on-ai-designed-quantum-error-correction.md)、Pasqal、Atom Computing 是同一赛道的直接竞争者;第二层是纠错解码层,包括 Riverlane 这样的专业解码公司,以及提供 GPU 和 CUDA-Q 的 NVIDIA;第三层是激光和光学器件,中性原子平台的规模化非常依赖高功率、高稳定度激光器和光学调制器件,斯特拉斯克莱德团队开发激光模块就是这个环节,上市公司里 Coherent、IPG Photonics、Thorlabs(非上市)这类激光与光学供应商处在这条链上。板块上这篇利好量子计算板块,机制是政府订单加上一套明确的纠错技术路线;同时利好 AI 板块里的算力层,因为量子纠错解码和量子-HPC 混合计算都在给 GPU 增加一个新的需求场景,不过这部分体量现在还很小。

现在还只是第一阶段,1,000 个物理比特是设计目标而不是交付结果。值得跟踪的是两件事:Infleqtion 2027 年在伊利诺伊的交付能不能按时完成,以及 ProQure 阶段评估时它能否公布"双物种 + 实时解码"下的逻辑错误率数据——这个数字比比特数更能说明这条路线离实用还有多远。
