# Could Anthropic’s Lattice Research Be the Start of QKD’s ChatGPT Moment?
https://thequantuminsider.com/2026/12/01/could-anthropics-lattice-research-be-the-start-of-qkds-chatgpt-moment/

(说明:这是一篇客座评论,作者包括海法大学、特拉维夫大学的研究者和一位 Tal Ventures 的人士,立场明显偏向推动 QKD;文中对 Anthropic 研究和 CIRG 评估的描述可以和前一天的报道对照,但"QKD 应该被采用"属于作者观点。)

这篇文章讨论的是,当 AI 开始参与密码分析之后,长期保密数据的保护逻辑是否需要从"选一个足够难的数学问题"扩展到"选一个根本不依赖数学难题的机制"。如果这个论证成立,量子密钥分发(QKD)就有机会从一个被政府机构反复否定的小众技术,变成长期机密链路上的一个补充层。

文章首先把 Anthropic 结果的边界交代清楚,这一点和 [Anthropic Finds Theoretical Quantum Attack on Math Behind U.S. Security Standards](2026-11-30-anthropic-finds-theoretical-quantum-attack-on-math-behind-u-s-security-standards.md) 一致:Claude 的一个内部研究版本帮助发现了一种针对特定结构化格问题的新量子算法,这类问题是 ML-KEM 和 ML-DSA 的数学基础;但攻击需要大规模量子计算,它的渐近优势体现在一个叫"环维度"的参数增长上,而两个标准恰恰把这个参数固定住了。文章引用 CIRG 的估计,即使 2 的 1000 次方次量子操作也远远不够攻破最小参数。Anthropic 也没有报告针对主流格密码的经典攻击改进。

文章的核心论点在后面。第一,"密码敏捷性"只能保证未来能换算法,却收不回已经被对手录下来的流量,也就是"先收集、后解密"的威胁:两个数据中心之间交换一份要保密二十年的工程档案,如果未来某种攻击能从录下的 PQC 握手里恢复密钥,那么即使组织已经换成更强的算法,这份档案也会被读出来。第二,QKD 用量子信号加一个经过认证的经典信道建立共享密钥,如果物理模型、设备和本地处理满足安全证明的假设,密钥的保密性可以抵御无限算力——一个新的格算法无论多聪明,都无法推翻一个从未假设格问题困难的证明。第三,把 QKD 和 PQC 组合成适当的混合方案,即使 PQC 部分日后失效,会话密钥仍可保密;而且认证只需要在交换进行时有效,即使认证方案多年后被破解,也不会泄露早先建立的 QKD 密钥。文章也承认另一种做法是混合不同数学基础的 PQC 方案,比如基于结构化格的 ML-KEM 加上 NIST 在 2025 年选中的基于纠错码的 HQC,而 QKD 能把安全假设进一步多样化。

文章同样把反方意见写得很完整。美国国家安全局(NSA)在 2026 年 10 月 1 日的文章里表示,除非技术限制被克服,否则不推荐在国家安全系统中使用 QKD;英国国家网络安全中心(NCSC)也不支持 QKD 用于政府或军事用途。反对理由集中在认证、实现保障、基础设施复杂度、运营韧性和成本:QKD 需要专用光学硬件和合适的光纤或自由空间信道,长距离网络依赖可信中继,每个中继都是一个需要保障安全的地点;NSA 还警告 QKD 可能增加对拒绝服务攻击的敏感性,商用 QKD 设备也已被发现存在实现漏洞。文章还提醒,QKD 生成的密钥如果拿去配合 AES 使用,得到的密文也并不能抵御无限算力。最后,作者给 QKD 厂商列出了"举证清单":在真实距离和条件下的密钥速率和可用性、针对侧信道和实现漏洞的独立评估、密钥中断时的行为、每个可信中继的位置与保护、覆盖组合器和认证的安全论证,以及真实的总拥有成本。

个人看法:这篇和 [Guest Post: After DeepMind's RSA Results, the Case for QKD on Critical Links](2026-11-25-guest-post-after-deepmind-s-rsa-results-the-case-for-qkd-on-critical-links.md) 是同一类文章,都是借 AI 实验室的密码学成果为 QKD 发声。我觉得这类论证有一个值得肯定的地方:它没有说 PQC 不行,而是精确地指出了 PQC 和 QKD 保护的是不同时间维度的风险——PQC 防的是"现在被破解",QKD 防的是"未来被追溯破解"。但它也暴露了 QKD 真正的问题不是理论,而是工程和信任链:可信中继、侧信道、设备认证,每一项都需要证据,而作者自己也承认这些证据目前还不够。最近几周其实已经出现了不少相关动作,比如 [芝加哥到欧洲 8,000 公里的 QKD+PQC 混合网络](2026-11-18-hybrid-qkd-and-pqc-network-connects-chicago-and-europe-across-8-000-km.md)、[NEC 和 IBM 日本的 QKD 与 PQC 集成演示](2026-11-17-nec-and-ibm-japan-demonstrate-integrated-qkd-and-pqc-communications.md)、[IDEMIA 与 IonQ 的 QKD 互操作验证](2026-11-17-idemia-and-ionq-validate-qkd-interoperability-for-enterprise-security.md),以及今天 [Falqon Systems 牵头的 750 万欧元欧洲 QKD 项目](2026-12-01-falqon-systems-to-lead-7-5-million-european-qkd-project.md),方向都是"混合"而不是"替代",这和这篇文章的结论一致。

投资角度,先找瓶颈:QKD 的瓶颈不是需求叙事,而是监管认可——只要 NSA 和 NCSC 不松口,美英政府和国防这两个最大的长期保密客户就进不来。所以短期真正受益的仍然是 PQC 迁移这一层,包括 PQC 软件方案商、HSM 厂商和安全芯片,这是确定性的;第二层是 QKD 设备和光通信厂商,比如 Toshiba、ID Quantique(已被 IonQ 收购)以及做量子网络的电信运营商,它们的机会更可能先出现在欧洲和亚洲的金融、电网和电信关键链路上,而不是美国国防;第三层是光纤基础设施和波分复用设备,因为 QKD 和经典流量共纤需要精细的损耗和噪声工程。对 **量子计算板块** 来说,这类文章是情绪上的温和利好,但要注意 QKD 属于量子通信而不是量子计算,两者的商业逻辑完全不同,不能因为"量子"两个字就一起炒;对 **AI板块** 来说,它再次说明前沿模型在专业数学研究上的能力正在被安全行业当成一个真实变量来对待。

现在还在观望阶段。值得跟踪的信号是 NSA 或 NCSC 的立场有没有任何松动,以及会不会有 QKD 厂商真的按照文章那份清单公开独立评估报告和真实部署数据——如果有,这类文章的论点才算真正被验证。
