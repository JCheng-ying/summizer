# Creotech Quantum Secures PLN 11 Million for Next-Generation QKD system Development
https://thequantuminsider.com/2026/12/04/creotech-quantum-pln-11-million-qkd-pqc-development/

(注:原文是 Creotech Quantum 的公司新闻稿,由 The Quantum Insider 转载,属于利益相关方的自我陈述;项目目标和技术方向都是公司说法,尚无独立验证的成果。)

这条消息金额不大,但它补上了昨天那份备忘录没回答的问题:一家 QKD 硬件公司要把产品卖进银行、保险和关键基础设施,除了"发密钥"这一层,还得自己把单光子探测器、密钥管理硬件和与 PQC 混用的架构都做出来。也就是说,欧洲 QKD 的竞争正在从"谁能演示一条量子链路"变成"谁能交付一整套能插进现有电信网络的系统",而这件事目前很大程度上还是靠公共资金在推。

文章指出,在华沙证券交易所上市的 Creotech Quantum S.A. 签署了一份研发协议,归属公司的金额接近 1100 万波兰兹罗提,其中超过 600 万是公共资金,项目受波兰企业发展局(PARP)委托,由 Creotech Quantum 作为唯一承包方和项目牵头方执行,周期 24 个月。项目全称里列出了三块内容,正好可以拆开看:第一是单光子探测器(SPD)及配套电子学,文章特别强调是"低成本"的,这是 QKD 接收端最核心、也最贵的器件之一;第二是可信硬件模块,用于加密密钥的安全处理和管理;第三是 QKD 与后量子密码(PQC)的混合密钥分发架构。另外,新一代系统要让量子信道、同步信道和经典信道在同一套传输基础设施里一起运行,最后在实验室和接近真实运营的环境里做验证。公司总裁 Anna Kamińska 在稿中把目标客户点得很明确:关键基础设施运营商和处理敏感数据的机构,尤其是银行和保险公司。

技术上,QKD 和 PQC 是两种思路:QKD 用量子态本身分发密钥,安全性来自物理原理,但需要专用光学硬件和链路;PQC 是一组被设计为能抵御量子计算机攻击的数学算法,可以直接跑在现有设备上。文章的说法是把两者结合,同时应对量子计算机和 AI 能力发展带来的安全挑战。"三信道共纤"这一点值得单独说明:早期 QKD 往往需要单独的暗光纤来传量子信号,因为量子信号极弱,很容易被同一根光纤里的经典光噪声淹没,能和经典业务共用一根光纤,部署成本才会明显下降。

个人看法:这篇和昨天的 [Creotech Quantum and Merqury Cybersecurity Sign QKD Integration Agreement](2026-12-03-creotech-quantum-and-merqury-cybersecurity-sign-qkd-integration-agreement.md) 放在一起看,Creotech Quantum 的打法就比较清楚了:密钥管理和网络编排的软件层找 Merqury 合作,而探测器、可信硬件模块这些硬件和混合架构自己在公共资金支持下做。这和 [NEC and IBM Japan Demonstrate Integrated QKD and PQC Communications](2026-11-17-nec-and-ibm-japan-demonstrate-integrated-qkd-and-pqc-communications.md) 以及 [Hybrid QKD and PQC Network Connects Chicago and Europe Across 8,000 km](2026-11-18-hybrid-qkd-and-pqc-network-connects-chicago-and-europe-across-8-000-km.md) 的方向是一致的——业内越来越少把 QKD 和 PQC 当成二选一,而是做成叠加的两层。原因也很现实,[NSA Urges National Security Systems to Accelerate Post-Quantum Cryptography Migration](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md) 那篇里,美国国安体系明确押注 PQC,QKD 如果不能和 PQC 共存,在政府和金融客户那里会很难进门。

按"先找瓶颈"的思路,QKD 落地卡在三处:第一是成本,单光子探测器和专用光纤让每条链路都很贵;第二是集成,密钥怎么进现有加密设备和网络管理系统;第三是标准与认证,客户要的是能通过合规审查的产品。这个项目瞄准的主要是前两个。所以受益的层次会是:第一层是光子器件,单光子探测器(包括 InGaAs 雪崩二极管和超导纳米线探测器)是 QKD 的核心成本项,Hamamatsu、ID Quantique 以及 Single Quantum 这类探测器厂商处在上游;第二层是能把 QKD 和 PQC 打包成网络设备的系统商,Toshiba、ID Quantique 是老玩家,Creotech Quantum 是在欧盟主权安全通信需求下冒出来的新进入者;第三层是电信运营商和密钥管理软件,它们决定 QKD 能不能从试验网变成服务。

这条我挂在量子计算板块上,机制是量子通信硬件的国产化和工程化,但力度很弱:接近 1100 万兹罗提是一个研发项目的体量,不是订单,而且一半以上是公共资金,成果要 24 个月后才能看到实验室加类现场环境的验证。从资本角度,它更像是在说明欧洲各国在用小额资助培养本土 QKD 供应链,而不是市场需求已经起来了。现在只能观望,值得跟踪的是 Creotech Quantum 的低成本探测器之后有没有进入某个欧洲量子通信基础设施(EuroQCI)相关的采购,或者第一次出现来自银行、保险公司的付费试点。
