# STMicrolectronics acquires laser tech from Almae Technologies to support multibillion-dollar optical interconnect supply deal with AWS
https://www.datacenterdynamics.com/en/news/stmicrolectronics-acquires-laser-tech-from-almae-technologies-to-support-multibillion-dollar-optical-interconnect-supply-deal-with-aws/

这条新闻的核心命题是：AI 数据中心的互联正在从铜缆走向光，而光互联真正卡脖子的环节不是光模块的组装，而是最上游的激光器。一家云厂商愿意签下"数十亿美元"的激光器供应协议，并且用认股权证把供应商和自己绑在一起，说明激光器已经被当作和 GPU、HBM 一样需要提前锁定的战略物料。

文章指出，STMicroelectronics 与 Amazon Web Services（AWS）签署了一份数十亿美元规模的协议，为 AWS AI 数据中心的云光互联部署供应激光产品。为了支撑这份协议，ST 另外宣布收购了法国公司 Almae Technologies 基于磷化铟（InP）的激光技术和制造产能，金额未披露，并计划在法国 Tours 工厂扩大量产。ST 称，加入 InP 能力之后，它可以在"单一独立的欧洲供应链"里提供全套光学技术，并同时发布了名为 ST Lumiere 的云光互联半导体技术平台。

协议金额本身没有披露，但文章给出了一个很有信息量的结构：ST 向 AWS 发行认股权证，AWS 最多可购买 1360 万股 ST 普通股，约占 1.5%，价值约 5.55 亿美元；权证按批次归属，归属条件与 AWS 及其关联方购买激光产品的付款挂钩，AWS 可在发行后七年内以 40.7966 美元的初始行权价分一次或多次行权。文章还提到，这是双方的第二份战略协议，此前在 2025 年 2 月双方合作推出了数据中心光子芯片 PIC100，支持 800Gbps 和 1.6Tbps 光互联。

这里需要把技术分清楚：数据中心光模块里的硅光芯片（比如 PIC100）负责调制、波导和探测，但硅本身是间接带隙材料，发光效率很低，所以光源一般还要依靠 InP 这类 III-V 族化合物半导体做的激光器。ST 已经有硅光能力，这次补上的正是 InP 激光器这一环，所以它才说可以提供"全套"光学技术。

个人看法：这和之前写过的 [ST 收购葡萄牙光子公司 PICadvanced](2026-12-04-stmicroelectronics-acquires-portuguese-photonics-company-picadvanced.md) 是同一条战略线，ST 在一个月之内连续补齐光互联的拼图。再结合 [Beacon Photonics 融资做芯片级激光器](2026-12-08-beacon-photonics-shines-with-20m-in-seed-funding-to-build-chip-scale-lasers-for-.md)、[Staera 做 chiplet 光互联](2026-11-10-staera-launches-with-4-6m-to-develop-an-optical-interconnect-for-chiplets.md) 来看，光互联的瓶颈越来越清楚地落在激光光源的产能上：InP 晶圆尺寸小、良率爬坡慢，全球能大规模供货的厂商不多，而 1.6T 及之后的光模块、以及未来的共封装光学（CPO）对激光器的需求量和一致性要求都会成倍提高。

谁在解决这个瓶颈，谁就是受益的那一层：第一层是有 InP 激光器量产能力的厂商，除了 ST，还有 Lumentum、Coherent、Broadcom 等，这一层是供给最紧的；第二层是硅光和光引擎平台，包括 ST、Broadcom、Marvell 以及 TSMC 的硅光工艺；第三层是光模块组装厂，比如中际旭创、新易盛这一类，它们受益于出货量但议价能力弱于上游；第四层才是云厂商本身，AWS 用认股权证绑定供应，本质是为自己的 Trainium 集群锁定互联产能。对应板块上，这主要利好 AI 板块，机制是 AI 集群规模扩大后，GPU/加速器之间的高速互联成为新的扩张瓶颈，而且这再次印证了"高速互联"是 AI 基础设施里确定性较高的一层。另外值得注意的是"欧洲独立供应链"这个说法，说明供应链安全已经成了光器件的卖点之一。只是协议金额没有披露，"数十亿美元"的具体量级和交付节奏都不清楚，后续值得跟踪的是 Tours 工厂 InP 产线的投产时间，以及 AWS 权证的归属进度——它直接反映了 AWS 实际买了多少激光器。
