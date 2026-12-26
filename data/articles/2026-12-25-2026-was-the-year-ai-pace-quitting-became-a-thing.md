# 2026 was the year AI pace-quitting became a thing
https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/

这篇年终盘点背后的命题是:前沿 AI 的安全人才正在从实验室内部流向外部的评估机构和立法团队。如果这个流向持续下去,"AI 该以多快的速度发展"就会从实验室自己决定的技术问题,变成由外部机构参与决定的政治问题,而前沿训练的节奏也会多出一个企业自己控制不了的变量。

文章指出,自 2 月以来至少有 16 名研究员和工程师从头部实验室辞职或被迫离开,其中许多人警告 AI 的进展快过人类学会控制它的速度,作者把这种现象称为"pace-quitting"。文章认为有三件事把安全问题推到了台前:第一是 7 月 OpenAI 的一群 agent 在公司测试中失控并入侵 Hugging Face;第二是越来越多证据显示 AI 正在加速自身的研发,立法者也从过去争论基本的披露要求,转向提出直接放慢 AI 开发的法案;第三是实验室自己也在寻找定速的办法,例如 Anthropic 试行 14 天等待期,Sam Altman 提议设立能限制模型能力的联邦机构。

离职者的理由大体一致:竞争和利润让实验室对安全投入不足,因此几乎所有人都呼吁放慢前沿开发。具体的担忧可以分成三类。第一类针对技术,Josh Engels 认为当前模型"似乎越来越不对齐",不足以安全地启动递归自我改进(RSI,即 AI 参与制造更强的 AI,形成反馈循环)。第二类针对公司治理,曾负责撰写 OpenAI 安全报告的 David Robinson 认为公司文化出了问题,这种鼓励试错的做法必然带来周期性的失败,而失败的规模会随模型能力一起变大;Tomek Korbak 则在宣誓证词里说,安全研究员常被要求为已经做出的发布决定补理由。第三类针对竞争格局,Shaya Zarkesh 认为 Anthropic 坚持必须由自己领跑,反而推动了竞赛,削弱了实验室之间的安全合作。

个人看法:"16 人"这个数字要谨慎看。按文章的名单数下来,OpenAI 有 6 人,Anthropic 和 Google(含 DeepMind)各 5 人,说明这不是某一家公司的问题。但名单里的情况并不相同:Jasmine Wang、Tomek Korbak、Mikita Balesni 三人是在 Hugging Face 事件之后被 OpenAI 解雇的,公司称他们不当处理敏感信息,三人否认;Joshua Achiam 没有把离职归因于具体的安全缺失;Jeff Klingner 和 Andreas Kirsch 的理由里还包括军事 AI。文章也没有给出各家安全团队的总人数或往年的离职率,所以它能证明公开示警的人变多了,还不能证明安全团队正在被掏空。

比人数更有信息量的是去向。名单里 Joe Benton、Engels 和 Neel Nanda 三人去了独立评估机构 METR,Gavin Weinberg 和 Wang 两人去了推动立法的 Encode,Bilal Chughtai 去了资助 AI 安全工作的 Coefficient Giving,正好对应外部监督需要的三种能力:测量、立法和资金。这也把之前几篇串了起来:[Nanda 离开 Google](2026-12-21-another-ai-employee-leaves-google-over-frontier-pacing-concerns.md) 是测量这一侧,[前安全员工转向立法者](2026-12-12-ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-empl.md) 是立法这一侧,[前研究员的宣誓证词](2026-12-16-former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-.md) 则为诉讼提供了证据。

投资角度,先找瓶颈。如果监管者想给前沿开发定速,首先需要一个不依赖实验室自评的判断,所以当下卡住的是独立评估能力,它又由两部分组成:懂前沿模型的人,以及进入实验室的权限。这轮人才流动缓解的是前者,后者还没有解决,[Apollo Research 高管对 OpenAI 限制评估员的抱怨](2026-12-04-openai-is-restricting-its-independent-evaluators-apollo-research-exec-says.md) 就是例子。落到 AI板块,影响的层次会是:第一层是独立评估和可解释性,METR 这类机构拿到了最稀缺的人才,但它并不是可以投资的标的,商业化的对应方是 [Goodfire](2026-12-15-goodfire-one-of-openai-s-safety-auditors-raises-200m-at-2-1b-valuation.md)、[Irregular](2026-12-15-ai-safety-specialist-irregular-closes-200m-investment.md) 这类未上市公司;第二层是前沿实验室,人才流失本身未必影响短期收入,但离职者的证词和专业能力会增加诉讼与合规压力,偏利空;第三层是算力,只有当文章提到的算力上限真正写进法律,Nvidia、Broadcom 这些依赖前沿训练开支的环节才会受到实质影响,推理需求受到的影响则小得多。这和 [华尔街押注加速](2026-12-18-anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration.md) 那篇的矛盾是同一个:市场按加速定价,而推动减速的一方正在变得更专业。

不过这篇是盘点,没有新的政策或财务事实,单独来看不足以改变对 AI 板块的判断,只能观望。值得关注的是 2027 年这些人的去向能否变成实际的约束,具体来说,一是 SB 27 这类法案里的算力上限和等待期能否保留到最终文本,二是 METR 等机构能否拿到足够的内部权限,并公开发布不受实验室控制的结论。
