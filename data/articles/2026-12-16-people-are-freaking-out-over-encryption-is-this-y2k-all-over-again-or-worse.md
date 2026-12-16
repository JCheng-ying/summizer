# People are freaking out over encryption. Is this Y2K all over again – or worse?
https://siliconangle.com/2026/12/16/people-are-freaking-out-over-encryption-is-this-y2k-all-over-again-or-worse/

这篇文章讨论的是一个正在从"量子计算远期风险"变成"企业 IT 当期预算"的问题：后量子密码（PQC）迁移。过去大家默认量子计算机能破解 RSA 还需要十年以上，所以迁移可以慢慢来；而过去两周 AI 实验室和政府机构的一连串披露，让这个时间表突然变得不确定。如果这个判断成立，PQC 迁移会成为历史上规模最大的 IT 现代化工程之一，而它的真正瓶颈不在算法，而在"企业根本不知道自己的密码学用在哪里"。

文章用一家大型国际银行的桌面推演开头：这家银行模拟"一项计算突破让现有加密大面积失效"的场景，第一个发现就是它不知道自己将近一半的密码学部署在哪里。这家银行有 4000 到 5000 个应用和系统，其中 400 到 600 个属于关键系统；其网络韧性负责人估计，全力投入的话关键系统不到两年可以升级完，其余还要四到五年，总成本在 5000 万到 1.5 亿美元之间。这位高管还提到，上一次迁移到 RSA 和 256 位加密时，有些系统拖了将近十年。这些说法来自 SiliconANGLE 旗下 theCUBE Research 委托 Qualitate 做的实地调研，银行未具名。

文章梳理了这轮恐慌的时间线。第一，11 月 30 日 Anthropic 发表研究，描述一种理论上的量子计算技术，能比此前预期更高效地求解美国政府两项新 PQC 标准背后的某些数学问题；但根据 Cryptography Incident Review Group 的判断，所需计算资源极其庞大，对已部署系统没有直接威胁。第二，两天后 NSA 发布公告，要求国家安全系统的运营方和供应商立即向 PQC 过渡，八家大型科技公司表态支持加速。第三，12 月 5 日 Anthropic 和 OpenAI 分别披露，其研究人员用未发布的模型在当前互联网使用的部分密码学数学基础中发现了弱点，细节只私下告知政府，并表示不影响新的 PQC 标准。文章指出，这两类发现性质完全不同——一个是针对 PQC 的理论量子攻击，一个是 AI 在经典密码学里找到的数学弱点——但在舆论里被混为一谈。Forcepoint 的 David Saunders 明确说，流传的"RSA-2048 已被攻破"并不成立；SecurityScorecard 的 CEO 也认为恐慌被夸大了，发表数学突破和把它变成可规模化的攻击之间差距巨大。

技术上，文章解释了为什么 RSA 和椭圆曲线会怕量子：它们依赖的是"正向计算容易、反向求解极难"的数学问题（大数分解和椭圆曲线离散对数），而 Shor 算法能让量子计算机高效求解这两类问题。NIST 在 2024 年 8 月定稿的前三项 PQC 标准里有两项基于格（lattice），即高维空间中的点阵结构，它们仍跑在经典计算机上，优势在于目前没有已知的量子方法能有效攻破。文章还提到"先收集、后解密"（harvest now, decrypt later）的威胁：信用卡号过几年就没价值，但基因数据、飞机工程参数、在研药物配方的保密期可能超过十年，这直接压缩了迁移的时间窗口。数字签名同样面临风险，SecurityScorecard 称之为"先收集、后否认"——签名算法一旦被攻破，合同签名的真实性就可以被质疑。

政策层面，文章提到美国第 14412 号行政令要求联邦机构在 2030 年底前采用抗量子密钥、2031 年底前采用抗量子数字签名，另有十多个国家发布了类似指引，业内普遍预计 2035 年前完成过渡。但私营部门准备不足：IDC 对 815 位受访者的调查显示，只有 14% 认为自己"非常有准备"；Thales 今年的调查显示，只有 34% 的组织知道自己所有数据（包括加密密钥）存放在哪里。OX Security 的 CEO 一句话点出核心：复杂性在于发现，而不是算法。Kyndryl 建议企业用接下来六个月做资产盘点，并建立"密码学物料清单"（CBOM），类似已经普遍使用的软件物料清单。（原文抓取到此处被截断。）

个人看法：这篇其实是把我们过去两周写过的几条线串起来的一篇综述——[Anthropic 的理论量子攻击](2026-11-30-anthropic-finds-theoretical-quantum-attack-on-math-behind-u-s-security-standards.md)、[NSA 要求加速 PQC 迁移](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md)、[八家科技公司支持加速](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md)、[OpenAI 和 Anthropic 称新发现的漏洞不构成直接威胁](2026-12-05-openai-and-anthropic-say-newfound-cryptography-vulnerabilities-aren-t-an-immedia.md)，以及 [Zapata 的 Q-Day 时钟](2026-12-15-zapata-quantum-launches-q-day-clock-for-encryption-risk-planning.md)、[英国央行催促加快量子安全](2026-11-29-bank-of-england-urges-firms-to-move-faster-on-quantum-security.md)。它最有价值的不是又一次复述时间线，而是把瓶颈说清楚了：算法已经有了，NIST 标准也定了，真正卡住的是密码学资产的发现与盘点。

按"先找瓶颈再找解决瓶颈的那一层"来拆，受益的层次会是：第一层是密码学发现与资产盘点工具，也就是能扫描代码、依赖、容器、证书、固件并生成 CBOM 的公司，文章里出现的 Snyk、OX Security 属于应用安全这一侧，Keyfactor、Venafi（已被 CyberArk 收购）、Entrust 这类证书与密钥管理厂商也在这一层；第二层是密钥管理和硬件安全模块（HSM），Thales、Entrust、Utimaco 这类需要整体替换成支持格密码的设备，这是有确定订单的硬件更新周期；第三层是集成与咨询，Kyndryl、IBM Consulting、Accenture 这类能替银行把 5000 个系统逐一改完的服务商，文中那家银行 5000 万到 1.5 亿美元的预算大部分会流向这一层；第四层才是量子本身，也就是 QKD、量子网络这些更前沿的方案，此前写过的 BT 与 Ciena、Toshiba 等都在这条线上，但它们和 PQC 是互补关系而不是主线。

对量子计算板块来说，这篇文章的含义是双向的。一方面，PQC 的紧迫性从侧面印证了市场对"量子计算机在可见时间内变得实用"的预期在提前，文章本身也写到"最近的进展显示量子计算机可能在两年内具备商业实用性"——这是文章的说法，我认为应当谨慎看待，因为能运行 Shor 算法破解 RSA-2048 的容错量子机和"商业实用"不是同一个门槛。另一方面，真正当期拿到钱的是量子安全和传统安全厂商，而不是量子硬件公司。对 AI板块，这件事带来一个新的变量：AI 不只是消耗算力的应用，也开始成为发现密码学弱点的工具，这让前沿模型实验室在国家安全层面的地位上升，同时也带来更多监管约束，此前 [NSA 要求 AI 实验室暂停相关研究](2026-12-06-nsa-told-ai-labs-to-halt-ai-enabled-encryption-research-as-it-mulls-tighter-rest.md)、[Anthropic 禁止用 Claude 研究广泛使用的加密算法漏洞](2026-12-08-anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encrypti.md) 就是信号。

和 Y2K 相比，文章引用 Thales 的说法最准确：Y2K 有一个确定的悬崖日期，而这次没人知道悬崖在哪里。没有确定截止日的迁移，在企业里通常会被一拖再拖，除非监管强制。所以现在还很难说这会变成一场 Y2K 式的集中支出潮还是一个十年慢周期。值得跟踪的是两个具体信号：一是金融监管机构（美联储、OCC、欧洲央行）是否会像美国联邦机构那样给出硬性的 PQC 截止日期；二是大型银行和电信运营商的 HSM、证书管理采购订单是否在 2027 年上半年出现明显放量。
