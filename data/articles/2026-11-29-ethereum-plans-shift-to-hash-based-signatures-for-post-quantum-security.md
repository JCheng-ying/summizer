# Ethereum Plans Shift to Hash-Based Signatures for Post-Quantum Security
https://thequantuminsider.com/2026/11/27/ethereum-shift-hash-based-signatures-post-quantum-security/

这篇文章的意义不在以太坊本身,而在于它是第一批把"量子计算机会破解现有公钥密码"当成工程排期来处理的大型系统之一。文章转述 Crypto Briefing 的报道指出,以太坊核心开发者计划逐步淘汰保护网络的椭圆曲线密码,改用基于哈希的签名,以防御量子计算机或 AI 驱动的密码学突破带来的攻击。计划以 PQAI 为名发布在 11 月 23 日和 24 日的系列博客中,以太坊基金会已把协议安全团队规模翻倍,其专门的后量子团队成立于 2026 年 1 月。

文章解释了为什么目标是椭圆曲线。钱包证明自己拥有资金而不暴露私钥,靠的就是椭圆曲线离散对数问题。文章提到,Google Quantum AI 研究人员在 2026 年 3 月的白皮书中写道,他们的电路可以在少于 50 万个物理量子比特的超导量子计算机上几分钟内运行,目标正是这个问题;以太坊基金会研究员 Justin Drake 甚至认为 AI 驱动的数学进展可能比量子计算机更早破解椭圆曲线签名。而哈希签名不依赖椭圆曲线数学,量子计算机只能削弱、预计无法攻破哈希函数。

升级覆盖三个部分:第一是验证者,共识层质押 ETH、确认区块的参与者改用哈希密钥;第二是钱包,为用户提供迁移到哈希签名的路径;第三是数据 blob,改为基于哈希的承诺。PQAI #1 经过与 Poseidon、BLAKE3 等的比较后推荐 Keccak-256,理由是其密码分析记录最扎实,而且已经内置在以太坊现有基础设施里。

文章指出的代价很具体:哈希签名大约 3000 字节,而现在的 BLS 签名只有 96 字节,并且 BLS 可以把几十万个签名聚合成一个,目前没有同等能力的抗量子方案。后量子团队正在开发基于 SNARK 的方法,用一个叫 leanVM 的极简 zkVM 把多个签名压缩成一个节点可验证的小证明。更大的签名可能提高运行节点的成本,小运营者压力最大;钱包迁移则需要全网协调。时间表上,基金会内部截止日期是 2029 年 12 月,2027 年 1 月会有进度评审,Drake 个人希望 2028 年 12 月完成,Ethlabs 则提议 2027 年。

个人看法:这件事和 [Securities regulators warn that slow progress on quantum security is a mistake](2026-11-19-securities-regulators-warn-that-slow-progress-on-quantum-security-is-a-mistake.md) 以及同批的 [Bank of England urges firms to move faster on quantum security](2026-11-29-bank-of-england-urges-firms-to-move-faster-on-quantum-security.md) 放在一起看,说明后量子迁移已经从"概念讨论"进入"排期执行",而且在金融和加密资产两个最在乎签名真实性的领域同时发生。先找瓶颈:迁移本身的瓶颈不是算法(NIST 标准和哈希签名都已存在),而是第一,签名变大带来的带宽和存储成本;第二,失去签名聚合带来的验证效率问题;第三,海量存量账户的协调迁移。所以受益的不是"量子概念股",而是:第一层是零知识证明和 zkVM 这一层,因为它正在被用来弥补抗量子签名的聚合缺陷,这是一个此前没有的新需求;第二层是 PQC 安全厂商和硬件安全模块,比如 PQShield、Thales、以及各类钱包硬件;第三层才是量子硬件公司本身,这条新闻反向说明了市场开始认真对待量子威胁的时间表。这利好量子计算板块,但机制是"量子安全"这一侧的确定性需求,而不是量子计算机本身的商业化。需要克制的是,Google 那份 50 万物理比特的估算距离现有硬件仍有一到两个数量级差距,值得关注的是 2027 年 1 月的进度评审是否维持 2029 年的时间表。
