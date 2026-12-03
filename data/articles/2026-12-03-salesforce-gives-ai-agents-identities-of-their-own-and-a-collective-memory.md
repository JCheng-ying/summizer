# Salesforce gives AI agents identities of their own and a collective memory
https://siliconangle.com/2026/12/03/salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory/

(说明:这是一篇以 Salesforce 首席营销官采访为主体的产品发布报道,信息基本来自公司方面,功能效果未经独立验证。)

这篇产品新闻背后更大的命题是:企业 AI 正在从"造 Agent"进入"管理一群 Agent"的阶段。当每个部门、每个员工都能用不同平台搭出自己的 Agent 时,真正稀缺的不再是 Agent 本身,而是一层统一的基础设施,决定这些 Agent 能看什么、能做什么、记住了什么、以及这些知识能不能在不同平台之间流动。谁占住这一层,谁就有机会在模型方掌握用户入口的格局里保住自己的位置。

文章指出,Salesforce 这次发布了两项 Agent 基础设施更新。第一是 Agent Identity,给每个 Agent 一个独立身份和带范围的权限开关。Motamedi 举的例子是:过去一些 Agent 直接继承员工本人的全部权限,而现在可以单独设定,比如允许它读取客户账户信息、起草邮件,但不允许直接发送,必须由人审核后才能发出。文章认为,人能凭直觉判断什么信息该保留、什么场合不该做什么事,而 Agent 没有这些社会线索,只能通过程序化的方式去约束:限制它能访问的信息、在输出端设护栏、并对动作进行监控。Agent Identity 就是试图把组织边界编码进 Agent 的运行环境,并且让用户和 IT 管理员都看得见。

第二是 Agent Memory。文章指出,Salesforce 的 Data 360 平台原本已经能给 Agent 提供企业数据和业务上下文,而 Agent Memory 的区别在于,它捕获的是 Agent、员工和客户互动过程中新产生的信息。例如客户在和销售 Agent 对话时提到公司准备进军欧洲,这条信息本来不在 CRM 里,但对负责营销活动的 Agent、或者负责续约的另一个销售 Agent 都有价值;Agent Memory 的作用就是让它不停留在那一次对话里,而是变成全企业 Agent 共享的知识。文章还提到,Salesforce 正在开发所谓的"context packs",企业可以通过界面划定范围,把这些积累下来的业务知识分享给 Salesforce 自家 Agentforce 平台以外的 Agent,例如基于 Amazon Bedrock 或 OpenAI Codex 构建的 Agent。

个人看法:我觉得这两项功能可以放在一个更大的框架里看,目前企业 Agent 落地卡住的其实有三类问题:1. 权限问题,也就是 Agent 到底以谁的身份行事、出事了责任落在谁身上,这在 [AI agents leaked confidential data in 87% of 100 test runs, Cyberhaven finds](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md) 和 [Meta's AI agent Muse is mixing up conversations and exposing private data](2026-11-19-meta-s-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report.md) 里已经暴露得很清楚;2. 记忆问题,也就是 style_reference 第 5 篇讲的 Transformer 缺乏长期目标保持能力,需要在模型外面加一层记忆管理,学术界的 [MEMCON](2026-11-21-researchers-at-ucla-washington-and-northwestern-release-memcon-for-agents.md) 和这次 Salesforce 的 Agent Memory 其实是同一个方向在研究端和商业端的两个版本;3. 数据入口问题,也就是 Agent 要从哪里拿到企业数据,[Dell 的统一网关](2026-11-17-dell-puts-a-single-gateway-between-enterprise-ai-agents-and-the-data-they-crave.md) 和 [Onyx 给 Glean 加的治理层](2026-11-13-exclusive-onyx-security-brings-ai-agent-governance-to-glean-s-enterprise-ai-plat.md) 都在抢这个位置。Salesforce 这次同时押了前两类,而 context packs 则是第三类的变体。

结合前一天写的 [Salesforce 财报](2026-12-02-salesforce-s-stock-nosedives-as-soft-guidance-undermines-a-stellar-quarter.md) 来看,这次发布的定位就更清楚了:财报里 ChatGPTforce、Copilot、Claude 三个集成已经说明 Salesforce 在主动把自己放到"被大模型调用的数据和权限层",而 context packs 允许把记忆分享给 Bedrock、Codex 上的 Agent,等于进一步承认用户入口不一定在 Agentforce 里。这是防守型的策略——如果入口守不住,那就把自己做成所有 Agent 都绕不开的身份、记忆和上下文底座。但问题在于,身份和权限管理这一层,云厂商(AWS、Microsoft、Google)、身份安全公司(Okta、CyberArk 这类)以及模型方自己都有天然的切入点,Salesforce 的优势只在于它已经握有大量客户互动数据。

从投资角度先找瓶颈:企业 Agent 现在卡住的不是模型能力,也不是算力,而是"能不能放心地让一群 Agent 拿着真实权限去干活"——权限边界、可审计性、跨 Agent 的知识共享。所以对 AI板块要分层看:第一层仍然是算力和云基础设施(NVIDIA、AWS、Microsoft),Agent 共享记忆、互相调用只会让推理调用次数增加,这一层不论谁赢都受益;第二层是真正解决瓶颈的治理和记忆中间层,包括身份安全、Agent 监控、记忆管理这类公司和产品,这是这篇文章真正指向的受益层;第三层是 Salesforce 这类按席位收费的 SaaS 应用层,这次发布更像是为了守住数据护城河,而不是一个能马上带来收入增量的产品,对它自身估值的意义还要看能不能单独收费。现在还处于各家都在发概念的阶段,值得跟踪的具体信号是 Agent Identity 和 Agent Memory 是否单独定价、以及 context packs 有没有真正和 AWS 或 OpenAI 签下双向打通的合作。
