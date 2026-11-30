# Cryptography researchers form new group amid rising speculation about AI’s ability to break encryption
https://siliconangle.com/2026/11/29/cryptography-researchers-form-new-group-amid-rising-speculation-about-ais-ability-to-break-encryption/

这篇文章表面上是一个学术组织成立的消息,背后的命题却更大:当"AI 实验室可能已经秘密攻破主流加密"这种传言能在社交媒体上发酵几周、甚至被拿来解释加密货币价格下跌时,说明市场对"密码学假设会不会突然失效"已经高度敏感。在这种环境里,真正稀缺的不是更多的猜测,而是一套可信的"如果真的出现破解,应该怎么披露、怎么通知受影响方、怎么切换到备用方案"的机制。

文章指出,一批知名密码学家成立了 Cryptography Incident Review Group(CIRG),成员包括斯坦福的 Dan Boneh、MIT 的 Yael Tauman Kalai 和 Vinod Vaikuntanathan、约翰霍普金斯的 Matthew Green。CIRG 在网站上把自己的职责写得很明确:就如何披露一次破解、如何与受影响方沟通、如何规划密码学韧性提供建议。网站链接了一份尚未发布的声明,没有指认任何已被攻破的加密系统,也没有提到任何 AI 实验室的具体发现。Vaikuntanathan 在 X 上一方面提醒大家不要相信"AI 突然能破解密码"的未经证实说法,另一方面又呼吁研究者主动用先进 AI 模型去测试现有密码系统,赶在真正的攻击者之前找到漏洞,同时投资新的密码方法和能快速部署的备用系统。他的原话核心是:在高风险场景下,过去太常为了效率牺牲保守的安全假设,应该在 Plan A 失效之前就把 Plan B 和 Plan C 准备好。

文章把这轮传言的来龙去脉梳理得比较清楚。第一,CIRG 引起关注是因为 Anthropic 软件工程师 Steve Weis 在 X 上转发了它的网站,但 Weis 随后澄清这是一个独立组织、与 Anthropic 无关,他的帖子也不是什么暗示性的官宣。第二,传言的源头据 Galaxy Digital 研究员 Alex Thorn 追溯,是 11 月 15 日一个 X 用户为解释加密货币下跌而发的帖子,声称听说某 AI 实验室破解了 ECDSA,没有任何证据,随后又衍生出"某实验室找到了高效分解大数的方法"这种可能威胁 RSA 的说法,Elon Musk 也回复称"从几个人那里听说过",同样没有给出细节。第三,传言之所以有市场,是因为最近确实出现了一系列 AI 辅助的数学突破,包括 11 月 20 日 Anthropic 数学家 Levent Alpöge 公布的黎曼猜想证明——这件事我们在 [黎曼猜想那篇](2026-11-21-ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too.md) 里写过。但文章强调,证明黎曼猜想和破解 RSA 或比特币使用的椭圆曲线签名算法没有直接关系,也没有任何知名 AI 实验室或研究者发表过相关突破。

文章接着区分了到底什么在风险之中。比特币并不使用 RSA,交易授权靠椭圆曲线数字签名,挖矿靠 SHA-256 哈希,专家认为大数分解上的突破不足以威胁这两者。安全研究者反而认为量子计算机的风险比 AI 更实在:理论上 Shor 算法可以从暴露的公钥推出私钥,只是目前还没有足够强大的量子计算机,而一旦出现,公钥已在链上暴露的钱包风险最高。Blockstream CEO Adam Back 也表示,网上猜测的数学进展不太可能影响 SHA-256 或椭圆曲线,而且比特币如果需要,可以换用 Lamport 这类基于哈希的签名方案。哥伦比亚商学院教授 Omid Malekan 则给出了一个更宏观的判断:如果密码学真的被攻破,需要担心的不是加密货币,而是整个经济,股市流动性更好、更容易做空,也离历史高位更近,反而是更诱人的目标。

个人看法:我觉得这篇文章最有价值的地方,是把"AI 破解密码"这件事拆成了三个不同层次的问题。第一层是事实层面,目前没有任何证据表明 AI 攻破了 RSA-2048 或 ECDSA,和 [DeepMind RSA 结果那篇](2026-11-25-guest-post-after-deepmind-s-rsa-results-the-case-for-qkd-on-critical-links.md) 里梳理的一致,DeepMind 的工作只是在特定条件下复现了攻击中的一步,没有恢复私钥;第二层是趋势层面,AI 确实已经能实质性地帮助密码分析,[Claude 削弱 HAWK 那篇](2026-08-07-claude-weakens-a-quantum-lock-anthropic-engineers-used-claude-mythos-to-identify-cryptographic-weaknesses-in-hawk-and-aes.md) 里 HAWK 被撤回就是先例,说明安全性估计是会变的;第三层是制度层面,一旦真的出现破解,行业缺少一个类似 CVE 那样的协调披露机制,CIRG 补的正是这一层。

从投资角度看,先找瓶颈:这件事里卡住的不是算力,也不是某项具体技术,而是"迁移速度"——全球大量系统仍建立在 RSA 和椭圆曲线之上,替换周期以年计,而威胁出现的时间点越来越不确定(量子计算机和 AI 两个变量叠加)。真正受益的是解决迁移瓶颈的那一层。第一层是后量子密码和密码敏捷性,也就是能帮企业盘点、替换加密算法的安全厂商和芯片厂商,比如 [Ethereum 转向哈希签名那篇](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md) 和 [英格兰银行催促量子安全那篇](2026-11-29-bank-of-england-urges-firms-to-move-faster-on-quantum-security.md) 体现的需求,PQShield、SEALSQ 这类公司以及 Thales、Entrust 等 HSM 厂商都在这条线上;第二层是 QKD 等不依赖计算假设的密钥分发,对应东芝、ID Quantique 等,但部署成本高,只适合关键链路;第三层才是量子计算本身,这类新闻会反复强化"Q-Day 威胁"的叙事,对量子计算板块的情绪是利好,但它并不改变量子硬件的实际进度。对 AI 板块来说,这件事是一把双刃剑:AI 在数学和密码分析上的能力被反复验证,强化了前沿模型的能力叙事;但如果传言持续发酵,监管对前沿实验室"负责任披露"的要求也可能随之收紧。

现在 CIRG 连第一份声明都还没发布,这轮传言本身大概率是噪音。但值得关注的是 CIRG 后续会不会审查具体的传闻、会不会公布第一起正式的"密码事件",以及 NIST 和各大金融监管机构是否因此加快后量子迁移的时间表——那才是会真正改变后量子安全公司订单节奏的信号。
