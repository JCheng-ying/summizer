# OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’
https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/

这篇文章是这一周 PQC 线索里第一次由两家前沿 AI 实验室自己出面定性,背后的命题是:当 AI 实验室同时成为密码弱点的发现者和披露者,它们说出口的每一句话都会直接变成市场信号,于是"怎么披露"本身就成了一种需要被管理的能力。这次声明想做的,是把一周以来被传言放大的恐慌,重新拉回到"弱点在数学里一直存在、不是当下的威胁、但迁移必须加速"这个框架里。

文章先梳理了事件的来龙去脉。第一,NSA 本周与其他安全机构发布声明,提到"Super Intelligence 的最新进展"(文章说明这是特朗普政府对 AI 的偏好用语)"不构成迫在眉睫的、大范围的威胁",但也称产业和政府有责任合作尽快升级数字基础设施和网络安全能力。第二,Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI 和 Oracle 随后发表简短声明,表示"强烈支持"政府的指引,并在加速向后量子密码过渡。值得注意的是,这里的名单比 [前天那篇八家公司联名](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md) 多了 Meta,两篇来源的表述不完全一致,这里按 TechCrunch 原文记录。第三,Cloudflare CEO Matthew Prince 在 X 上说,人们应当假设"任何使用 RSA 或椭圆曲线密码的东西"都可能受影响;在一条后来删除的帖子里,有人问 RSA 2048 是否已被破解,他回答"还有比那更糟的事"。文章指出,这引发了比特币和其他加密货币的大范围抛售,交易者担心它们会受到 AI 网络攻击。

文章接着提到舆论的分化:社会学家 Zeynep Tufecki 认为这是一场基于"层层叠加的可能性"的"假"恐慌,但她仍然认为行业需要问责、标准、监测和责任机制。OpenAI 和 Anthropic 的联合声明正是在回应这些担忧。文章指出,两家公司的研究人员"各自独立地"发现了保护互联网的部分密码中存在弱点,但强调这些弱点"存在于底层数学之中,一直都存在",它们的发现"不是对公众的直接威胁";两家公司一直与美国政府密切合作,文章认为这指的正是本周那份政府声明所依据的研究。声明还说,两家已经限制了这些发现的访问范围、收紧了最强模型周边的安全措施,并且不会公开方法和具体的发现时间线;同时援引图灵奖得主、密码学家 Shafi Goldwasser 本周的观点:放慢正当研究并不能阻止对手做出类似的发现。文章最后的判断是,两家公司在"放慢正当研究"(反对)和"给前沿定节奏"(支持)之间划了一条线。

需要强调的是,这篇文章和这一周的几篇报道一样,都没有说明到底是哪些算法、哪种弱点、是否涉及经典计算攻击。原文唯一具体指向 RSA 和椭圆曲线的,是 Prince 在社交媒体上的个人表态,而且他的关键一条已经删除;两家实验室的正式声明里没有点名任何算法。所以不宜把它读成"RSA 已经被 AI 攻破"。

个人看法:把这一周的几篇放在一起看,能看到一个很清楚的披露链条。[Anthropic 发现针对美国安全标准背后数学结构的理论量子攻击](2026-11-30-anthropic-finds-theoretical-quantum-attack-on-math-behind-u-s-security-standards.md) 那篇,发现是先交给 [新成立的密码学审查组](2026-11-29-cryptography-researchers-form-new-group-amid-rising-speculation-about-ai-s-abili.md) 评估的,而且对象是 ML-KEM、ML-DSA 这类后量子标准;[NSA 加速后量子迁移](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md) 和 [IBM 响应 NSA](2026-12-04-ibm-supports-nsa-call-to-accelerate-post-quantum-cryptography-migration.md) 是安全机构和产业接棒;而这篇的新信息在于,OpenAI 也"独立"发现了弱点,并且两家都选择了"不公开方法、不公开时间线"。这和 Anthropic 此前在 [推迟下一代模型、呼吁立法放慢前沿](2026-11-30-anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier.md) 里表达的"给前沿定节奏"是一致的,也和 [Anthropic 与 OpenAI 员工公开担忧模型过于强大](2026-11-24-staff-at-anthropic-and-open-ai-sound-alarm-on-advanced-models-too-powerful-to-re.md) 那条线索接上了。我的理解是,AI 实验室在密码学上的角色正在从"研究者"变成"准安全机构":它们掌握了有市场影响力的信息,却不公开细节,只给结论。这里有一个结构性的矛盾:密码学的信任恰恰来自公开审查,声明自己也说"系统通过反复经受攻击来赢得信任",但同时又不公开方法,外界只能相信它们和政府的判断。

按"先找瓶颈,再找解决瓶颈的那一层"来看,这次的瓶颈不是技术本身,而是信息不对称造成的信任缺口:市场不知道弱点在哪里,所以只能对所有用 RSA/ECC 的资产一起折价,加密货币的抛售就是这个缺口的直接表现。谁在解决这个缺口,谁就是受益的一层。第一层仍然是能"一次替所有人升级"的基础设施方,Cloudflare、AWS、Google Cloud、Azure 在 TLS 层默认启用后量子密钥交换,把迁移成本从长尾客户身上拿走;第二层是密码资产盘点、密码敏捷性和硬件信任根的供应商,比如 Thales、Entrust、Infineon、NXP 以及专做 PQC 的 PQShield、SEALSQ,因为"不知道自己用了哪些密码"才是大多数企业的真实起点;第三层是加密货币基础设施自身的迁移,[以太坊转向基于哈希的签名](2026-11-29-ethereum-plans-shift-to-hash-based-signatures-for-post-quantum-security.md) 已经是一个先例,这次抛售会给比特币社区更大的压力去讨论签名方案升级。而那些只是把"量子安全"贴在产品名上、没有真实部署能力的公司,只是蹭概念。

落到板块上:对 **AI板块**,这是一个两面的信号。一方面,两家头部实验室的模型能力强到可以独立找出影响互联网密码的弱点,并让政府据此调整政策,这是能力叙事的加分,也强化了它们作为"国家安全合作方"的地位;另一方面,"限制访问、收紧最强模型安保、不公开方法"意味着前沿模型的发布节奏和开放程度会进一步受安全考量约束,问责、标准、监测的呼声也会转化为监管成本,对依赖快速迭代的软件层估值是压力。对 **量子计算板块**,这次声明本身强调的是"新标准基于不同的数学原理、不共享这些弱点",等于再次给后量子迁移背书,量子安全这一细分方向会继续拿到真实预算;但需要注意,这次的弱点是 AI 发现的、而不是量子硬件逼近破解的结果,它利好的是量子安全和 PQC 迁移服务,而不是量子计算硬件本身。

现在还看不出这件事的实际技术分量,两家公司刻意没有给出可以被验证的信息,只能观望。值得关注的信号是:CIRG 这类独立审查组织是否会对 OpenAI 的发现也出具公开评估;以及 Cloudflare、AWS 等是否会给出默认启用后量子算法的具体日期——如果几周后迁移时间表明显提前,说明政府和实验室看到的风险比声明里说的更紧迫。
