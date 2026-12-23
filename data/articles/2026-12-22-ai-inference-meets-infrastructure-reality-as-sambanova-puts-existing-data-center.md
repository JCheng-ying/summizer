# AI inference meets infrastructure reality as SambaNova puts existing data centers to work
https://siliconangle.com/2026/12/22/sambanova-sustainable-inference-aifactoriesdatacenters/

先说明利益相关：这是 SiliconANGLE 旗下 theCUBE 与 NYSE Wired 合办的系列节目里对 SambaNova CEO 的访谈，内容几乎全部是公司自己的说法，性能数字按"未经独立验证"处理。但它背后的命题值得讨论：当投资人开始嫌 AI 的回报来得太慢，推理芯片的卖点就会从"比 GPU 更快"变成"让你已经买下的 GPU 和机房更快回本"。如果这个逻辑成立，AI 基础设施的下一段增量不一定都来自新建园区，也会来自对存量资产的再利用。

文章指出，SambaNova 联合创始人兼 CEO Rodrigo Liang 认为推理已经是 AI 的经济中心，客户从训练转向推理之后，考虑的是怎样部署才能拿到财务回报。围绕这一点，SambaNova 提出了两种用法。第一是解耦式推理，与 Nvidia GPU 配合，把推理的预填充（prefill，一次性处理整段输入）和解码（decode，逐个生成输出 token）分给不同的专用硬件，Liang 称只要在现有 Nvidia 硬件旁边放一个 SambaNova 机柜，总吞吐就能提升到 3 倍。第二是利用棕地数据中心，也就是已经建成的老机房，不需要新的投资、不用重新动土，也不用新上液冷，直接放入 SambaNova 的风冷设备。Liang 把目标概括为缩短回本时间、提高 ROI，让企业不至于身处泡沫之中。

这里的技术逻辑并不新，关键在于两个阶段的瓶颈不同：预填充吃算力，解码吃内存带宽。GPU 在解码时大量算力会闲置，把解码挪走，GPU 就可以集中做它擅长的预填充，所以"旁边加一个机柜，整体吞吐上升"在原理上说得通。但 3 倍这个数字需要打个问号，文章没有交代用的是哪一代 GPU、什么模型、多长的上下文、延迟要求是多少，也没有说明新增机柜本身的价格和功耗。吞吐提升 3 倍不等于回本速度提升 3 倍，真正该看的是每一美元和每一兆瓦新增投入换来多少 token，而这恰恰是文章没有给出的。

个人看法：这篇可以看作 [SC26 上 SambaNova 讲"推理芯片到电信和托管老机房里找空间"](2026-11-18-stalled-data-center-buildouts-send-inference-chips-hunting-for-space-in-telco-an.md) 的后续，风冷和老机房的说法基本一致，变化在于搭档。上次展示的是用 Intel 的 GPU 做预填充，当时我的理解是，这种组合意味着推理不必再买一整套英伟达系统；这次 CEO 主打的却是给客户手里已有的 Nvidia GPU 做增效。这两种定位差别很大，前者是替代，后者是附加件。从销售角度看，附加件的阻力小得多，因为客户不用承认之前的 GPU 买错了，但代价是 SambaNova 的市场会依附在 Nvidia 的装机量上。

另外，这条路上 Nvidia 自己已经有了人选。在 [Nvidia 与 Cerebras 合作做 agentic 推理](2026-12-01-nvidia-partners-with-big-chip-co-cerebras-to-boost-agentic-ai-inference.md) 那篇里，Nvidia 用 GB300 做预填充、Cerebras 做解码，再由自家的 Dynamo 软件协调，是有参考设计的正式合作。而这篇虽然提到 SambaNova 与 Nvidia 的合作，却只有 SambaNova 一方的表述，没有 Nvidia 的发言，也没有合同或参考设计，所以不能把两者看成同一个分量。相对更实在的证据是 [Roman AI 用 GPU 做预填充、用 SambaNova SN40L 做解码](2026-12-17-ai-clouds-roman-ai-and-featherless-launch.md)，至少说明这种组合已经有云服务商在用，只是规模没有披露。

先找瓶颈：这里卡住的不是芯片峰值性能，而是资本回报周期，以及新机房在电力和液冷上的交付速度。按这个瓶颈来看，AI板块里受益的层次会是：第一层是能插进存量 GPU 集群、又能风冷部署的解码专用芯片，SambaNova、Cerebras、d-Matrix、Groq 都在抢这个位置，其中风冷和低改造成本是 SambaNova 想拉开差距的地方；第二层仍然是 Nvidia，存量 GPU 的经济寿命被拉长，对它的客户是好事，也支撑了老卡的残值，但反过来看，如果旧卡加一个机柜就够用，部分客户换新的节奏可能会放慢，所以对它是双向的；第三层是手里有闲置电力和空间的老机房运营商，以及连接两种硬件、负责传输 KV cache 的网络厂商，比如 Arista、Broadcom。相对承压的是押注"所有推理都必须进全新液冷园区"的那部分预期，不过一篇厂商访谈还远不足以推翻它。

现在判断 SambaNova 能不能靠"让旧资产回本"打开市场还太早。但值得关注的是有没有客户公开"GPU 加 SambaNova 机柜"前后的每 token 成本对比，以及 Nvidia 会不会像对待 Cerebras 那样，把它正式纳入自己的参考设计。
