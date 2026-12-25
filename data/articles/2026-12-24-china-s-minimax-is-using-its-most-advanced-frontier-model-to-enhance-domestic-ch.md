# China’s MiniMax is using its most advanced frontier model to enhance domestic chip design
https://siliconangle.com/2026/12/24/chinas-minimax-is-using-its-most-advanced-frontier-model-to-enhance-domestic-chip-design/

这篇文章背后更大的命题是:当先进芯片、光刻机和 EDA 软件都可能被管制时,前沿模型能不能变成一种追赶工具,用算力和模型能力去补国产芯片设计工具链的短板。如果这件事成立,出口管制要面对的就不只是硬件流向,还有模型能力向芯片设计环节的扩散。需要先说明的是,文中的合作内容和性能数据都来自 MiniMax 自己的声明,没有第三方验证。

文章指出,MiniMax 宣布与四家中国 EDA 公司合作,分工可以拆成三块。第一是芯片设计 Agent,合作方是 Empyrean(华大九天),文章称它是中国市场份额最高的本土 EDA 厂商,MiniMax 已经把它的十多个 EDA 工具接进了模型的训练环境,让模型直接学习这些工作流;第二是数字芯片设计,合作方是深圳的 Giga Design Automation;第三是先进模拟芯片架构和芯片封装技术,合作方是上海的 Primarius(概伦电子)和 Xpeedic(芯和半导体)。MiniMax 称已经用最先进的 M4 模型自动完成写代码、电路验证和设计优化等任务,并且"验证"了两种可编程 AI 芯片。

文章提到的唯一一个具体数字,是 M4 让一段运行在 Nvidia RTX Pro 6000 Blackwell 上的 CUDA 实现,在特定的稀疏注意力负载上能效提升了 7.86 倍。这个数字要小心理解:它优化的是跑在 Nvidia GPU 上的软件,不是国产芯片的设计,而且只针对一种负载,文章也没有说明对比的基线是什么。真正和芯片设计相关的部分,也就是那两种可编程 AI 芯片,文章没有给出制程、功耗、面积,也没有说明"验证"指的是仿真、原型还是流片后的实测。

背景方面,文章指出美国曾威胁限制 Synopsys、Cadence、Siemens 等公司的 EDA 平台出口,中国芯片设计公司因此不得不寻找本土替代;而 Trump 当天表示将在近期签署 Export Controls Modernization Act,这在 [今天早些时候那篇](2026-12-24-trump-says-he-will-sign-chip-focused-export-controls-modernization-act.md) 里已经详细写过。文章还提到,MiniMax 和 DeepSeek 也都在尝试用 AI 提升华为昇腾等国产芯片平台的性能。

个人看法:这条新闻几乎是 [OpenAI 芯片设计那篇](2026-11-19-openai-claims-its-models-have-delivered-chip-design-improvements-across-both-in-.md) 的中国版本。当时我把 AI 进入芯片设计分成三种方式:1. 在 EDA 工具内部做局部优化;2. 让模型直接写和改 RTL;3. 让模型作为 Agent 操作整套 EDA 工具链。OpenAI 与 Synopsys 合作的 GPT-Synopsys 属于第三种,MiniMax 把 EDA 工具接进训练环境,走的也是这条路。区别在于披露的程度:OpenAI 至少给出了标准单元面积减少 10% 到 13% 这样的 PPA(功耗、性能、面积)数据,MiniMax 目前没有给出任何芯片层面的指标。

两边的动机也不一样。美国公司是在成熟的工具链上争取更快的迭代,中国公司则要先解决工具链本身够不够用的问题。把模型和国产 EDA 绑在一起训练,我觉得更实际的意义在于迁移成本:工程师习惯了 Synopsys 和 Cadence 的流程,换工具要重新学习、重写脚本,如果 Agent 能替人操作国产工具,这道门槛会降低。但模型不能替代工具内核,仿真器算得准不准、签核结果晶圆厂认不认,靠的是长期积累的工艺数据和器件模型。底层工具如果有误差,Agent 只会更快地得到一个有误差的结果。

从投资角度先找瓶颈:中国 AI 芯片目前卡住的地方,我会按顺序排成制造和封装设备、HBM、软件生态,然后才是设计工具。这次合作主要缓解的是设计效率和工具替代,碰不到光刻,所以不能把它理解成突破了管制。按这个逻辑,受影响的层次会是:第一层是国产 EDA 公司,也就是被点名的这四家,它们既得到模型能力,也多了一个推动客户迁移的理由,不过文章没有披露任何合同金额或收入;第二层是国产 AI 芯片设计公司,除了华为,寒武纪、海光信息这类公司如果能缩短设计周期也会受益,这两家是我按产业链补充的,原文没有提到;第三层是先进封装,Xpeedic 的参与值得留意,因为制程受限之后,用小芯片加封装来换性能是最自然的路线,而新法案恰好也限制了混合键合和 TSV 设备,设计端做得出来,制造端未必跟得上;第四层是方向相反的 Synopsys 和 Cadence,中国收入面临的长期替代压力会增加,但短期内高端设计仍然很难离开它们。

落到板块上,**AI板块** 我认为是中性偏利好,利好集中在国产 EDA 和芯片设计这条线,同时 AI 参与芯片设计这个方向又多了一个参与者;对 Nvidia 的影响偏长期,而且 MiniMax 的能效案例本身就是在 Nvidia 的 GPU 上做的,反而说明中国的模型公司现在还没有离开 CUDA。这和 [AscendGYM 那篇](2026-11-23-import-ai-482-huawei-kernel-benchmarks-airborne-drone-detection-and-a-national-l.md) 里讲的是同一个问题:软件生态的差距,可能比芯片参数更难追。

目前还早,这更像一份合作声明,而不是一项成果。但值得关注的是,那两种可编程 AI 芯片会不会公布流片结果和 PPA 数据,以及这四家 EDA 公司之后的财报里,会不会出现由 AI Agent 带来的实际订单。
