# memQ Selects Infleqtion Technology for Quantum Networking Interoperability Testbed
https://thequantuminsider.com/2026/12/09/memq-selects-infleqtion-technology-quantum-networking-testbed/

先说明利益相关:这是 memQ 发布的新闻稿,The Quantum Insider 原样转载,关于"行业领先""中性原子是领先路线"这类判断都是公司自述。但这条新闻触及量子计算一个越来越清楚的命题:单台量子计算机的比特数终究有物理上限,真正走向大规模的路径很可能是"把多台中小型量子计算机联网",也就是模块化和分布式量子计算。如果这条路成立,量子网络就不再是一个独立的通信赛道,而是量子计算扩展规模的必经层。

文章指出,memQ 选择了 Infleqtion 的磁光阱(MOT)技术作为其量子网络互操作性与验证测试平台的首个量子比特平台。磁光阱是用激光和磁场把中性原子冷却并囚禁起来的装置,是中性原子量子计算机的基础物理组件。这个测试平台安装在 memQ 位于芝加哥 Hyde Park Labs 的总部,会把 Infleqtion 的中性原子硬件和 memQ 的 xQNA 技术结合起来,测试量子计算系统之间的连接。memQ 的 CTO Sean Sullivan 称,他们需要一个量子计算"沙盒"既供自己测试集成,也服务于更大的生态。文章提到,未来会加入更多量子比特模态,把验证扩展到多模态配置,两家公司还计划发表论文公布实验结果。这次选择是在两家此前签订互操作性 MoU 之后的进一步动作;文章还提到 Infleqtion 团队开发过一种名为 Supercheq 的协议,被描述为哈希函数的"不可破解"类比,需要量子计算机和量子网络同时存在才能运行,公司称其不依赖复杂性理论假设就能获得相对经典安全的指数级优势——这一点目前只是公司表述,原文没有给出独立验证。

技术上,量子网络要解决的问题和经典网络很不一样。经典网络可以把信号放大、复制、转发,而量子态不能被复制,一测量就会坍缩,所以把两台量子计算机连起来需要三个环节:第一是把计算比特的量子态转换成能在光纤里传输的光子(量子转导);第二是在传输中保持纠缠不被噪声破坏;第三是在接收端把光子的态再存入另一台机器的比特里。memQ 自称做的是集成量子光子平台,处在第一和第三个环节;而 Infleqtion 提供的是被连接的那一端"计算节点"。这个分工类似经典数据中心里 NVIDIA 卖 GPU、而 Broadcom、Marvell 卖互联芯片——算力和互联是两个独立的生意。

个人看法:这和前两天写的[Infleqtion 拿下英国 1,400 万英镑合同建 1,000 比特量子计算机](2026-12-07-infleqtion-wins-14-million-uk-contract-to-build-1-000-qubit-quantum-computer.md)以及今天的[Infleqtion 与斯特拉斯克莱德合作下一代 Sqale](2026-12-09-infleqtion-partners-with-strathclyde-professor-on-next-generation-sqale-system.md)放在一起看,Infleqtion 正在同时做两件事:一边造整机,一边把 MOT 这样的底层组件卖给别的公司当"标准件"。后者的意义在于,如果量子网络行业需要一个公认的测试基准,谁的硬件被选为基准,谁就在生态里有了话语权。从投资角度,当下量子计算板块的瓶颈是"规模化"——比特数、纠错和互连。受益的层次会是:第一层是能卖出底层组件的硬件公司,包括中性原子路线的 Infleqtion,以及 IonQ 这类同样押注量子网络的公司;第二层是量子互连和转导技术,memQ、[Quantized Technologies](2026-12-01-quantized-technologies-raises-5-5-million-for-quantum-networking.md)这类早期公司在这一层,上市公司里没有纯粹标的;第三层是激光、光学器件和单光子探测器这些上游,不论哪种比特路线胜出都需要它们。这条新闻对量子计算板块是一个小的结构性利好,但规模很小,只是一个实验室测试平台,没有披露投资金额,和[东芝拿下英国量子网络合同](2026-11-08-toshiba-secures-uk-contract-to-develop-quantum-networking-technologies.md)一样都还在验证阶段。

现在还早,值得关注的是两家承诺发表的论文:如果论文能给出中性原子节点与光子之间转换的保真度和速率,那才是判断这条路线可行性的第一个硬数据。
