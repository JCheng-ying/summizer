# Here is Jensen Huang’s plan to stop Nvidia chip diversion
https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/

Megaspeed 丑闻到这一步，真正值得关注的已经不是 Jensen Huang 个人，而是 Nvidia 为了应对出口管制压力提出的商业模式改变：从"卖芯片"变成"保留所有权、按合规条件交付整套系统"。如果这个模式真的落地，Nvidia 和海外云服务商的关系会从卖家-买家，变成类似出租方-承租方，这会改变 GPU 在全球流动的方式。

文章指出，Huang 在本月第三次出现在国会（这次是众议院情报委员会的闭门简报），在开场陈述里提出 Nvidia 将采用"端到端合规的商业模式"交付 AI 基础设施。具体包括几条：第一，向云服务商供应完整的计算机系统而不是单独的部件；第二，Nvidia 在整个使用期内保留这些系统的所有权，云服务商必须向 Nvidia 披露所有最终用户，并在需要时先拿到美国商务部的许可才能为这些用户提供访问；第三，Nvidia 会对云客户进行实地检查，核实是否遵守安全标准；第四，所有非美国的 neocloud 客户都必须使用 Nvidia 的 Fleet Intelligence 软件追踪 GPU 部署后的活动。Huang 的原话是"云服务商无法转卖它不拥有的系统"，并称如果这些措施早已到位，就能防止 Megaspeed 的芯片转运。SiliconANGLE 的报道补充说，Fleet Intelligence 是 Nvidia 5 月发布的可观测性应用，原本用来监控 AI 集群健康和硬件利用率，现在将要求区域云服务商在 Vera Rubin 架构服务器上安装；Huang 还表示已经把首席安全官提升到高管层级，Nvidia 的情报团队会与美国政府共享相关信息。Huang 在陈述中承认与 Megaspeed 前 CEO Alice Huang 的婚外情"是严重的个人错误，也反映了对安全的判断失误"，对设备的处理也是如此。文章提到参议员 Mark Warner 已表示希望 1 月再次传唤他作证。

同一天 TechCrunch 另一篇报道提到，Nvidia 股价当天收于 125.57 美元，下跌 5.5%，只比 Huang 11 月 23 日复职前高 4 美分，复职带来的近 1 万亿美元市值涨幅基本回吐。

个人看法：这件事的前因可以看 [美国起诉三人向 Megaspeed 转运 Nvidia GPU](2026-12-08-us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed.md) 和 [Huang 解释为何 2025 年 6 月封禁 Megaspeed](2026-12-03-huang-explains-why-nvidia-banned-megaspeed-in-june-2025.md)。把这次提出的方案拆开看，它其实把三件原本分开的事绑在了一起：出口合规、资产所有权和遥测软件。目前来看可能的影响有三种：1. 对海外 neocloud 来说，不再拥有 GPU 意味着不能用 GPU 做抵押融资，这和今天同批 [Nscale Monarch 园区因融资停工](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md) 叠加在一起看，海外 neocloud 的融资模式会更难；2. 对 Nvidia 来说，保留所有权意味着资产留在自己的资产负债表上，收入确认方式可能从一次性销售更多地转向租赁式，短期营收节奏和利润率都会受影响，而这又发生在它刚承认内部财务控制"不应再被依赖"之后；3. 对客户来说，强制安装遥测软件和接受实地检查，会让一部分对数据主权敏感的海外客户更有动力考虑替代方案。

按"先找瓶颈"来看，Nvidia 现在的瓶颈不是产品，而是监管信任。解决这个瓶颈的那一层，是合规基础设施——遥测、资产追踪、最终用户审核，这部分 Nvidia 选择自己做。受影响的层次是：第一层 Nvidia 本身，治理折价短期难以消除，对 AI 板块情绪偏利空；第二层是海外 neocloud，所有权和遥测要求会提高它们的运营和融资门槛；第三层是替代算力路线，AMD、Broadcom 定制 ASIC 以及各国主权 AI 项目的本土芯片，会因为"不想被单一供应商监控"而获得更多考虑，这对 AI 板块内部是结构性分化而不是整体利空。

这个方案目前只是 Huang 在闭门简报中的承诺，具体执行细节、是否需要商务部配套规则、海外客户接受度都还不清楚，只能观望。值得跟踪的信号是 1 月 Warner 的传唤是否成行，以及 Nvidia 下一份财报里收入确认方式有没有因为"保留所有权"而发生变化。
