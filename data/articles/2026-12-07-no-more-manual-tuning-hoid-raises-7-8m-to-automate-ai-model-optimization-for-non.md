# No more manual tuning: Hoid raises $7.8M to automate AI model optimization for non-Nvidia chips
https://siliconangle.com/2026/12/07/no-more-manual-tuning-hoid-raises-7-8m-to-automate-ai-model-optimization-for-non-nvidia-chips/

这篇文章背后的命题是:所谓"算力短缺",有一部分其实不是芯片不够,而是芯片用不上。如果这个判断成立,那么算力供给的瓶颈就会从晶圆厂和 GPU 交期,部分转移到"把每个新模型适配到每一种芯片上"的工程人力上,而谁能把这层人力自动化,谁就在替整个非 Nvidia 阵营打通最后一公里。

文章指出,模型优化初创公司 Hoid 完成 780 万美元种子轮融资,由 Inovo.vc 领投,a16z Speedrun 和 Triamotic Capital 跟投,另有来自 Nvidia、OpenAI、Google DeepMind 和 Palantir 的天使投资人参与。CEO Momčilo Mrkaić 的说法是,市场上其实有各种 AI 芯片可用,难点在于绝大多数模型是为 Nvidia GPU 优化的,移植到其他硬件上性能会大幅下降;每发布一个新模型,都得有人针对每一种芯片手工调优,而这项工作又慢又依赖稀缺的专家。文章举的例子是:DeepSeek 今年发布 DeepSeek-V4-Pro 后,AMD 的工程师花了 26 天把它调到 MI355X 平台上,最终速度提升到原来的 10 倍——但 Mrkaić 认为这是少见的案例,大多数公司根本没有能重复这种工作的工程师,结果就是模型在一家厂商的芯片上跑得好,其他硬件则闲置。

Hoid 的方案可以拆成三个部分来理解。第一是问题定义:它不把模型优化看成一套固定规则,而是一个搜索问题,文章提到过去用静态、预写规则的 AI 编译器通常达不到人类工程师的优化水平。第二是方法:一个经过训练的 AI agent 扮演"模型优化工程师",先测量模型在目标芯片上的慢点在哪,尝试一个改动,只有可测量地变快才保留,然后不断循环直到收敛,文章称之为"agentic AI compiler"。第三是执行层:由一个在优化搜索空间里导航的 agent 框架,加上一个在目标硬件上运行模型的自研低延迟 runtime 组成。按公司的说法,过去专家需要几周的工作现在只需几天,且不需要工程师介入。三位创始人中,两位联合创始人曾在 Tenstorrent 的高级工程团队负责把新发布的前沿模型适配到与 Nvidia 架构完全不同的芯片上,CEO 则曾在 Databricks 做低延迟数据摄取管道的性能工作。需要说明的是,"几周变几天"和"无需工程师"都是公司和投资方的说法,文章没有给出第三方基准数据,应按未经独立验证处理。

这个"测量—改动—验证—保留"的闭环,和 NVIDIA ENPIRE 里机器人自我改进的循环结构相似,但难度低得多,更接近 coding agent 在有明确评测指标时的工作方式:只要奖励信号是客观可测的(这里是延迟和吞吐),agent 就可以不断试错而不需要人判断对错。模型优化恰好是这类"评测便宜、搜索空间巨大"的任务,所以比起很多宣称用 agent 替代人工的场景,它的技术可行性反而更站得住。

个人看法:这篇和 [Luminal 拿到 2300 万美元](2026-11-12-with-23m-in-funding-luminal-is-the-latest-startup-to-put-nvidia-s-cuda-moat-in-i.md)几乎是同一个命题的两种解法——Luminal 用搜索式编译器加自营推理云,Hoid 用 agent 驱动的编译器加自研 runtime,两家都在攻击同一个瓶颈:替代芯片已经存在,卡住它们的是软件迁移成本。再结合今天 [英国政府向 Fractile、Lumai、Olix 采购芯片](2026-12-07-uk-gov-t-to-purchase-146-8m-worth-of-chips-from-fractile-lumai-and-olix-for-ai-s.md)那篇,可以看出非 Nvidia 芯片这条线正在同时从"需求侧补贴"和"软件侧降本"两头被推进。按"先找瓶颈再找解决瓶颈那一层"的思路,AI板块里受益的层次会是:第一层是已经有成熟替代芯片、但生态弱于 CUDA 的厂商,包括 AMD 的 Instinct 系列、Google TPU、AWS Trainium、Cerebras 以及 Tenstorrent 这类初创,新模型适配周期从几周缩到几天,直接提高它们对外部客户的可用性;第二层是推理服务商和云厂商,能在多种硬件之间按价格调度负载,等于拿到对 Nvidia 的议价筹码;第三层才是 Hoid、Luminal 这样的编译器公司本身,它们的价值和芯片多样化程度成正比,但也最容易被芯片厂自建工具链或开源编译器(比如 OpenAI Triton、Apache TVM 这类)挤压。值得注意的是,Nvidia 员工以天使身份参投,说明 Nvidia 内部的人也不认为这类工具在短期内会动摇它的地位——更现实的结果是推理端的价格竞争加剧,而训练端仍然是 Nvidia 的主场。

另外这件事对 edge AI板块也有一层间接意义:端侧芯片(手机 NPU、车载和机器人 SoC)的碎片化程度远高于数据中心,把新模型移植到端侧同样卡在手工调优上;如果 agent 式编译器真的能把"一模型一芯片"的适配成本降下来,受益最大的反而可能是这些长尾硬件。不过文章只讨论了数据中心芯片,这一点是我自己的延展,目前没有证据表明 Hoid 在做端侧。

780 万美元的种子轮在这条赛道上只能算起步,现在还早。值得跟踪的是 Hoid 能否公开给出某个新发布模型在非 Nvidia 芯片上"首日可用"的可复现基准,以及有没有芯片厂或推理云和它签下正式合作。
