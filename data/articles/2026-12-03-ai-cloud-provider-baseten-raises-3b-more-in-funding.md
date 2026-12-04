# AI cloud provider Baseten raises $3B more in funding
https://siliconangle.com/2026/12/03/ai-cloud-provider-baseten-raises-3b-more-in-funding/

这篇文章背后更大的命题是:当推理成为 AI 算力的主要用途之后,资本开始愿意为"不拥有一块 GPU、只负责把别人的 GPU 调度好"的那一层支付极高的估值。如果这件事成立,意味着 AI 基础设施的价值不再只沉淀在芯片和机房里,也会沉淀在跨云调度、推理优化和 agent 运行环境这一层软件上。

文章指出,Baseten 在上一轮融资结束六个月后,又完成了 30 亿美元的 G 轮融资,分两批完成,对应估值分别为 260 亿和 300 亿美元,由 Sands Capital 和 Altimeter Capital 领投,另有二十多家机构跟投,其中包括 Nvidia 和 Alphabet 旗下的 CapitalG。这家 2019 年成立的公司提供专门运行 AI 工作负载的云平台,但它自己并不运营基础设施,而是从二十多家云服务商那里租用算力,把工作负载分散到多家云上,以减轻单一云服务商局部宕机带来的影响。

文章对它的技术架构拆得比较细。第一是调度引擎 MCM,它基于 Kubernetes,可以把工作负载部署到离终端用户最近的数据中心以降低延迟,同时把敏感数据留在其产生的司法辖区内以满足合规要求。文章提到,按 Baseten 的说法,Kubernetes 在部分处理任务延迟超过 10 毫秒时会出现技术问题,而跨多家云服务商数据中心运行的 AI 负载经常超过这个阈值;MCM 的解决办法是在每家云里各部署一个本地 Kubernetes 集群,再用一个中心化的控制平面统一管理这些集群,Baseten 称这种架构能为客户负载提供 99.99% 的可用性。第二是训练服务 Loops,让研究人员不必手动管理显卡。第三是推理服务,提供数百个容器化模型,可以在几分钟内部署,并通过 batching(把多个 prompt 合并成一个大请求)和对高频重复 prompt 的结果做缓存来减少所需硬件。第四是面向 agent 的 Sandboxes,把每个 agent 放进一个 microVM(比标准虚拟机更轻量、占用更少硬件的虚拟机),再通过 Agent Drive 让多个 microVM 共享数据、协同处理同一批文件。文章最后指出,这轮资金将用于增强推理功能、购买更多基础设施,以及扩充帮助客户在平台上运行负载的前置部署工程团队。需要说明的是,99.99% 可用性、10 毫秒阈值这些数字都来自 Baseten 自己的说法,文章没有给出独立验证。

个人看法:先找瓶颈。这篇文章里真正被解决的瓶颈不是 GPU 数量,而是三件事:第一是单一云的可用性和容量风险,和 [CoreWeave 转向客户预付款和更短合同](2026-11-11-coreweave-turns-to-customer-prepayments-shorter-contracts-to-fund-ai-growth.md)、[AI 数据中心越来越难建、neocloud 开始感到压力](2026-11-25-ai-data-centers-are-becoming-harder-to-build-and-neoclouds-are-feeling-it.md) 这些文章放在一起看,单个算力供应商的交付节奏本身就不稳定,把负载分散到二十多家云上,本质上是在对冲这种供给端的不确定性;第二是推理的单位成本,batching 和缓存都是在不增加 GPU 的前提下提高每块 GPU 的产出,和 [推理已占 AI 负载三分之二](2026-11-21-inference-now-drives-two-thirds-of-ai-workloads-changing-where-chips-get-deploye.md) 那篇的判断一致——推理占比越高,调度和推理优化软件的价值就越大;第三是 agent 的运行环境,microVM 加共享存储,其实对应的是 [agentic AI 把 neocloud 竞争从 GPU 数量推向全球平台](2026-11-19-agentic-ai-pushes-the-neocloud-race-beyond-gpu-counts-toward-global-platforms.md) 里讲的那种转变。

所以受益的层次会是:第一层仍然是 GPU 和底层算力,Nvidia 既是投资方也是 Baseten 租来的那些算力的最终供应者,Baseten 拿钱"购买更多基础设施",最后还是流向 CoreWeave、Nebius、Lambda 以及三大公有云这些被它租用的算力提供商;第二层是跨云调度和推理优化软件,也就是 Baseten 自己所在的这一层,同类玩家包括 Together AI、Fireworks AI 等,这一层的特点是轻资产、高估值,但护城河取决于调度引擎和客户粘性能不能跑赢底层云服务商自己做的推理服务(比如 [AWS 在 Bedrock 上推出的降推理成本工具](2026-12-01-aws-debuts-new-amazon-bedrock-tools-for-reducing-inference-costs.md));第三层是 agent 运行时和沙箱基础设施,microVM 这条技术路线背后是 Firecracker 这类轻量虚拟化技术,这一层会随着 agent 负载增长而变重要。这些都落在 AI 板块上,主要是 AI 基础设施和推理软件层;文章本身没有涉及机器人、能源等其他板块,不硬挂。

还有一个值得注意的点:Nvidia 和 CapitalG 同时出现在投资方里。和 [Nvidia 的初创公司持股膨胀到 650 亿美元](2026-11-17-nvidia-s-startup-stakes-ballooned-to-65b-but-huang-s-exit-puts-future-deals-in-d.md) 那篇联系起来,Nvidia 一边通过投资绑定下游的算力需求方,一边又在 Huang 风波后被追问这类"投资换订单"的循环;Alphabet 则是同时作为云服务商和投资方出现。上游供应商投资下游客户的结构,在估值六个月内从上一轮跳到 300 亿美元的速度下,需要多一分谨慎。另外,前一天写过的 [Subquadratic 的 Savant 模型](2026-12-02-subquadratic-releases-savant-ai-model-to-bring-low-cost-ultra-long-context-reaso.md) 就是通过 Baseten 平台提供的,说明它确实在成为新模型分发的一个渠道。

现在还很难判断这个估值是否合理,轻资产的推理平台在算力紧缺时有优势,一旦算力供给宽松、底层云服务商压价,中间层的利润空间就会被挤压。但值得关注的是,Baseten 新增的资金里有多大比例用于购买自有基础设施——如果它开始从"纯租用"转向"部分自建",说明中间层也在被迫变重,这会是判断这一层商业模式是否稳固的一个信号。
