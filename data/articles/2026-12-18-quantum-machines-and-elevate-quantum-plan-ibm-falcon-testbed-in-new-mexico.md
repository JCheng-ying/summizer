# Quantum Machines and Elevate Quantum Plan IBM Falcon Testbed in New Mexico
https://thequantuminsider.com/2026/12/18/quantum-machines-elevate-quantum-ibm-chip-testbed-new-mexico/

(说明:原文是 Quantum Machines 与 Elevate Quantum 的联合新闻稿,属于公司自我宣传,其中"服务全球过半量子计算公司""全美最成熟的量子 Tech Hub"等表述均出自发布方,未经独立验证。)

这篇新闻稿背后真正的命题是:量子计算的"全栈"正在开始被拆开。过去 IBM、Google 这类超导路线的大厂基本都是垂直一体化的——芯片、稀释制冷、控制电子学、校准软件、云接入全由自己做,外部厂商很难在真实的商用芯片上验证自己的零部件。如果"控制层"可以变成一个开放的、可替换的层,那量子计算的供应链就会更像经典计算:芯片是一层,控制电子学是一层,线缆、放大器、软件又是各自独立的一层,每一层都可以有专业供应商竞争。

文章指出,Quantum Machines 与联邦资助的山地西部量子 Tech Hub Elevate Quantum 将在新墨西哥州阿尔伯克基建设一个开放式量子测试平台,把一颗 27 量子比特的 IBM Quantum Falcon 芯片接到 Quantum Machines 的控制系统上,计划 2027 年 1 月开始提供商业测试服务,由 Elevate Quantum 托管和运营。文章强调这是第一次由第三方控制电子学来驱动 IBM 的量子芯片,而这颗 Falcon 芯片已于 2024 年退出 IBM 的公共访问。平台的定位是"open box",让初创公司、研究者和产业伙伴在一颗真实的超导芯片上测试和表征放大器、布线、控制元件以及脉冲级的软件集成,同时承担量子工程师和技术人员的培训。文章还提到 IBM 本身是 Elevate Quantum 的成员,双方已在劳动力培训上合作,而 Quantum Machines 此前已经为 Elevate Quantum 的低温测试实验室提供控制栈。

把这件事拆开看,其实是在解决三个不同的问题。第一是零部件验证的问题:做低温放大器、同轴线缆、滤波器或者控制芯片的供应商,过去很难拿到一颗"工业级"的芯片做系统级测试,只能用自家的测试样片,结果的说服力有限;第二是控制层的可移植性问题:Quantum Machines 想证明它的控制硬件和脉冲级软件不依赖某一家的芯片设计,能在完全不同的量子和经典硬件上跑通,这是它作为"量子界的通用控制供应商"最核心的卖点;第三是人才问题:量子系统越大,需要的不只是物理学博士,还有大量能动手接线、校准、排查故障的工程师和技术员,而这类人才只能在真实设备上训练出来。

个人看法:这和之前写过的 [Quantum Machines 推出 Quanta 自主校准 AI 系统](2026-12-08-quantum-machines-launches-quanta-ai-system-for-autonomous-quantum-processor-cali.md) 是一条线——Quantum Machines 的战略一直是把自己定位成"不造芯片、只做控制层"的卖铲子公司,这次能驱动 IBM 的芯片,相当于拿到了一张最有分量的兼容性证书。同时它也呼应了 [DOE 征集低温与量子超算测试平台意见](2026-11-17-doe-seeks-input-on-cryogenic-and-quantum-supercomputing-testbeds.md) 和 [美国量子供应链面临考验](2026-11-13-u-s-quantum-ambitions-face-a-supply-chain-test-policy-analysts-warn.md) 两篇里反复出现的判断:美国量子产业当下卡住的瓶颈并不完全在量子比特数量上,而在于供应链上一大批小零部件(低温电子学、线缆、放大器、制冷)缺乏测试和规模化能力。新墨西哥州本周还刚刚和 Microsoft 宣布了量子合作([New Mexico 与 Microsoft 的量子合作](2026-12-15-new-mexico-microsoft-announce-strategic-quantum-collaboration.md)),山地西部正在用公共资金把自己堆成一个区域性量子产业集群。

从量子计算板块的投资角度看,先找瓶颈:瓶颈是"零部件供应商没有真实芯片可测、控制层被大厂锁死、工程人才不足"。解决这个瓶颈的那一层,受益的层次会是:第一层是独立控制电子学厂商,Quantum Machines 是最直接的(仍为私有公司),同类的还有 Qblox、Zurich Instruments 这类做控制和测量仪器的公司;第二层是低温与微波零部件供应商,比如做稀释制冷机的 Bluefors、Maybell,做低温放大器和线缆的各类小厂,它们是这类测试平台最主要的"客户",也是测试平台存在的意义;第三层是 IBM 自己——一颗已退役的 Falcon 芯片对它几乎没有成本,但换来的是第三方生态围绕 IBM 的芯片架构做开发,这和它 [十年内 300 亿美元量子营收潜力的预期](2026-12-10-ibm-projects-annual-revenue-potential-of-30-billion-within-a-decade.md) 里强调的生态打法是一致的。需要克制的是,27 比特的 Falcon 是几代以前的芯片,这个平台的价值在于"开放"本身,而不是算力;它对上市量子公司的直接业绩影响很小。

真正值得跟踪的信号是:IBM 会不会把这种"开放第三方控制"的做法推广到更新一代的 Heron 或 Nighthawk 芯片上。如果会,那说明超导量子的产业结构真的在从垂直一体化走向分层分工;如果只停留在退役芯片上,那这更像是一次友好的生态示好,还在观望阶段。
