# HPE expands sovereign and AI cloud infrastructure with emphasis on control and cost
https://siliconangle.com/2026/12/02/hpe-expands-sovereign-and-ai-cloud-infrastructure-with-emphasis-on-control-and-cost/

这是 HPE 在巴塞罗那 Discover 大会上的一组产品发布,内容基本来自公司简报,产品指标属于厂商自述、未经独立验证。但它背后的命题比单个产品更重要:企业 AI 正在从"怎么建 AI 工厂"转向"怎么把 AI 工厂运营起来",而运营阶段的核心问题是两个——控制权在谁手里,以及每一次推理花多少钱。HPE CTO Fidelma Russo 在简报里原话就是这么说的:真正的问题是企业和 neocloud 如何把 AI 运营化。

文章指出,HPE 对"主权"的定义很宽,不只是数据存在哪里,还包括谁控制基础设施、运维数据放在哪里、出事之后如何恢复。具体落到四件事上:第一是 CloudOps Software for Service Providers 增加了一个主权云框架,参与的服务商必须实现本地数据驻留、所有权、运维、加密、灾备等控制,并应对外国司法管辖带来的风险,首批有六家服务商;第二是原本以云服务形式交付的 OpsRamp 监控软件推出本地部署版,让运维遥测和 AI agent 监控数据不出企业环境;第三是 HPE Private Cloud 的机密计算服务,加密虚拟机内存,并用本地证明服务校验底层基础设施完整性后才释放客户自持的密钥;第四是 Private Cloud PC3000 的物理隔离(air-gapped)版本,计划 1 月正式可用。另外 HPE 和 Wipro 合作推出 Sovereign Fabric,HPE 出私有云和 AI 基础设施,Wipro 出咨询、集成和托管服务,先面向欧洲企业和政府。

成本这一侧,文章认为 HPE 在和 Nvidia 的 AI Factory 合作里处理的是三个影响推理成本的变量:模型选择、GPU 利用率和数据检索。第一,Private Cloud AI 加入了基于 Nvidia NeMo Switchyard 的混合模型路由,按客户定义的成本、质量、性能和数据敏感度策略,把请求分配给本地模型或外部模型,在调用前估算 token 成本、执行预算上限,并按部门、应用甚至单个 agent 记账——Russo 的说法是"不是每个请求都需要最大最贵的模型"。第二,专门设了一个基于 Nvidia Vera 处理器的 CPU 执行层,把 agent 工作流里的编排、代码执行、工具调用和数据处理从 GPU 上卸下来,让 GPU 只做推理。第三,Alletra Storage MP X10000 加入了把向量检索和数据之间关系信息结合起来的上下文图,HPE 声称可以在答案相同的情况下减少最多 75% 的 token 消耗,或在 token 消耗相同时把准确率提高最多 40%。此外还有一个 XL 配置的 Private Cloud AI,单系统 8 块 Nvidia B300 GPU、最多 2.3TB 显存,支持万亿参数以上模型,风冷,可做物理隔离部署;AI Factory At-Scale 加了按 token 计量计费;Zerto 恢复软件和 Nvidia OpenClaw、NemoClaw 的集成正式可用,可以识别 AI agent 的操作,把受影响的虚拟化负载恢复到某个破坏性操作之前的时间点。

开放路线这一侧,HPE 推出 Project Andiamo,跨 AMD 和 Nvidia GPU 做资源编排和共享算力管理,计划 2027 年第一季度初步可用;和 AMD 围绕开放的 Helios 机架架构扩大合作,提供经过验证的以太网网络设计,以及自动识别、诊断、修复网络问题的 agentic 运维软件;四款搭载 AMD EPYC 9006 的 ProLiant Gen13 服务器计划 2027 年上半年出货。

个人看法:这组发布可以和之前几篇放在一起读。[HPE 第四季度财报解读那篇](2026-11-24-key-insights-from-hpe-s-q4-earnings-report.md) 里 Neri 判断到本十年末 80% 的 AI 基础设施需求会是推理,而且大量落在企业本地;这次发布基本就是在为这个判断配产品——推理负载回到企业机房后,企业关心的就是控制和成本。主权这条线则和 [2026 年超大规模云主权采购指南那篇](2026-11-13-sovereign-or-not-the-2026-hyperscaler-buyer-s-guide.md)、[阿联酋 du 推出主权 AI 平台那篇](2026-11-23-uae-telco-du-launches-sovereign-ai-platform.md) 是同一个需求:欧洲和中东的政府、受监管行业不愿意把 AI 负载交给美国超大规模云,这给了 HPE 这类本地部署厂商和本地服务商一块差异化市场。

先找瓶颈。这篇里瓶颈写得很清楚:不是 GPU 不够,而是 GPU 被浪费——agent 工作流里大量的编排、工具调用、代码执行原本占着昂贵的 GPU;检索不准导致多花 token;所有请求都打到最大的模型上。所以这篇真正利好的不是"更多 GPU",而是"让每块 GPU 和每个 token 更值钱"的那几层。受益的层次会是:第一层是 CPU,agent 化之后 CPU 在 AI 数据中心里的角色被重新抬高,Nvidia 用 Vera 抢这块,AMD 用 EPYC 抢这块,Intel 的 Xeon 也在同一个位置上;第二层是存储和数据检索,上下文图、向量检索、高容量盘位(两机架近 100PB)说明存储正在从"放数据"变成"决定推理成本"的环节,NetApp、Pure Storage、VAST Data 这类厂商和上游的 NAND/HDD 原厂(Samsung、SK Hynix、Micron、Western Digital、Seagate)都在这一层;第三层是网络,AMD Helios 走以太网、自动修复网络问题,和财报那篇里"价值在往互联层移动"的判断一致,Broadcom 这类以太网交换芯片厂商继续受益;第四层是编排、计量、监控和恢复软件,也就是 token 级计费、模型路由、agent 行为回滚这一类——它们本身收入不大,但会决定哪家平台能锁住企业客户。所以这篇利好 AI 板块,具体利好的是 CPU、存储、网络和运维软件这几层,以及 AMD 作为 Nvidia 替代供应商在机架级方案上的位置。我也会把它挂在 edge AI 板块上,但只是弱关联:推理从公有云下沉到企业本地、物理隔离部署,方向上是推理算力离数据更近,但原文讲的是企业机房,不是终端或边缘设备,不能直接等同。

需要提醒的是,这些都是发布会上的路线图,很多产品要到 2027 年上半年才出货,75%、40% 这类数字也是 HPE 自己给的。值得跟踪的信号是两个:一是主权云框架的六家首批服务商之后能不能扩到更多国家、形成真实收入;二是 Project Andiamo 和 Helios 机架明年的实际落地,如果企业真的在同一套软件里混用 AMD 和 Nvidia GPU,说明"去单一供应商"这件事从口头需求变成了采购行为。
