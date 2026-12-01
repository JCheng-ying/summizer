# AWS and OpenAI collaborate to help customers build and scale AI apps
https://siliconangle.com/2026/12/01/aws-and-openai-collaborate-to-help-customers-build-and-scale-ai-apps/

这篇文章背后更大的命题是：企业 AI 落地的瓶颈正在从"有没有好模型"转移到"有没有人把模型接进企业自己的系统"。当最大的云厂商和最大的模型实验室决定一起派工程师驻场，说明双方都承认，光把 API 放上货架已经不够了，真正卡住收入的是最后一公里的集成和安全合规。

文章指出，AWS 和 OpenAI 在 re:Invent 上宣布扩大今年早些时候建立的合作。回顾一下时间线：两家先是宣布把 OpenAI 的前沿模型带到 AWS 云上，6 月客户第一次可以通过 Amazon Bedrock 使用包括编程 Agent Codex 在内的 OpenAI 模型；现在已经在 AWS 上跑 OpenAI 工作负载的客户包括 AlphaSense、Amgen、Autodesk、Box 和 JPMorgan Chase。AlphaSense 的工程执行副总裁举了一个例子：基于 Bedrock 上 GPT-6.2 的常驻 Agent SuperAnalyst，可以让投行交易团队输入一个尽调问题，直接拿到附带可引用证据的完整投资备忘录。反方向上，OpenAI 也说自己在过去一年借助 AWS 把训练规模扩大到了 10 倍，并用 AWS 自研的 Graviton4 CPU 实例跑 Apache Spark，性价比提升了 20%。

这次扩展有三块具体内容。第一是安全：OpenAI 的网络安全计划 Daybreak 在 Bedrock 上扩展，经过审批的安全团队可以通过 Daybreak Red 使用网络安全模型 GPT-6 Cyber，通过 Daybreak Blue 使用 GPT-6 Sol 和 GPT-6 Luna；符合条件的客户可获得 5 万美元 OpenAI 额度和（按文章原文）2500 万美元 AWS 额度用于漏洞挖掘测试；同时 AWS 的漏洞发现与修复平台 AWS Continuum 直接接入 Daybreak。第二是发布节奏：Sam Altman 在主题演讲中说目标是所有新模型都在 Bedrock 同日发布。第三是驻场工程，两家称自己是第一对联合派驻前线部署工程师（forward-deployed engineering）进入客户环境的云厂商和 AI 实验室；AWS 6 月已经以 10 亿美元投入组建了专门的前线部署工程部门，现在将和 OpenAI 及 OpenAI Deployment Company 一起，在客户自己的数据、系统和管控下把 AI 系统上线。

这里的"forward-deployed engineering"值得多解释一句。这个模式最早由 Palantir 做成标志性打法：不是卖一个标准软件，而是派工程师坐进客户办公室，用客户的真实数据把系统搭起来，再把通用部分沉淀回产品。它的本质是承认企业 IT 环境太碎片化，标准 API 解决不了数据权限、遗留系统和合规这些问题。AWS 和 OpenAI 一起做，等于是 AWS 负责"系统怎么跑在我的基础设施上"、OpenAI 负责"模型在哪些任务上最好用"。

个人看法：这篇和同一天的 [AWS is making Anthropic Claude available on-premises for the first time](2026-12-01-aws-is-making-anthropic-claude-available-on-premises-for-the-first-time.md) 放在一起看很有意思——AWS 在同一届 re:Invent 上一边把 Anthropic（它持有大量股份的公司）推进客户机房，一边把 OpenAI 推成"同日发布、联合驻场"的一等公民，再加上自己的开放权重模型 [Ergo](2026-12-01-amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust.md)。这说明 AWS 的定位非常坚定：不赌哪个模型赢，而是做所有模型都必须经过的那一层。之前 [What we learned about the hyperscalers from earnings season](2026-11-10-what-we-learned-about-the-hyperscalers-from-earnings-season.md) 里提到 AWS 以模型中立的 Bedrock 和微软的 Copilot 锁定竞争，这次 OpenAI 这个曾经和微软深度绑定的实验室也全面上 Bedrock，模型中立策略的说服力又加强了一步。

按"先找瓶颈"的思路，这篇文章揭示的瓶颈有两个：第一是企业集成能力，之前 [Ramp data shows AI spending stalling](2026-11-08-ramp-data-shows-ai-spending-stalling-just-as-anthropic-nears-its-ipo.md) 那篇已经显示企业 AI 支出有放缓迹象，原因很大程度上就是落地难，而 10 亿美元驻场团队就是在直接用人力解决这个瓶颈；第二是安全，AI 让攻击者更快发现漏洞，防守方也必须用前沿模型来修，所以 Daybreak 这类"受控访问的攻防模型"是在解决 AI 自己制造出来的问题。受益的层次会是：第一层是云平台本身，AWS 通过把 OpenAI 和 Anthropic 都留在自己的平台上，锁定了推理和数据的长期消耗，这对 Amazon 是实打实的利好；第二层是底层算力，OpenAI 训练规模扩大 10 倍、Graviton4 跑数据处理，意味着 GPU、Trainium 和 CPU 三条线的用量都在涨，延续了 [AWS launches Nvidia Vera Rubin UltraServers](2026-12-01-aws-launches-nvidia-vera-rubin-ultraservers-and-instances-powered-by-rubin-gpus.md) 里"两条腿加码"的逻辑；第三层是网络安全板块，CrowdStrike、Palo Alto Networks 这类公司面临的是双刃剑——AI 漏洞挖掘让安全需求变大，但云厂商和模型实验室亲自下场做攻防模型，也会挤压一部分传统安全软件的空间。整体挂 AI 板块，主要是基础设施和平台层，而不是应用层。

需要保留的一点是，文章里的客户案例和性能数字都来自两家公司的发布会和合作伙伴的说法，还没有独立数据验证驻场模式能带来多少收入增量。值得关注的是 OpenAI 下一代模型是否真的在 Bedrock 和 Azure 同日上线，以及 AWS 下个季度是否单独披露前线部署工程带来的合同规模。
