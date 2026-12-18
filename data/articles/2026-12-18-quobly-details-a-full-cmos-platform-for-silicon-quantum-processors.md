# Quobly Details a Full CMOS Platform For Silicon Quantum Processors
https://thequantuminsider.com/2026/12/18/quobly-details-a-full-cmos-platform-for-silicon-quantum-processors/

(说明:这篇是 Quobly 发布的新闻稿,介绍的是它与 STMicroelectronics 联合署名的 IEDM 2026 受邀论文,属于公司利益相关方的表述;新闻稿没有给出门保真度、读出保真度等具体指标,相关结论按未经独立验证处理。)

这条新闻背后的命题是:量子计算的扩展瓶颈,正在从"比特本身好不好"转移到"比特和控制它的电子学能不能作为同一颗芯片来设计和制造"。如果硅自旋路线能够把量子比特和经典控制/读出电路放在同一套商用 CMOS 工艺里一起做,那么量子处理器的设计方法就会开始向传统芯片行业靠拢——有工艺、有设计套件(PDK)、有器件模型,工程师按规则画版图,而不是每一颗芯片都是实验室里的手工艺品。

文章指出,这篇论文题为《28FDSOI-Based Qubit/Logic Architecture for Quantum Chip Compatible with 300mm-Fab》,由 Quobly 与 STMicroelectronics 联合署名,合作者还有 CEA-Leti 和 CROMA,由 ST 的 Franck Arnaud 在 IEDM 上报告。论文介绍的是 Quobly 的 QSOI 平台:基于 ST 商用 28nm FD-SOI 工艺,在 300mm 晶圆上制造,是一个用于量子处理器(QPU)设计的完整 CMOS 平台。2026 年 9 月,Quobly 已经在 ST 位于 Crolles 的产线生产的单颗 QSOI 芯片上演示了硅自旋量子计算机的三项基本操作:比特读出、单比特门和双比特门——这正是 [Quobly 入选 PROQCIMA 第二阶段那篇](2026-12-14-quobly-selected-for-phase-2-of-france-s-proqcima-programme.md) 里提到的那组 9 月结果,这次论文是把它背后的平台细节公开了。

平台的具体改造可以拆成三层来看。第一是工艺层:为了让量子点能和 CMOS 逻辑器件一起制造,文章提出在 ST 的 28nm FD-SOI 工艺上做了三处改动——三重栅氧、双接触多晶硅间距,以及一个专门的接触结构,用来形成量子点之间的交换栅(exchange gate)。交换栅控制相邻两个电子自旋之间的交换耦合强度,双比特门就是靠调节它实现的,所以这一处改动直接对应"双比特门能不能在产线器件上做出来"。平台使用的是同位素纯化的硅-28 晶圆,目的是去掉硅-29 核自旋带来的磁噪声,延长自旋相干时间。第二是器件层:论文报告了单比特演示,用片上集成的 RF 天线驱动单个电子自旋,观测到了 Rabi 振荡;同时利用 FD-SOI 特有的背栅偏置(back-bias)提升了读出信号的对比度。这一点是 FD-SOI 相对体硅工艺的独特优势——埋氧层下方的背栅可以额外调节沟道电势,相当于多出一个调节旋钮。第三是设计层:文章指出团队开发了一套专用的低温设计套件(cryogenic design kit),覆盖包括无源器件在内的全部所需器件,并用它设计了一颗集成多路复用比特控制、自旋操控用 RF 天线和读出电路的 QPU 电路。

论文还讨论了下一步的互连问题。文章指出,铜互连中传输的高频信号(包括经片上 RF 天线驱动比特的信号)会产生热量,而比特必须工作在极低温下,超导互连可以限制这部分耗散。按论文的说法,由于 QSOI 是单芯片架构,切换到超导互连时不需要改动电路原理图、版图和器件模型,只需要重新定义互连层的寄生参数;而多芯片架构则需要额外引入混合键合、中介层和硅通孔(TSV)等超导工艺。这其实是在和"量子芯片 + 独立低温 CMOS 控制芯片"的多芯片方案做路线比较。

个人看法:这篇和最近几篇放在一起读,能看出硅自旋/低温电子学这条线上目前大致有三种整合方式:1. 单片集成,比特和控制电路在同一颗芯片、同一套工艺里,Quobly + ST 的 QSOI 就是这一种,优点是互连最短、升级超导互连不用重新设计,缺点是比特工艺和逻辑工艺互相牵制,良率要一起扛;2. 多芯片/封装集成,比特芯片和低温 CMOS 控制芯片分开做再通过先进封装连接,[Quantum Logic 融资做低温量子电子学](2026-12-17-quantum-logic-raises-1-1-million-to-develop-cryogenic-quantum-electronics.md) 和 [Rhonexum 推出低温 CMOS 开关矩阵](2026-12-09-rhonexum-launches-cryo-cmos-switch-matrix-for-quantum-computers.md) 更接近这一侧的零部件供应;3. 保留室温控制、只在制冷机里做最少的电子学,这是目前多数超导和早期系统的做法,扩展性最差。Quobly 赌的是第一种,而它这次公开"设计套件"这件事本身比单个比特指标更重要——有 PDK 才有可能让外部团队在同一平台上设计电路,这才是"像芯片行业一样扩展"的前提。

投资角度,先找瓶颈再找解决瓶颈的那一层。[之前 Quobly 融资那篇](2026-12-08-quobly-raises-additional-25-million-expands-series-a-to-140-million-152-million.md) 我判断硅自旋的瓶颈是大规模制造下的一致性和比特控制;这篇论文针对的是后者里的一个具体约束——控制线数量和低温下的热预算:比特数上去后,每个比特都要从室温拉线到低温是不可能的,只能把多路复用控制做进芯片,而片上电路又会发热。所以解决这个瓶颈的层次会是:第一层仍然是代工产线,STMicroelectronics 这次不仅是制造方,还是论文的报告方,FD-SOI 背栅这类工艺特性被证明对量子读出有用,等于是给 ST 的 FD-SOI 平台增加了一个量子用途的背书,同类的还有 GlobalFoundries 的 22FDX 这类 FD-SOI 平台,而同样走硅自旋路线的 [Diraq](2026-11-09-diraq-deploys-silicon-spin-quantum-computer-inside-a-commercial-data-center.md) 也依赖半导体代工体系;第二层是低温 EDA 和器件建模,这次"低温设计套件"说明低温下的器件模型和 PDK 是刚需,传统 EDA 厂商(Synopsys、Cadence)理论上在这一层,但目前看量子专用的低温模型主要还在 CEA-Leti 这类研究机构手里;第三层是超导互连与低温制冷,论文明确把超导互连作为下一步,这会带动超导薄膜工艺以及稀释制冷机厂商(Bluefors、Oxford Instruments、[Maybell Quantum](2026-12-16-sqc-partners-with-maybell-quantum-on-cryogenic-cooling-infrastructure.md))的需求。因此这篇主要利好量子计算板块,机制是硅自旋路线在"控制电子学与比特单片集成"这个扩展瓶颈上拿出了基于商用 300mm 产线的工艺方案。和上一篇一样,量子业务对 ST 的营收贡献可以忽略,不能当作 ST 的投资理由;Quobly 本身未上市。

现在还早,论文公开的仍是单比特、少比特的演示,没有给出保真度和比特间参数分布。值得跟踪的信号是:QSOI 的低温设计套件会不会对 Quobly 以外的团队开放,以及超导互连版本的芯片什么时候真正流片。
