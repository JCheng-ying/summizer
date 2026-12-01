# 16 European Startups Selected for Quantum Grand Challenge to Advance European Quantum Computing
https://thequantuminsider.com/2026/12/01/16-european-startups-selected-quantum-grand-challenge/

(说明:原文是 EuroHPC JU 新闻稿的转载,各公司的技术路线描述和目标(比如"2030 年超过 1000 个量子比特")是官方/公司自述,未经独立验证。)

这篇放在上周 [European Commission Proposes Quantum Act and New Sovereign Tech Equity Fund](2026-11-25-european-commission-proposes-quantum-act-and-new-sovereign-tech-equity-fund.md) 后面看,意义比新闻本身的金额大:欧盟的量子产业政策正在从"写法案、定方向"落到"挑名单、给钱"的阶段,而且挑名单的方式本身就在回答一个问题——欧洲到底押哪条技术路线。答案是:不押,全都押。

文章指出,EuroHPC Joint Undertaking 为 Quantum Grand Challenge 第一阶段选出了 16 家欧洲初创公司,每家在四个月内最多获得 30 万欧元,整个项目预算约 400 万欧元,资金来自 Horizon Europe。第一阶段的任务不是造机器,而是在已有原型或原理验证的基础上,做技术路线图和财务路线图、评估性能和可扩展性、找到工业应用场景和投资需求;表现最好的项目可以进入第二阶段,向欧洲投资银行(EIB)寻求融资。换句话说,这一轮钱很少,真正的筛选价值在于"谁能拿到 EIB 的第二阶段门票"。

从名单看,技术路线覆盖得非常完整。第一是超导路线:IQM、Alice & Bob(猫比特)、Planckian;第二是离子阱:EleQtron(用微波代替复杂激光系统控制离子)、QUDORA(近场量子控制,目标 1000 比特系统再到百万比特)、neQxt(模块化离子阱,目标数万比特);第三是光量子:Quandela(自旋-光混合)、QuiX Quantum、Sparrow Quantum(确定性纠缠光源);第四是中性原子:Pasqal;第五是半导体/硅基自旋:Equal1(Bell-1 六比特处理器,设计成放进标准数据中心机柜)、Quobly(利用欧洲现有半导体产线)、Groove Quantum(锗基,已有 18 比特原型)、C12(碳纳米管自旋比特);另外还有 NVision 的分子自旋比特和 Qilimanjaro 面向超大规模数据中心的多模态集成方案。几乎每个项目描述里都出现了同一个词:和欧洲 HPC 基础设施集成。

个人看法:这份名单其实把"量子计算在欧洲的瓶颈"说得很直白。瓶颈不是物理原理,而是两个工程和资本问题:第一是从原型到可扩展系统的融资断层(实验室钱用完了、风险投资又嫌周期太长);第二是量子机器最终要接进超算中心,需要和经典 HPC 一起调度。所以真正解决瓶颈的那一层,一是能拿到 EIB 这种低成本长期资金的公司,二是做 HPC-量子集成的那一层——这和 [NVIDIA Reports Nearly 14-Fold Speedup in Quantum Error-Correction Decoding](2026-12-01-nvidia-reports-nearly-14-fold-speedup-in-quantum-error-correction-decoding.md) 里"经典算力在量子价值链里占据确定性位置"的判断是同一条线:不管欧洲最后哪条路线胜出,超算中心、经典加速硬件和混合调度软件都会被用上。

从投资角度,这条新闻主要挂在量子计算板块,而且偏利好但力度很小。利好在于政策和资金方向持续明确,欧洲的量子公司估值有一个"主权背书"的托底;力度小在于 30 万欧元对这些公司几乎只是象征性的,IQM、Pasqal、Quandela、Alice & Bob 都已经融过大得多的轮次。公开市场上能直接对应的标的很少,这些公司基本都是私有公司,能间接受益的反而是给量子系统提供低温、控制电子学和激光的上游供应商(比如 Bluefors、Oxford Instruments、Zurich Instruments 这一层),以及欧洲超算中心的经典硬件供应商。

现在还只是第一阶段的路线图作业,四个月后谁能进入第二阶段、EIB 最终给多少钱,才是值得跟踪的信号。如果硅基路线(Equal1、Quobly、Groove)在第二阶段占比较高,那说明欧洲在主动把量子计算和自己的半导体产线绑定,这个方向值得单独留意。
