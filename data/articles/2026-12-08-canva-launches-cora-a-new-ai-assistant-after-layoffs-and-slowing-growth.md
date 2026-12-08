# Canva launches Cora, a new AI assistant, after layoffs and slowing growth
https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/

(说明:同一事件 SiliconANGLE 也有报道([Canva unveils Cora, rebuilding its agentic AI platform from the ground up](https://siliconangle.com/2026/12/08/canva-unveils-cora-rebuilding-its-agentic-ai-platform-from-the-ground-up/)),下文合并两篇的信息并分别注明。"成本降低 90%""最低为前沿模型 1/16 的成本"均来自 Canva 内部评估,未经独立验证。)

这件事背后的命题是:AI 应用层公司正在被推理成本反向逼着做垂直模型。Canva 在 4 月把 AI 助手接上各种工具和第三方应用之后,用量上去了,成本也跟着失控,只能暂停部分功能的推广;八个月后它交出的答案不是换一个更便宜的前沿模型 API,而是用自研的设计模型把整个助手重做一遍。如果这条路走得通,说明应用层的护城河会越来越落在"自有领域数据 + 自有小模型"上,而不是"谁先接上最强的大模型"。

TechCrunch 的文章指出,这次发布的背景并不轻松:Canva 此前裁掉了 22% 的员工,并下调了今年的增长预期,原因是 AI 正在冲击整个软件行业。Cora 能生成海报、网站、表格、演示文稿和图表,运行在 Canva 近几个月自研的图像生成和设计编辑模型上,以及去年推出的理解和生成可编辑设计的模型上。Canva 称这种做法能把成本降低 90%。SiliconANGLE 的报道补充了两处细节:第一,4 月发布 Canva 2.0 之后需求翻了三倍,但成本暴涨,联合创始人兼 CEO Melanie Perkins 坦言当时面临"带着不达标的质量比继续推"还是"暂停并从头重建"的选择,最后选了后者;第二,内部评估中 Cora 生成设计的成本最低只有领先前沿替代方案的 1/16,对比对象包括 Anthropic 的 Claude Design、Adobe Express 和 Microsoft Designer。

架构上的变化值得说清楚。文章提出,Canva 过去是为视频、文档、演示文稿等不同任务分别做专门的 agent;Cora 则把整个平台的功能暴露成工具,由单一 agent 调用,Canva 的 AI 产品负责人 Danny Wu 说为此还要专门搭内部工具和 API,让 Cora 能为每个请求选对功能。Wu 把旧路线描述为"中等智能、中等成本",结果反而很贵,这次是先把设计智能做到最好,再想办法让它能大规模低成本运行。这和编程 agent 的演化路径很像:与其做一堆各管一段的子 agent,不如给一个更强的主 agent 一套完整工具集,协调成本反而更低。用户侧则是 Standard、Premium、Ultra 三档模型选择,把"花多少算力"直接交给用户决定。生成结果落在 Canva 的"magic layers"里,元素可以单独修改。

文章也没有回避问题。TechCrunch 指出,Canva 称超过 8,000 万人(包括三分之二的付费用户)用过它的 AI 功能,用户发布设计的比例也在上升,但这个数字本身并不能说明 AI 就是原因;同时 Gemini、ChatGPT、Claude 这类通用聊天机器人已经能直接做海报和演示文稿,Adobe、Figma、Gamma 也在进入 Canva 的地盘。Wu 自己也承认,AI 改变了产品驱动增长的逻辑,很多用户根本不知道 Canva 能做白板、演示和代码。

个人看法:这篇和今天早些时候写的 [Google Nano Banana 3 支持图层和非破坏性编辑](2026-12-08-google-s-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with.md) 放在一起看,就很清楚设计软件这条赛道正在被两头挤压:上面是 Google、Anthropic、OpenAI 这类模型厂商直接把"可编辑的设计文件"做进模型和聊天入口;下面是 Canva、Adobe、Figma 这类应用公司为了不被模型厂商吃掉毛利,被迫自研垂直模型。目前来看应用层公司有三种应对方式:1. 继续调用前沿模型 API,产品体验跟得上但毛利被模型厂商拿走,这是 Canva 4 月走过、又放弃的路;2. 自研小而专的领域模型,用自有的设计和编辑行为数据(SiliconANGLE 提到的"数十亿次设计和编辑操作")换取成本优势,这是 Cora 的路;3. 把模型厂商的能力接进自己的工作流,做分发和编辑层,这是 Adobe、Figma 接入 Nano Banana 3 的路。

按瓶颈来拆:Canva 这次暴露出来的瓶颈非常具体,不是模型能力不够,而是推理成本和用量增长之间的剪刀差——用户越爱用,亏得越多。解决这个瓶颈的那一层,第一是推理算力本身,不管用前沿大模型还是自研小模型,生成请求总量在上升,GPU 和推理云仍然是确定性受益方,只是单位请求的利润分配在变;第二是能帮应用公司训练和部署自有模型的基础设施,比如 Nvidia 的推理栈、各家云厂商的训练和推理服务,"自研垂直模型"这条路走的人越多,这一层越受益;第三才是应用层本身,Canva 尚未上市,而 Adobe 和 Figma 在这场竞争里更多是防守方,"AI 冲击软件行业"导致 Canva 裁员 22%、下调增长预期,本身就是 SaaS 估值压力的一个注脚。所以这篇对 AI 板块的含义是分化的:利好算力和推理基础设施层,对设计类 SaaS 应用层偏利空或至多中性。

现在还看不出 Cora 能不能扭转 Canva 的增长放缓。值得跟踪的信号是,Canva 后续会不会披露 AI 功能带来的付费转化或单位用户 AI 成本的变化,以及 Ultra 档的使用比例——如果用户普遍愿意为更高档付费,说明设计 agent 能变成收入而不只是成本;如果大多数人停在 Standard,那 90% 的降本才是这次发布真正的意义。
