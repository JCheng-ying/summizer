# Atom Computing Raises $355 Million in Series D Funding at $5.9 Billion Valuation
https://thequantuminsider.com/2026/12/08/atom-computing-raises-355-million-series-d-5-9-billion-valuation/

(说明:这是 Atom Computing 的公司新闻稿,由 The Quantum Insider 转载,属于利益相关方的自我陈述;稿中"首个 1000 物理 qubit""首台商售逻辑 qubit 量子计算机"等里程碑为公司说法,按未经独立验证处理。)

这篇新闻稿背后更大的命题是:量子计算的融资逻辑正在从"押一个物理突破"变成"押一条能交付的产线"。一家还没有公开财报的量子硬件公司,能在一年之内拿到 7.8 亿美元以上的股权融资和政府合同,并且引来 Fidelity International、J.P. Morgan 这类传统长线资金,说明至少在一部分投资人眼里,中性原子路线已经被当成一个工程和制造问题来定价,而不是一个科研问题。

文章指出,Atom Computing 完成 3.55 亿美元 D 轮融资,投后估值 59 亿美元。本轮由 USIT 领投,老股东 Third Point Ventures、Liquid 2 Ventures 和 DCVC 跟投,新进投资方包括 Fidelity International、J.P. Morgan(代表旗下部分基金)和 General Innovation。新闻稿说,加上这一轮,公司仅 2026 年就拿到了超过 7.8 亿美元的股权融资和美国政府合同。资金用途分三块:第一是部署下一代容错系统;第二是扩大制造产能;第三是开发面向企业和政府客户的软件栈。稿件同时复述了公司这一年的背书:1 亿美元的美国商务部研发资金、作为唯一一家中性原子公司进入 DARPA 量子基准计划(QBI)C 阶段、首个超过 1000 个物理 qubit 的系统、首台商售的逻辑 qubit 量子计算机,以及首个在多轮完整端到端纠错中达到低于阈值表现的中性原子平台。

文章还提到一个需求侧的变化:来自国家安全、科研、能源和先进制造的客户,对本地部署(on-premises)的量子计算机兴趣在上升,希望直接、安全地掌握设备,并在行业普及之前先开发关键应用。领投方 USIT 的董事总经理 Gaetano Crupi 的说法更激进,他认为 QPU 将和 GPU、CPU 一起成为"超级智能算力底座"的一部分,商业采用曲线会比以前预想的陡得多。CEO Ben Bloom 则把接下来 12 到 18 个月定义为"部署期",衡量进展的标准要从科学里程碑转向客户结果。

个人看法:这篇要和前两篇连着读。[Atom Computing Finalizes $100 Million U.S. Department of Commerce R&D Award](2026-11-13-atom-computing-finalizes-100-million-u-s-department-of-commerce-r-d-award.md) 里政府资金解决的是"工程化周期太长、私人资本不愿意承担"的问题,[Atom Computing Expands Boulder Facilities with $200 Million Investment](2026-12-04-atom-computing-expands-boulder-facilities-with-200-million-investment.md) 是在空间上落地微纳加工和电子装配,当时那篇提到稿件没说清 2 亿美元从哪来——这次 3.55 亿美元的 D 轮至少给出了一个可能的答案,但新闻稿本身没有把两者挂钩,这里也不下结论。三篇放在一起看,顺序很清楚:政府先出钱降风险,公司租厂房建产线,然后私人资本按"制造公司"的逻辑进来。

按"先找瓶颈,再找解决瓶颈的那一层"来拆。中性原子路线现在的瓶颈已经不是原子阵列能不能做大(1000 qubit 这一关公司说已经过了),而是三件事:第一是纠错后的逻辑 qubit 数量和逻辑门速度,中性原子的门操作比超导慢,纠错轮次一多,速度劣势会被放大;第二是激光、光学和真空系统的可制造性和稳定性,这决定一台机器能不能被复制出第二台、第十台;第三是交付后谁来运维、谁来写应用,本地部署意味着客户机房里要有人能把机器开起来、调起来。

受益的层次会是:第一层是光学和激光供应链,包括 Coherent、Lumentum、滨松光子这一类精密激光与光电器件公司,以及今天写过的 [Beacon Photonics](2026-12-08-beacon-photonics-shines-with-20m-in-seed-funding-to-build-chip-scale-lasers-for-.md) 这种想把激光器芯片化的初创公司——原子数量往上走,激光通道数是线性甚至超线性增长的;第二层是经典控制电子学,也就是 Quantum Machines、Qblox 以及 [三菱电机的 FPGA 方案](2026-12-02-mitsubishi-electric-develops-fpga-system-for-neutral-atom-quantum-computers.md) 这类测控厂商,纠错越多轮,对实时控制的要求越高;第三层才是整机公司本身,对量子计算板块的上市公司(IonQ、D-Wave、Rigetti 等)来说,一家私有公司 59 亿美元的估值会成为二级市场的一个比价锚,同一条中性原子路线上的 QuEra、Pasqal、Infleqtion 下一轮估值也会被拿来对照。USIT 那句"QPU 和 GPU、CPU 一起组成算力底座"如果成立,长期还会利好 AI 板块里做异构调度和混合计算的那一层,但这目前只是投资方的观点,不是已经发生的事实。

所以挂量子计算板块是确定的,而且是偏正面的信号:长线机构资金入场、估值抬升、明确写进"扩产"。但也要看到另一面,一年 7.8 亿美元的资金消耗规模,意味着后面必须有真实的设备订单和收入去接,不然估值就是建立在政府合同和下一轮融资上的。值得跟踪的具体信号是:未来 12 到 18 个月 Atom 能公开披露多少台本地部署系统的交付和客户名字,以及 DARPA QBI C 阶段的评估结果。
