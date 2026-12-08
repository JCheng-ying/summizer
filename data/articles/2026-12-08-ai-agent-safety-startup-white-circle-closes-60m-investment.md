# AI agent safety startup White Circle closes $60M investment
https://siliconangle.com/2026/12/08/ai-agent-safety-startup-white-circle-closes-60m-investment/

这条融资新闻和四天前 [F5 以 7 亿美元收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 放在一起看,背后的命题更清楚:AI agent 的"监管层"正在同时被两股资本抢——一边是安全和网络大厂用收购补齐能力,另一边是成长期基金继续给独立初创公司高估值。如果这个趋势成立,agent 安全就不再是一个功能点,而是会形成一层独立的基础设施,和身份认证、防火墙一样成为企业部署 agent 的前置条件。

文章指出,总部在巴黎的 White Circle PBC 完成 6000 万美元融资,由 DST Global 领投,BOND、QuantumLight 和若干老股东跟投,公司估值 5 亿美元;今年 3 月的种子轮里有来自 OpenAI、Mistral AI 等公司的高管参与。它卖的平台做几件事:第一是规则定义,用户可以写明 agent 不能执行哪些动作,平台用一组专门的 AI 模型去执行这些规则;第二是按市场定制策略,比如在欧盟使用的 agent 可以加上考虑 GDPR 的规则;第三是双向拦截,不仅拦截有风险的 AI 输出,也拦截恶意提示词;第四是可观测性,把检测到的威胁做成仪表盘,比如发现发给客服 agent 的恶意提示突然激增。

除了商业产品,White Circle 还开源了两个工具。文章提到 HALO 是一个管理后训练阶段的框架,后训练通常是模型开发的最后一步,用来改进推理和安全特性;公司称它在部分训练任务上比 Nvidia 开源的后训练工具 Megatron-Bridge 快四倍(这是公司自己的说法,未经独立验证)。HALO 内置超过半打并行化方式——参数量大的模型可以把模型本身切块分到多块 GPU 上,用超长提示训练的模型有时把提示切分到不同 GPU 更有效——开发者改一行代码就能切换。另一个开源工具 RISE 通过模拟恶意提示寻找图像生成模型的漏洞,公司称比此前的红队方法有效得多。新融资会用于购买 GPU 算力和改进 agent 安全功能,目标是让模型能在毫秒级判断 agent 的动作是否有风险。

个人看法:这篇文章最值得注意的不是 6000 万美元本身,而是"毫秒级判断"这个目标。agent 安全的真正瓶颈是延迟和误报:如果每个 agent 动作都要过一遍安全模型,检查本身就会变成 agent 执行链路上的一个推理调用,慢了会拖垮体验,误报多了企业会直接关掉它。所以 White Circle 把钱花在 GPU 上、同时开源一个后训练框架,逻辑是一致的——它要训练又小又快、专门做分类判断的安全模型,而不是拿通用大模型来当裁判。这和 [Zenity 那篇](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 里我分的三种做法对应起来,White Circle 介于"在模型里做"和"在运行时做"之间:它不改业务方的模型,但用自己的专用模型在运行时卡住输入和输出。按市场定制规则这一点也不是噱头,和 [纽约 AI 安全法生效](2026-11-10-openai-anthropic-face-new-oversight-as-new-york-s-ai-safety-law-takes-effect.md) 一样,监管正在碎片化,跨地区合规本身就是企业愿意付钱的需求。

投资角度先找瓶颈,再找解决瓶颈的那一层。企业 agent 落地卡在"敢不敢放权",而 [Cyberhaven 测试里 agent 在 87% 的运行中泄露机密数据](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md) 说明这个担心是有根据的。受益的层次会是:第一层仍然是算力,安全检查本质上是给每次 agent 调用再叠加一次推理,agent 越多、规则越细,推理负载越大,Nvidia 这类 GPU 和推理云是确定性受益方;第二层是平台型安全公司,CrowdStrike、Palo Alto Networks、F5 这些已经在用收购补这一块,独立初创公司最现实的退出路径大概率还是被它们买走;第三层才是 White Circle 这类独立公司,5 亿美元估值对应的收入文章完全没提,目前只能按早期公司看待。所以这篇对 AI板块 是一个正面的边际信号——它说明资本认为 agent 部署的瓶颈正在从模型能力转向可控性,而解决可控性的这一层开始有真金白银进来。

现在还在早期。值得跟踪的是两个具体信号:一是 HALO 在开源社区里有没有被独立复现出相对 Megatron-Bridge 的速度优势;二是 White Circle 的毫秒级风险判断模型有没有公开延迟和误报率数据,以及会不会像 Zenity 一样很快成为大厂的收购标的。
