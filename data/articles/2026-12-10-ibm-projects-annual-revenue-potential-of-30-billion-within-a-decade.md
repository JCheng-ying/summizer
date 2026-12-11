# IBM Projects Annual Revenue Potential of $30 Billion Within a Decade
https://thequantuminsider.com/2026/12/10/ibm-showcases-scale-of-its-quantum-business-projects-annual-revenue-potential-of-30-billion-within-a-decade/

（说明：本文主体是 IBM 的新闻稿，营收预测和技术指标是公司口径，未经独立验证；SiliconANGLE 同日也有一篇报道，补充了部分细节，下文一并转述。）

IBM 这次在投资者活动上给量子业务定了一个具体数字，这件事比数字本身更重要：这是第一次有一家大型上市公司把量子计算当成一条可以向华尔街交代营收预期的业务线，而不是研发支出。如果这个预测被市场接受，量子计算板块的估值逻辑会从"押注科学突破"慢慢转向"看订单和交付"。

文章指出，IBM 预计到 2030 年量子业务的年度 book of business 接近 50 亿美元，并在十年内实现每年 300 亿美元的量子营收潜力。SiliconANGLE 的报道补充说明，IBM 口径下的 book of business 是"量子签约额减去已确认收入"，而 300 亿美元的估算结合了 IBM 自己的路线图里程碑，以及一份委托 BCG 做的量子行业专有报告。文章列举了支撑这个预测的几块基础：第一是规模，IBM 称拥有全球最大的量子计算机机群，约 350 家机构在上面跑工作负载，云端机群在线率 97%，每天运行 15 亿个量子电路；第二是硬件路线，目前最强的 Nighthawk r2 处理器有 120 个比特、可以准确完成 7500 次操作，明年的 Nighthawk r3 计划做到 520 个比特、1 万次操作，并把两颗 r3 直接连成超过 1000 比特的系统；第三是投资和并购，5 月宣布未来五年在量子上投入超过 100 亿美元，8 月收购 HRL Laboratories 补上硅自旋比特路线；第四是制造，IBM 设立的量子代工厂 Anderon 拿到了 CHIPS 法案 10 亿美元资助，IBM 再配套 10 亿美元，并在 12 月与 Rigetti 签了制造协议；第五是外部验证，IBM 进入了 DARPA 量子基准计划（QBI）的 Stage C 独立测试阶段。SiliconANGLE 还提到，当天 IBM 股价收跌约 1.8%。

个人看法：这篇基本上把过去一个多月我们读过的 IBM 新闻串成了一张图——[1040 比特 Nighthawk 系统计划](2026-11-11-ibm-plans-1-040-qubit-quantum-system-with-next-generation-nighthawk-processors.md)、[与 ORNL 和 AMD 的纠错协同设计平台](2026-11-05-oak-ridge-national-laboratory-ibm-and-amd-launch-new-co-design-platform-for-quan.md)、[与 Nvidia 和 Fermilab 的模块化平台](2026-11-16-ibm-nvidia-and-fermilab-plan-modular-quantum-computing-platform.md)，以及 [Rigetti 找 Anderon 代工超导芯片](2026-12-07-rigetti-taps-anderon-foundry-to-make-superconducting-quantum-chips.md)。把它们放在一起，IBM 的策略其实是在复制半导体行业的垂直整合：自己做芯片设计、自己做代工、自己做软件（Qiskit）、自己做云服务，再把代工能力卖给同行。

先找瓶颈：量子计算板块现在的瓶颈有两个，一个是技术上的容错（错误率和逻辑比特数），另一个是资本市场上的"没有收入可以估值"。IBM 这次针对的是第二个瓶颈，给出了一个可以被检验的营收路径。受益的层次会是：第一层是 IBM 自己和走同样超导路线、能用上 Anderon 代工的公司（比如 Rigetti）；第二层是量子制造和配套供应链，包括稀释制冷机（Bluefors 这一类）、低温电子、量子晶圆代工，因为 IBM 的 1000 比特级系统需要模块化低温和长程互连；第三层是后量子密码这条相对确定的需求线，文章特意提到 IBM 参与了 NIST 前四个后量子标准中的三个，并已在 z17、Power11、红帽系统里内置，这部分收入不依赖量子计算机真正成熟。另外 Nvidia 和 AMD 都出现在协同设计平台里，说明经典 GPU/CPU 仍然是量子-经典混合计算里绕不开的一层，这对 AI 板块的基础设施逻辑是一个小的佐证。

但 300 亿美元是"营收潜力"而不是营收指引，2030 年 50 亿美元的口径也不是确认收入，市场当天股价下跌也说明投资者并不完全买账。现在还只能观望，值得跟踪的信号是 2027 年 Nighthawk r3 和双芯片 1000 比特系统能不能按时交付，以及 DARPA QBI Stage C 的评估结论。
