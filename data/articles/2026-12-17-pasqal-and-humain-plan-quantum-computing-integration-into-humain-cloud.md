# Pasqal and HUMAIN Plan Quantum Computing Integration into HUMAIN Cloud
https://thequantuminsider.com/2026/12/17/pasqal-humain-mou-quantum-computing-integration-humain-cloud/

(说明:原文是 Pasqal 与 HUMAIN 的联合新闻稿,签的只是谅解备忘录(MoU),文中大量用的是"计划""拟"等措辞,没有金额,也没有约束性承诺。)

这条新闻背后的命题是:主权 AI 云会不会成为量子计算最先落地的渠道。过去一年量子硬件公司接入公有云(AWS Braket、Azure Quantum)和 HPC 中心,已经成了标准动作;而沙特这类国家正在用主权资金从零建设 AI 基础设施,如果量子处理器被当作这套新基础设施的一部分一起建进去,量子公司拿到的就不只是一个销售渠道,而是一个由国家预算托底的长期客户。

文章指出,Pasqal 和 PIF 旗下的全栈 AI 公司 HUMAIN 签署了 MoU,拟把 Pasqal 已经在沙特运行的生产级中性原子量子处理器 SA1 接入 HUMAIN Cloud,与平台上的 HPC 和 AI 服务并列,让符合条件的用户在本地部署的硬件上开发和测试量子应用;同时双方建立联合市场推广框架。合作还包括把 HUMAIN 的企业级 agentic AI 操作系统 HUMAIN ONE 接入 Pasqal 的量子软件栈,用来在 CPU、GPU 和 QPU 之间编排工作负载。初步探索的行业是三个:第一是金融服务,比如投资组合优化和风险分析;第二是油气,包括生产调度和用于加速新化合物发现的材料模拟;第三是供应链管理,包括复杂运输路线和车队调度。文章还提到双方会"建立可信的经典基准",并由 Pasqal Arabia 作为对接 HUMAIN 的主体,负责交付、用户支持和技术开发。

有几个细节值得拆出来看。第一,"建立可信的经典基准"这句话写进了新闻稿,说明双方都清楚量子优化在这些行业里目前最大的问题不是能不能跑,而是能不能证明比最好的经典算法更好。第二,选的三个行业里,油气排在中间但最有分量——对沙特来说,能源化工是最大的本地产业客户,和 [Pasqal 用中性原子处理器改进分子 AI 模型](2026-12-01-pasqal-uses-neutral-atom-quantum-processor-to-improve-molecular-ai-models.md)那篇的材料/化学方向是一条线。第三,这其实是 Pasqal 最近一系列"接入现有计算栈"动作的延续:[接入 Slurm 调度](2026-11-19-pasqal-integrates-quantum-processors-with-slurm-hres.md)、[接入 qBraid 平台](2026-12-07-pasqal-integrates-quantum-processors-into-qbraid-platform.md),现在是接入一个主权 AI 云。

个人看法:和刚写的 [ORCA B 轮融资](2026-12-17-orca-computing-raises-32-million-in-series-b-funding.md)放在一起看,两家公司在讲同一个故事:量子处理器作为"加速器"嵌进现有的 AI/HPC 基础设施,而不是单独卖一台机器。但两者的客户不同,ORCA 走的是托管数据中心,Pasqal 这次走的是主权 AI 云。按"先找瓶颈,再找解决瓶颈的那一层"来看,Pasqal 现在最直接的瓶颈是收入——[第三季度财报那篇](2026-11-08-pasqal-reports-third-quarter-revenue-decline-as-qpu-services-revenue-grows.md)里总收入在下降、只有 QPU 服务收入在增长,说明它需要更多"按使用付费"的接入渠道。一个有主权资金支持、已经在本地放了硬件的云平台,恰好能补这个缺口。

受益的层次会是:第一层是已经把硬件放在当地的量子公司,SA1 已经在沙特运行是这份 MoU 能签下来的前提,先落地的公司有明显的位置优势;第二层是负责 CPU/GPU/QPU 混合编排的软件层,不管是 HUMAIN ONE 还是 NVIDIA CUDA-Q 这类框架,混合工作流越多,调度层越重要;第三层是 HUMAIN 自身所在的海湾主权 AI 基础设施,[HUMAIN 6.67 亿美元融资那篇](2026-11-13-humain-raises-667m-for-ai-buildout-in-saudi-arabia.md)显示它的钱大部分还在 GPU 和电网上,量子在它的预算里只是很小的一块。板块上这篇利好量子计算板块,机制是给中性原子硬件开了一个主权云的接入渠道;对 AI 板块的影响很小,只是说明主权 AI 云在尝试把产品线做宽。

现在还只是 MoU,没有金额,也没有约束力,这类合作很多停留在新闻稿阶段。值得关注的是 HUMAIN Cloud 何时真正上线 SA1 的访问,以及首个油气或金融客户的基准测试结果是否公开、和经典方法比到底差多少。
