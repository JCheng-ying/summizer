# SpaceX is planning to launch $19 billion of chips into space every year
https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/

过去几周关于 Starmind 的消息大多是"能不能做"——机柜怎么定制、牌照批不批、钱怎么借;这篇文章第一次把它换算成了"要花多少钱买芯片",于是轨道数据中心从一个航天问题变成了一个半导体采购问题。如果 SpaceX 真按 Musk 的节奏推进,它会在两三年内变成全球最大的单一 GPU 买家之一,而且买的是一批无法回收、无法转卖的芯片。

文章指出,Nvidia 今天发布了与 SpaceX 联合设计的太空计算系统 Kyber Galaxy,取代了今年春天发布、但一直没有推出的 Vera Rubin Space-1 芯片。这套系统包含 72 颗 Vera Rubin GPU 和 36 颗 Vera CPU,算力规模对标地面的 NVL72 机柜,但体积更紧凑,增加了辐射屏蔽和容错设计;功耗约 220kW,和 Starmind 数据中心航天器的设计发电能力接近,文章认为这里能看出 SpaceX 的影响。按文章引用的市场调研,这套系统里的芯片总价约 400 万美元,而地面版 NVL72 含内存等组件约 780 万美元。文章接着做了一笔账:第一,如果真的部署 100 万颗卫星,仅芯片就是 4 万亿美元;第二,FCC 牌照要求 2038 年前发射一半星座,对应约 2 万亿美元芯片承诺;第三,更现实的口径是 Musk 预期的 2027 年底达到每年部署 1GW 算力,约合每年发射 4500 颗卫星,仅芯片年支出就在 190 亿美元左右。这就是标题里那个数字的来源,它不是 SpaceX 的官方计划,而是记者按公开信息的估算。

文章还补充了几条和这条线相关的细节。第一,SpaceX 表示会和 Tesla、Intel 合作建自己的晶圆厂,为未来的卫星生产芯片,但资本需求巨大,何时建成并不清楚。第二,Nvidia 预计 Kyber Galaxy 2027 年向客户供货,Musk 则说首批 SpaceX 数据中心明年第三季度开始发射。第三,近期的主要动作其实在地面:SpaceX 上个月提交的环境许可申请显示,它计划在德州 Cameron County 建地面数据中心,安装"专门为太空优化的 GPU",训练一个"能够支持 Starmind 计算机"的 AI 模型;一位业内人士告诉 TechCrunch,SpaceX 可能想先在地面对太空级芯片做几个月"老化测试"(burn-in),把有缺陷的芯片筛掉再发射。

最有意思的是监管和融资之间的一个细节。文章指出,SpaceX 曾请求 FCC 豁免"卫星寿命结束后必须在大气层中烧毁"的常规要求,FCC 因为 SpaceX 没有说明替代方案而拒绝,要求所有卫星离轨处置。非营利组织 Secure World Foundation 也要求 FCC 让轨道数据中心公司提供更多安全和影响分析,因为大量卫星再入大气层的环境影响信息不足,传统"万分之一碰撞或伤亡概率"的风险门槛在几十万颗航天器的规模下也会失效。至于 SpaceX 为什么想让卫星留在轨道上,文章给了两种解释:一是大型复杂航天器很难设计成完全烧毁;二是融资——SpaceX 在借 400 亿美元债务买 GPU 时,贷方对"无法收回的芯片"作为抵押物有顾虑,卫星保持完整,至少在理论上还保留了把芯片取回来的可能。

个人看法:第二种解释如果成立,这篇文章就和 [Chips can survive the space environment — can their financing?](2026-11-21-chips-can-survive-the-space-environment-can-their-financing.md) 接上了,而且是从反方向接上的。那篇讲的是"贷方不愿意让抵押的芯片上天",这篇则暗示 SpaceX 试图在工程上保留"芯片可回收"的选项来安抚贷方,而 FCC 拒绝豁免等于把这个选项关掉了——在现行规则下,上天的芯片最终都要随卫星烧掉,残值为零。也就是说,监管和金融这两个看起来不相关的约束,在"离轨处置"这一个技术条款上撞在了一起。之前 [FCC 批准 100 万颗 Starmind](2026-11-25-fcc-clears-spacex-to-put-up-to-1-million-starmind-data-centers-in-space.md) 那篇里我说牌照是一张"按里程碑兑现的期权",现在看这张期权里还夹着一个"芯片零残值"的条款。

按"先找瓶颈"来拆,这条新闻里的约束可以分成三层:第一是芯片供给,年 190 亿美元的口径对 Nvidia 来说体量可观,但 Kyber Galaxy 要到 2027 年才供货,所以短期瓶颈仍在 Nvidia 的太空版产能和良率,这也是 SpaceX 要在地面做 burn-in 的原因;第二是资本成本,芯片零残值意味着这部分资产只能靠股权或现金流融资,杠杆空间比地面数据中心小得多;第三是长期的芯片自主,SpaceX 与 Tesla、Intel 的晶圆厂计划是为了绕开前两层,但它的时间表和资本需求都还是空白。

所以受益的层次会是:第一层仍然是 Nvidia,Kyber Galaxy 是和 SpaceX 联合设计的定制产品,单套芯片价值约 400 万美元,如果 SpaceX 每年真的买 4500 套,这是 AI板块里一条新增的需求曲线,而且和 [今天 Nvidia 与 SpaceX 发布的 Space Computing 平台](2026-12-01-nvidia-and-spacex-collaborate-on-orbital-data-center-compute-platform-dubbed-spa.md) 是同一件事的两面;第二层是太空经济板块里的抗辐射和测试验证环节,burn-in 测试、辐射屏蔽、容错设计都是地面服务器不需要的增量,传统航天电子和测试设备商(比如做抗辐射器件的 Microchip、BAE Systems 一类)有机会参与;第三层是 Intel,作为原文点名的晶圆厂合作方,如果 SpaceX/Tesla 的晶圆厂真的推进,Intel 的代工业务会多一个有分量的客户,但这一层目前只有表态没有时间表。需要说明的是,190 亿美元是记者基于 Musk 目标反推的估算,Musk 的部署时间表历来偏乐观,真实采购节奏很可能慢于这个口径。

现在还早,首批卫星明年第三季度能不能如期发射本身就是第一个检验点。但值得关注的是 Cameron County 那个地面数据中心:它是 SpaceX 在太空算力上第一笔落在地面、可以被观察到的资本支出,它装的是不是 Kyber Galaxy、规模多大,会比任何发射目标更早告诉我们 SpaceX 实际在买多少芯片。
