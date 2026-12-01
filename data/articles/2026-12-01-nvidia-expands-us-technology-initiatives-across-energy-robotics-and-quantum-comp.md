# NVIDIA Expands US Technology Initiatives Across Energy, Robotics and Quantum Computing
https://thequantuminsider.com/2026/12/01/nvidia-us-technology-energy-robotics-quantum-computing/

(说明:原文是 NVIDIA 在 GTC Washington, D.C. 发布的公司新闻稿,由 The Quantum Insider 转载。文中 Nscale 降低 25% GPU 功耗、Groq 3 LPX 解码提速 14 倍、Agility 搬运 10 万个周转箱等数据均为公司或合作方自述,未经独立验证。)

这份新闻稿表面上是一张"合作伙伴清单",但它背后的命题是:NVIDIA 正在把自己从"卖 GPU 的公司"重新包装成"美国生产力基础设施"的提供者,而且选择在华盛顿讲这个故事。结合过去一个月 [黄仁勋离职又复职](2026-11-23-nvidia-reverses-course-and-brings-jensen-huang-back-as-ceo.md)、[出口管制收紧](2026-11-30-nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements.md) 的背景,这份清单的政治含义并不比技术含义小——NVIDIA 需要向政策制定者证明,它的产品主要在为美国本土的电网、工厂、医院和国家实验室服务。

文章指出,这次发布覆盖五个方向,真正有信息量的是前三个。第一是电网。NVIDIA DSX AI Factory Platform 把数据中心的能源管理系统和工作负载控制接在一起,当电网发出信号时,运营方可以暂时放慢或暂停那些"可以等"的任务。参与方分成三类:电力公司和电网运营方,包括 Constellation Energy、ENGIE 和 Silicon Valley Power;能源设备和软件公司,包括 Baker Hughes、Eaton、GE Vernova、Hitachi Energy、Johnson Controls、Emerald AI、Phaidra、SLB、TotalEnergies 等;以及 AI 基础设施开发商 Nebius、Nscale 和 Verrus。文章给出两个早期结果:GE Vernova 在模拟测试中完成了与 DSX 的信号交换,Nscale 在早期测试中收到电网信号后把 GPU 功耗降低了 25%。

这里需要讲清楚这件事在技术上意味着什么。过去数据中心对电网来说是一个"刚性负载"——一旦接入,就按合同容量全天候用电,所以电网在审批接入时必须按峰值准备容量,这也是 [PJM 接入排队](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md)、[挪威暂停数据中心接入申请](2026-11-09-norway-halts-grid-connection-applications-for-new-data-centers.md) 这些新闻的根源。DSX 想做的是把 AI 工厂变成"柔性负载",也就是需求响应(demand response):训练任务可以 checkpoint 后暂停或降频,推理任务则不能。如果一个数据中心能承诺在电网高峰时让出一部分功率,电网就可以按更低的保证容量批准它接入,从而缩短排队时间。这和 [Import AI 483 里 Google 自愈数据中心](2026-11-30-import-ai-483-google-s-self-healing-datacenter-autonomous-electrical-engineering.md) 讲的是同一个方向:数据中心的电气系统正在从"被动用电"变成"可调度的电网参与者"。

第二是聚变。文章提到 NVIDIA 正在开发一个新的 CUDA-X 库 cuPlasma,用于模拟聚变所需的极端等离子体条件,Pacific Fusion、Inertia Enterprises 以及劳伦斯利弗莫尔、普林斯顿等离子体物理和萨凡纳河三个国家实验室参与开发;通过能源部的 Genesis Mission,NVIDIA 还在支持 Commonwealth Fusion Systems 为其 SPARC 装置做数字孪生。这建立在 NVIDIA 此前承诺的五年 10 亿美元美国科研投入之上。

第三是机器人。文章指出,NVIDIA IGX Thor 片上系统通过了 TÜV Rheinland 的 IEC 61508 功能安全认证;Agility 正把 Halos 安全栈和 IGX Thor 集成进 Digit 人形机器人的人员检测安全系统,Digit 已在 Schaeffler 南卡州工厂和 GXO 为 SPANX 运营的佐治亚州仓库工作,GXO 称已搬运超过 10 万个可循环周转箱;Boston Dynamics 也把 Halos 集成进仓库机器人;Skild AI 用 Isaac Lab、Cosmos 世界模型和 Newton 物理引擎训练机器人基础模型,目标任务之一是 GPU 机柜组装。另外两个方向是无线和医疗:T-Mobile、Nokia、NVIDIA 和 AEG 在 LA Galaxy 主场部署 5G AI-RAN 上的视觉 AI 和 Serve Robotics 的机器人,开源的 Aerial Sense 可以用 5G/6G 通信信号做无雷达的目标探测和定位;医疗方面是与 ARPA-H 自主介入与机器人项目的合作,以及给 Verily 研究代理加一层 OpenShell 护栏。量子部分(Groq 3 LPX 用于纠错解码)在 [同日另一篇报道](2026-12-01-nvidia-reports-nearly-14-fold-speedup-in-quantum-error-correction-decoding.md) 里有更多细节,这里不重复。

个人看法:这份清单里我觉得最值得重视的是 IEC 61508 认证,而不是那些合作伙伴名字。人形机器人走进工厂,当前真正卡住的瓶颈不只是"会不会干活",还有"能不能合法地和人共处一个空间"。没有功能安全认证,机器人就只能在围栏里或者与人隔离的区域工作,这会把人形机器人相对传统工业机器人的最大卖点——不需要改造产线、能在人身边工作——直接抵消掉。目前来看机器人安全有三种做法:1. 物理隔离(围栏、光幕),最成熟但限制场景;2. 机器人厂商自研安全控制器,再逐台送去认证,成本高、周期长;3. 用已经通过认证的计算平台作为安全底座,上层应用继承一部分认证结果,这就是 IGX Thor + Halos 想占的位置。如果第三种路线跑通,NVIDIA 在机器人里的角色就从"提供训练算力和仿真"延伸到"提供合规底座",粘性会比卖 Jetson 芯片高得多。这和 [Agility 在 Nasdaq 上市](2026-11-05-humanoid-robot-maker-agility-robotics-debuts-on-the-nasdaq-after-spac-merger.md) 那篇是呼应的:上市之后市场会问 Digit 什么时候能规模化,而规模化的前提之一就是安全认证。

投资角度,先找瓶颈。能源这条线的瓶颈是电网接入容量和排队时间,解决它的那一层不是 GPU 本身,而是"让负载变柔性"的软件和电气设备:第一层是电力设备和电网侧软件,文中出现的 GE Vernova、Eaton、Hitachi Energy、Johnson Controls 都在这一层,也可以延展到原文没提到的 Schneider Electric、Vertiv 这类配电和储能供应商,因为柔性负载往往需要现场储能来缓冲;第二层是愿意用"可中断"换"更快接入"的 AI 基础设施开发商,比如 Nscale、Nebius,这对它们是实打实的工期优势;第三层才是电力公司,Constellation 这类有核电基荷的公司本来就是数据中心的首选供电方,需求响应对它们是锦上添花。所以这篇利好能源板块,机制是"数据中心从刚性负载变成可调度负载,缓解接入瓶颈"。但 25% 降功耗只是早期测试,真正的信号要看有没有电网运营方据此给出更快的接入批准。机器人这条线利好机器人板块和 edge AI板块:瓶颈是安全合规,受益的是提供认证计算平台的 NVIDIA(Jetson/IGX Thor 都是端侧推理芯片,所以也挂 edge AI)以及已经把它集成进产品的 Agility、Boston Dynamics。AI板块这里没有新的增量逻辑,算力层仍然是默认受益方,这篇更多是在为 NVIDIA 的政策处境加分。

现在还早,这份新闻稿里大多数项目都处在"合作""开发中""早期测试"阶段,没有订单金额。值得跟踪的是两个具体信号:第一,有没有电力公司公开把"支持 DSX 类需求响应"写进数据中心接入条款;第二,IGX Thor 认证之后,Digit 或其他人形机器人有没有在不设物理隔离的产线上拿到规模化部署订单。
