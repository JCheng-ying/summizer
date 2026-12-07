# Photonic Inc. and Maybell Target Scalable Cooling for Distributed Quantum Computing
https://thequantuminsider.com/2026/12/07/photonic-maybell-quantum-modular-quantum-cooling/

(说明:这是 Photonic 发布的公司新闻稿,由 The Quantum Insider 转载,文中关于性能和部署前景的说法都是公司自述,没有独立验证的技术指标。)

这条消息本身很小,但它指向量子计算商业化里一个经常被忽略的命题:当量子计算机从"一台装在稀释制冷机里的单体机器"变成"由很多模块联网组成的分布式系统"时,制冷这一层的架构也必须跟着改。量子处理器能不能做大,最后可能不只取决于量子比特本身,而取决于背后那套低温基础设施能不能按模块线性扩张。

文章指出,Photonic 正在和 Maybell Quantum 合作,把 Maybell 的 ColdCloud 低温技术适配到 Photonic 的模块化架构上。Photonic 的路线是从量子比特层面开始就为"原生联网的大容量模块"设计,通过把多个模块连接起来扩展规模;ColdCloud 则是一种模块化的低温方案,把制冷集中产生、再分配给各个独立节点。两家公司把这个思路概括为"分布式算力配分布式冷量"——每增加一个计算模块,制冷基础设施也随之增加,而不是每台机器各配一台独立的制冷机。文章提到双方的技术重点是在 Photonic 架构所需的约 1 K 温度下提供较高的制冷功率,同时保证模块化和数据中心环境下对量子处理器的可维护访问。Maybell 的 CEO 还特别强调了在北美本土设计和制造,把"有韧性的北美供应链"当成卖点。

这里值得拆开看的是"1 K"这个数字。超导量子比特通常需要在约 10 mK 的稀释制冷机里运行,而 Photonic 用的是硅中 T 中心这种自旋-光子接口路线,工作温度要求在 1 K 左右,比超导路线高两个数量级。温度要求一旦放宽,制冷就有可能从"每台机器一台昂贵的稀释制冷机"变成更接近数据中心里集中供冷的工程问题。这也解释了为什么这家公司会把"数据中心可部署"放在叙事的核心。

个人看法:量子计算的瓶颈正在从"能不能做出高质量比特"慢慢移向"能不能把系统工程化地塞进数据中心"。目前来看,量子计算机进入数据中心有三种方式:第一是像 Diraq 那样直接把单体系统部署进商业数据中心(和之前写过的[Diraq 在商业数据中心部署硅自旋量子计算机](2026-11-09-diraq-deploys-silicon-spin-quantum-computer-inside-a-commercial-data-center.md)是同一个方向);第二是像 IBM、NVIDIA、Fermilab 那样做模块化平台,靠互联扩展规模([IBM、NVIDIA 和 Fermilab 的模块化量子平台](2026-11-16-ibm-nvidia-and-fermilab-plan-modular-quantum-computing-platform.md));第三就是这篇里的思路,连同制冷基础设施本身一起模块化、分布化。先找瓶颈:对模块化路线来说,卡住的是低温系统的扩展成本和供应链——这一点在之前[美国量子雄心面临供应链考验](2026-11-13-u-s-quantum-ambitions-face-a-supply-chain-test-policy-analysts-warn.md)里已经被政策分析人士点出来过,DOE 也在[征集低温与量子超算测试平台的意见](2026-11-17-doe-seeks-input-on-cryogenic-and-quantum-supercomputing-testbeds.md)。

所以从量子计算板块看,受益的层次会是:第一层是低温与制冷设备,包括 Maybell 这类新进入者,也包括 Bluefors、Oxford Instruments 这些传统稀释制冷机厂商,如果模块化低温成为标配,这一层的需求是跟着量子比特数量线性增长的;第二层是光子互联和量子网络器件,因为分布式架构的前提是模块之间能高保真地传递纠缠;第三层才是量子计算整机公司本身。这个判断利好量子计算板块中"卖铲子"的基础设施层,但需要注意这是公司新闻稿,没有给出任何制冷功率数字或交付时间表。现在还只是合作研发阶段,值得关注的是后续有没有公开 ColdCloud 在 1 K 下的实际制冷功率,以及 Photonic 第一套多模块系统在哪个数据中心落地。
