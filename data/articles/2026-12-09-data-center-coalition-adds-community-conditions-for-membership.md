# Data Center Coalition adds community conditions for membership
https://www.datacenterdynamics.com/en/news/data-center-coalition-adds-community-conditions-for-membership/

这篇文章讲的是美国数据中心行业的一个转折:行业协会开始主动把"社区成本"写进会员门槛。这背后的命题是,AI 数据中心扩张的约束正在从技术和资金,转向"社会许可"——如果拿不到当地社区和选民的认可,再多的 GPU 订单也落不了地,而行业的应对方式是先自我约束,换取继续建设的空间。

文章指出,Data Center Coalition 的董事会在中期选举之后投票通过了一套新的会员条件,而这次选举选出了一大批反对数据中心的议员。按照这些承诺,会员需要处理并披露用水量,放弃和地方政府官员签订保密协议(NDA),并尽量减少对所在社区的交通干扰、噪音和光污染。电力方面,会员承诺采取"build, bring, or buy"(自建、自带或购买)的方式,由数据中心运营方自己负责获取新增发电容量,并承担为其设施配套的电网基础设施费用,而不是把成本转嫁给居民电价用户。文章提到,这些承诺紧跟《Bipartisan American Affordability and Jobs Act》的签署,该法案要求数据中心开发商承担服务其设施所需电力基础设施的全部成本,协会表示支持。Google、Microsoft、Amazon 和 Meta 等最大的几家会员已经开始减少与地方官员签订 NDA。这个协会代表 50 多家公司,包括 AWS、Google、Meta、Microsoft、Oracle、Aligned、Digital Realty、Equinix 和 EdgeConneX 等。

这件事可以拆成三层来看。第一是电力成本归属:"build, bring, or buy"实际上把"新增发电和电网升级"从公共事业的费率基础里拿出来,变成数据中心自己的资本开支,这和 [参议院通过的要求数据中心为电网基础设施多付费的法案](2026-11-20-us-senate-passes-bill-requiring-data-centers-to-pay-more-for-grid-infrastructure.md)、[众议院通过的许可改革并让数据中心承担成本的法案](2026-12-02-us-house-passes-bill-to-overhaul-federal-permitting-and-make-data-centers-cover-.md) 是同一条线,现在法案已经签署,行业也公开站队。第二是信息透明:放弃 NDA、披露用水,回应的正是 [美国数据中心反对派的分类](2026-11-01-a-taxonomy-of-american-data-center-opposition-politics-misinformation-and-conspi.md) 里反复出现的"暗箱操作"指控,也和昨天 [ERCOT 要求德州数据中心自愿披露能耗和用水](2026-12-08-ercot-asks-texas-data-centers-to-voluntarily-disclose-energy-and-water-use-ahead.md) 方向一致。第三是外部性:噪音、光污染、交通,这些看起来是小事,但在地方分区听证会上往往是决定性的。

个人看法:先找瓶颈。这篇文章说明,美国数据中心当下最具体的瓶颈之一是"选民和地方政府的同意",而行业给出的解法是把电网成本内部化。这对产业链的影响是分化的。受益的层次会是:第一层是表后发电和自建电源,"build, bring"意味着数据中心会更多地自带燃气轮机、燃料电池、储能甚至核电 PPA,GE Vernova、Siemens Energy、Bloom Energy、Tesla 储能这类公司的需求更确定;第二层是输配电设备和电网升级,成本由谁付变了,但变压器、开关设备、输电线路的总需求没有减少,反而因为责任明确而可能更快落地;第三层是节水型冷却,用水披露会推动闭环液冷和干冷技术,Vertiv、Schneider 这类公司受益。反过来,对数据中心运营方和超大规模云厂商来说,这是一项实打实的成本上升,单位算力的建设成本会抬高,利润率最薄的 neocloud 压力最大。

我会把它挂在能源板块和 AI 板块:能源板块是因为发电和电网成本正式转移到数据中心身上,自带电源会成为标配;AI 板块是因为这是 AI 算力建设成本的结构性上升,短期偏利空、长期可能换来更稳定的建设许可。现在还很难判断这些承诺有多少约束力,毕竟是协会自律,不是法律条款,值得关注的是接下来几个月各州的大负荷电价分类和分区听证中,签了这套承诺的公司是否真的更容易拿到批准。
