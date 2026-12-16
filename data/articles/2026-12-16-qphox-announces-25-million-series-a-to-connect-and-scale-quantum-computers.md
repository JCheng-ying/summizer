# QphoX Announces €25 Million Series A to Connect and Scale Quantum Computers
https://thequantuminsider.com/2026/12/16/qphox-announces-e25-million-series-a-to-connect-and-scale-quantum-computers/

(说明:原文是 QphoX 的公司新闻稿,产品能力和"扩展一个数量级以上"等说法属于公司自述,未经独立验证。)

如果说量子计算的单机路线最终会撞上稀释制冷机的体积和布线上限,那么接下来的问题就是:多台量子计算机能不能像今天的 GPU 集群一样,用光纤连成一台更大的机器。这篇融资新闻背后的命题正是这个——量子计算的扩展瓶颈正在从"比特本身"转移到"比特之间、比特与外界之间的连接"。

文章指出,QphoX 完成 2500 万欧元(约 2900 万美元)A 轮融资,由 Wind Capital 和 Santander Climate Fund 联合领投,imec.xpand 和 Waves Capital 作为新的主要投资方加入,老股东 Ground State Ventures 和欧洲创新理事会(EIC)跟投,其他参与方还包括 Quantonation、High-Tech Gründerfonds、Speedinvest、Paeonia Capital 和 QAI Ventures。公司的核心产品是量子转换器(quantum transducer),把超导量子处理器使用的微波光子转换成光学光子,让量子处理器可以通过普通光纤互相通信。文章提到这项技术已经被 IBM 使用,并通过与 Rigetti Computing 的合作被美国空军研究实验室(AFRL)使用。

这里需要讲清楚为什么这件事难。超导量子比特工作在几 GHz 的微波频段,而光纤通信用的是约 200 THz 的近红外光,两者频率相差约五个数量级。要在不破坏量子态的前提下完成这种转换,转换器本身既要高效率、又要低噪声,还要在毫开尔文温度下工作——任何泵浦光带来的发热都会直接干扰旁边的比特。文章也承认,量子转导被普遍视为这个领域最难的技术挑战之一,但对超导路线和其他几种路线的最终成功是必不可少的环节。

文章还提到 QphoX 的第二条产品线:光学控制(optical control),用光纤代替目前控制量子处理器所用的同轴电缆,公司称可以让单个量子系统的规模扩展一个数量级以上。这个产品已经装进了几家客户的设施,并与低温系统供应商 Bluefors 合作做过演示,预计 2027 年初扩展到多通道应用,之后再扩展到数百、数千通道。同时,QphoX 正在和用户一起尝试在原本相互隔离的量子处理器之间纠缠比特,公司称这在业内是第一次。

个人看法:量子计算机"做大"目前来看有三种方式:1. 单体扩展,在一台稀释制冷机里塞更多比特,瓶颈是布线密度和制冷功率,IBM 的 [1040 比特系统规划](2026-11-11-ibm-plans-1-040-qubit-quantum-system-with-next-generation-nighthawk-processors.md) 已经在逼近这个上限;2. 模块化,在同一台或相邻的低温系统里用微波链路把几块芯片连起来,比如 [IBM、NVIDIA 和 Fermilab 的模块化平台](2026-11-16-ibm-nvidia-and-fermilab-plan-modular-quantum-computing-platform.md);3. 分布式,用光纤在不同低温系统之间传递纠缠,这才需要微波-光转换。QphoX 的两条产品线恰好分别对应第一种和第三种方式的瓶颈:光学控制解决的是单体里同轴线太多、带进太多热量的问题,转换器解决的是跨机互联问题。前者离商业化更近,后者是更长期的期权。

这和之前 [Photonic 与 Maybell 的分布式制冷](2026-12-07-photonic-inc-and-maybell-target-scalable-cooling-for-distributed-quantum-computi.md) 是一条线索的两端:那篇在讲冷量怎么跟着模块分布,这篇在讲信号怎么跨模块传递。先找瓶颈:超导路线今天最实际的工程瓶颈是"进出制冷机的线",每个比特要几根同轴线,数千比特就意味着上万根线和随之而来的热负荷。所以受益的层次会是:第一层是解决布线和互联的器件公司,QphoX 这类转换器/光学控制厂商,以及做低温柔性线缆和低温 CMOS 控制的公司;第二层是低温平台本身,Bluefors、Oxford Instruments、Maybell,因为光学控制最终要集成进它们的制冷机设计里;第三层是光子学供应链,包括 imec 这类研究和代工平台(这次 imec.xpand 参与投资就是一个信号)以及低损耗光纤器件厂商;第四层才是 IBM、Rigetti 这些整机公司,它们是最终买单方。这些都落在量子计算板块里。

现在还早:2500 万欧元对一家硬件公司来说只够撑过下一个产品节点,而"在隔离的 QPU 之间纠缠比特"目前只是公司自述,没有给出纠缠保真度或速率。值得跟踪的信号是 2027 年初多通道光学控制能否按时交付,以及有没有第三方公开跨机纠缠的保真度数据——后者才决定分布式量子计算是不是能从实验走向工程。
