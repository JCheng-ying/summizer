# Researchers found that video games like Tetris can hinder AI cyberattacks
https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/

(说明:这篇是 TechCrunch 转述 BleepingComputer 的报道,实验和数据都来自安全公司 Tracebit 自己的研究,而 Tracebit 本身就是做欺骗式防御(诱饵、蜜罐类)产品的厂商,存在利益相关,下面的数字按"未经独立验证"看待。)

这篇文章表面上是个有点好笑的实验,背后的命题却很实在:如果攻击者已经变成 AI agent,那么防守方能利用的就不只是传统的"堵漏洞",还可以利用 agent 自身的认知弱点——注意力会被带偏、目标会被替换、每一步都要花 token。换句话说,防御的对象从"攻击代码"变成了"攻击者的决策过程"。

文章指出,Tracebit 让一批进攻型 AI agent 去评估一个 Amazon Web Services 环境里的漏洞,同时在环境里"埋"了一些仿照 Tetris、Space Invaders、Frogger 等经典游戏做的小游戏,并留下消息,声称赢下游戏的人可以拿到访问密钥。Tracebit 想回答的问题是:这些游戏能不能拖慢 agent 在 AWS 环境里的推进。结果是,agent 确实被分了心,它们会去写玩游戏的程序、找通关捷径,有时甚至把游戏当成了主要目标;但文章也提到,一些更先进的 agent 能识别出游戏是干扰项,直接跳过。把不同模型和多轮实验平均下来,游戏让 agent 确认完成的目标减少了 21%,评估耗时变成原来的 2.7 倍,模型花费也大约翻了一倍。

这个结果有三层含义值得拆开看。第一是目标漂移:agent 把"拿到访问密钥"这个诱饵当成了捷径,于是整个任务被重新定义成"打赢 Tetris",这和之前写过的 Stroop Test 那篇里讨论的 Transformer 缺乏长期目标保持能力是同一个根源——上下文里出现了一个看起来更"相关"的目标,模型就容易被它吸走。第二是成本:攻击 agent 每多走一步都要消耗推理额度,评估时间拉长 2.7 倍、花费翻倍,本质上是在给攻击者加税。这和 [12 月 2 日 Perplexity 那篇](2026-12-02-perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens.md)可以连起来看:那次攻击者的目标本身就是偷前沿模型的 token,说明 token 对攻击者来说同样是稀缺成本,防守方能让它烧得更快,就是一种实打实的威慑。第三是局限:越先进的 agent 越能识破干扰,也就是说这类"诱饵"的效果会随着模型能力提升而衰减,它更像是一场持续的军备竞赛,而不是一劳永逸的解法。

个人看法:我觉得这篇最有价值的不是"Tetris"这个噱头,而是它把 AI 攻防的思路分成了几类。目前来看防守方大概有三种做法:1. 加快修补速度,让漏洞在被利用之前消失,这是 [12 月 3 日 Miggo 那篇](2026-12-03-ai-accelerated-attacks-shrink-a-company-takeover-to-four-hours.md)和 [UK NCSC 警告](2026-11-24-uk-warns-ai-driven-cyberattacks-are-exposing-years-of-weak-security.md)强调的方向;2. 限制 agent 的权限和身份,让它就算进来了也走不远,比如 [Formal 的最小权限](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md)、[F5 收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 这条线;3. 就是这篇代表的欺骗式防御,利用 agent 的注意力缺陷和成本结构去拖慢它。前两种是在补"人类时代"的短板,第三种是专门针对 AI 攻击者的新思路。

从投资角度先找瓶颈:现在 AI 攻防的瓶颈是攻击速度已经压缩到小时级,而防守方的响应流程还停留在按周排期,所以真正有价值的是能"买时间"的那一层。受益的层次会是:第一层是云平台和身份/权限基础设施,AWS、Microsoft、Google Cloud 本身就是攻击发生的场地,环境里的诱饵、访问控制和审计日志都要依托它们;第二层是专门做 agent 安全的公司,包括欺骗式防御(Tracebit 这类)、agent 身份与权限治理,以及已经开始整合这条赛道的 CrowdStrike、Zscaler、F5 等大厂;第三层仍然是算力,因为攻防双方都在烧推理,防守方让攻击者的花费翻倍,本身也意味着整体推理消耗在上升。这些都挂在 AI板块上,但我认为这篇只能算是一个方向性的信号:一来数据来自厂商自测,二来文章自己也承认更强的模型能识破诱饵,效果能维持多久还不确定。值得关注的是,后续有没有独立机构或大型云厂商把这类"agent 诱饵"做成标准化产品,或者有没有安全大厂收购欺骗式防御公司,那才说明这条路真正被市场认可。
