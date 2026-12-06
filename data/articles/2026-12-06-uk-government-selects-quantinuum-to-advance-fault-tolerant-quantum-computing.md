# UK Government Selects Quantinuum to Advance Fault-Tolerant Quantum Computing
https://thequantuminsider.com/2026/12/06/uk-government-selects-quantinuum-to-advance-fault-tolerant-quantum-computing/

(说明:原文是 Quantinuum 的公司新闻稿,"世界上最精确的量子计算机"等表述属于公司自我表述,未经独立验证;新闻稿也没有披露合同金额。)

这是 ProQure 中标名单里又补上的一块,而且是很关键的一块。昨天写过的 [ProQure 总公告](2026-12-05-uk-backs-11-firms-with-140-million-to-build-and-test-quantum-computers.md)、[IonQ](2026-12-05-ionq-selected-for-uk-s-proqure-national-quantum-computing-program.md) 和 [OQC](2026-12-05-oqc-wins-proqure-contract-to-test-quantum-error-correction-and-algorithms.md) 几篇,讨论的都是"英国用分阶段采购来筛选量子路线"。Quantinuum 这一份的特别之处在于,它的项目目标从一开始就被写成"通往大规模容错量子计算机的第一步",而且不是一家公司单干,而是把整机、互联和纠错三层拼在一起投标。这背后的命题是:容错量子计算到底是一台机器的问题,还是一条供应链的问题。如果是后者,那么以后能拿到大订单的可能不是单个硬件厂商,而是一个分工明确的联合体。

文章指出,英国政府在 ProQure 计划下授予 Quantinuum 一份合同,建设一个量子计算开发平台,作为未来在英国本土建造大规模容错量子计算机的第一步,属于英国政府最高 20 亿英镑量子技术承诺的一部分。这个开发平台是一个测试床,基于驱动 Quantinuum 商用系统(包括 Helios)的离子阱架构。项目由三家公司共同交付:第一是 Quantinuum 自己,提供离子阱硬件和多代商用系统的工程经验;第二是 Nu Quantum,新闻稿称它是 Quantinuum 的"scale-out(横向扩展)技术提供商",这家 2018 年从剑桥大学分拆出来的公司做的是把分散的量子处理核心连接起来的量子网络单元;第三是 Riverlane,负责在 Quantinuum 的离子阱系统上跑纠错实验,并把自己的开源 Deltakit 平台接入 Quantinuum 的工具链。文章还提到,Quantinuum 目前在伦敦、剑桥和牛津有 200 多名员工,计划扩大英国研发;ProQure 由 Innovate UK 与国家量子计算中心(NQCC)合作执行。此外,Quantinuum 的机器已经通过 UKRI 的 Hartree Centre 向英国企业开放,Rolls-Royce、HSBC 和 bp 都曾在工业设计仿真、加密和能源领域与它合作过用例。

几位发言人的表态值得对照着读。商务大臣 Jonathan Reynolds 重复的依然是"再工业化"的说法,和 IonQ、Diraq 那几篇里的原话几乎一样;Innovate UK 执行主席则把 ProQure 说成"战略采购":不是等市场出现,而是用采购去创造市场。Riverlane 创始人的说法最直接——量子纠错是通往实用规模量子计算的唯一路径。这句话当然有立场,Riverlane 本身就是卖纠错的,但它和这份合同的设计是一致的:测试床的核心任务不是堆比特数,而是在真实硬件上跑纠错实验。

个人看法:先找瓶颈。离子阱路线的强项是保真度和全连接,短板一直是规模——单个离子阱能稳定囚禁和操控的离子数量有上限,再往上走就必须把多个模块连起来。所以对 Quantinuum 来说,通往容错的瓶颈其实有两个:第一是模块之间怎么高保真地互联,这正是 Nu Quantum 要解决的;第二是逻辑比特怎么在实时解码下稳定运行,这是 Riverlane 的领域,也和前几天写的 [Quantinuum 用 GPU 做实时解码](2026-12-02-quantinuum-demonstrates-real-time-gpu-decoding-during-quantum-computation.md) 是同一条线。换句话说,这份合同把"规模化"这件事拆成了互联和纠错两块,分别交给了专门的公司。这和昨天 IonQ 的 OCTET 形成了一个有意思的对比:同样是离子阱,IonQ 的方案是在一台机器里做到 256 比特全连接,Quantinuum 这边则明确把横向扩展的互联作为一个独立环节拿出来。哪种思路先在 NQCC 的测评里站住,会是 ProQure 第二阶段最值得看的对照。

按"谁在解决瓶颈"来拆受益层次:第一层是整机厂商,Quantinuum 本身已经是上市公司(新闻稿写的是 Nasdaq: QNT),对它来说这份合同的意义更多是背书——新闻稿连金额都没写,和 [三季度上调收入指引那篇](2026-11-05-quantinuum-raises-revenue-outlook-after-landing-its-largest-cloud-agreement.md) 里的大额云合同相比,财务上不是一个量级;第二层是被多家整机厂共用的"横向"供应商,Riverlane 在 ProQure 里反复出现,[刚完成 1.4 亿美元 D 轮](2026-11-30-riverlane-raises-140-million-in-series-d-funding.md),它不需要押对哪条硬件路线,这一层的确定性反而比整机厂高;Nu Quantum 这类量子网络公司也属于这一层,只是目前还没上市;第三层是解码所需的经典算力,实时纠错越往大规模走,对低延迟 GPU/FPGA 解码的需求越大,NVIDIA 这类公司在量子纠错里扮演的是"卖铲子"的角色。板块上,这篇利好量子计算板块,机制是政府采购直接为"容错"这个最难的环节付费,而不是为一台展示机付费;它和 AI 板块的联系只在解码算力这一层,目前还太薄,不单独算作 AI 利好。

不过现在还早。这只是第一阶段的测试床,金额未披露,离"英国本土的大规模容错量子计算机"还隔着第二阶段和 2030 年以后的采购。值得跟踪的是这个测试床上第一批公开的纠错实验结果,尤其是跨模块互联之后逻辑错误率能不能继续下降——如果能,离子阱的规模化瓶颈就有了一条看得见的路;如果不能,"联合体投标"也只是把问题分摊给了更多公司。
