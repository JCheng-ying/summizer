# Emerald AI secures investment from NTT Docomo
https://www.datacenterdynamics.com/en/news/emerald-ai-secures-investment-from-ntt-docomo/

这篇文章背后的命题是:当 AI 数据中心的瓶颈从 GPU 转移到电网接入之后,"让数据中心变得可以弹性用电"本身正在变成一个可以单独融资、单独定价的产品层。过去数据中心对电网来说是一个刚性负载,要多少电就必须给多少电,电网只能按峰值去规划容量;如果数据中心可以在电网紧张时主动降功耗,那它就能在电网没有完全扩容之前先接进来——用灵活性去换并网时间。

文章指出,数据中心编排软件公司 Emerald AI 获得了日本最大移动运营商 NTT Docomo 的投资,金额未披露。NTT 方面表示,这笔投资是 Emerald AI 与 NTT 集团其他公司进一步合作的基础。Emerald AI 2024 年成立,总部在华盛顿特区,核心产品叫 Emerald Conductor,是一套在电网和数据中心之间做"中间人"的软件,实时编排 AI 工作负载;公司声称这套系统能让数据中心动态调整用电,在维持可接受的 AI 算力性能的同时支持电网稳定。创始人兼 CEO Varun Sivaram 的说法是,让数据中心变得灵活可以带来更快的并网、更强的可靠性,并突破限制 AI 发展的电力约束。需要说明的是,这些效果都是公司自己的表述,文章没有给出独立验证的数据。

文章列出了它目前的进展:已经完成七个示范项目,其中美国三个(Santa Clara、Phoenix、Chicago),英国一个(与 National Grid 合作),最近一个在冰岛;去年 10 月宣布了第一个商业部署,将用于 Nvidia 在弗吉尼亚州 Manassas 在建的 96MW Aurora 数据中心。融资方面,8 月追加了 1.5 亿美元 A 轮,此前还有三轮——2 月 2,500 万美元种子扩展轮、去年 7 月 2,450 万美元、10 月再追加 1,800 万美元。公司是 Nvidia Inception 初创计划成员,也得到了 Google 首席可持续发展官 Kate Brandt 的支持。

从技术上拆,这类"弹性数据中心"要成立,需要三件事同时满足:第一是工作负载本身可以被推迟或降速,训练任务和批处理推理比实时推理更容易做到;第二是数据中心和电网之间有可靠的信号通道,电网发出指令后数据中心能在秒级到分钟级响应;第三是电网运营方愿意在规则上承认这种灵活性,用它来换取更快的并网批准。Emerald 做的是第二层的软件,但它的商业价值完全取决于第一层和第三层。

个人看法:这篇文章和 [NVIDIA 扩大美国技术计划](2026-12-01-nvidia-expands-us-technology-initiatives-across-energy-robotics-and-quantum-comp.md) 那篇是直接接上的——那篇里 Emerald AI 已经作为能源软件参与方出现在 NVIDIA 的电网协同计划里,Nscale 在收到电网信号后把 GPU 功耗降了 25%,说明"GPU 功耗可调"这件事技术上是可行的。也和 [PJM 计划把并网时间缩短到 12 个月](2026-11-20-pjm-plan-could-cut-data-center-and-power-plant-grid-connection-times-to-12-month.md) 呼应:电网运营方愿意给可中断负载开快速通道,弹性软件才有用武之地。但也要看到 [那篇厂商赞助文章](2026-12-01-sponsored-beyond-ai-load-smoothing-why-the-industry-is-missing-the-real-grid-thr.md) 提出的另一面:负载平滑不一定能解决电网的全部问题。至于 NTT 为什么投,结合之前的 [NTT Docomo 数据中心余热养虾试点](2026-11-13-ntt-docomo-to-pilot-data-center-heat-reuse-for-on-shore-shrimp-farm-in-japan.md) 和 [NTT DATA 转向债券和股权市场为数据中心融资](2026-12-07-ntt-data-turns-to-debt-and-equity-markets-to-fund-data-center-projects.md),NTT 集团本身就是一个大规模数据中心运营商,日本电网又相对紧张,这笔投资更像是战略性的技术储备,而不是纯财务投资。

先找瓶颈:这里的瓶颈是并网排队和电网峰值容量,不是 GPU。解决瓶颈的层次会是:第一层是电网侧和电力设备,因为弹性负载最终要电网运营方认可,National Grid 这类公用事业公司和 GE Vernova、Hitachi Energy 这类电网软硬件供应商是制定规则和接口的一方,利好**能源板块**;第二层是编排软件本身,也就是 Emerald AI 所在的这一层,同时还有 Phaidra 这类做数据中心能效 AI 的公司,但这一层目前大多是未上市初创,且护城河取决于能否被电网规则写进去;第三层是 GPU 和数据中心运营商,能更快并网意味着算力更快上线,NVIDIA 和 neocloud 们是间接受益者,挂在 **AI板块**——这个机制是"灵活性换并网速度",而不是新增了算力需求。现在还早,七个示范加一个商业部署说明它还在验证期。值得关注的是 Aurora 数据中心上线后的实际调节数据,以及 NTT 是否会在日本落地第一个商业部署——如果灵活负载开始出现在电网运营方的正式并网规则里,这一层的价值才算真正被确认。
