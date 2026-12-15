# Nvidia is latest to challenge Jev with its first open weight decision model
https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/

这条新闻背后的命题是:决策模型这个品类正在从"一家创业公司定义的新物种"变成"每家大厂都必须有的标配",而竞争的焦点也随之从"谁的模型更准"转向"谁的模型能被客户拿走、用自己的数据再训练、部署在自己选择的硬件上"。如果这个转变成立,决策模型本身会快速商品化,价值会流向后训练数据、部署渠道和底层硬件。

文章指出,Nvidia 周二发布了 Nemotron 3.5 Decision,一个 80 亿参数、开放权重、可定制的决策模型。文章对决策模型的定义是:用来替代 LLM 处理简单、重复任务的高速低成本模型,比如评估某个决策的概率,常和 AI agent 搭配使用。这个品类今年走红,起点是 TypeSafe AI(由一位前 OpenAI 研究员创立)9 月发布的 Jev 模型;文章引用的数据是,截至 11 月,决策模型(主要就是 Jev)已经占到 Vercel AI 网关全部模型请求的四分之一。这篇是 [12 月 1 日 Nvidia 预告 Nemotron 推理与决策模型](2026-12-01-nvidia-previews-new-nemotron-reasoning-decision-models.md) 那篇的落地——当时说的"12 月中旬发布"按时兑现了。

文章提出,Nvidia 的版本和 Jev 的区别有三点:第一是开放权重,可以直接从 Hugging Face 免费获取;第二是可定制,用户可以用自己的数据做后训练来提升速度和准确率;第三,不出意外地,它针对 Nvidia 自家硬件做了专门调优。同时文章也列出了这条赛道已经有多拥挤:Amazon 推出了一个小型开放权重决策模型,Microsoft 和 Google 都在各自的云上提供闭源版本,Cloudflare 和 Perplexity 也有自己的产品。Nvidia 给出的卖点是速度、准确率、agent 执行动作前的安全检查,以及把低置信度的决策转交给更大的模型或人类;模型可以托管在 Amazon、Google、Microsoft 的云上,也上架了 OpenRouter、Baseten、Lambda 等 neocloud。文章最后提到,Nvidia 称已有 CrowdStrike、Docusign、Factory、Harvey、Plurai、SAP、ServiceNow、Thoughtworks、Writer 等公司在使用——这份客户名单和上面的性能承诺都来自 Nvidia 自述,文章没有给出独立的基准数据,应按未经独立验证处理。另外文章开头顺带提到 Nvidia CEO 的"跌落",但没有展开,本文也不做延伸。

个人看法:把这篇和 [11 月 17 日决策模型是否会走向定制化](2026-11-17-as-decision-model-use-skyrockets-is-customization-the-next-frontier.md) 那篇放在一起看,当时文章的判断是"这个品类门槛很低,胜负手在数据和持续调优",一个月后的格局几乎完全印证了这一点:Jev 定义了品类,但跟进者没有在"更准"上竞争,而是在"可定制"和"开放"上竞争。Nvidia 这次做的事情本质上就是把 Sqwish 那篇里讲的"内置后训练"能力,用开放权重的形式免费送出去。再加上 [Amazon 发布首个开放权重模型 Ergo](2026-12-01-amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust.md),现在决策模型的竞争者大致可以分成三类:1. 闭源专业厂商,比如 TypeSafe 的 Jev,靠先发和校准质量;2. 云厂商闭源版,比如 Microsoft、Google,靠捆绑自家云;3. 开放权重版,比如 Nvidia 和 Amazon,靠让客户把模型拿走自己调。第三类对第一类的威胁最大,因为决策模型的核心难点是校准,而校准恰恰最依赖客户自己的业务数据,谁允许客户用自己的数据后训练,谁就更容易在真实场景里比通用模型更准。

投资角度先找瓶颈。决策模型这一层当下卡住的不是算力,也不是模型能力,而是"置信度在客户自己的场景里是否可信"——这只能靠客户数据后训练来解决。所以真正受益的层次会是:第一层仍然是 Nvidia 自己,开放一个 8B 模型对它来说几乎没有收入,但"针对自家硬件调优"意味着每一次客户做后训练、每一次部署推理,都更大概率跑在 Nvidia GPU 上,这和 [11 月 25 日开放权重模型是否适合你](2026-11-25-open-weight-models-are-the-hottest-thing-in-ai-are-they-right-for-you.md) 那篇里讲的逻辑一致——开放模型是硬件需求的放大器,这是 AI板块里最确定的一层;第二层是推理托管和路由平台,文章点名的 OpenRouter、Baseten、Lambda 这类 neocloud,以及 Vercel 这样的模型网关,决策模型数量越多、越碎片化,客户越需要一个聚合层来路由和比较,和 Together AI、Fireworks 这类开放模型推理云是同一个受益逻辑;第三层是 agent 应用层的企业软件公司,比如名单里的 ServiceNow、SAP,它们是决策模型的使用者,单次判断成本下降会改善它们 agent 产品的毛利,但这一层的受益取决于它们能否把省下来的成本转化为定价权,目前还看不出来。反过来看,对 TypeSafe 这样的闭源先行者来说,这是明显的压力,Jev 现在的护城河主要是先发和校准经验,一旦开放权重版在客户数据上调完比它更准,迁移成本并不高。

另外有一点值得和 edge AI板块联系起来想:8B 参数、只做窄任务、可以自己后训练,这个规格已经接近可以放在本地或边缘设备上运行的量级。如果后续出现把决策模型部署在端侧、只把低置信度请求转发到云端的方案,它会成为 edge AI 一个很自然的落地形态——但原文完全没有提到端侧部署,这只是我的推测,现在只能观望。

现在还早,Nvidia 的性能和客户名单都还是自述。值得跟踪的信号是:Vercel 和 OpenRouter 上决策模型的流量份额里,Jev 之外的开放权重模型能分走多少,以及 Hugging Face 上基于 Nemotron 3.5 Decision 的社区后训练版本会不会快速增加——后者是"可定制"这个卖点是否真的被采纳的最直接证据。
