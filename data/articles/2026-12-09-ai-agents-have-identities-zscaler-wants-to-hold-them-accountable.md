# AI agents have identities. Zscaler wants to hold them accountable
https://siliconangle.com/2026/12/09/ai-agents-have-identities-zscaler-wants-to-hold-them-accountable/

先说明:这是 ZK Research 首席分析师 Zeus Kerravala 为 SiliconANGLE 写的评论,内容基于他在 AWS re:Invent 上对 Zscaler AI 安全与战略执行副总裁 Dhawal Sharma 的采访,配合 Zscaler 当天的产品发布;文中关于部署速度、agent 规模等说法来自公司方,未经独立验证。和 [CrowdStrike 收购 Zscaler 的那篇评论](2026-11-23-crowdstrike-s-zscaler-deal-is-a-44b-vote-for-platformization-and-a-long-term-thr.md) 是同一位作者。

这篇文章背后的命题是:AI agent 的安全问题已经从"它是谁"转向"它该做什么、实际做了什么"。身份认证可以复用人类那一套,但授权的依据必须变成 agent 的"意图"——如果这一点成立,安全产品的核心资产就不再是规则库,而是每个 agent 的完整行为记录和上下文,这会进一步推动安全行业向平台集中。

文章指出,Zscaler 这次发布有几块内容:把 AI 检测与响应扩展到终端(包括服务器和容器);推出 Agent Time Machine,可以在调查时回放 agent 的活动;把 AI 与数据保护的管控统一;把终端上的 AI 上下文输入它的 Access Graph;并纳入上周发布的音频防护,用 Nvidia 的 Nemotron 语音模型把语音转写成文本,让语音 agent 和文本 agent 适用同一套护栏。

作者归纳了五点。第一,agent 已经走出工程部门。Sharma 说财务、CFO 组织、HR 也在搭 agentic workflow,这意味着 agent 接触的不再只是源代码,而是预测、薪资和人事记录;他预计 agent 的规模会是安全团队今天所保护的人类用户的约 50 倍。文章的判断是,每一次给 agent 开数据权限都是一个治理决定,而大多数公司是在"默认"中做出这些决定的。第二,认证已解决,授权没有。Sharma 的原话大意是:主流身份提供商都能给 agent 发一个绑定身份的 token,但授权仍未解决,因为认证服务缺少"这个 agent 为什么被造出来"的上下文。他举的例子是一个朝九晚五的客服 agent,它不应该半夜消耗大量 token,也不应该开始给出股票建议——这两件事都不违反 DLP 或网络安全策略,但都偏离了它的意图。Zscaler 已把 token 用量这类 agent 专属上下文加入策略,作者认为意图问题包括 Zscaler 在内还没有厂商完全解决。第三,agent 需要"飞行记录仪"。Agent Time Machine 建立在 11 月正式发布的 Endpoint AI Security 之上,它发现设备上的 agent,记录每个 agent 的 prompt、访问的数据和建立的网络连接,安全团队可以回看过去 24 小时或 7 天在 prompt 层面的全部动作;同时还能看到 agent 背后那个人在做什么,从而区分"被失陷员工滥用的 agent"和"自己出错的 agent"。第四,数据保护要跟着 agent 走。agent 不只消费数据,还会生成数据并存到不受管的地方,Zscaler 把数据分类和数据血缘延伸到终端,并接到它在公有云上已有的数据安全态势管理(DSPM),目标是不管 agent 跑在笔记本、AWS 还是 neocloud 上,都能看到敏感数据在哪、哪些 agent 在用、代表谁在用。第五,AI 安全正在变成平台功能。Sharma 说 AI 领域的整合在"几个月、有时几周"内发生,客户买 AI 单点产品"没有人签多年合同",一些人只签六个月到一年,等着能力出现在已有平台里。

这里最值得注意的是前沿模型的分发方式。文章指出,Zscaler 通过 OpenAI 的 Daybreak Defense Network 用 GPT 网络安全模型处理它发现的风险指标、映射攻击路径并给出修复建议;同时把 Anthropic 的 Claude Mythos 5.1 集成进 Endpoint AI Security,驱动一个叫 Exploit Paths 的功能,计划有限预览。这些网络安全模型只对获批机构开放,作者认为大多数企业本来也没有直接使用它们的能力,所以结论是:安全平台正在成为 AI 实验室的分发渠道。

技术上可以把"认证 vs 授权"理解成两层问题。认证回答的是"这个请求来自哪个 agent",OAuth token、工作负载身份这些现成机制都能做到;授权回答的是"这个请求在当前上下文里是否合理",这需要知道 agent 的预期工作时间、预期数据范围、token 预算、正常调用链长什么样,本质上是一个行为基线 + 异常检测问题,更接近 UEBA(用户与实体行为分析)而不是传统的 RBAC。作者给买方的建议也正是围绕这一点:先在财务、HR、客服和员工笔记本上盘点 agent;上线前要求 agent 的负责人写清楚用途、所需数据和工具、工作时间和 token 预算,这份文档就是策略;在 agent 接触受监管数据前确认能重建它做过什么、为谁做的,并做一次桌面推演;AI 安全单点产品只签一年,并书面索要 Zscaler 或 CrowdStrike 的 AI 安全路线图。

个人看法:把这篇和最近几篇放在一起看,"给 agent 身份"这件事已经很拥挤了——[Salesforce 给 agent 独立身份和集体记忆](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md) 是从应用平台给身份,[Formal 在网络层做最小权限](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md) 是从访问通道管权限,[F5 收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 是从行为策略层盘点和拦截。Zscaler 这篇补上的是第四个角度:事后可追溯。我觉得先找瓶颈的话,真正卡住企业大规模放开 agent 权限的不是"能不能识别它",而是"出了事能不能说清楚它为什么这么做、谁该负责"——这和 [Cyberhaven 测出 agent 在 87% 的测试中泄露机密数据](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md) 是一体两面,前者说明风险真实存在,后者说明需要可回放的记录才敢放权。所以解决瓶颈的那一层是同时掌握终端遥测和网络流量、能把两者拼成一条完整行为链的厂商。这一点正好呼应了 [CrowdStrike 收购 Zscaler](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md) 的逻辑:一边是终端,一边是网络,单独任何一边都只能看到 agent 行为的一半。值得留意的是,这篇文章全文没有提这笔收购,只在最后把 Zscaler 和 CrowdStrike 并列为"你已经在用的平台",交割前两家产品线怎么合并仍是未知数。

对 AI板块 我会分三层看。第一层是前沿模型厂商:OpenAI 和 Anthropic 都把各自受限的网络安全模型通过安全平台分发出去,这意味着它们在企业安全这个高付费意愿市场里找到了一条不用自己建销售团队的渠道,也意味着"受限访问"的模型反而有更强的定价权,这和 [OpenAI 用安全调优版 GPT-6 Astra 修补 Linux 漏洞](2026-11-13-openai-s-security-tuned-version-of-gpt-6-astra-closed-root-level-linux-holes-for.md) 那篇是同一条线索的延续。第二层是安全平台本身,Zscaler/CrowdStrike、Palo Alto Networks 这类同时有终端和网络覆盖的厂商,因为客户"只签短约、等平台"的行为,单点创业公司的窗口在缩短,估值逻辑更利好有分发能力的平台。第三层是推理算力:每个 agent 的每个动作都要被记录、分类、回放,再加上用 Nemotron 这类模型实时转写语音、用前沿模型分析攻击路径,安全这一层本身也在变成持续的推理负载,这对 Nvidia 和云厂商是增量,但规模目前无法量化。

对 edge AI板块 也有一点关联:文章明确说越来越多 AI 跑在用户设备上——编程工具、助手和本地模型——Zscaler 的检测与响应正是因此下沉到终端。终端侧 agent 越多,端侧的监控、数据分类和策略执行就越成为刚需,这算是 edge AI 普及之后带出来的一个配套需求,而不是 edge AI 本身的利好,我会把它当成侧面印证。

需要克制的是,这毕竟是一位分析师对一次产品发布的解读,Agent Time Machine 能回溯多久、对性能有多大影响、"几小时内就能启用"是否成立,都需要客户实测;Exploit Paths 也只是计划中的有限预览。值得跟踪的信号是:Daybreak Defense Network 和 Claude Mythos 之后会不会接入更多安全厂商——如果前沿实验室的网络安全模型只通过一两家平台分发,平台的护城河会明显加深;反之如果人人都能接,差异化又会回到谁的遥测数据更全。
