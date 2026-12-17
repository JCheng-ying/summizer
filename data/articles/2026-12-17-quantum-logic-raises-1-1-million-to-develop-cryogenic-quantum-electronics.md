# Quantum Logic Raises €1.1 Million to Develop Cryogenic Quantum Electronics
https://thequantuminsider.com/2026/12/17/quantum-logic-raises-1-1-million-pre-seed-funding/

这是一篇公司新闻稿(原文标注 PRESS RELEASE),产品指标都来自公司自述,未经独立验证。但它点出的问题本身很值得记下来:量子计算正在从"证明 qubit 能工作"转向"把机器造大",而一旦进入工程化阶段,真正卡住扩展的往往不是量子处理器本身,而是处理器周围那一圈看起来很"传统"的东西——制冷、布线和控制电子。如果这个判断成立,量子产业链的价值分布会越来越像经典芯片行业:处理器之外,会长出一批专门做零部件的供应商。

文章指出,Quantum Logic 是一家无晶圆厂(fabless)的低温射频电子公司,刚完成 110 万欧元(约 120 万美元)的 pre-seed 融资,投资方包括 Constructor Capital、Choi 家族办公室、QAI Ventures、Graduate Ventures 和 BCGrowth Equity,资金用于扩充团队、做出概念验证样机并开始和首批客户合作。

文章把瓶颈讲得很具体。超导量子计算机运行在只比绝对零度高一点点的稀释制冷机里,而今天几乎每一个 qubit 都需要一根自己的线缆,从室温电子设备一路拉进制冷机。这里的问题可以拆成三层:第一是热,每根线缆都会把热量带进一个本来制冷功率就极其有限的系统;第二是空间,制冷机内部空间稀缺,线缆本身就占位置;第三是成本,文章引用了一篇 2025 年 12 月、包括 John Martinis 在内的研究者的论文,在用现成仪器搭建的早期系统里,光控制电子一项就约每个 qubit 5 万美元,布线和制冷还要另算。而按文章引用的 2026 年 1 月一篇综述,真正有用的纠错量子计算机需要几十万到一百万个物理 qubit。Quantum Logic 自己的说法是,要走到几十万 qubit,每 qubit 成本必须下降一个数量级。

它的解法是"多路复用":在室温端把很多控制信号合并到一根线上送下去,再在制冷机内部、靠近 qubit 的地方拆分出来。第一款产品是一个正在开发中的低温解复用器(demultiplexer),目标是一根线顶 100 根用。因为元件用超导电路制造,公司预期在制冷机内产生的热量比现有方案低 100 到 1000 倍。作为 fabless 公司,它只做设计,交给现有的半导体代工厂生产来压成本。这个思路其实就是经典电子里最基本的时分/频分复用,只是把它搬到了 mK 温区,难点不在概念而在"在极低温下几乎不发热地完成信号分配"。

同一天 The Quantum Insider 还有一条相关消息:做 4K 低温 CMOS 控制与读出电子(QELVIN 系统)的 Qifrost 请来了自旋量子比特的奠基人之一 Daniel Loss 担任科学顾问。两件事放在一起看,方向完全一致——把控制电子往制冷机里面推,只是 Qifrost 走的是 4K 温区的 cryo-CMOS,而 Quantum Logic 走的是更靠近 qubit 的超导电路。

个人看法:这篇和之前几篇是一条线上的。和 [Rhonexum 发布 cryo-CMOS 开关矩阵](2026-12-09-rhonexum-launches-cryo-cmos-switch-matrix-for-quantum-computers.md) 那篇解决的是同一个"每个 qubit 一根线"的问题;和 [SQC 与 Maybell 合作低温制冷基础设施](2026-12-16-sqc-partners-with-maybell-quantum-on-cryogenic-cooling-infrastructure.md)、[Photonic 与 Maybell 做可扩展制冷](2026-12-07-photonic-inc-and-maybell-target-scalable-cooling-for-distributed-quantum-computi.md) 那几篇一起看,会发现量子扩展的瓶颈在"制冷功率 × 布线热负载"这个乘积上:制冷公司在把分母做大,低温电子公司在把分子做小。另外 QAI Ventures 合伙人在原文里那句"很多价值会在量子处理器周围的供应链里被创造出来",和 [Guest Post: Six Layers, Six Gaps](2026-12-05-guest-post-six-layers-six-gaps-where-quantum-computing-stands-today.md) 那种分层看量子产业的框架也是呼应的。

按"先找瓶颈,再找解决瓶颈的那一层"来拆,对量子计算板块的意义在于:当前卡住超导路线扩展的具体瓶颈是控制信号的布线热负载和每 qubit 控制成本,所以受益的层次会是:第一层是制冷平台本身,Bluefors、Maybell 这类稀释制冷机厂商,无论控制电子怎么演进,制冷机都是刚需;第二层是控制与读出电子,包括 Quantum Machines、Zurich Instruments、Qblox 这类室温控制系统,以及 Quantum Logic、Qifrost、Rhonexum 这类试图把控制下沉到低温的公司——这一层是真正在"解决瓶颈"的,但也最可能被技术路线的变化改写;第三层是代工,fabless 模式意味着最终还是要靠能做超导电路和低温 CMOS 的产线,这对拥有超导工艺线的代工厂是一点增量。需要注意的是,这个瓶颈主要属于超导(以及部分硅自旋)路线,中性原子和离子阱路线的布线问题形态完全不同,所以它不是整个量子计算板块的普适利好,而是对超导路线能否扩展到十万级 qubit 的一个关键变量。

现在 Quantum Logic 只是 110 万欧元的 pre-seed、产品还在开发,离进入任何一家量子计算机厂商的整机还早得很,只能观望。值得跟踪的是它的概念验证样机能不能在真实制冷机里给出发热和串扰数据,以及有没有超导路线的整机厂(IBM、Rigetti、IQM 之类)公开采用这类低温复用方案。
