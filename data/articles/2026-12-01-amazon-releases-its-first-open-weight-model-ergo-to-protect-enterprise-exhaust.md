# Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’
https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/

这篇文章表面上是 Amazon 发了一个模型，背后的命题其实是云厂商和前沿模型实验室之间的关系正在变化：云厂商过去是模型的"货架"，现在开始自己做模型，并且用"数据隐私"和"成本"两个理由，把企业的一部分推理需求从 Anthropic、OpenAI 这些专有模型那里拉回到自己的芯片上。

文章指出，Ergo 是 Amazon 第一个内部开发的开放权重模型，1.1 万亿参数，专门为长时程任务设计，适合 AI agent 使用，目前主要面向编程任务，企业可以下载后在自己的基础设施上运行，或者用 SGLang、vLLM 部署。但它针对 Amazon 自研芯片做了深度优化：在 Bedrock 上用 Trainium3 运行时每秒输出超过 400 个 token，"turbo 模式"可达每秒约 2200 个 token。AWS 芯片副总裁 Ron Diamant 的说法是，Ergo 要么提供更快的 agent 任务速度，要么提供更低的单任务成本，作为 Claude、GPT 这些在 AWS 上提供的专有推理模型之外的选择；Amazon 内部工程团队也是按"有时用 Claude、在看重单任务时间和成本时用 Ergo"来分工的。

文章认为，更重要的定位是解决所谓"context exhaust"——企业的提示词和数据。文章提到 Microsoft CEO Satya Nadella 去年夏天就提醒过企业不要把这些交给专有模型厂商，担心它们被用来做竞品或者泄露给其他用户；文章也承认这对卖自家 AI 服务的云厂商是"好营销"，但企业确实还没有办法监控专有模型厂商怎么处理这些数据。Ergo 的开发大约用了半年，起因是 Peter DeSantis 被任命负责一个合并了 AGI、芯片和量子计算的团队，他让芯片团队和模型团队每周轮流去对方办公室一起工作，结果发现"模型的形状并不适合硬件"，于是用自研模型配自研硬件，降低成本再让利给客户。

个人看法：这和之前 [Token sticker shock pushes enterprises toward open-weight AI](2026-11-17-token-sticker-shock-pushes-enterprises-from-frontier-labs-toward-open-weight-ai-.md)、[Open-weight models are the hottest thing in AI](2026-11-25-open-weight-models-are-the-hottest-thing-in-ai-are-they-right-for-you.md) 是同一条线，只是这次下场的是最大的云厂商。也和同一天 [AWS is making Anthropic Claude available on-premises](2026-12-01-aws-is-making-anthropic-claude-available-on-premises-for-the-first-time.md) 形成一个有意思的对照：AWS 一边帮 Anthropic 做本地部署，一边推自己的开放权重模型抢"成本敏感"的那部分 agent 负载。先找瓶颈的话，企业 agent 落地现在卡在两个地方：第一是 token 成本，agent 一次任务要生成大量 token，单价决定能不能规模化；第二是信任，企业不愿意把内部数据交给第三方。Ergo 同时瞄准这两个瓶颈，所以真正的受益层不是模型本身，而是它背后的硬件——Ergo 的速度优势全部绑在 Trainium3 上，等于用一个开放权重模型给 Trainium 拉需求，这是 Amazon 版的"软硬一体"，和 Google 用 Gemini 拉 TPU 是同一个打法。对 AI 板块来说，第一层受益仍是算力，但这里的分化是：定制 ASIC 和背后的设计/代工伙伴（Marvell、Alchip、TSMC）在 agent 推理里份额可能继续上升；第二层是 agent 平台和开发工具，因为模型越便宜，agent 调用量越大。对前沿实验室来说是一个温和的竞争压力——从 Amazon 内部"复杂任务仍用 Claude"的分工看，Ergo 更像是抢走成本敏感的那部分负载，而不是正面替代。

Ergo 的实际性能目前只有 Amazon 自己的说法，没有独立评测，而且"能在别的硬件上跑"到底有多容易也不清楚，现在下结论还早。值得跟踪的是企业有没有真的把 Ergo 下载到自己的基础设施上运行，还是绝大多数仍然在 Bedrock 上用——后者才说明它主要是 Trainium 的销售工具。
