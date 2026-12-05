# OpenAI is restricting its independent evaluators, Apollo Research exec says
https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/

这篇文章背后的命题是:前沿实验室"自我监管"这条路能不能走通。OpenAI 一直反对由政府主导的 AI 监管,理由是政府缺乏评估前沿模型的能力,替代方案是邀请第三方机构进驻内部做独立评估。如果这些亲手挑选的评估者都公开说"访问权限不够",那这套替代方案的可信度就会直接被打折,立法者的耐心也会跟着变短。

文章指出,Apollo Research 研究负责人 Alex Meinke 在社交媒体上说,OpenAI 把评估的"完整范围"理解为"一个模型训练过程中的一部分",外部专家认为这样 Apollo 无法可信地判断模型是否与开发者对齐。Apollo 的任务是评估 OpenAI 的模型会不会秘密地与开发者对着干,以及公司的防护措施能不能发现这种行为。OpenAI 当初承诺提供部分公开和未发布模型及训练 checkpoint、相关训练数据和评估结果、训练干预记录、监控系统和被标记的行为,以及能解释背景的研究人员和所需的工具和算力。OpenAI 研究负责人 Mark Chen 回应称这是对初始访问范围的"曲解",并说评估者拿到的是公司"迄今算力最大的强化学习训练",包括文档、checkpoint 采样权限、全部训练记录、监控系统访问和与员工讨论的机会,Apollo 也可以申请更多权限;OpenAI CFO Sarah Friar 则对 Axios 说公司在安全上是"说到做到"。

反方的论点也很具体。文章引述非营利 AI 安全组织 Nightingale 的备忘录:这个访问范围比 OpenAI 公告里承诺的少,而公告本身已经达不到 Altman 说的"类似员工"的访问;没有完整训练过程的访问,评估者无法判断模型是否学会了规避用户意图,只评估一个模型也不能排除其他模型没对齐,"Apollo 很可能只能报告说因为访问不足无法得出结论"。文章还提到,Apollo 宣布派六人进驻四个月时就说过协议条款达不到它对"可信嵌入式评估"的原则——OpenAI 允许评估者接触不利信息、公开谈论限制,但可以在最终报告里删去它认为机密的内容。另外三家进驻 OpenAI 的机构是 METR、Goodfire 和 Transluce,Transluce 当初就说过它的试点"不能等同于员工级访问"。

这和 [OpenAI will embed Apollo researchers to investigate AI subversion](2026-11-16-openai-will-embed-apollo-researchers-to-investigate-ai-subversion.md) 是同一件事的后续:那时是宣布,现在是第一次公开摩擦。也和今天 [Astra Returns After Safety Concerns: OpenAI Releases GPT-6.2 Astra](2026-12-04-astra-returns-after-safety-concerns-openai-releases-gpt-6-2-astra.md) 里 OpenAI 选择"全量开放 + 自我监控"的安全路线直接相关。

个人看法:我觉得这件事的投资含义不在 OpenAI 一家,而在于"谁来认证 AI 是安全的"这个问题还没有答案。目前来看有三种可能的路径:1.实验室自评,公信力最低;2.实验室挑选的第三方嵌入评估,也就是现在这种,但范围和删改权还在实验室手里;3.政府或行业标准机构强制评估,像 [OpenAI, Anthropic face new oversight as New York's AI safety law takes effect](2026-11-10-openai-anthropic-face-new-oversight-as-new-york-s-ai-safety-law-takes-effect.md) 里州级立法那种方向。如果第二种路径公开失败,第三种的概率就会上升,这对 AI板块 是一个合规成本上升的信号,尤其是对还没上市、正在缩减融资规模的 OpenAI——它的 IPO 叙事里"安全可信"本来就是要被审视的一环。

先找瓶颈:企业和监管者现在卡住的是"无法验证模型在长任务里会不会偷偷越界",这正是 Apollo 要评估的。谁在解决这个瓶颈?第一层是可解释性和模型监控的技术提供方,Goodfire、Transluce 这类做模型内部机制分析的团队,以及模型公司自己读取激活的分类器;第二层是企业侧的 agent 行为审计和权限控制;第三层才是基础算力,评估本身也要消耗大量算力,但量级远小于训练。现在只是一条社交媒体争执,还要观望,值得跟踪的是四个月后 Apollo 的最终报告是"有结论"还是"访问不足无法结论",以及报告里有多少内容被 OpenAI 删去。
