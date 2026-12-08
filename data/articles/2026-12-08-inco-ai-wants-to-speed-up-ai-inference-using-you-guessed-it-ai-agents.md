# Inco AI wants to speed up AI inference using, you guessed it, AI agents
https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/

这篇文章背后的命题是:当 AI 的主要负载从训练转向 agent 推理之后,"每个 token 要花多少算力"本身变成了一门生意。如果推理效率可以通过软件层持续压榨,那么推理服务商的竞争就不再只是谁手里 GPU 多,而是谁能在同一块芯片上跑出更多有效 token——这对整条算力产业链的利润分配都有影响。

文章指出,推理优化没有一刀切的方案,效率取决于模型结构、底层芯片、可用内存等一系列因素,于是出现了一批初创公司,用 AI agent 去为每个具体任务定制模型的运行方式。其中一个核心技术是 speculative decoding(投机解码):模型通常一个 token 一个 token 地生成回答,agent 往模型里灌入长数据流时会更慢、更贵;投机解码让一个更小更快的草稿模型先猜出接下来的几个 token,再由大模型一次性并行验证这些猜测,猜对的部分直接接受,从而把串行生成变成批量校验。这和 CPU 里的分支预测在逻辑上是一回事:先投机执行,再验证回滚,前提是草稿模型的命中率足够高。

文章提到,总部在 Palo Alto 的 Inco AI 刚完成 4500 万美元种子轮,由 B Capital、E14 和 Tectonic 领投。公司成立约六个月,创始人是 MIT 校友 Lucas Liebenwein 和 Zhijian Liu,平台建立在 Liu 在 UC San Diego 实验室的开源框架 DFlash 之上,DFlash 进一步加速了投机解码。Inco 称自己在 DFlash 的基础上做了改进,并以此为底座搭建 agent,实时调整给客户提供模型服务的方式。CEO Liebenwein 的说法是,他们的 agent 持续分析负载,拆解从芯片到客户看到的 token 之间到底哪一层是瓶颈,优化范围覆盖 kernel、芯片、内存和模型本身。文章给出的案例是一家机器人客户:视频处理吞吐量从每周几百小时视频提升到每天一千小时以上。需要注意,这些数字(包括下面的 token 量和营收增速)都是公司自述,没有独立验证。

商业模式上,文章指出 Inco 本质上是在卖"按需求定制的算力":小客户按 token 计费,承诺大批量采购的客户给折扣,最大的客户直接买专用推理容量。公司称目前每天处理约 4 万亿 token,营收 run rate 自 8 月以来几乎每月翻倍,但没有披露营收绝对值和客户数,企业和 AI 原生公司贡献了 70%–80% 的 token 量。竞争方面,文章点名了上周刚走出隐身模式的加拿大公司 AutoInference、同样用 agent 优化推理的 Asari AI,以及提供自动化优化工具的 Fireworks AI 和 AWS。由于底层研究大多是开源的,Liebenwein 认为护城河会在于随客户增多而积累的工程经验——"知道该聚焦什么问题、怎么拆解问题"。

文章最有意思的部分是 Inco 自己承认的那个昂贵问题:推理业务的"翻倍不是免费的"。和传统软件公司不同,推理服务商每扩张一步都要为服务器和芯片持续砸钱。文章拆出了几层矛盾:第一,买更多芯片或签更长租期可以压低单位算力成本,但闲置芯片同样昂贵;第二,需求高峰时临时租算力会侵蚀利润;第三,要在"以折扣换稳定量的大客户"和"愿意付更高单价但需求难预测的小客户"之间分配容量,还要考虑峰谷时段,维持全平台的高平均利用率。新资金主要用于扩充算力和招工程师,但 Liebenwein 希望尽量保持轻资产,能租就租,合适时直接在客户自己的硬件上跑软件。他押注的是客户最终会更看重性能,而不是从云巨头那里买推理的便利——"token 的价值将主导一切"。

个人看法:这篇文章和之前几篇推理相关的文章可以串成一条线。[Inference now drives two-thirds of AI workloads](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md) 讲的是负载结构已经转向推理,[Tokenomics: putting a price on intelligence](2026-11-21-tokenomics-putting-a-price-on-intelligence.md) 和 [Token sticker shock](2026-11-17-token-sticker-shock-pushes-enterprises-from-frontier-labs-toward-open-weight-ai-.md) 讲的是企业开始按 token 算账,而 Inco 这类公司就是在"每个 token 的成本"这一层做文章。同时它和 [Baseten 再融 30 亿美元](2026-12-03-ai-cloud-provider-baseten-raises-3b-more-in-funding.md)、[AWS 推出 Bedrock 降推理成本工具](2026-12-01-aws-debuts-new-amazon-bedrock-tools-for-reducing-inference-costs.md) 是同一个赛道的不同体量玩家。

先找瓶颈:这里卡住的不是模型能力,而是推理的单位经济性——一方面是 agent 长上下文带来的串行解码延迟和内存带宽压力,另一方面是算力容量的利用率和采购节奏。Inco 自己说的"翻倍不是免费的"其实点破了这类推理服务商的结构性弱点:软件优化可以提高毛利,但规模扩张仍然被资本开支和算力租赁价格绑住,这和 [Bloomberg Intelligence 下调 neocloud 支出预测 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md) 里 neocloud 面临的问题是同构的。

再找解决瓶颈的那一层,目前来看有三种方式:1. 芯片层,做专用推理硬件,比如 Groq、Cerebras 这类路线,直接从硬件上提高 token 吞吐;2. 软件优化层,就是 Inco、AutoInference、Asari AI 以及 Together AI、Fireworks AI 这类,在通用 GPU 上用投机解码、kernel 调优、调度把效率挤出来;3. 云巨头的一体化层,AWS 这种把优化工具直接打包进自己的平台。第二层的风险最大,因为底层算法开源、云厂商可以直接复制功能,而且自身不掌握算力,毛利夹在上游芯片和下游客户之间。

所以受益的层次会是:第一层仍然是 GPU 和推理芯片,NVIDIA、AMD 以及专用推理芯片厂商,不管哪家推理服务商胜出,它们的扩张都要先买芯片,这是 AI板块里最确定的部分;第二层是内存,投机解码和长上下文推理本质上对 HBM 容量和带宽依赖很重,SK hynix、Micron、Samsung 这类存储厂商会继续受益;第三层是提供容量的 neocloud 和云厂商(CoreWeave、Nebius 以及 AWS 等),因为 Inco 明确说要租算力、保持轻资产;第四层才是 Inco 这类推理优化软件公司本身,它们是在解决真瓶颈,但护城河是否成立还要看工程经验能否转化为对云巨头的持续性能优势。另外值得一提的是那个机器人客户的视频处理案例,它说明机器人训练对视频数据处理的需求很大,推理效率提升会间接降低机器人板块的数据处理成本,不过这只是一个客户的自述数据,对机器人板块的支撑力度有限。

整体来看,这篇文章继续支撑 AI板块里"算力基础设施确定性受益"的判断,对推理优化软件这一层则只能观望。值得关注的信号是 Inco 后续是否披露营收绝对值和毛利率,以及云巨头会不会把类似的 agent 化推理优化做成默认功能——如果是后者,这一层的独立公司空间会被明显压缩。
