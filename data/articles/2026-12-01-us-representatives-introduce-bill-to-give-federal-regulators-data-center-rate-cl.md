# US representatives introduce bill to give federal regulators data center rate-class authority
https://www.datacenterdynamics.com/en/news/us-representatives-introduce-bill-to-give-federal-regulators-data-center-rate-class-authority/

这条新闻和十天前参议院通过的 BAAJA 是同一条线索的下一步:美国关于"AI 数据中心的电网成本该由谁来付"的争论,正在从地方听证会走向联邦层面的定价权之争。如果这类法案落地,数据中心的电价将不再由各州公用事业委员会逐个谈判,而是被单独划成一个由联邦监管的费率类别,这会直接改写 AI 园区的选址逻辑和成本模型。

文章指出,俄亥俄州众议员 Greg Landsman 提出了《无害数据中心法案》(No Harm Data Centers Act,H.R. 8033),核心是让联邦能源监管委员会(FERC)对受监管公用事业中峰值需求超过 50MW 的数据中心零售电价拥有唯一审批权。法案的内容可以拆成四点:第一是定价权上收,FERC 成为这类电价的唯一审批方,但电力合作社、州属和地方公用事业、田纳西河谷管理局(TVA)以及联邦电力营销机构不在适用范围内;第二是成本全额自担,数据中心要承担为其供电所需的全部成本,包括新建、升级和扩建输电、配电以及发电设施;第三是禁止成本转嫁,数据中心的零售电价成本不得转移给数据中心以外的任何用户,违规者每天最高可被处以 1000 万美元民事罚款;第四是环境评估,要求美国环保署(EPA)与美国国家科学院达成协议,评估数据中心在用水、空气污染、噪声和排放等方面的环境与公共健康影响。

文章还交代了背景:Landsman 认为这份法案比此前非约束性的《纳税人保护法案》更进一步,后者在 10 月被参议院否决,理由是保护力度不够;而参议院上个月以 62 比 33 通过的 BAAJA 只是指示 FERC 为 20MW 以上的数据中心建立纳税人保护机制。新法案接下来要在众议院表决,通过后再交参议院。文章最后提到,中期选举后民主党拿下了参众两院,AI 数据中心在竞选中是重要议题,很多社区以电力、用水和 AI 对就业的影响为由反对吉瓦级园区。

这里值得对比一下两份法案的差别。BAAJA 是一个交换:数据中心"承担更大比例"的电网成本,换来输电和发电项目审批提速、环境审查缩短;而 H.R. 8033 只有"付费"这一半,没有"提速"那一半,要求的是"全部增量成本",还附带了高额罚款和新的环境评估。换句话说,前者是给产业链松绑的同时加价,后者是单纯加价加监管。另一个容易被忽略的细节是豁免范围:TVA 和电力合作社不受约束,而今天刚写过 [TVA 为 SpaceXAI 的 1.2GW Colossus 2 接网](2026-12-01-tennessee-valley-authority-connects-spacexsi-s-1-2gw-colossus-2-data-center-to-i.md),如果法案按现在的文本通过,由 TVA、合作社或市政电力供电的地区在定价上会相对更宽松,这可能反过来影响下一批园区的选址。

个人看法:用"先找瓶颈,再找解决瓶颈的那一层"来看,这份法案本身不解决任何物理瓶颈,它处理的是社会许可这个瓶颈——也就是社区愿不愿意让数据中心建在自己旁边。前面写过的 [Loudoun 县 12 个月禁令](2026-11-18-virginia-s-loudoun-county-officially-adopts-12-month-moratorium-on-data-center-d.md)、[Ottawa 十年禁令](2026-11-11-10-year-data-center-moratorium-approved-in-ottawa-kansas.md)、[Meta 警告选举反弹](2026-11-05-meta-warns-that-election-backlash-against-data-centers-could-make-ai-expansion-h.md) 说明,这个瓶颈现在比 GPU 供给更难绕开。目前来看解决这个瓶颈有三种方式:1. 数据中心自己付电网钱换许可,也就是 BAAJA 和 Google 出资升级输电线的路线;2. 绕开电网自建电源,比如 [Anthropic 的燃气发电机合同](2026-11-09-anthropic-signs-3-4bn-gas-generator-deal-to-support-1-7gw-of-data-center-power.md) 和 SpaceX 在 Starbase 上 Bloom 燃料电池;3. 去电价规则更宽松的地方,包括 TVA 辖区、海外,甚至轨道。H.R. 8033 会同时推高第 1 种的成本、提高第 2 和第 3 种的相对吸引力。

所以对能源板块,受益的层次会是:第一层是表后电源和现场发电,燃气轮机和发电机组(GE Vernova、Caterpillar)、燃料电池(Bloom Energy)、储能(Tesla Megapack、Fluence),因为"全额承担电网增量成本"会让自建电源的经济性相对上升;第二层仍然是电网设备,无论谁付钱,变压器、开关柜和输电工程(Eaton、Hitachi Energy、Quanta Services)的订单都要做;而受监管公用事业本身则是中性偏好,成本能全额回收、居民电价压力减轻,但在数据中心客户上失去了部分定价自主权。对 AI板块是成本上的利空,尤其是靠融资扩张的新兴 GPU 云和开发商,前期资本开支会更重,而现金充足的超大规模云厂商受影响相对小。

但要保持克制:这只是刚提出的众议院法案,还没有任何表决,和参议院已通过的 BAAJA 在门槛(50MW 对 20MW)、成本分摊("全部"对"更大比例")和监管主体上都不一致,两院最终会形成什么版本很难预判,特朗普政府是否签署也是未知数。值得跟踪的是众议院能源和商务委员会会不会举行听证,以及两份法案会不会在协商中合并——如果最终文本保留了"全部增量成本 + 联邦定价权"而去掉了审批提速,那对数据中心建设节奏的影响会比 BAAJA 大得多。
