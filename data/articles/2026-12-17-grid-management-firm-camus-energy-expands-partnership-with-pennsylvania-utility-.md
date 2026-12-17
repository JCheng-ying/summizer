# Grid management firm Camus Energy expands partnership with Pennsylvania utility PPL
https://www.datacenterdynamics.com/en/news/grid-management-firm-camus-energy-expands-partnership-with-pennsylvania-utility-ppl/

这篇文章讨论的是 AI 数据中心电力瓶颈里一个经常被忽略的解法:不是建更多电厂、更多输电线,而是用软件把现有电网的"可用容量"算得更准、用得更满。如果"柔性接入"成为主流,数据中心接电的时间表可能从等多年的电网升级,缩短到先以可调负载的身份提前接入,这对整个 AI 算力上线节奏是一个实质性的变量。

文章指出,总部在旧金山的电网管理软件公司 Camus Energy 扩大了与美国公用事业公司 PPL 的合作。双方 2022 年开始合作,最初集中在电网调度编排软件;这次扩展后,Camus 会在 PPL 的整个服务区域部署 FlexConnect 技术,覆盖宾夕法尼亚、肯塔基、弗吉尼亚和罗德岛四个州的三百多万用户。FlexConnect 结合 AI、电力系统建模、实时电网监测和预测,判断电网在不同时刻还有多少可用容量,并动态管理用电。对数据中心来说,这意味着可以签"柔性用电协议",在电网紧张的时段削减或转移负荷,换取更早的并网时间。文章特别提到背景:PPL 在 11 月披露,其服务区内处于推进阶段的数据中心管线已经达到 35GW。合作的具体金额没有披露。

文章还提到,Camus 由三位前 Google 工程师于 2019 年创立,今年 8 月入选了 Google for Startups 面向能源行业 AI 方案的加速器,9 月又和 Google、Nvidia 一起作为联合创始方成立了 AI Energy Management Alliance(AEMA),目标是推进柔性并网和智能能源管理。

这里的技术逻辑值得拆开说。传统并网审批是按"最坏情况"算的:假设数据中心全年每一个小时都满负荷用电,再看电网在最紧张的那一小时能不能承受,承受不了就必须先升级变电站和输电线,这一等就是好几年。但电网真正紧张的时间其实只占全年很小一部分。柔性接入的思路是:第一,用实时监测和预测知道哪些时段电网有富余;第二,和数据中心约定在少数紧张时段削减负荷(比如推迟训练任务、切换到现场储能或发电);第三,在这个约定下,按"大多数时间可用的容量"而不是"最坏时刻的容量"来批准并网。这和之前 [DOE 资助 AI 驱动的并网技术](2026-12-16-us-doe-awards-19-1m-in-funding-to-advance-ai-powered-grid-interconnection-techno.md)那篇是同一个方向,也呼应了 [Neuralwatt 声称不新建电厂就能把推理容量翻倍](2026-12-15-neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-here-s.md)的逻辑——都是在"更聪明地用现有电力"上做文章。

个人看法:这篇我觉得比很多"签了多少 GW"的新闻更接近瓶颈本身。现在 AI 数据中心最卡的不是 GPU,而是并网排队,而并网排队的根源之一是审批模型过于保守。谁在解决这个瓶颈?第一层是电网软件和预测层,也就是 Camus 这类公司,以及 AEMA 里的 Google、Nvidia,它们提供的是让电网"看得清"的能力;第二层是让数据中心"能弹性"的硬件,包括现场电池储能、燃料电池、UPS 和电力电子,因为柔性协议要求数据中心在紧张时段能迅速切换,这部分会利好 Tesla Energy、Fluence、Bloom Energy、Eaton 这一类;第三层是公用事业本身,PPL 这样的公司如果能更快把 35GW 管线中的一部分转成实际用电,就能更早把收入落地,而不用先背上巨额的电网资本开支。同时它也和今天另一篇 [Microsoft 数据中心诉讼](2026-12-17-microsoft-data-centers-in-new-jersey-and-france-face-lawsuits.md)形成对照:Vineland 园区就是因为接电来不及才大量使用燃气发电机,如果柔性接入更早普及,这种过渡方案和随之而来的社区冲突都可能减少。所以这篇主要挂在能源板块(利好电网软件、储能和柔性用电相关的电力电子),也挂在 AI 板块(并网提前意味着算力上线提前,对 AI 基础设施是正面信号)。

不过要克制一点:文章没有披露合作金额,也没有给出柔性接入实际帮哪些数据中心提前了多久并网。现在还只是部署阶段,值得关注的是 PPL 之后有没有公布具体的"柔性接入数据中心"案例和对应的提前时间——那才是这套模式能否被其他公用事业复制的关键信号。
