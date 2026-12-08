# Jeff Bezos’ Blue Origin raises $10B+ in first outside funding round
https://siliconangle.com/2026/12/07/jeff-bezos-blue-origin-raises-10b-in-first-outside-funding-round/

这篇文章背后真正的命题是:商业航天的资金结构正在从"创始人个人输血"切换到"产业资本定价"。Blue Origin 成立二十多年,一直靠 Bezos 卖 Amazon 股票维持运转,这意味着它的节奏取决于一个人的耐心,而不是市场对它的估值。这一次它第一次引入外部资金,而且出钱的不是传统航天投资人,而是 AI 产业链上最核心的几家公司——Nvidia、OpenAI、Amazon。如果这件事说明了什么,那就是 AI 公司已经开始把"进入轨道的能力"当成自己算力战略的一部分来押注。

文章指出,这轮 Series A 融资超过 100 亿美元,由 Coatue 和 Bezos 本人领投,Amazon 借此入股,Nvidia、OpenAI 以及六家以上机构投资者跟投,投后估值 1,400 亿美元。资金的第一用途是提高 New Glenn 的发射频率。New Glenn 高 320 英尺,最大运力 45 吨,一级可回收,设计目标是至少复用 25 次,并且尽量减少两次飞行之间的人工维护——文章明确把"维护少"直接和"发射频率高"挂钩。但文章也提到,今年 5 月一枚 New Glenn 搭载 48 颗 Amazon Leo 卫星时爆炸,严重损坏了佛罗里达的发射台,Blue Origin 因此停飞,据 CNBC 报道预计下个月复飞。

文章接着介绍了它的长期路线:第一是 New Glenn 9×4,一二级各比上一代多两台发动机,运力提升 55%,Amazon 上周已经为 Leo 星座预订了 70 次 9×4 发射,另外还有 50 批卫星会用当前一代火箭发射;第二是 TeraWave,一个对标 Starlink 的互联网星座,区别在于除了射频之外还支持光通信,Blue Origin 宣称速率可达 6 Tbps;第三是 Project Sunrise,目标是在轨道上部署 AI 数据中心。文章推测这正是 Nvidia 入局的原因之一,因为 Nvidia 上周刚推出了一款专门为 AI 卫星设计的计算模块。

个人看法:把这条新闻放到最近几周的线索里看会更清楚。SpaceX 那边已经是"自己造火箭、自己有星座、自己做轨道算力"的完整闭环,[Nvidia 和 SpaceX 合作的轨道数据中心计算平台](2026-12-01-nvidia-and-spacex-collaborate-on-orbital-data-center-compute-platform-dubbed-spa.md)、[Apollo 和高盛牵头的 440 亿美元 SpaceX GPU 融资](2026-11-23-apollo-and-goldman-sachs-lead-44bn-spacex-gpu-financing-deal.md)都说明轨道算力正在被当作真实的资本开支来规划;同一天还传出 [Tesla 和 SpaceX 取消合并](2026-12-07-tesla-spacex-call-off-merger-over-disagreements-on-valuation.md),SpaceX 体系的资本走向仍有变数。对其他 AI 公司来说,如果不想把"进入太空"这件事完全押在 SpaceX 一家身上,Blue Origin 几乎是唯一有重型可回收火箭的第二选择。所以 Nvidia 和 OpenAI 这次出钱,我更倾向于理解为"买第二供应商的期权",而不是单纯的财务投资。

按照"先找瓶颈再找解决瓶颈的那一层"来拆,Blue Origin 现在卡住的瓶颈其实非常具体:不是技术路线,而是发射频率和发射台可用性。5 月的爆炸让它停飞了大半年,Amazon Leo 只能分散到别的火箭上([ULA Vulcan 带着第一批 Amazon Leo 载荷复飞](2026-11-12-ula-s-vulcan-set-to-return-to-flight-with-first-amazon-leo-payload.md)就是这个背景),而之前写过的 [GS2 二级在 B-2 试车台点火](2026-12-04-blue-origin-fires-up-first-new-glenn-gs2-on-historic-b-2-stand.md)、[GS3 三级和 Northstar 发动机](2026-11-05-blue-origin-unveils-new-glenn-gs3-third-stage-and-northstar-booster-engine.md)都是在补产能和运力。因此受益的层次会是:第一层是解决"发射节奏"本身的环节,包括发动机、发射台重建、地面测试设施和一级回收后的快速翻修能力,这部分主要在 Blue Origin 内部,但上游的特种材料、阀门和航天级制造供应商会跟着放量;第二层是星座制造,Amazon Leo 已经锁定了 120 批发射,TeraWave 如果真的做光通信,激光通信终端和星间链路会成为新的采购项,这是太空经济板块里最先能看到订单的一层;第三层才是轨道算力,Project Sunrise 和 Nvidia 的卫星计算模块利好 AI 板块里做抗辐射、低功耗推理硬件的那一侧,同时也会把在轨 edge AI 推理需求拉起来,因为在轨处理数据本来就是为了省掉下行带宽;第四层是能源,轨道数据中心的瓶颈和之前反复讨论的一样,是太阳能阵列和散热面积,而不是 GPU 本身。

整体上这条新闻利好太空经济板块(估值锚和资金来源都被抬高了一档),对 AI 板块和 edge AI 板块是间接利好,逻辑是 AI 公司在主动扶持第二条进入轨道的通道。但要克制一点看:1,400 亿美元的估值是建立在一枚还没复飞的火箭和两个还在 PPT 阶段的星座之上,TeraWave 的 6 Tbps 和 25 次复用都是公司自己的目标,不是已经验证的数据。值得跟踪的信号是下个月的复飞能不能按时完成,以及 9×4 首飞前 Amazon 那 50 批当前一代火箭的发射能不能真正跑出节奏——这比估值数字更能说明这笔钱有没有花在瓶颈上。
