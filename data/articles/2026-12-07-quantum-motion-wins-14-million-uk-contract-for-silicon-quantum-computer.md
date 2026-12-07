# Quantum Motion Wins £14 Million UK Contract for Silicon Quantum Computer
https://thequantuminsider.com/2026/12/07/quantum-motion-14-million-uk-contract-silicon-quantum-computer/

(说明:原文是 Quantum Motion 的公司新闻稿,"全球硅晶体管量子计算领导者""全球第一台商用全栈硅 CMOS 量子计算机"等表述属于公司自述,未经独立验证。)

这篇是 ProQure 第一阶段中标名单里的又一块拼图。[英国政府的总公告](2026-12-05-uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers.md)里已经点过 Quantum Motion 的名字,这次是公司自己公布了合同细节。它背后真正的命题是:量子计算能不能"搭便车"——不去自己建一条全新的制造链,而是直接借用现成的、价值数千亿美元的半导体 CMOS 产业链去造量子比特。如果这条路走得通,量子计算的规模化瓶颈就会从"物理上能不能做"变成"晶圆厂愿不愿意排产",整个产业的成本曲线会完全不同。

文章指出,Quantum Motion 通过 Innovate UK 的 ProQure 计划拿到了 1,400 万英镑的合同,要在英国国家量子计算中心(NQCC)部署下一代硅自旋量子计算机,这是它在 NQCC 的第二次部署。和它一起组成联合体的是三家英国工业伙伴:Phasecraft、QinetiQ 和 Johnson Matthey,它们会用这台机器开发终端应用和实用基准测试,目标领域是材料发现、下一代电池设计和复杂化学建模,并用这些结果反过来指导未来量子计算机的架构设计。技术上,文章说这台机器延续公司的专有架构,自旋量子比特可以通过"物理穿梭"(shuttling)在芯片上快速移动——也就是不只靠固定位置的近邻耦合,而是把载有量子信息的电子在芯片上搬运到需要交互的位置,这对减少布线、提高连接性很关键。文章还列举了公司过去一年的里程碑:2025 年向 NQCC 交付了全栈硅 CMOS 量子计算机、是唯一进入 DARPA QBI 第二阶段(Stage B)的英国公司、在西班牙圣塞巴斯蒂安和美国马里兰开设办公室,以及今年由 DCVC 和 Kembara 领投的 1.6 亿美元融资。

这里联合体的构成很值得拆开看。第一是 Phasecraft,一家做量子算法的公司,在今天的 [Infleqtion 中标稿](2026-12-07-infleqtion-wins-14-million-uk-contract-to-build-1-000-qubit-quantum-computer.md)里同样出现,负责把"能跑什么"翻译成具体算法;第二是 Johnson Matthey,一家老牌的化学和催化材料公司,它代表的是真正可能付费的工业用户,电池材料和催化剂正是它的本业;第三是 QinetiQ,英国的国防科技公司,代表国防和安全方向的需求。也就是说,这份合同不只是"买一台机器",而是把硬件商、算法商和终端用户绑在了一起做应用验证。

个人看法:ProQure 里硅自旋路线不只 Quantum Motion 一家——[Diraq 在英国拿到同样 1,400 万英镑的合同](2026-12-05-diraq-expands-into-uk-with-14-million-quantum-computing-contract.md),之前也写过 [Diraq 把硅自旋机器放进商业数据中心](2026-11-09-diraq-deploys-silicon-spin-quantum-computer-inside-a-commercial-data-center.md) 和 [Classiq 与 Diraq 的合作](2026-12-01-classiq-and-diraq-partner-on-fault-tolerant-silicon-quantum-computing.md)。目前来看硅自旋路线的价值主张有三点:1. 制造复用,用标准 CMOS 工艺,理论上能在单芯片上做到百万量级比特;2. 尺寸小,单个比特物理尺寸远小于超导和中性原子;3. 能耗和成本低,这也是 CEO 在稿子里反复强调的。但它的瓶颈也很清楚:比特数量目前远小于中性原子和离子阱,而且在极低温下需要大量控制电子学,"能在晶圆上做出很多比特"和"能把这些比特都精确控制住"是两件事。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,硅自旋路线当下卡住的不是制造,而是低温控制和大规模比特的均一性(良率)。受益的层次会是:第一层是能把低温 CMOS 控制芯片和量子芯片集成在一起的整机公司,Quantum Motion 和 Diraq 是直接竞争者,谁先在 ProQure 测试平台上拿出更好的保真度数据谁就更可能进入第二阶段;第二层是代工和设备,如果这条路线最终跑通,真正吃到规模红利的会是愿意为量子芯片开专门工艺的晶圆厂(比如 GlobalFoundries、imec 这类已经在做量子相关工艺的机构)以及低温测试设备商(比如 Bluefors、Oxford Instruments 这类稀释制冷机厂商);第三层是像 Phasecraft 这样的算法公司,它不押硬件路线,同时服务多家中标者。板块上这篇利好量子计算板块,机制是政府采购把硅自旋这条路线放进了和其他路线同台比较的测试平台;同时间接关联能源板块,因为联合体明确把下一代电池设计作为目标应用之一,不过这在现阶段只是应用方向的探索,还谈不上实质利好。

现在还在很早的阶段,1,400 万英镑只是第一阶段的开发资金。值得关注的是 Quantum Motion 在 DARPA QBI 和 ProQure 两条独立评估线上能不能同时晋级,以及 Johnson Matthey 这种真正的工业用户会不会在阶段结束时公开说出"这台机器对我们的电池或催化剂研究有用"——那会比任何比特数都更有说服力。
