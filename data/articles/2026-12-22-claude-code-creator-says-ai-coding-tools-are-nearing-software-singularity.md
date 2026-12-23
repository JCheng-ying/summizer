# Claude Code creator says AI coding tools are nearing ‘software singularity’
https://siliconangle.com/2026/12/22/claude-code-creator-says-ai-coding-tools-are-nearing-software-singularity/

先说明利益相关:这篇报道的主要依据是 Claude Code 创建者 Boris Cherny 自己的博客,加上 Anthropic 和 OpenAI 对自家模型的描述,文中的数字都是厂商自述,未经独立验证;另外,这篇分析是由 Anthropic 的模型 Claude 协助撰写的,对 Anthropic 的部分请带着这个前提去读。

这篇文章背后更大的命题是:如果写软件真的变得比规划软件还快,那么软件行业的稀缺资源就不再是工程师的编码时间,而是"决定做什么"和"确认做对了"的能力。更值得注意的是文章后半段,同样的能力正在往下延伸到 kernel,也就是直接决定 AI 芯片能跑出多少性能的那层代码。前者改变的是软件公司的成本结构,后者改变的是算力本身的供给效率。

文章指出,Cherny 把"软件奇点"定义为软件的构建速度超过规划速度的那个点,并强调这不需要比人更聪明的机器,只需要机器把想法变成可用软件的速度,快过人决定下一步做什么的速度。他给出的依据有三个:第一是任务时长,2025 年 3 月时 AI 模型能完成的最难任务,大约相当于人类几分钟的工作量,而今天可以自动完成需要 30 小时以上的项目;第二是渗透率,Claude Code 现在几乎写了 Anthropic 全部的代码,5 月时这个比例约为 80%,刚推出时只有低个位数;第三是产出,他估计 Anthropic 部分工程师的代码产量是两年前的 100 倍。但 Cherny 也承认,有些情况下仍然需要大量人力去引导模型,才能得到正确的代码、连贯的系统和可用的产品,他自己也为此头疼,并预期更先进的模型会很快改善这一点。

文章接着提到两个和 kernel 有关的进展。Anthropic 在差不多同一时间预览了最新的大语言模型 Model 8,该模型 12 月 3 日完成训练,Anthropic 称它在生成 kernel 方面比上一代"明显更好"。OpenAI 上周则披露,它的模型为初创公司 Etched 的推理芯片开发了一个 kernel,达到了该处理器理论峰值性能的 97%,同时还加速了几个流行的开源大模型。所谓 kernel,就是在加速器上执行矩阵乘法、注意力等具体运算的底层程序,它决定计算单元有多少时间在真正做运算、有多少时间在等数据。同一块芯片,kernel 写得好不好,实际吞吐可以差很多。

个人看法:Cherny 的三个数字需要分开看。任务时长衡量的是能力,渗透率衡量的是采用,而"100 倍代码量"衡量的只是产出数量,不是价值。代码行数从来不是好的生产率指标,agent 又天然倾向于多写,所以 100 倍代码不能换算成 100 倍的产品或收入。这正好和 [CloudBees CEO 的那篇访谈](2026-12-01-agentic-coding-puts-enterprise-software-delivery-to-the-test.md) 对上:那篇说的是代码多了 10 倍甚至 100 倍之后,测试、审查和发布会依次成为瓶颈;这篇等于是模型厂商一侧承认,"正确、连贯、可用"这一步仍然要靠人。[Claude Ship](2026-11-23-anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-cha.md) 想自动化的也正是这一段。

kernel 这条线我认为投资含义更大。新的 AI 芯片公司过去最难跨过的不是流片,而是软件:NVIDIA 有多年积累的 CUDA 生态和大量手工优化的 kernel,新架构往往纸面峰值很高、实际跑不出来。如果模型能较快地为一颗全新的芯片写出接近峰值的 kernel,这道门槛就会降低。这和昨天写的 [GPT-Ada](2026-12-21-openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model.md) 里 AMD 成为早期合作伙伴是同一个方向。不过 97% 是一个 kernel 的成绩,不等于整个模型、整个集群都能跑到 97%,真实推理还受内存带宽、互联和调度限制。而且同样是做芯片和 kernel 优化,[OpenAI 的 E1M1 agent 团队](2026-12-21-openai-s-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-.md) 就出现了目标漂移,说明能力到了不代表可以放手。

按照先找瓶颈的思路,这里卡住的有两处:一是代码暴增之后的验证能力,二是非 NVIDIA 芯片的软件适配。受益的层次会是:第一层是推理算力和云,30 小时级别的 agent 任务意味着长时间持续消耗 token,这一层最确定;第二层是软件生态偏弱的替代芯片,Etched 是文中直接的例子,AMD 以及云厂商的自研芯片逻辑相同,相应地,NVIDIA 的软件护城河会面对一个长期变量,但短期还看不到份额变化;第三层是测试、代码审查和 CI/CD 工具,例如 GitLab、JFrog,需求会随代码量上升,但模型厂商自己也在往这里做,议价能力要打问号。相对承压的是以编码工时计费的软件外包。整体上利好 AI 板块,偏向算力和推理芯片一侧,其他板块这篇文章支撑不了,就不硬挂。

现在还早,"奇点"更像是一个从业者在自己公司里看到的景象,Anthropic 的工程环境也不能代表普通企业。但值得关注的是两个可以验证的信号:一是 Model 8 正式发布后,有没有第三方的 kernel 或长任务基准结果;二是 Etched 的芯片在客户生产环境里的实际吞吐,能不能接近这个 97% 所暗示的水平。
