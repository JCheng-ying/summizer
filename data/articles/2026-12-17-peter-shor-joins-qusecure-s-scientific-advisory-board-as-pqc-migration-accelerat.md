# Peter Shor Joins QuSecure’s Scientific Advisory Board as PQC Migration Accelerates
https://thequantuminsider.com/2026/12/17/peter-shor-joins-qusecure-scientific-advisory-board/

需要先说明:这是 QuSecure 的公司新闻稿,有明显的利益相关,文中关于产品效果的数字(比如迁移时间缩短 95%)属于厂商自述,未经独立验证。但这篇稿子里转述的政策时间线和量子资源估算本身很有信息量,它把一个问题摆得很清楚:后量子密码(PQC)迁移已经从"未来某天要做的事"变成了有明确截止日期的合规项目。

文章指出,Shor 算法的提出者、MIT 数学家 Peter Shor 加入了 QuSecure 新成立的科学顾问委员会,QuSecure 称这是 Shor 唯一担任顾问的 PQC 公司。背景有三个时间点:第一,12 月 2 日 NSA 要求国家安全系统(NSS)的所有者、运营方和供应商立即加速 PQC 迁移,理由是前沿 AI 公司向美国政府披露了新的密码学发现;第二,三天后 Anthropic 和 OpenAI 发表联合声明,将在 2027 年上半年把自己的系统迁移到 PQC,关键系统更早完成;第三,从 2027 年 1 月 1 日起,所有新的 NSS 采购必须符合 NSA 的 CNSA 2.0 算法套件。

另一个值得注意的数字是,文章称用 Shor 算法破解 RSA-2048 所需物理量子比特的公开估算,已经从 2019 年的约 2,000 万个降到今年 10 月的 22,593 个。Shor 本人的表态也很克制:我们已经有防护方法,但改造全球数字基础设施需要大量意志和编程时间,突破的时间无法确知,最近的事件表明可能比预期更早,而等到确定时再动手可能就太晚了。QuSecure 的产品 QuProtect R3 的卖点是不改写应用、集中式地发现和替换加密,文中称在美国空军部署中把迁移时间缩短了 95%。

这篇和之前几篇是一条线:[NSA urges national security systems to accelerate post-quantum cryptography migration](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md)、[Leading tech companies back faster shift to post-quantum cryptography](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md)、[IBM supports NSA call to accelerate post-quantum cryptography migration](2026-12-04-ibm-supports-nsa-call-to-accelerate-post-quantum-cryptography-migration.md),以及区块链侧的 [Ethereum plans shift to hash-based signatures for post-quantum security](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md)。今天这篇的增量信息是"2027 年 1 月 1 日的 CNSA 2.0 采购门槛"这个硬节点,以及物理比特估算的快速下降。

个人看法:先找瓶颈。PQC 迁移的瓶颈不是算法,NIST 标准已经有了,瓶颈是"大型组织根本不知道自己的加密用在哪里",也就是加密资产清点和替换的工程量。所以受益的层次会是:第一层是加密发现与"加密敏捷性"平台,QuSecure 这类做集中替换的公司,以及传统 PKI 和身份安全厂商(比如 Entrust、DigiCert、Thales)都在这一层;第二层是硬件安全模块和芯片,HSM、TPM、网络设备的固件都需要升级到 PQC 算法,这会带来一轮设备更换周期;第三层是量子计算板块本身,物理比特需求从 2,000 万降到两万多,这是纠错和算法优化的进展,说明"有用的容错量子计算机"的门槛在下降,对 IonQ、IBM 这些硬件路线是间接利好。

把这件事挂到板块上:它直接利好量子计算板块里的量子安全子方向,因为 CNSA 2.0 给了一个确定的采购截止日期;同时和 AI 板块有一条新的联系,也就是文章所说的 AI 正在加速密码分析,前沿 AI 公司本身成了推动 PQC 迁移的力量。不过 QuSecure 是未上市公司,22,593 这个估算也需要看原始论文的假设条件。值得跟踪的是 2027 年 1 月之后联邦采购合同里 PQC 相关条款的实际执行力度,这会比任何新闻稿都更能说明这条赛道的真实需求。
