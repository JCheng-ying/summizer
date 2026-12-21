# Guest Post: Why Post-Quantum Cryptography Needs an AI Stress Test
https://thequantuminsider.com/2026/12/21/ai-change-testing-post-quantum-cryptography/

先说明一下来源:这是 The Quantum Insider 上的一篇客座文章,作者是一家安全研究机构(X-Labs)的高级安全研究员,文中提出的 "PQC-AI Lab" 是作者自己设想的实验框架,还没有任何实验结果,所以下面关于这个框架的部分只能当作一个提议来看,不是已经被验证的结论。

这篇文章真正想说的命题是:过去几年整个安全行业把"后量子迁移"当成一次性的工程,换掉 RSA、ECC、DH,装上 NIST 的新标准就算完成了;但如果 AI 开始能参与密码分析,那么"一个数学问题到底有多难"这件事本身就不再是一个稳定的常数,密码学会从"一次性迁移"变成"持续被压力测试、随时准备再换"的状态。这对量子安全和 AI 两个产业的意义都比单纯的"Q-Day 什么时候来"要大。

文章先把基础讲清楚:今天的公钥密码学本质上是在押注某些数学问题足够难,RSA 押的是大数分解,ECC 和 DH 押的是离散对数,而 Shor 算法在足够强的量子计算机上可以把这些问题变得可解。文章指出,真正的风险不是从量子计算机造出来那天才开始,而是从现在就开始,因为攻击者可以今天截获加密通信、存起来,等将来有了量子计算机再解密,也就是 Harvest Now, Decrypt Later。所以 NIST 在 2024 年 8 月发布了第一批三个 PQC 标准:用于密钥建立的 ML-KEM、用于数字签名的 ML-DSA,以及基于哈希的签名 SLH-DSA,其中前两个建立在格(lattice)数学结构上,第三个建立在哈希函数上。文章特别强调一个常见误解:PQC 并不需要量子计算机,它就是跑在今天普通计算机上的、换了一套数学难题的算法。

文章的核心转折在于,这些新算法"对已知的量子攻击有抵抗力",不等于"对未来的新发现有抵抗力",而 AI 恰好在加速这种新发现。文章列了一条时间线:2026 年 7 月,Anthropic 发布研究称其 Claude Mythos Preview 模型对两个目标找到了新的密码分析攻击,一个是当时还是 NIST 候选的后量子签名方案 HAWK,另一个是 10 轮中只保留 7 轮的 AES-128;11 月 30 日,Anthropic 披露了一项 AI 辅助的研究,描述了针对某些格相关数学问题的新的理论量子攻击,因为格正好是 ML-KEM 和 ML-DSA 的基础,所以引起很大关注;12 月 1 日和 2 日,英国 NCSC 和澳大利亚 ASD 分别表示这些发现并不构成对现有标准化后量子算法的实际攻击,并继续鼓励机构迁移到 PQC;12 月 5 日,Anthropic 和 OpenAI 发表联合声明,确认双方各自独立发现了部分现有密码学中的数学弱点,但这些发现和 Anthropic 的格研究是分开的,也不影响 NIST 的后量子标准。这几件事我们之前都分别写过,包括 [Claude 用 Mythos 找出 HAWK 和 AES 弱点](2026-08-07-claude-weakens-a-quantum-lock-anthropic-engineers-used-claude-mythos-to-identify-cryptographic-weaknesses-in-hawk-and-aes.md)、[Anthropic 格研究是否会成为 QKD 的 ChatGPT 时刻](2026-12-01-could-anthropic-s-lattice-research-be-the-start-of-qkd-s-chatgpt-moment.md)以及 [OpenAI 和 Anthropic 称新发现的密码漏洞不构成即时威胁](2026-12-05-openai-and-anthropic-say-newfound-cryptography-vulnerabilities-aren-t-an-immedia.md),这篇文章的价值在于把它们串成了一条线。

文章接着提出了一个区分:第一是算法层面的弱点,也就是数学难题本身被发现没有那么难;第二是实现层面的弱点,即使数学本身是安全的,实现时的随机数生成不安全、密钥管理不当,同样会让整个系统失守。所以作者认为未来的密码安全要同时评估"算法强度"和"实现安全"。基于这个判断,作者提议搭一个叫 PQC-AI Lab 的小型实验框架,由一个 AI 推理代理、一个受控的密码环境和一个验证引擎组成,AI 负责找弱点,验证引擎负责确认这些弱点是不是真的,因为 AI 有时会生成看起来很有说服力但数学上是错的解释。实验覆盖四个方向:第一是故意削弱的 RSA 配置;第二是简化的 Learning with Errors 问题,看 AI 能不能识别故意设置得不安全的格参数;第三是受控 PQC 实现里的随机数和密钥管理问题;第四是模拟一次弱点被发现后,AI 能不能帮忙定位受影响系统并给出缓解方案。文章认为光证明 AI 能找出一个已知弱点是不够的,需要把三种方法放在一起比:传统的规则加数学工具分析、单纯用推理模型(LLM)分析、以及让 AI agent 调用计算工具并多轮自我检验的 agentic 分析,对比检测准确率、误报率、发现时间和需要多少人工介入。

最后文章落在"密码韧性"上:假设一个机构已经从 RSA 迁到了 ML-KEM,几年后 AI 辅助研究发现 ML-KEM 有重大弱点(作者明确说这是假设情景),具备密码韧性的机构可以快速定位受影响系统并以最小代价恢复安全。过渡期的一个对冲办法是混合密码,传统算法和后量子算法叠加使用,像一扇门上两把不同的锁,坏了一把另一把还能顶住,但代价是实现、集成和维护的复杂度都会上升。

个人看法:这篇文章把我之前读这几篇 Anthropic/OpenAI 密码学新闻时的一个模糊感受讲清楚了,就是"量子威胁"和"AI 威胁"其实不是两件事,而是同一件事的两个加速器:量子计算机把某些难题从"不可能"变成"可能",AI 把发现新解法的时间从"几年"压缩到"几个月"。所以真正的瓶颈其实不是"哪个 PQC 算法最安全",而是大多数机构根本不知道自己的系统里哪里用了什么密码、用了多少,也就是密码资产清点和可替换能力(crypto-agility)。这和 [Zapata 推出 Q-Day 时钟](2026-12-15-zapata-quantum-launches-q-day-clock-for-encryption-risk-planning.md)、[Eigenorbit 重算 RSA-2048 和格攻击的量子资源估计](2026-12-18-eigenorbit-reruns-quantum-resource-estimates-for-rsa-2048-and-lattice-attacks.md)、[密码学研究者因 AI 破解能力的猜测组建新团体](2026-11-29-cryptography-researchers-form-new-group-amid-rising-speculation-about-ai-s-abili.md)这几篇是一条线,Q-Day 的时间表在被不断往前拉,而且拉动它的不只是量子硬件。

按照"先找瓶颈,再找解决瓶颈的那一层"来看,受益的层次会是:第一层是量子计算板块里的后量子安全公司,但不是所有喊 PQC 的公司都受益,真正受益的是做密码资产发现、迁移编排和 crypto-agility 的那一层,比如 [QuSecure](2026-12-17-peter-shor-joins-qusecure-s-scientific-advisory-board-as-pqc-migration-accelerat.md) 这一类,以及 IBM、Thales、Entrust、PQShield 这类能提供硬件安全模块和 PQC 库的厂商,因为"随时可能要再换一次算法"这件事会让迁移从一次性项目变成持续订阅的服务;第二层是混合方案和 QKD,如果格密码这条主线反复被质疑,"数学加物理"双保险的 QKD 叙事会被加强,这在之前 NEC/IBM Japan、BT/Ciena 的几篇里已经看到了苗头;第三层是 AI板块,前沿模型公司(Anthropic、OpenAI)在密码分析上展示的能力,本身就是模型推理能力的一个非常硬的证据,而"AI 密码分析压力测试"如果真的变成行业标准流程,又会是一块新的推理算力需求,继续利好底层算力。但需要提醒的是,这是一篇客座观点文章,PQC-AI Lab 只是一个设想,NCSC、ASD 和两家模型公司自己都说现有标准没有被实际攻破,现在离"PQC 标准失效"还很远。

值得跟踪的信号是 NIST 或各国安全机构会不会正式把"AI 辅助密码分析"纳入算法评估流程,如果出现这种制度性的变化,crypto-agility 这一层的需求就会从"建议"变成"合规要求"。
