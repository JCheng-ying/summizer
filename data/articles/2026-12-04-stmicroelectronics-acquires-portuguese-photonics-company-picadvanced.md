# STMicroelectronics acquires Portuguese photonics company PICadvanced
https://www.datacenterdynamics.com/en/news/stmicroelectronics-acquires-portuguese-photonics-company-picadvanced/

这笔收购本身金额没有披露，规模大概不大，但它反映的问题很明确：AI 集群的互联正在从电转向光，而光互联真正稀缺的可能不只是代工产能，还有"把一个光引擎从设计做到能量产"的工程能力。如果是这样，半导体厂商的竞争会从"谁有硅光工艺"变成"谁能把客户的设计带到量产"。

文章指出，欧洲芯片厂商 STMicroelectronics（ST）收购了葡萄牙光子公司 PICadvanced，财务条款未披露，预计 2026 年底前完成。PICadvanced 成立于 2014 年，业务同时覆盖光子集成电路（PIC）和电子集成电路（EIC）设计，并提供光电验证、测试和原型制作服务。双方此前已经在硅光开发上合作过。ST 的说法是，PICadvanced 的工程团队和光学实验室会用来扩大它面向客户的设计支持和验证服务，让 ST 成为光引擎方案的"一站式"供应商。ST 射频与光通信子集团执行副总裁 Vincent Fraisse 表示，AI 基础设施的演进让硅光和先进封装成为 scale-out、scale-up 以及未来 scale-in 架构的基础技术，有些客户不只需要先进工艺和大规模制造能力，还需要把设计变成可量产方案的经验。文章还提到，这是 ST 两年内第二笔收购，上一笔是 2025 年 7 月以最多 9.5 亿美元现金收购 NXP Semiconductors 的 MEMS 传感器业务。

这里有必要把"光引擎"拆开看。一个用于 AI 集群的光引擎至少包含三部分：第一是光子芯片，负责调制、波导和探测，把电信号变成光信号再变回来；第二是电子芯片，也就是驱动器和跨阻放大器这类模拟电路，ST 擅长的 BiCMOS 工艺正适合做这部分；第三是封装和光学耦合，把光纤和芯片对准、把光电两颗芯片封装在一起，这一步往往决定良率和成本。PICadvanced 同时做 PIC 和 EIC 设计，再加上光电验证和原型能力，补的正是第一和第三部分之间"设计—验证—量产"的衔接。

个人看法：先找瓶颈。AI 集群越大，GPU 之间、机柜之间的数据搬运越多，铜缆在距离和功耗上都在接近极限，于是 scale-up 里也开始考虑光互联，这是之前 [Lambda deploys Nvidia photonics switches at QScale data center](2026-11-20-lambda-deploys-nvidia-photonics-switches-at-qscale-data-center.md) 和 [Staera launches with $4.6m to develop an optical interconnect for chiplets](2026-11-10-staera-launches-with-4-6m-to-develop-an-optical-interconnect-for-chiplets.md) 讨论过的方向。上一篇 AWS Re:Invent 复盘里每周上线"数十万个光学器件"也是同一个需求在部署端的体现。但光引擎的瓶颈不完全在晶圆，而在光学测试、耦合和封装这些更依赖经验的环节，这就是 ST 买 PICadvanced 的逻辑。所以 AI 板块里受益的层次会是：第一层仍然是 GPU 和交换芯片厂商，Nvidia、Broadcom、Marvell 决定光互联的需求规模；第二层是硅光代工和光引擎制造，这里 ST 和 TSMC、GlobalFoundries、Tower Semiconductor 是同一赛道，ST 的差异在于用收购补设计服务能力；第三层是光模块和激光器公司，比如 Lumentum、Coherent、中际旭创，硅光渗透率上升会改变它们的产品结构，但不一定减少它们的份额；第四层是光学测试和封装设备，这一层规模小，但良率问题越突出它越重要。

和 NXP MEMS 那笔放在一起看，ST 是在两头同时补：一头是传感器（偏汽车、工业和 edge AI 设备），一头是数据中心光互联。不过这笔收购的金额和 PICadvanced 的团队规模都没有披露，短期内对 ST 的营收影响应该很有限。值得跟踪的是 ST 的硅光平台有没有拿到明确的超大规模云厂商或交换芯片厂商订单，那才说明它的"一站式"定位真的被买单。
