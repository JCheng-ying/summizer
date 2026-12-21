# Aggreko launches UPS rental fleet for North American data center customers
https://www.datacenterdynamics.com/en/news/aggreko-launches-ups-rental-fleet-for-north-american-data-center-customers/

这条消息基本是 Aggreko 的产品发布,文中的产品定位以公司说法为准。它本身体量不大,但说明了一件事:AI 数据中心的电力系统正在出现"租赁化"——当建设速度跑在电力设备交付前面时,连 UPS 这种原本随楼一起采购、按十年折旧的设备,也开始有人按临时方案来租。

文章指出,总部在英国的临时电力供应商 Aggreko 在北美推出了 UPS 租赁车队,单机容量分为 10kW、20kW、40kW、75kW、80kW 和 500kW 几档,其中 500kW 机组可以并联运行,让超大规模数据中心等关键设施按需扩容并实现 N+1 冗余。这些 UPS 可以和 Aggreko 现有的临时发电机、配电设备和电池储能系统(BESS)一起部署,公司还提供安装、调试和负载管理的工程支持。Aggreko 北美销售与市场副总裁 Stephen Saal 的说法是,在高密度数据中心里哪怕不到一秒的断电都可能造成数据丢失和硬件损坏,UPS 用来在发电机和电池之间"补上空档"。文章也提到,公司没有披露车队的 UPS 数量和电池续航时间。

个人看法:回到数据中心四大系统里的第二块,也就是电力系统(变电站、高压输电、UPS、备用发电)。这几个月读到的电力文章大多在讲"并网排队太久",于是出现了燃气发电机过桥供电的方案,比如 [Anthropic signs $3.4bn gas generator deal to support 1.7GW of data center power](2026-11-09-anthropic-signs-3-4bn-gas-generator-deal-to-support-1-7gw-of-data-center-power.md) 和 [eRock to supply natural gas generators for 486MW bridge-to-grid project](2026-12-04-erock-to-supply-natural-gas-generators-for-486mw-bridge-to-grid-project-planned-.md)。Aggreko 这次做的是把这套"临时电源"补齐:发电机 + 电池 + UPS 都能租,意味着客户可以在永久电力设施到位之前先让算力上线。瓶颈在于电力设备交付和并网的时间差,解决这个时间差的那一层才是受益方。

受益的层次会是:第一层是永久性 UPS 和电源设备厂商,比如 [Vertiv launches medium-voltage UPS for AI data center sector](2026-11-23-vertiv-launches-medium-voltage-ups-for-ai-data-center-sector.md) 里的 Vertiv,以及 Eaton、Schneider Electric,长期需求不会因为租赁而减少,租赁反而说明它们交付跟不上;第二层是储能电池,UPS 的核心是电池,和 [Proper Voltage launches sodium-ion battery cabinet for data center UPS systems](2026-11-24-proper-voltage-launches-sodium-ion-battery-cabinet-for-data-center-ups-systems.md) 是同一条线;第三层是临时电力租赁商,Aggreko(私有)之外还有 United Rentals、Caterpillar 的租赁渠道。这对能源板块是一个小的正面信号,对 AI 板块的意义则是间接的——算力上线速度又多了一个"先租后买"的办法。不过一条产品发布说明不了需求规模,值得关注的是后续有没有超大规模客户公开采用临时 UPS 方案,以及 Aggreko 是否披露车队规模。
