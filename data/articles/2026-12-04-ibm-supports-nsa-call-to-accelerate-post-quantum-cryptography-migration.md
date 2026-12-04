# IBM Supports NSA Call to Accelerate Post-Quantum Cryptography Migration
https://thequantuminsider.com/2026/12/04/ibm-supports-nsa-call-accelerate-post-quantum-cryptography-migration/

先说明利益相关:这是一篇 IBM 自己发布的新闻稿,由 The Quantum Insider 原样转载,文中关于 IBM 产品能力和"已经做到什么"的表述都来自公司本身,未经独立验证。但它值得单独记一笔,因为它是这一周 PQC 线索里第一次出现"供应商主动站出来接单"的姿态:政府定调之后,下一步就是谁来卖迁移所需的产品和服务。背后的命题是,后量子密码迁移正在从一个政策议题,变成一个有明确卖方和买方的采购市场。

文章指出,IBM 表态强烈支持 NSA 加速向后量子密码过渡的要求,理由有两条:一是 AI 正在帮助发现比以往认知更新、更快的攻击方式;二是"先收集、后解密"(harvest now, decrypt later)的攻击已经在发生,也就是攻击者现在截获加密数据,等将来量子计算机足够强时再解密。IBM 给出的"资质"可以拆成三层:第一是标准层,IBM 称自己参与制定了 NIST 四项后量子密码标准中的三项,其科学家也为相关的很多密码库写过代码;第二是硬件层,IBM 称已经把后量子保护做进了 IBM z17 大型机、LinuxONE 5 和 Power11 服务器;第三是软件与服务层,包括 Red Hat OpenShift、IBM SDK Java 8、HashiCorp Vault 和 IBM Quantum Safe,用来帮助客户发现易受攻击的密码、评估暴露面并部署抗量子防护。文章还说 IBM 在本十年早些时候就开始了自身的迁移。整篇新闻稿没有给出任何客户名单、合同金额或迁移进度数据。

个人看法:把这篇和前两天的文章连起来看,时间线非常紧凑。[NSA 要求国家安全系统加速 PQC 迁移](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md)是规则制定方,[八家科技公司联名支持加速迁移](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md)是云和模型公司表态,而 IBM 这一篇则是企业 IT 供应商在第二天就把自己的产品线对上号。值得注意的是,IBM 并不在那八家联名名单里,它选择用单独的新闻稿回应 NSA,我的理解是它的目标客户不一样:联名的八家更多替互联网和云上的客户升级 TLS 层,而 IBM 卖的是银行、保险、政府这些跑大型机和私有云的客户,这一类恰恰是 NSA 文件里点到的"固件信任根换不掉、可能要换硬件"的长尾。另外 IBM 同时是量子计算机的主要建造者之一,之前写过的 [IBM 计划 1040 量子比特系统](2026-11-11-ibm-plans-1-040-qubit-quantum-system-with-next-generation-nighthawk-processors.md)和 [NEC 与 IBM 日本演示 QKD 与 PQC 融合通信](2026-11-17-nec-and-ibm-japan-demonstrate-integrated-qkd-and-pqc-communications.md)说明它两头都在下注——一边造可能威胁现有加密的机器,一边卖防御这种威胁的方案,这在商业上是很顺的闭环。

按"先找瓶颈,再找解决瓶颈的那一层"来看,迁移卡住的不是算法,而是三个具体环节:第一是盘点,大部分企业不知道自己的系统里到底用了哪些密码;第二是替换,大型机、HSM 和嵌入式设备里的密码往往跟硬件绑定;第三是密钥和机密管理,换算法意味着整套密钥生命周期都要重做。IBM 这次列出来的产品正好对应这三层(Quantum Safe 做发现与评估,z17/Power11 做硬件,Vault 做密钥与机密管理),所以它在 **量子计算板块** 里属于"量子安全"这个细分方向的直接受益方,但需要强调这是量子威胁带来的防御性预算,不是量子硬件本身的商业化。产业链上同一层的还有 Thales、Entrust 这类 HSM 厂商,以及做芯片级 PQC 的 Infineon、NXP,迁移预算最终会分散到这些公司,而不会只流向 IBM 一家。至于 **AI板块**,IBM 把"AI 在帮助发现更快的攻击"写进了自己的销售理由,这和 [Anthropic 发现针对美国安全标准背后数学结构的理论量子攻击](2026-11-30-anthropic-finds-theoretical-quantum-attack-on-math-behind-u-s-security-standards.md)那篇是同一个逻辑:AI 能力的提升正在被当成一种需要现在就定价的安全风险,这对前沿模型的能力叙事是加分,但对 AI 本身并不构成直接的收入利好,所以这里不单独挂 AI 板块信号。

新闻稿本身信息量有限,说到底只是一次表态。值得跟踪的是 IBM 下一次财报或业务更新里有没有单独披露 Quantum Safe 相关的咨询或软件收入,以及 NSA 的采购要求落地后,大型机客户是否因此提前进入 z17 的更换周期。
