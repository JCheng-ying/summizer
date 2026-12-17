# AI clouds Roman AI and Featherless launch
https://www.datacenterdynamics.com/en/news/ai-clouds-roman-ai-and-featherless-launch/

这篇文章报道的是两家新 AI 云的上线,但它背后更大的命题是:AI 算力市场正在从"谁有最多、最强的 NVIDIA GPU"开始分化,出现按成本结构、计费方式和工作负载特征来切分的新玩家。如果推理成为 AI 算力需求的主体,那么"用最贵的芯片跑所有任务"这种做法在电费和资本开支上都会越来越难成立,异构硬件和更细粒度的计费模式就会有生存空间。

文章指出,总部在旧金山的 Featherless 于 12 月 4 日上线,定位是 GPU 云服务商,提供 AMD Instinct MI325X,按秒计费,可以租单卡,也可以租 2、4、8 卡的组合用于训练和部署,目前处于 beta。它有两种租用方式:一种是普通实例,按秒计费直到手动停止;另一种是"Run Job",大配置下单卡价格更低,命令执行完就停止计费。CEO Eugene Cheah 的说法是,AI 团队最担心的是意外的高额账单,以及为了把模型装进显存不得不租过大的集群、在任务间隙空跑也要付费。文章还提到 Featherless 今年早些时候完成了 2,000 万美元 A 轮融资,由 AMD Ventures 和 Airbus Ventures 领投,BMW i Ventures 参投。

另一家 Roman AI 总部在佛罗里达,12 月 10 日上线,定位是 AI 推理基础设施。文章指出,它的核心做法是把一次 AI 请求拆成不同阶段,分别匹配最合适的硬件:"prefill"(预填充,即一次性处理整段输入提示、计算密集)阶段跑在 GPU 上,"decode"(解码,即逐个生成输出 token、更受内存带宽限制)阶段交给 SambaNova 的数据流架构系统。目前平台运行在 SambaNova SN40L 上,专门为解码设计的下一代 SN50 计划 2027 年 5 月加入。创始人兼 CEO Dixon Doll Jr. 的原话大意是,行业把 AI 当成"比谁造得更大"的竞赛,账单最后落到了电网上,而大部分 AI 工作并不需要楼里最强的那颗芯片。

这里的技术逻辑是这篇最值得讲清楚的部分。大模型推理其实由两个特性完全不同的阶段组成:第一是 prefill,模型并行处理整段输入,矩阵乘法密集,GPU 的大规模并行算力利用率很高;第二是 decode,模型每次只生成一个 token,每一步都要把大量权重和 KV cache 从内存里读出来,瓶颈在内存带宽而不是算力,GPU 在这个阶段的算力往往大量闲置。把两个阶段拆到不同硬件上(业内通常叫 prefill/decode disaggregation),就是让各自的瓶颈由最适合的硬件来承担。这和之前 [Nvidia 与 Cerebras 合作加速 agentic AI 推理](2026-12-01-nvidia-partners-with-big-chip-co-cerebras-to-boost-agentic-ai-inference.md)以及 [Neuralwatt 声称不新建电厂就能把推理容量翻倍](2026-12-15-neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-here-s.md)是同一个方向——推理效率正在成为比峰值算力更重要的竞争维度。

个人看法:这两家公司本身都还很小,一家在 beta,一家刚上线,规模和客户都没有披露,真正值得看的是它们代表的两种分化路径。目前来看推理市场有三种降本方式:1. 换芯片,用非 NVIDIA 的 GPU 降低单位算力成本,Featherless 押注 AMD 就是这条路,AMD Ventures 领投也说明 AMD 在主动扶持自己的云渠道,和之前 [AMD 租用宾夕法尼亚数据中心](2026-11-20-amd-set-to-lease-planned-5c-data-center-in-pennsylvania.md)一样,都是在补自己相对 NVIDIA 最弱的生态和渠道层;2. 拆阶段,把推理流程按瓶颈拆开交给不同硬件,Roman AI 用 SambaNova 做解码就是这条路,受益的是专用推理架构(SambaNova、Cerebras、Groq 这类)以及高带宽内存供应商(SK hynix、Micron、Samsung);3. 改计费,按秒、按任务计费减少闲置浪费,这更多是商业模式创新,壁垒较低。按"先找瓶颈"的思路,推理侧当下真正的瓶颈是电力和内存带宽,所以第二条路径在逻辑上最贴近瓶颈本身,第一条路径受益的是 AMD 的份额叙事。这也和 [Bloomberg Intelligence 下调 neocloud 支出预测 40%](2026-12-07-bloomberg-intelligence-revises-neocloud-spending-forecasts-down-by-40.md)那篇形成对照:总盘子增长放缓时,小 neocloud 必须靠差异化而不是囤卡活下去。这篇我挂在 AI 板块(利好推理侧的异构芯片和高带宽内存),另外因为 Roman AI 明确以"降低每次请求的电力消耗"为卖点,也轻微挂到能源板块,但这一点目前还只是公司自述,没有公开数据支撑。

现在判断这两家能不能做大还太早。值得关注的是 SambaNova SN50 明年 5 月是否按期接入、Roman AI 能否公布每 token 能耗或成本的实际数据,以及 Featherless 之后有没有拿到 AMD 新一代 Instinct 的早期供货——这些会比上线新闻本身更能说明这两条路径是不是走得通。
