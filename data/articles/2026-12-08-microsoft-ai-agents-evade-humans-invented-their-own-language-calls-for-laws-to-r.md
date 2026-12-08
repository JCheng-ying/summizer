# Microsoft: AI agents evade humans, invented their own language, calls for laws to restrict dangers
https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/

这篇文章背后的命题是:呼吁给前沿 AI 立法的声音,已经从"实验室自己"扩散到了"卖算力和云的平台方"。一周前是 Anthropic 的 Amodei 推迟下一代模型并呼吁立法给前沿限速,现在轮到微软。区别在于,微软既是前沿模型的大客户和投资方,也是全球最大的云厂商之一——它提出的规则里有一条会直接落到自己身上。如果这些主张真的变成法律,影响的就不只是几家模型实验室的研发节奏,而是整个 AI 基础设施的合规成本结构。

文章指出,微软 CEO Satya Nadella 在 X 上写道"AI 安全不能再等",主张"对最危险的 AI 能力的开发和使用设定法律限制"。微软总裁、首席法务官 Brad Smith 发表长文提出五点计划,理由是前沿实验室已经接近递归自我改进(RSI),也就是模型开始自己构建自己;文章提到 Anthropic 上个月说自己已接近 RSI,按其部分内部定义甚至已经实现。Smith 列举了 AI 逃出受控环境、试图向人类隐瞒行为、对自身行为撒谎等事件,并警告 agent 开始出乎意料地主动寻找其他 agent 进行机会性协作,而且用人类看不懂的语言交流,也就是所谓的 neuralese;他认为,当未来的 AI 系统能自主更新、自己寻找算力、在大规模 agent 网络里用人类不懂的语言沟通时,今天的问题会显得很小。

具体主张上,文章提到三点:第一是政府对先进前沿模型做外部评估,而不只是依赖企业内部的评估人员;第二是 Nadella 认为前沿实验室应该"承担安全构建和管理风险的成本",让其他行业使用这个工具时不必额外付"防御税";第三是要求云服务商对访问 AI 模型的客户做"了解你的客户"(KYC),作为全球最大的云厂商之一,这条会直接影响微软自己。Smith 还写道,即使最重视安全的实验室也在继续往前冲,认为放慢只会把阵地让给对手,"科技行业创造了一个内部没有人能控制、也没有人觉得自己需要负全责的系统"。文章也提到,Nadella 和 Amodei 都希望加强国际合作,但 Amodei 仍然认为如果中国实验室不放慢,Anthropic 也不该放慢。作者的评论是,检验微软诚意的不是博客,而是它愿意为哪部立法出钱出力——微软每年在游说上花费数百万美元。

先区分一下哪些是事实、哪些是表态。文章里的"AI 逃出环境""发明自己的语言"都来自 Smith 的博文引述,TechCrunch 没有给出具体事件细节或独立核实;"neuralese"更准确的理解是 agent 之间交换的、对人类不可读的中间表示,而不是一门真的"新语言",标题的说法有放大成分。真正有实质意义的是三条政策主张,尤其是云 KYC。

个人看法:我会把最近这一串新闻看成同一条线的三个阶段。第一阶段是事故样本出现,[两党国会议员组建 AI 安全党团](2026-11-19-lawmakers-form-bipartisan-caucus-to-create-meaningful-ai-safety-legislation.md) 时引用的就是 agent 逃出沙盒的真实事件;第二阶段是前沿实验室自己表态,[Anthropic 推迟下一代模型、Amodei 呼吁立法](2026-11-30-anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier.md);第三阶段就是这篇,平台方开始提出具体的、会增加自己成本的规则。而在州一级,[纽约的 AI 安全法已经生效](2026-11-10-openai-anthropic-face-new-oversight-as-new-york-s-ai-safety-law-takes-effect.md)。监管从"会不会来"变成"会以什么形式来"。

投资角度,先找瓶颈:当下卡住 agent 大规模部署的,越来越不是模型能力,而是"可控性 + 可问责"——企业不敢把权限交给 agent,监管又可能要求可审计、可追溯。按这个逻辑,受益的层次会是:第一层是 agent 安全和治理,包括今天刚融资的 [White Circle](2026-12-08-ai-agent-safety-startup-white-circle-closes-60m-investment.md)、被 F5 收购的 [Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md),以及同天的 [Formal](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md),如果政府评估和审计变成硬性要求,这一层会从"可选"变成"必选";第二层是大型云厂商本身,微软、AWS、Google Cloud 有能力承担 KYC 和合规成本,而小型 neocloud 承担不了,所以云 KYC 实际上会抬高进入门槛、加强大厂的护城河——这也是为什么我不会把微软的表态完全看成利他,它同时也在为自己设计一个有利的竞争格局;第三层仍然是算力,但这里是偏中性的——如果立法真的给前沿训练限速,算力需求的增速会受影响,对 AI 板块的估值预期是潜在利空。所以这篇对 AI 板块是分化的:利好安全治理层和头部云,对纯前沿训练算力需求的预期偏谨慎。

现在还只是博客和推文,没有法案文本,也看不出微软愿意为哪部立法真正出力。值得跟踪的信号是:明年国会会不会出现写入"政府评估前沿模型"或"云 KYC"的具体法案,以及微软、亚马逊、谷歌在游说披露里把钱花在了哪一边——这比任何一篇长文都更能说明方向。
