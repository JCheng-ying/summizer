# Limestone & Overwatch Capital to deploy GPUs at Plano data center
https://www.datacenterdynamics.com/en/news/limestone-overwatch-capital-to-deploy-gpus-at-plano-data-center/

这条新闻体量不大，但它反映的是 AI 算力供给侧一个正在发生的结构变化：过去做裸金属云和托管的中型服务商只需要"买硬件、找机房"，而现在电力和交付执行能力变成了稀缺资源，于是算力运营方开始和手里握着电力和场地的地产/能源投资平台绑定，直接参与基础设施的所有权。

文章指出，Limestone Networks 与 Overwatch Capital 成立了合资公司开发和运营 AI 基础设施，第一个项目落在 Overwatch 位于德州 Plano 的旗舰数据中心 Resilience DFW：占地 11 英亩、建筑面积 14.9 万平方英尺，园区最终可达 80MW。首期目标是 12MW 关键 IT 容量，专为高密度液冷 GPU 负载设计，其中约 8MW 计划部署液冷的 Nvidia Vera Rubin 系统，目标 2027 年 6 月开始可用。两家公司打算利用已有建筑加速首批部署，而不是从零新建。

两位负责人的话很能说明问题。Limestone CEO Preston Gosdin 说，AI 基础设施"已经不只是采购硬件再找个地方部署"，合资让 Limestone 可以直接参与基础设施的所有权、开发和运营，从而对客户的长期路线图有"更强的控制和可预测性"。Overwatch 的 Sean Lyle 则说，"电力和执行力现在决定了谁能交付 AI 容量"，但拿到电只是一部分，还需要有能力部署、管理算力并带来客户的运营方。文章还提到 Overwatch 上个月宣布与半导体公司 CHIPX 合作，计划到 2028 年部署最多 340MW、之后几年扩到 3GW 以上，此前也与日本能源公司 Idemitsu 合作开发 1GW 的美国数据中心。

个人看法：这件事可以拆成三个角色来看：第一是电力和土地的持有者（Overwatch 这类地产/能源投资平台），第二是算力运营方（Limestone 这类有二十年裸金属运维经验、手里有客户的服务商），第三是芯片和整机（Nvidia Vera Rubin、液冷机架）。以前这三者之间是买卖关系，现在前两者通过合资绑在一起，说明瓶颈已经从 GPU 采购转移到了"带电的、能做液冷的机房"。这和 [neocloud 建设越来越难](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md) 那篇的判断一致，也和 [Bloomberg Intelligence 下调 neocloud 支出预测](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md) 形成对照——总量预期在收缩，但有电、有现成建筑的玩家仍在加码。另外德州电网的约束在 [ERCOT 预测德州用电需求到 2032 年可能翻倍](2026-12-11-ercot-projects-texas-power-demand-could-double-by-2032-driven-by-data-centers.md) 里已经写过，利用现有设施改造正是绕开新建并网排队的一种办法。

从投资角度看，受益的层次会是：第一层仍然是 AI 板块里的 Nvidia，Vera Rubin 已经从 [AWS](2026-12-01-aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus.md)、[Nscale](2026-11-19-nscale-brings-nvidia-vera-rubin-nvl72-rack-online.md) 这样的大客户扩散到 8MW 级别的中型部署，说明下一代平台的需求层次在变宽；第二层是液冷和电力设备，Vertiv、Schneider、Eaton 这类公司在"旧楼改高密度"的场景里是刚需；第三层是能源板块里能为数据中心供电的电源方，Overwatch 与 Idemitsu 的合作说明能源公司在主动往下游走。不过这个项目首期只有 12MW、2027 年中才交付，规模很小，Overwatch 与 CHIPX 的 GW 级规划也只是计划。值得跟踪的是 Overwatch 的 3GW 路线图里有没有真正签下的电力协议和租户合同，这比合资公告本身更能说明问题。
