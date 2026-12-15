# RedStone to Deliver Post-Quantum-Signed Data to Ethereum, Starting With Securitize Tokenized Funds
https://thequantuminsider.com/2026/12/15/redstone-to-deliver-post-quantum-signed-data-to-ethereum-starting-with-securitize-tokenized-funds/

先说明来源:这是 RedStone 的公司新闻稿(The Quantum Insider 以 PRESS RELEASE 形式转载),"第一个"这类定位、以及 RedStone 自报的业务规模数字,都属于利益相关方口径,未经独立验证。它值得写的原因是:后量子密码(PQC)迁移这两周的讨论主要集中在"底层协议什么时候升级",而这篇给出的是另一条路径——不等底层链升级,先在数据层把签名换掉。如果这条路径被证明可行,PQC 迁移的第一批真实需求就不是来自国家安全系统或公链本身,而是来自管理真金白银的金融中间层。

文章指出,RedStone 与 Securitize 合作,在以太坊测试网上交付了用后量子数字签名保护的预言机数据。第一批更新携带的是 Securitize 代币化基金的资产净值(NAV)数据,包括 BlackRock 的 BUIDL、Neuberger HINC、Hamilton Lane SCOPE 和 Apollo ACRED。新数据源使用 ML-DSA 签名,也就是 NIST 发布的抗量子签名标准 FIPS 204,替代今天使用的椭圆曲线签名;数据本身不变,新旧数据源并行运行,基金和它们的智能合约都不需要改动,改变的只是估值数据的签名和交付方式。主网部署要等以太坊原生支持后量子签名验证之后。文章还提到,这次工作建立在双方 2025 年联合推出的 Trusted Single Source Oracle(TSSO)基础上,TSSO 的升级版本会纳入这次的后量子能力。

文章把风险点讲得很直接:进入区块链的每一个价格、抵押品价值和基金估值,都带着一个证明其真实性的数字签名,足够强大的量子计算机被认为可以伪造这些签名,让假数据以真数据的身份通过。RedStone 自称 2026 年保护了 7,000 亿美元链上衍生品交易量、为 110 多条链上的 230 多个客户保护 100 亿美元存入资产。联合创始人 Marcin Kaźmierczak 的说法是,预言机数据决定了链上代币化基金的价格,也决定了抵押品什么时候被清算,如果这些数据能被伪造,建立在上面的一切都不安全。文章同时引用了两条时间线:以太坊的目标是在 2029 年 12 月前实现完全抗量子;以及 12 月 2 日 NSA 要求国家安全系统的所有者、运营方和供应商加速迁移到后量子密码。

把这篇和之前几篇放在一起看,会更清楚它的位置。[Ethereum Plans Shift to Hash-Based Signatures](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md) 写的是以太坊底层签名方案的技术路线;[Ethereum Foundation Enters 'War Mode'](2026-12-09-ethereum-foundation-enters-war-mode-backs-q1-2027-quantum-security-upgrade.md) 里基金会已经把时间表提前到 2027 年第一季度做一次网络升级,而这篇新闻稿引用的仍是 2029 年 12 月的目标,两者口径不一致,读的时候要注意新闻稿可能用的是旧时间线;[NSA 的加速迁移呼吁](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md) 则提供了政策层的推力。RedStone 这篇是第三个层次:应用和数据中间层在底层还没准备好的时候自己先动手。

个人看法:先找瓶颈。PQC 迁移目前卡在哪?我觉得有三个具体瓶颈:第一是底层协议的验证能力,以太坊主网还不能原生验证 ML-DSA 签名,所以 RedStone 只能在测试网上跑,这一点它自己也承认;第二是成本,后量子签名比椭圆曲线签名大得多,在链上验证要消耗更多 gas,原文没有提这一点,但这是链上 PQC 绕不开的工程问题;第三是迁移的组织成本,也就是每一个基金、每一份合约要不要改。RedStone 的设计恰好只解决了第三个瓶颈——不改合约、新旧并行——而第一个瓶颈仍然要等以太坊。所以这篇更准确的定位是"迁移路径的验证",而不是"量子安全已经落地"。

从量子计算板块看,这类新闻利好的不是量子硬件公司,而是"量子威胁"催生出来的防御侧:第一层是 PQC 软件和密码库供应方,包括做 PQC 迁移服务的安全公司、以及 PQShield、SandboxAQ 这类专门做后量子密码的公司;第二层是硬件安全模块(HSM)和签名基础设施,因为金融机构的密钥管理最终要落到 Thales、Entrust 这类 HSM 厂商的产品上,换算法意味着一轮设备和固件更新;第三层才是像 RedStone 这样的数据中间层,它们本身规模小、多数未上市,对二级市场的直接意义有限。这个逻辑和之前写 NSA、IBM 那几篇时的判断一致:量子计算对资本市场最先兑现的,反而是"防御量子计算"的这条支线,因为它有明确的标准(FIPS 203/204/205)、明确的政策时间表和明确的采购主体。

还是要克制。这是一家公司在测试网上的首次实现,"第一个"的说法无法核实,代币化基金的规模相对传统资管也还很小。值得跟踪的信号是两件事:以太坊那次 2027 年第一季度的升级里是否包含原生的后量子签名验证,因为那才是 RedStone 能上主网的前提;以及 Chainlink 这类更大的预言机网络会不会跟进,如果头部预言机也开始换签名,说明链上金融的 PQC 迁移从"一家先行"变成了行业动作。
