# Former Google Cloud networking lead named Groq CEO amid post-Nvidia rebuilding
https://www.datacenterdynamics.com/en/news/former-google-cloud-networking-lead-named-groq-ceo-amid-post-nvidia-rebuilding/

这篇人事新闻背后的命题是:一家推理芯片创业公司在核心团队被 Nvidia 以"授权+挖人"方式带走之后,能不能从"芯片公司"转型成"AI 云公司"活下去。这也是整个推理加速器赛道都要面对的问题——当 Nvidia 可以直接把你的技术和人一起吸收进去,独立芯片公司剩下的价值到底在哪里。

文章指出,Groq 任命前 Google Cloud 基础设施与解决方案事业部副总裁兼总经理 Sachin Gupta 为 CEO,他在 Google Cloud 负责过网络、存储和分布式云团队,接替临时 CEO Adam Winter,成为去年 12 月那份"非独占授权协议"之后的首位正式 CEO。文章回顾,长期掌舵的创始人 Jonathan Ross 和多名核心成员随该协议加入 Nvidia,据信有 150 到 200 名工程师离开 Groq,这笔交易目前正受到美国司法部和联邦贸易委员会调查,关注点是涉嫌"收购式招聘"。文章提到,Groq 今年 8 月还请来了 Meta 前首席网络工程师负责网络与数据中心工程;Groq 自称目前在全球 13 个数据中心运营约 54MW 在线产能,计划在 2027 年用 Nvidia 的系统扩展算力,包括 Vera Rubin 和低延迟的 LPX 平台,而后者正是基于 Groq 自己开发的 LPU 推理技术。执行董事长 Alex Davis 表示公司资产负债表稳健、没有负债。

这里最微妙的一点是:Groq 未来要扩产,买的是 Nvidia 的系统,而其中的 LPX 平台又建立在 Groq 自己授权出去的 LPU 技术上。换句话说,Groq 的身份已经从"和 Nvidia 竞争的芯片公司"变成了"Nvidia 生态里的推理云运营商"。新 CEO 来自云基础设施而不是芯片设计,也印证了这一转向。这和之前 [Nvidia 与 Cerebras 合作做 agentic 推理](2026-12-01-nvidia-partners-with-big-chip-co-cerebras-to-boost-agentic-ai-inference.md) 的那篇可以放在一起看:Nvidia 正在把推理赛道里的潜在对手逐一变成合作方或技术来源。

个人看法:推理赛道当前的瓶颈不是"有没有比 GPU 更快的架构",而是"独立架构能不能形成足够的软件生态和产能规模"。Groq 的经历说明,单靠架构优势很难守住,最终要么被吸收,要么转型做运营。受益的层次会是:第一层仍然是 Nvidia,它通过授权吸收了 LPU 的低延迟推理技术,把潜在替代方案变成了自己的产品线;第二层是推理云运营本身,低延迟推理服务的需求是真实的,Groq 54MW 的规模虽小,但如果转型成功,会和 CoreWeave、Nebius 这类 neocloud 处在同一赛道;第三层是网络和数据中心工程能力,连续从 Google 和 Meta 挖网络负责人,说明在推理云里,互联和调度比芯片本身更决定体验。因此这篇利好 AI板块,但更多是在强化 Nvidia 的平台地位,而不是利好独立推理芯片公司。需要注意的变数是 DOJ 和 FTC 的调查,如果监管认定这种"授权+挖人"模式规避了并购审查,可能会改变整个行业的交易方式。目前还是观望,值得关注的是监管调查的结论,以及 Groq 2027 年的产能扩张是否兑现。
