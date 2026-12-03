# Liteon and MaiaEdge offer micro data center and connectivity solution for inferencing
https://www.datacenterdynamics.com/en/news/liteon-and-maiaedge-offer-micro-data-center-and-connectivity-solution-for-inferencing/

这篇文章是一则厂商联合发布的方案新闻,但它指向的命题比产品本身更大:推理算力的部署逻辑正在从"把数据送到大型数据中心"变成"把 GPU 放到已经有电和网的地方"。如果这个方向成立,电信运营商手里那些现成的机房、电力接入和网络节点,会变成 AI 推理的新一层基础设施。

文章指出,Liteon 和 MaiaEdge 推出了一个联合方案,让电信运营商、数据中心运营商和 neocloud 可以利用现有站点的电力和网络,把它们改造成 AI 推理节点。方案由两部分组成:第一是 Liteon 旗下 PII 子公司的 Server-in-a-Box,这是一个自带供电和散热的单机柜封闭单元,可以接电网、太阳能或电池等任何能源;第二是 MaiaEdge 的 Path Border Controller(PBC),它实现了一种叫 SD-Ethernet 的架构,能在现有光纤、专线、卫星或 5G 等任意传输方式之上,构建可编程的私有以太网,把各个客户站点安全地连到 GPU 所在的位置。首个落地客户是电信服务商 HDCO Group,它正在搭建一个推理服务,让客户在共享 GPU 上运行自己的模型或开源模型。GPU 放在德州 Plano 一个由太阳能供电的 Liteon 站点,通过两端的 PBC 和 HDCO 的数据中心相连,未来还计划在南美的站点上运行同样的服务。HDCO 的 CTO 把这种模式概括为:不拥有硬件也能提供推理服务。MaiaEdge 的 CEO 则说 HDCO 是在"不属于自己的 GPU、不由自己运营的电力、不需要自己建设的网络"上交付推理服务。

需要说明,这是厂商联合发布的方案,所有能力描述来自 Liteon、MaiaEdge 和 HDCO 自身,文章也说明两个部署的完整细节没有公开,规模和性能都未经独立验证。

把这个方案拆开看,它其实是在解决推理下沉时的三个约束:第一是电力,边缘站点没有大型数据中心那样的变电站和冗余供电,所以 Liteon 强调"任何能源都能用";第二是散热,传统电信机房多数只有风冷,Server-in-a-Box 把供电和散热封装在一个机柜里,绕开了机房改造;第三是网络,推理服务需要把很多客户站点私密地接到 GPU 上,MaiaEdge 的 SD-Ethernet 解决的是跨运营商、跨传输介质的连接问题。

个人看法:这条线索最近出现了好几次。[Nvidia 考虑利用 Brightspeed 的电信局端机房做推理网络](2026-11-09-nvidia-looks-to-tap-brightspeed-central-offices-for-inference-network-report.md)、[数据中心建设停滞让推理芯片转向电信机房找空间](2026-11-18-stalled-data-center-buildouts-send-inference-chips-hunting-for-space-in-telco-an.md),以及[推理已占 AI 工作负载三分之二](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md)那篇,讲的都是同一件事:训练集中在超大规模园区,推理则在往离用户更近、电力更容易拿到的地方扩散。这篇的价值在于给出了一个"轻资产"的样板:服务商不买 GPU、不建电站、不铺光纤,只做客户关系和服务。按照"先找瓶颈,再找解决瓶颈的那一层"的思路,推理下沉的瓶颈不在 GPU 本身,而在电力接入和机房条件,所以受益层次会是:第一层是一体化的供电散热机柜,也就是 Liteon 这类电源厂商,以及 Vertiv、Schneider 的模块化/微型数据中心产品;第二层是边缘网络和可编程连接,这一层除了 MaiaEdge,还有 Juniper(现属 HPE)、Arista、Ciena 等;第三层是分布式能源,太阳能加电池给单柜供电,利好储能和光伏逆变器厂商如 Enphase、Tesla Energy;第四层才是推理芯片和 GPU,这一层依旧是确定性需求方。

板块上可以挂三个:edge AI 板块,因为这是标准的推理下沉到网络边缘的部署形态;AI 板块,因为它扩大了推理算力的可部署位置;能源板块,因为方案的核心卖点就是用现场可得的电力(包括太阳能)解决电力约束。但目前只有一个客户、一个站点,还是很早期的验证。值得跟踪的是 HDCO 在南美站点是否真的落地,以及有没有更大规模的电信运营商采用类似的"托管 GPU + 可编程连接"模式。
