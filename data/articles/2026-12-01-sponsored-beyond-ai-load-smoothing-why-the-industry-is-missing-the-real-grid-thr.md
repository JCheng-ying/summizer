# Sponsored: Beyond AI load smoothing: Why the industry is missing the real grid threat
https://www.datacenterdynamics.com/en/opinions/beyond-ai-load-smoothing-why-the-industry-is-missing-the-real-grid-threat/

(说明:这是 DCD 上的赞助内容,作者来自 Schneider Electric,文末直接推介 Schneider 的 BESS、UPS 和 800VDC 方案,利益相关明显;文中的数字(比如 20% 的快速波动、20–40% 的深度跌落)属于厂商表述,未经独立验证。)

这篇文章讨论的是 AI 数据中心接入电网时一个容易被笼统化的问题:大家都在说"AI 负载平滑",但如果把功率波动拆开看,不同来源的波动需要完全不同的储能技术和容量规划,而其中最难的那一种,恰恰可能决定一座数据中心能不能获准并网。如果这个判断成立,AI 数据中心的电力系统设计重心会从"平滑 GPU 的毛刺"转向"在电网故障和训练中断时控制爬坡速率"。

文章提出,功率波动可以分成三个维度。第一是高频波动,来自 GPU 在计算和数据搬运之间切换,功率在最大和接近零之间每秒变化数百万次,但这些微秒级波动停留在电源的直流侧,电网看不到;经过电源自然滤波后,交流侧看到的是每 16 到 50 毫秒一次、幅度最高约为最大功率 20% 的变化(比如 1MW 集群上 200kW),现代集群已经可以在机架层用软件控制和增强电容滤波消除。第二是深度循环,来自模型检查点(checkpoint)——写检查点时计算停止,机架功率会跌落最大值的 20% 到 40%,按检查点策略从几秒到几分钟重复一次;这种跌落太深太长,机架层滤不掉,会传回数据中心入口,如果在 10–30Hz 范围产生谐波,会给表后发电机、柴油机组甚至电网发电机的转轴带来过大的短时扭矩,磨损轴承甚至损坏转轴。文章说 Schneider 正在把平滑这类波动的能力嵌入新的和已安装的 UPS 平台。第三是爬坡速率,这是文章认为被忽视的一维:它既可以由数据中心内部事件触发(训练任务结束、计算故障导致停机),也可以由电网事件触发(毫秒级的瞬态故障或数小时的停电),两种情况都会让数据中心在满功率和接近零之间切换。新的并网要求规定,在计算停机或电网停电时功率变化要控制在每秒 1% 左右,在约 200 毫秒的电网瞬态故障中要实现"穿越",也就是功率持续变化小于 1%。

文章的关键论点是,这三种波动适合的储能技术不同:高频用电容,深度循环用超级电容和高循环次数储能,爬坡速率则需要能量型储能,消耗更多的 MWh 容量和物理空间。而且爬坡速率和故障穿越不只是 AI 的问题,推理和云数据中心都要满足,文章提到弗吉尼亚最近的事件说明,级联停电的风险来自暴露在同一输电级故障下的数据中心集中度,而不是数据中心的类型。目前爬坡速率的方案(BESS、UPS 等组合)高度定制化,容易在空间和资本开支上过度配置,挤占本可用于算力的预算,而且故障穿越很难验证。Schneider 的方向是把 BESS、UPS 和 800VDC 变换器做成标准化模块,从"按订单设计"变成"按订单配置",再用 SimReady 资产做仿真验证。

个人看法:抛开推销部分,这篇的三维拆解本身是有价值的,它把"AI 数据中心的电力问题"拆成了三个时间尺度,而且每个时间尺度对应不同的硬件层。这和我之前读的几篇能接上:[Norway halts grid connection applications for new data centers](2026-11-09-norway-halts-grid-connection-applications-for-new-data-centers.md) 和 [Merlin 因电网问题暂停毕尔巴鄂附近两个数据中心](2026-11-19-merlin-pauses-development-on-two-data-centers-near-bilbao-spain-due-to-grid-issu.md) 说明电网接入已经是硬约束;[PJM 计划把并网时间缩短到 12 个月](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md) 说明电网方愿意加快,但前提是数据中心自己能证明不会把波动甩给电网——而这篇讲的爬坡速率和故障穿越,就是那个"证明"的技术内容。另外,深度循环会伤害表后发电机转轴这一点,和 [SpaceX 在 Starbase 数据中心部署 Bloom 燃料电池](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md)、[Quanta 与 Bloom 的燃料电池微电网合同](2026-11-26-quanta-inks-367m-deal-with-bloom-energy-for-two-fuel-cell-anchored-microgrid-sys.md) 这类表后供电方案直接相关:越多数据中心用自备燃气轮机或燃料电池,负载波动对发电设备的影响就越现实。

投资角度,先找瓶颈:这里的瓶颈不是电力总量,而是"并网许可"——不能证明满足爬坡速率和故障穿越要求,就拿不到并网。所以解决这一层的才是真正受益方。受益的层次会是:第一层是能量型储能和 BESS 集成,包括 Tesla Megapack、Fluence 这类公司,[SpaceX 在 Starbase 数据中心装了 2.5 亿美元的 Megapack](2026-11-29-spacex-installs-250m-worth-of-tesla-megapack-batteries-at-starbase-data-center-s.md) 就是一个现实例子;第二层是 UPS 和电力电子厂商,Schneider、Vertiv、Eaton,以及 800VDC 架构和固态变压器的供应链,因为深度循环的平滑功能正在被做进 UPS;第三层是超级电容和高循环储能这类更细分的器件;第四层是仿真和验证软件,因为故障穿越"很难验证",能用仿真证明合规本身就有价值。这对 **能源板块** 是利好,机制是 AI 负载把储能从"备用电源"变成了"并网的前置条件";对 **AI板块** 是间接影响,意味着每兆瓦算力需要配套的储能和电力电子成本会上升,挤占部分本可用于算力的资本开支。

不过这些都是厂商视角下的问题定义,"爬坡速率是被忽视的最大威胁"这个判断本身也服务于 Schneider 的产品推广。值得跟踪的是各地电网运营商是否真的把每秒 1% 的爬坡限制和故障穿越写成强制并网条件,以及弗吉尼亚那类级联事件会不会再次发生——一旦成为规则,储能在数据中心资本开支中的占比会出现结构性上升。
