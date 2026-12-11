# Nscale’s Anthropic data center on hold as Nvidia’s austerity bites
https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/

这条新闻是这一轮 AI 基础设施调整里第一个"实物层面"的信号：之前我们读到的都是预测下调、风险提示、融资延迟，而这次是一个给头部模型公司供算力的 GW 级园区真的停工了。它检验的是一个更大的命题——AI 数据中心的融资链条里，Nvidia 作为"最后担保人"的角色一旦收缩，neocloud 能不能独立拿到钱。

文章指出，Nscale 宣布开始"有序减少" West Virginia Monarch 计算园区的施工，工作预计暂时停止，以处理项目融资问题。原本工地就计划在假期停工，但现在看起来会延续到 2027 年；Nscale 表示希望在第一季度完成新融资，但"当前市场环境让这个过程需要更多时间"。这家英国开发商原本计划 11 月上市，现在 IPO 推迟到明年。按照原计划，Nscale 将为 Monarch 初始 1.38GW 容量中约三分之一提供给 Anthropic，Anthropic 曾表示会花费最多 450 亿美元使用托管在 Monarch 的 Nvidia 芯片。文章把这件事放在 Nvidia 融资策略变化的背景下：Nvidia 经常为数据中心交易兜底，帮开发商拿到更好的融资条件，被称为"Bank of Nvidia"，今年据报道已经承诺了超过 400 亿美元的股权投资，还提出过如果数据中心运营方破产就托底二手 GPU 价格。而在推迟发布的季报里，Nvidia 自己写到 neocloud 合作伙伴"已经并可能继续遇到"融资计划延迟、获取土地电力困难以及无法按期完工的问题。

DCD 同日的报道补充了几处细节：Nscale 和 Anyscale 放弃了此前宣布的 16.5 亿美元全股票收购，改为"战略合作"，基于 Anyscale、由 Nscale 提供算力的推理服务将通过 OpenRouter 提供；Nscale COO 表示公司正在"加强支出纪律"。据 Bloomberg 报道，Nscale 需要为 Monarch 至少筹集 300 亿美元，如果资金不到位或项目延期，与 Anthropic 的合同可能被终止；Monarch 园区占地 2250 英亩、最高规划 8GW，第一期 2GW 原计划 2028 年上半年上线，电力由 Caterpillar G3500 系列燃气发电机组提供。另外 DCD 还报道 Nscale 同一天在挪威 North Sea Energy Park 签下了最高 360MW 项目的收购权，说明它在欧洲的扩张并没有停。

个人看法：这几周的线索在这里汇合了。从 [Nvidia 考虑为 Nscale West Virginia 园区做担保](2026-11-01-nvidia-weighs-playing-the-cosigner-for-nscale-s-ai-data-center-in-west-virginia.md)、[Nvidia 澄清何时继续为 neocloud 融资](2026-11-18-nvidia-clarifies-when-it-will-and-won-t-keep-financing-neoclouds.md)、[Bloomberg Intelligence 把 neocloud 支出预测下调 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md)，到昨天 [Nvidia 10-Q 里的一系列新风险提示](2026-12-09-nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business.md)，再到今天 Monarch 停工，这是一条完整的传导链：Nvidia 自身治理和合规出问题 → 担保和兜底能力收缩 → 高杠杆 neocloud 融资困难 → 项目停工。

先找瓶颈：这次的瓶颈很明确是融资，不是需求——Anthropic 这个客户还在，450 亿美元的使用承诺也还在。问题是 neocloud 模式本质上是"借钱买 GPU、建数据中心、再租给模型公司"，当最大的信用增级方退后，300 亿美元级别的项目融资就很难做。受影响的层次会是：第一层是高度依赖 Nvidia 融资支持的 neocloud，这是最脆弱的一层，对 AI 板块情绪偏利空；第二层是模型公司的算力供给，Anthropic 需要寻找替代容量，这反而利好有自有资产负债表的超大规模云（AWS、Google、Microsoft）和已经建成的容量，在算力紧缺期，已上线的 MW 会更值钱；第三层是能源板块，Monarch 用的是现场燃气发电，项目停工意味着 Caterpillar 这类现场发电设备的订单节奏可能被推迟，但从同批 [Giga Energy 拿到 4.65 亿美元融资](2026-12-10-giga-energy-raises-465m-to-scale-manufacturing-of-factory-built-ai-data-center-p.md) 来看，资本仍然愿意投向手里有现成电力、模式可复制的开发商，能源这一层整体只是被筛选而不是被抛弃。

Nscale 说融资预计在明年第一季度完成，现在下结论说项目失败还太早，只能观望。值得跟踪的信号是：Nscale 能否在 Q1 关闭融资并恢复施工、IPO 是否如 Bloomberg 所说在 3 月推进，以及 Anthropic 会不会因为延期触发合同终止条款而转向其他供应商。
