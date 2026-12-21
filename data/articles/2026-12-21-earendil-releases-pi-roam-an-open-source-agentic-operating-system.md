# Earendil releases Pi Roam, an open-source agentic operating system
https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/

这篇文章表面上是一家维也纳初创公司的融资新闻,背后的命题其实是:在 AI 时代,模型和人之间的那一层"harness"(给模型提供上下文和工具的软件)到底归谁所有。如果 harness 被前沿实验室自己的产品(Claude Code、Codex)垄断,企业就会被锁定在单一模型上;如果开源 harness 能做到同样效果、更低成本,那么价值就会从"卖模型"部分转移到"中立的 agent 运行层"。

文章指出,开源 harness Pi 背后的公司 Earendil 发布了 Pi Roam,一个让多个用户构建、共享和运行 AI agent 的平台,并宣布了由 USV、Accel 和 Balderton 领投的 2500 万美元种子轮。Pi 最初由 Mario Zechner 打造,目标是做一个极简但高度可定制的 LLM 使用工具,他在 2026 年 4 月带着 Pi 加入了 Earendil。文章提到第一个爆火的 agent 工具 OpenClaw 就是基于 Pi 构建的,其作者 Peter Steinberger 是 Earendil 的天使投资人;Databricks 今年夏天的一项研究认为 Pi 是对多种 LLM 最有效的 harness 之一;DeepSeek、Cloudflare、Vercel、Hugging Face 在 Pi 上构建产品,Microsoft、Salesforce、Nvidia、Adobe 等已把 Pi 集成进自己的平台。文章还引用一项研究称,在同一模型、同样的编程任务上,Claude Code 的成本是 Pi 的两倍,成功率没有统计学意义上的差异(这项研究的出处文章没有给出,只能当作未经独立验证的说法)。

在产品层面,文章提到 Earendil 10 月发布了支持长时运行 agent 的 Pi Durable,CEO Colin Daymond Hanna 称每周下载 240 万次;Pi Roam 则是下一步,让长时运行的 agent 可以被多人远程协作访问。联合创始人 Armin Ronacher 把它形容为一个"agent 操作系统":启动一个应用后,它可以在保证安全的前提下把自己重新编程成别的体验,空间内可以有不同角色和权限。他举的例子包括内部用来分诊 bug 报告的机器人,以及团队修改字体时临时生成一个多人实时协作的字形编辑器,用完就关掉。商业模式上,Pi 免费,Earendil 另外提供付费的推理和相关服务 Radius;公司是公益公司,USV 的 Fred Wilson 把它类比为 MongoDB 的开源+付费模式,认为企业愿意为了灵活性和不被锁定而牺牲一部分性能。

个人看法:这篇和 [Perplexity 推出 Claude Code 和 Cursor 的竞品](2026-12-17-perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor.md)、[LangChain 估值 30 亿美元](2026-11-13-ai-agent-startup-langchain-hits-3b-valuation.md)、[MIT 的 VISTA agent harness](2026-11-08-mit-researchers-build-vista-an-agent-harness-that-keeps-images-in-memory-for-fas.md) 是一条线索:模型之上的 agent 运行层正在变成一个独立的竞争层。

先找瓶颈。企业部署 agent 现在卡在哪?我觉得有三个:1.成本,同样任务 token 消耗差一倍,对大规模部署是决定性的;2.锁定风险,企业不想把核心流程绑死在某一家实验室的模型和工具上;3.长时运行和多人协作,agent 不再是单个开发者的工具,而是要像操作系统一样有权限、角色和持久状态。Pi 这类开源 harness 恰好在这三点上都在做文章,所以它是在解决瓶颈的那一层,而不是蹭概念。

投资角度,受益的层次会是:第一层仍然是推理算力,harness 层越中立、越能在不同模型之间切换,模型之间的价格竞争就越激烈,但总的 token 消耗只会更多,利好 GPU、云和推理服务商,这也是 Earendil 自己要卖 Radius 推理服务的原因;第二层是承载 agent 的开发者云平台,文章点名的 Cloudflare、Vercel、Hugging Face 都在 Pi 上构建,这类边缘/开发者平台会受益于"临时生成、用完即关"的软件形态;第三层是 agent 权限与安全,Pi Roam 强调多角色、多权限,这和之前那几篇 agent 安全融资(比如 [Formal 做 agent 最小权限](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md))呼应。这些都落在AI板块,主要是 AI 软件和推理基础设施。对前沿实验室来说,如果"harness 和模型可以解耦"被验证,它们靠自家工具绑定用户的策略会受到压力,这算是一个轻微的反向信号。

现在还早,2500 万美元的种子轮和每周 240 万次下载说明开发者在用,但"开源 harness 能否形成像 MongoDB 那样的付费业务"还完全没有被证明。值得关注的是 Radius 的付费客户情况,以及前沿实验室会不会通过只在自家 harness 上训练、提供独占功能来回应这种解耦趋势。
