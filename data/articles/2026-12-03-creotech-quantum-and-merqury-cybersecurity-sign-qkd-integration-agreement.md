# Creotech Quantum and Merqury Cybersecurity Sign QKD Integration Agreement
https://thequantuminsider.com/2026/12/03/creotech-quantum-merqury-cybersecurity-qkd-integration-agreement/

(注:原文是两家公司的联合新闻稿,只是一份谅解备忘录(MoU),没有披露金额、客户或时间表,产品能力属于公司自述。)

QKD 的商业化讨论最近一直在从"物理层能不能连通"往"能不能接进现有网络"转移。这份备忘录本身规模很小,但它正好落在这条转移线上:量子密钥生成出来之后,谁来管、怎么交给现有的路由器、加密机和应用去用,这一段软件层才是运营商真正采购时会卡住的地方。

文章指出,在华沙证券交易所上市的波兰公司 Creotech Quantum S.A. 与马耳他的 Merqury Cybersecurity 签署了 MoU,把 Creotech Quantum 的 QKD 系统和 Merqury 的密钥管理与网络编排方案整合起来,目标是让量子生成的密钥能被现有设备、安全系统和 ICT 服务直接调用,并保证与不同厂商方案的互通。文章提出,这样做可以让 QKD 部署在现有电信和 IT 基础设施上,不必另建一张新网络。分工上,Creotech Quantum 负责密钥的生成和分发硬件;Merqury 提供三件软件:第一是 Vulcan,一个量子密钥管理系统(QKMS);第二是 Janus,负责量子网络的控制与管理,包括动态拓扑和故障切换;第三是 Athena,监控网络状态、密钥生成参数和服务质量。Merqury 此前还在马耳他的 PRISM 项目里搭建过一个量子安全通信测试网。文章还说明,这份协议是在两家团队已有合作的基础上签的。原文页面附带的公司介绍写的是 Creotech Instruments——一家波兰微卫星制造和航天公司,而新闻稿主体是 Creotech Quantum S.A.,两者的关系原文没有交代,这里不做推测。

个人看法:Merqury 这个名字两天前刚在 [Falqon Systems to Lead €7.5 Million European QKD Project](2026-12-01-falqon-systems-to-lead-7-5-million-european-qkd-project.md) 里出现过,在那个欧盟项目里它负责的也恰好是密钥管理和多厂商网络控制。两件事放在一起看,一个小公司同时被两家 QKD 硬件方拉进来做"中间层",说明欧洲 QKD 生态里正在形成一种分工:硬件厂商负责发密钥,独立的软件厂商负责把密钥变成网络服务。按照"先找瓶颈"的思路,QKD 现在的瓶颈不是量子物理,而是第一,多厂商设备之间能不能统一调度;第二,密钥能不能通过标准接口交给传统加密设备;第三,网络出问题时能不能像普通网络一样被监控和切换。这三点正好对应 Vulcan、Janus、Athena 三件产品,所以受益的层次会是:第一层是密钥管理和编排软件,这一层最容易和传统网络安全厂商融合,也是最有可能被大厂并购的环节;第二层是能把 QKD 做成标准网络设备的硬件商,Toshiba、ID Quantique 以及 Creotech Quantum 这类新进入者;第三层是光通信器件和电信运营商的网络改造。

这条我挂在量子计算板块上,机制是量子通信这一侧的工程化进展,但力度很弱:它只是 MoU,没有订单。另外 QKD 和后量子密码(PQC)的路线之争并没有结束,[Could Anthropic’s Lattice Research Be the Start of QKD’s ChatGPT Moment?](2026-12-01-could-anthropic-s-lattice-research-be-the-start-of-qkd-s-chatgpt-moment.md) 讨论的就是格密码受到挑战后 QKD 有没有机会被重新重视。现在只能观望,值得关注的是这套整合方案有没有进入某家欧洲电信运营商或政府网络的实际招标。
