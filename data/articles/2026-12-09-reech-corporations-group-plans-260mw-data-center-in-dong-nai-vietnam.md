# Reech Corporations Group plans 260MW data center in Dong Nai, Vietnam
https://www.datacenterdynamics.com/en/news/reech-corporations-group-plans-260mw-data-center-in-dong-nai-vietnam/

这条消息值得放在一起看的,是一个数字对比:一个项目 260MW,而按文章的推算,越南全国现在的数据中心 IT 容量大约只有 350MW 出头。也就是说,一个外资项目如果真的落地,几乎相当于再造一个越南的数据中心市场。它背后的命题是,AI 数据中心正在把选址逻辑从"哪里有用户"改成"哪里能先拿到电",于是一些原本不是数据中心枢纽的新兴市场工业园,开始以"电力打包"的方式抢项目。

文章指出,迪拜投资集团 Reech Corporations Group(RCG)通过旗下 Nodelis Global Data Centers,与 KN Industrial City(KNIC)签署了 Heads of Terms(一种不具完全约束力的意向条款),计划在同奈省 KNIC Nam Long Thanh 工业城建设一座 260MW 的 AI 数据中心,投资约 28 亿美元。签约发生在 KNIC Nam Long Thanh 一期的落成仪式上。文章提到,KNIC 正在分阶段给这个工业城建电网,目标客户是数据中心和半导体这类高耗电产业,规划了 600MWp 屋顶光伏和 60MW 电池储能。PMX 会负责咨询、设计、施工、培训和运营。同奈位于越南东南部,目前不是数据中心集中地,越南的数据中心主要分布在河内和胡志明市。文章还提到 KNIC 也在和 Viettel 合作智能运营中心和 AI 数据中心方案,而 Viettel 自称运营 141.5MW、约占全国四成。

把这个项目拆开看,有三个地方需要打折扣。第一是协议性质,Heads of Terms 是框架性意向,不等于签了建设合同或土地租约,28 亿美元也只是计划投资额。第二是电力匹配,600MWp 是光伏的峰值装机,换算成实际平均出力要乘以容量因子,在越南南部大约只有一成多到两成,也就是说屋顶光伏平均只能提供几十到一百多兆瓦,加上 60MW 储能也只能平滑短时波动,远不足以支撑一个 260MW 全天候负载,大头仍然要靠当地电网——而文章没有说明电网侧的接入容量。第三是需求方,文章没有提到任何承租客户。RCG 董事长 Christophe Reech 的说法是"AI 算力需求在快速增长",但谁来租这 260MW,目前是空白。

个人看法:这篇和今天写的 [Viettel launches two data centers in Vietnam, signs MoU for sovereign AI deployment](2026-12-09-viettel-launches-two-data-centers-in-vietnam-signs-mou-for-sovereign-ai-deployme.md) 正好构成越南 AI 数据中心的两种模式:Viettel 是国家主导、军队背景、做本土主权云,体量是 60MW、GreenNode 只租 2MW;RCG 是外资地产/投资集团做批发型园区,一次报 260MW。前者规模小但需求确定,后者规模大但需求不确定。我上一篇的判断是越南卡住的不是电,而是本土需求和运营能力,这个项目如果要成立,唯一合理的解释是它瞄准的不是越南本土需求,而是给海外客户(比如新加坡、马来西亚溢出的算力需求)做承接——但文章没有给出任何这方面的证据,所以只能是推测。

先找瓶颈,再找解决瓶颈的那一层。对这类绿地项目来说,第一瓶颈是可交付的电力,第二是锚定租户。所以受益层次是:第一层是电网和电力设备,包括变压器、开关柜和储能,这一层不管项目最终多大,只要一期动工就会先采购,对 **能源板块** 是实打实的需求,ABB、Schneider、Siemens Energy 以及本地 EPC 都在这一层;第二层是数据中心机电和散热,Vertiv、Schneider 这类厂商;第三层才是 GPU 和服务器,它要等到锚定租户出现才会兑现,对 **AI 板块** 的影响目前只是间接的、远期的。结合 [Hitachi Energy signs MoU with EcoDataCenter](2026-12-09-hitachi-energy-signs-mou-with-ecodatacenter-on-sustainable-data-center-power-inf.md) 那篇的瑞典案例看,不管在北欧还是东南亚,数据中心开发商现在都在把"电网接入"当成第一件要谈的事,这本身就是能源板块的长期逻辑。

但这类意向条款在新兴市场的转化率历来不高。值得跟踪的信号是:RCG 有没有宣布具体的电网接入批复或一期开工,以及有没有出现第一个点名的租户。
