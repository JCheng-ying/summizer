# EQT-Managed Fund Co-Leads planqc’s Series B as it Pushes Toward Industrial Scale
https://thequantuminsider.com/2026/12/03/eqt-managed-fund-co-leads-planqcs-series-b-as-it-pushes-toward-industrial-scale/

(说明:这篇的信息来源是 EQT 官网的投资公告,对 planqc 技术和前景的评价属于投资方表述,未经独立验证。)

这篇融资新闻背后的命题是:欧洲量子硬件公司正在从"靠补贴和早期风投做实验室原型"走向"需要成长期资本去建产线"的阶段,而这一步恰恰是欧洲过去最容易断档的地方。文章指出,EQT 管理的 Scaleup Europe Fund 与 Artal Group(由 Invus 提供顾问服务)、Firgun Ventures 共同领投慕尼黑中性原子量子计算公司 planqc 的 B 轮,资金将用于建设制造产能、扩大与商业伙伴的合作,并向北美和亚洲扩张。需要注意的是,这一轮预计要到 2027 年上半年才完成交割,EQT 没有披露金额,只说交割时再公布细节——所以这更像是一份"领投意向的公开表态",而不是已经到账的钱。

文章给出了 planqc 的融资历史作为参照(来自 The Quantum Insider 数据库):成立于 2022 年,三轮私募累计约 6040 万美元,包括 2022 年 6 月 460 万欧元种子轮(Speedinvest、UVC Partners)、2023 年 2 月 140 万欧元(Apex Ventures、Amadeus Capital Partners),以及 2024 年 7 月由 CATRON Holding 领投的 5000 万欧元 A 轮;另外 2023 年从德国航空航天中心(DLR)拿到一份 2900 万欧元的中性原子量子计算机建造合同。换句话说,在这轮之前,planqc 的钱一半以上来自一轮 A 轮,而最大的单笔"收入"来自政府科研机构的采购合同,这是欧洲量子公司非常典型的资金结构。

技术层面,文章解释了 planqc 路线的三个要点。第一是光晶格(optical lattice):用一张由激光干涉形成的"光栅格"同时囚禁成千上万个中性原子,不需要给每个原子单独配一束激光(对比之下,很多中性原子方案用光镊阵列逐个囚禁原子),EQT 认为这有助于做出更多量子比特的处理器。第二是规模和纠错:与马普量子光学所、慕尼黑大学合作,团队已经演示了超过 10,000 个原子的阵列,以及中性原子平台上的逻辑量子比特——前者说明能排多少原子,后者说明能不能把一份量子信息分散到多个物理比特上加以保护。第三是专利的读出方法:测量量子比特状态既是输出计算结果的方式,也是纠错过程中发现错误的手段,文章称这一设计旨在提升速度、支持规模扩大后的纠错。此外,planqc 把机器设计成可以接入现有数据中心和超算系统,合作方包括 DLR、莱布尼茨超算中心(LRZ)和 SAP。

文章最后提到 EQT 对这笔投资的定位:把它作为欧洲建设并掌控自身计算基础设施的一部分,点名医药、化工、金融服务这些处理敏感数据和专有研究的行业,同时提到国家安全——足够强大的量子计算机可能威胁今天保护数据的部分密码体系。

个人看法:把最近几篇 planqc 的新闻串起来看,路径非常清楚——[11 月 23 日在英国剑桥设点](2026-11-23-planqc-expands-into-the-uk-with-new-cambridge-site.md)扩地理布局,[11 月底和 SAP 扩大合作、计划 2027 年做真实硬件测试](2026-11-29-sap-and-planqc-expand-quantum-computing-partnership-plan-hardware-tests-in-2027.md)打通企业客户入口,现在再用 B 轮去解决"造得出来、造得多"的问题。先找瓶颈:中性原子路线在"能排多少比特"上已经不是最大问题(一万个原子的阵列已经演示过),真正卡住的有三层——第一是工程化和可重复制造,实验室里的光学平台怎么变成能交付、能维护、能放进机房的产品;第二是保真度和纠错开销,逻辑比特演示和"长时间稳定跑有用计算"之间还有很大距离,而读出速度慢一直是中性原子路线的公认短板,所以 planqc 专门强调读出专利并不意外;第三是持续的资金和买家,[Pasqal 第三季度收入下滑](2026-11-08-pasqal-reports-third-quarter-revenue-decline-as-qpu-services-revenue-grows.md)和 [Qubit Pharmaceuticals 宣布关闭](2026-12-02-qubit-pharmaceuticals-to-close-after-six-years-in-quantum-drug-discovery.md)都提醒我们,欧洲量子生态里"收入跟不上融资"的问题很现实。这次 B 轮针对的是第一和第三层,第二层仍然要靠技术本身兑现。

如果按价值链拆,受益的层次会是:第一层是有制造能力和政府/超算客户的中性原子硬件公司,planqc 之外还有 Pasqal、QuEra、Atom Computing、Infleqtion,它们的融资估值会互相参照;第二层是中性原子路线最依赖的上游——高功率、高稳定性激光器、声光/空间光调制器、超高真空腔体和高速相机/探测器,像 TOPTICA、Coherent、Hamamatsu 这类光电公司,以及 [Mitsubishi Electric 刚发布的中性原子 FPGA 控制系统](2026-12-02-mitsubishi-electric-develops-fpga-system-for-neutral-atom-quantum-computers.md)那样的控制电子,"建制造产能"最先变成的就是对这些部件的订单;第三层是量子-超算混合部署的承接方,LRZ 这类超算中心以及 NVIDIA CUDA-Q 一类的混合编程栈。这篇主要利好量子计算板块,机制是成长期资本开始进入欧洲量子硬件的制造环节。和 [欧盟 Quantum Act 与 Sovereign Tech Equity Fund](2026-11-25-european-commission-proposes-quantum-act-and-new-sovereign-tech-equity-fund.md) 放在一起看,EQT 用"技术主权"来定位这笔投资,与政策层面想补的"成长期股权资本缺口"是同一个方向,只是这次的钱来自私募基金管理人。对 AI 板块的联系只是间接的"量子进超算/数据中心",量级很小,不单独计入。

需要克制的是,这一轮没有金额、2027 年上半年才交割,中间存在条款变化甚至流产的可能,而 planqc 目前没有公开的商业收入数据。值得跟踪的信号是交割时披露的金额和估值,以及 planqc 能否在 2027 年交付 DLR 合同对应的机器、并在 SAP 场景里拿出真实硬件上的对比结果。
