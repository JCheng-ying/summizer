# Silicon photonics startup Ceres raises $65M to accelerate AI inference at light speed
https://siliconangle.com/2026/12/08/silicon-photonics-startup-ceres-wants-to-accelerate-ai-inference-to-light-speed-after-raising-65m-in-funding/

这篇文章背后的命题是:如果 AI 推理的瓶颈真的已经从"芯片算得够不够快"变成"数据中心能拿到多少电、散得掉多少热",那么下一代推理芯片的竞争维度就会从每秒算力转向每焦耳算力。光子计算之所以十年来一再被提起又一再落空,是因为它在实验室里能效很漂亮,但做不大、做不稳、做不进标准产线;这家公司声称解决的恰恰是"做大"这一步。

文章指出,总部在伯克利的 Ceres Compute(由 Opticore 更名而来)完成 6500 万美元融资,由 Maverick Silicon 领投,Sequoia Capital、Micron Ventures、J&M Copper Beech、Osel 和 Origin Ventures 参投。公司由加州大学伯克利分校的教授创立,技术源自 MIT 的光子学研究,目标是做可量产的硅光芯片,声称能效最高可比传统电子处理器高 100 倍。CEO Zaijun Chen 的论点是:推理的核心是大规模矩阵乘法,电子在细小铜线里流动会因电阻把能量变成废热,这个热的上限正是数据中心运营方受困于电网配额和土地约束的根源。

技术部分是这篇文章最有信息量的地方。文章提出,过去光子计算难以扩展有两个原因:第一,每个计算单元里都要放一个体积很大的光调制器,结果芯片做不大;第二,另一类方案用自由空间光学,靠镜子和透镜阵列,负载一重就容易失准。Ceres 的做法是把计算放到微型光电探测器上(和手机摄像头里数以千万计使用的是同一类成熟器件),并且把数据编码在时间域。这样调制器只需要 N 个给输入、N 个给权重,数量随 2N 而不是 N² 增长。公司因此做出了 256×256 的光子矩阵处理器,称是同类中最大的。另一个关键点在模数转换:每个单元在时间上累加,一次模数转换对应 1000 次乘加运算,所以转换器只需跑在约 20MHz,而不是高功耗的高速档位。这里要补一句技术背景:光子矩阵运算本身是模拟计算,真正吃能耗的往往是光电转换和模数/数模转换,Ceres 把 ADC 次数压低三个数量级,针对的正是这个环节。

不过时间线要看清楚。文章指出公司尚未商业化,计划在明年 3 月的 OFC 光纤通信大会上演示在自家芯片上运行大语言模型,2028 年初开始合作伙伴芯片评估,2028 年底目标量产。100 倍能效是"最高"的公司说法,文中没有给出整机系统层面的实测数据。

个人看法:这篇和之前几条推理芯片的线索可以放在一起看。[Fractile 拿到 7.2 亿美元](2026-11-11-british-inference-chip-developer-fractile-raises-720m-in-funding.md) 和 [d-Matrix 的堆叠 DRAM 方案](2026-11-19-d-matrix-bets-stacked-dram-can-solve-inference-s-memory-bandwidth-problem.md) 主攻的是内存带宽,[Q.ANT 的光子-GPU 混合系统](2026-11-17-q-ant-demonstrates-hybrid-photonic-gpu-system-for-language-models.md) 是让模型去用光擅长的傅里叶变换,而 Ceres 是正面用光去做矩阵乘法。目前来看推理芯片的挑战者大致有三条路:1. 改内存层次,把数据搬运的能耗压下来;2. 改计算物理,用光或模拟电路替代数字乘法;3. 改算法,让模型适配新硬件。第二条路回报最大,但离量产最远,Ceres 就属于这一条。

先找瓶颈:推理侧真正卡住的是功耗墙和电网配额,这在 [推理已占三分之二 AI 负载](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md) 那篇里已经讲过。那解决这个瓶颈的层次会是:第一层仍然是现有的 GPU 和加速器厂商(NVIDIA、AMD 以及各家云厂商自研芯片),在 2028 年之前,光子计算不会在规模上替代它们;第二层是硅光制造链,Ceres 的投资人特别强调它"利用现有半导体供应链",如果成立,受益的是 TSMC、GlobalFoundries、Tower Semiconductor 这些有硅光工艺的代工厂,以及做光电探测器和低速 ADC 的模拟芯片公司;第三层是存储,Micron Ventures 出现在投资人里并不奇怪,因为无论计算用光还是用电,权重都要从内存里搬出来,光子计算越快,对内存带宽的要求越高。

所以挂 AI 板块,逻辑是"推理能效成为一级竞争维度,资本开始给非数字计算路线定价",但这是早期风险投资信号,不是可以兑现的产业信号。CEO 说想让模型便宜到"每个设备都能负担",听起来像 edge AI,但现有方案明确针对的是超大规模云厂商和 AI 实验室的数据中心推理,我不把它挂到 edge AI 板块。值得跟踪的具体信号是明年 3 月 OFC 上的大模型演示:关注它公布的是芯片级还是系统级能效、精度损失多少、以及能跑多大的模型。
