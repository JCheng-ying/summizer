# Google unleashes Gemini agent to transform the way people get work done
https://siliconangle.com/2026/12/09/google-just-unleashed-gemini-agent-to-transform-the-way-people-get-work-done/

(说明:文章内容基本来自 Google Cloud CEO Thomas Kurian 的博客和发布会口径,早期客户案例也是 Google 提供的,效果描述未经独立验证。TechCrunch 同一天对同一发布做了报道,这里合并在这一篇里写,不单独成文。)

这次发布背后更大的命题是:企业 AI 的竞争单位正在从"模型"变成"agent 平台",而一个 agent 平台一旦允许接入竞争对手的模型,模型本身就开始被当作可替换的零部件。Google 自己是前沿模型厂商之一,却在自家旗舰 agent 里把 Anthropic 的 Claude 和 OpenAI 的模型放进同一个下拉菜单——这说明它判断未来企业客户的锁定点在工作流、记忆和权限治理,而不在哪个模型更强。

文章指出,Google 10 月发布的 Gemini agent 现在向全球客户全面开放,深度集成进 Google Workspace,覆盖从几人初创公司到大型集团的各种规模。它基于 Google 最强的推理模型 [Gemini 4 Neon](2026-11-18-google-s-latest-midtier-model-gemini-4-neon-is-three-times-faster-than-carbon-an.md),但会把较简单的任务动态路由给 Gemini Flash 这类更快更便宜的模型,以节省 token 消耗。用户也可以选择第三方模型,包括 Anthropic 的 Claude Opus 5.5 和 Claude Sonnet 5.5,OpenAI 的首批模型下周接入,Model Garden 里还有 200 多个其他模型。设计上它是"整个组织一个通用 agent",可以在网页、iOS/Android、命令行、Slack 或 Workspace 里被调用,始终保留每个人的完整上下文;因为常驻云端,用户布置任务后可以合上电脑,回来再看结果。

这次新增的是"minis"——可以用自然语言创建的无代码子 agent。文章提出有两类:第一类是个人 minis,作为用户主 agent 的延伸,用用户自己的凭据运行,只访问被授权的系统和数据,用户可以开多个并行处理不同任务;第二类是团队 minis,作为"协作同事"对整个团队可用,各自有独立的企业身份、@agents 邮箱地址以及自己的日历和 Drive,访问私有数据需要单独授权。治理上,两类 minis 都由统一的管理员控制台管理,安全团队可以通过 Microsoft Entra ID 或 Google Identity 强制最小权限、把敏感任务隔离在临时虚拟机里运行、并在 mini 执行敏感操作或对外通信前设置人工审批节点。生态上,Gemini agent 接入了 300 多个 Model Context Protocol 连接器和 20 个经过验证的插件,来源包括 Adobe、ServiceNow、GitHub、Atlassian 和 Salesforce。TechCrunch 的报道补充了一个产品层面的观察:Meta 的 Muse、OpenAI 的 Dots 和 Google 的 minis 都选择给 AI 助手加上色彩鲜艳的卡通形象,把"看不见的软件"做得更容易被普通用户接受。

拆开看,这次发布其实是在同时解决企业部署 agent 的三个瓶颈。第一是上下文,Kurian 的原话大意是,过去的 AI 工具停留在单文件、单应用的 copilot,一协作就丢上下文,所以 Gemini agent 的卖点是"一个跨所有应用共享的云端记忆";第二是成本,动态路由本质上是把一次任务拆成多个步骤、每步匹配最便宜够用的模型,这和数据中心里按负载调度不同规格的 GPU 是同一个思路;第三是权限和问责,给每个团队 mini 一个独立身份和邮箱,意味着 agent 的每个动作都能被审计到一个具体的"员工"身上。

个人看法:第三点和这两天写的几篇连起来看很清楚。[AI agents have identities — Zscaler wants to hold them accountable](2026-12-09-ai-agents-have-identities-zscaler-wants-to-hold-them-accountable.md)、[Formal raises $35M to enforce least-privilege security for AI agents](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md) 都在讲"agent 需要身份和最小权限",现在 Google 直接把这件事做成了平台的默认设计,甚至接入了微软的 Entra ID。这对独立的 agent 安全初创公司是双刃剑:需求被证实了,但平台方也在把这一层收进自己的产品里。同样,[Meta 的 Muse 被曝混淆对话、泄露隐私数据](2026-11-19-meta-s-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report.md) 那篇说明,消费级 agent 在权限隔离上已经出过事,Google 在企业版里强调人工审批节点和临时虚拟机隔离,某种程度上是在回应这类风险。

按"先找瓶颈,再找解决瓶颈的那一层"来看,企业 agent 当下卡住的不是模型能力,而是:第一,长任务执行的可靠性(style_reference 第五篇讨论的长期目标保持问题,常驻云端、跑完再回来看的模式恰恰最依赖它);第二,跨系统的权限治理;第三,推理成本。所以受益层次是:第一层仍然是推理算力,agent 常驻云端、主动执行、并行开多个 minis,每个用户消耗的 token 是聊天机器人的数倍,这对 **AI 板块** 的算力基础设施——Google 自己的 TPU 和云、Nvidia、以及高速互联——是最确定的需求增量;第二层是被接入的模型厂商,Anthropic 和 OpenAI 的模型出现在 Google 的分发渠道里,意味着模型层可以通过竞争对手的平台触达企业客户,但同时也意味着模型被"商品化"成可路由的选项,定价权在往平台方转移;第三层是被连接的企业 SaaS,ServiceNow、Salesforce、Atlassian、Adobe 这些成为 agent 的工具端,短期是新的调用入口,长期则要面对"用户不再打开你的界面"的风险。

但要克制地看,企业 agent 的真实渗透率还缺乏独立数据,文章里的案例(比如 Deloitte 一位合伙人说做 PPT 从几小时缩短到 30 分钟以内)都是 Google 挑选的个例。值得跟踪的是 Google Cloud 下一次财报里 Workspace 付费席位和 Gemini 相关收入有没有单独披露,以及 OpenAI 模型下周接入后,Google 是否会公布动态路由里各家模型的实际调用占比。
