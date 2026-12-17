# Infinity announces Ignition: a universal model compiler for any AI chip
https://siliconangle.com/2026/12/17/infinity-announces-ignition-a-universal-model-compiler-for-any-ai-chip/

(说明:这篇主要基于 Infinity 自己的发布内容和创始人的表态,属于公司新闻稿性质,文中的性能数据和"首个"之类的说法均为公司自报,未经独立验证。)

这条新闻背后的命题和 [Luminal 那篇](2026-11-12-with-23m-in-funding-luminal-is-the-latest-startup-to-put-nvidia-s-cuda-moat-in-i.md)是同一个:替代 AI 芯片已经存在,真正卡住它们的是软件。如果"让任意模型在任意芯片上高效运行"这件事能被自动化,那么芯片之间的竞争就会更多回到硅本身的性能和能效上,Nvidia 依靠 CUDA 积累的软件护城河会被削弱。

文章指出,AI 基础设施研究公司 Infinity Inc. 发布了 Ignition,自称是首个通用 AI 编译器,可以把 Hugging Face 上的任意模型准确、高效地跑在几乎任何加速器芯片上。公司称它目前覆盖九款不同架构的芯片:d-Matrix Corsair、Google TPU v6e、AWS Trainium2、Nvidia Blackwell B300、AMD MI300X、Tenstorrent Blackhole、Axelera Metis、Qualcomm Snapdragon 和 Kneron KL730。创始人兼 CEO Jeremy Nixon 的说法是,每家芯片公司都要面对同一个问题两次:第一次是让模型在新芯片上跑起来,第二次是跟上业界发布的每个新模型;传统上让一个模型在新芯片上就绪需要数月工程投入,而 Ignition 号称只需要几小时。

技术路径上,文章介绍 Ignition 起源于 Infinity 用来"点亮"新 AI 硬件的自主 agent,同样的自动化研究方法被用来为每款新芯片的底层架构生成一整套编译器,直接针对芯片最底层的公开接口生成、测试和优化低层代码,绕开厂商的高层软件栈。公司给出的数据是:在 3.2 小时内完成 Nvidia B300 的接入,已在 B300 上编译 174 个模型、AMD MI300X 上 190 个、AWS Trainium2 上 173 个、Google TPU v6e 上 81 个;另外还称在预发布的 DGX Station 中的 GB300 上把 Nvidia Nemotron 3.5 Super VL 的每秒 token 数提升 3.9 倍,在 d-Matrix Corsair 上跑 Qwen 3 提升 20 倍,在 HP ZGX Fury 上运行 Nemotron 3 Super 的并发请求数翻倍。Nixon 还借 Nvidia 近期的 CEO 争议发挥,说完全依赖 Nvidia 是不负责任的,"Jensen 的篮子装不下我们所有的鸡蛋"。

这里要把"编译器"讲准确:它做的事情是把模型的计算图映射成某款芯片能执行的底层指令,包括算子怎么切分、数据怎么在片上存储和内存之间搬运、哪些操作可以融合。CUDA 生态的优势就在于这一层已经被 Nvidia 和社区打磨了十几年,而其他芯片厂商往往要为每个新模型手工写和调优 kernel。Ignition 的主张是用 agent 自动完成这件事,本质上和 NVIDIA ENPIRE 那种"让 AI agent 读日志、改代码、重新训练"的自我改进闭环是同一种思路,只是对象从机器人策略换成了编译器。需要注意的是,"20 倍提升"这类数字的基准是什么、和芯片厂商自己的软件栈比较还是和未优化的版本比较,原文没有说明。

个人看法:先找瓶颈。对非 Nvidia 芯片来说,瓶颈不是峰值算力,而是"新模型上线到能高效运行之间的时间差"和背后的工程人力。谁能把这段时间从数月压缩到数小时,谁就在解决真正的瓶颈。如果 Ignition 的效果被独立验证,受益的层次会是:第一层是二线和新兴加速器厂商,d-Matrix([d-Matrix 的堆叠 DRAM 推理方案](2026-11-19-d-matrix-bets-stacked-dram-can-solve-inference-s-memory-bandwidth-problem.md))、Tenstorrent、Axelera([与 SiPearl 合作的欧洲 AI 服务器](2026-12-07-axelera-ai-and-sipearl-co-develop-first-european-designed-ai-server.md))这类软件生态最薄的公司获益最大;第二层是云厂商自研芯片,AWS Trainium 和 Google TPU 本来就在推自家框架,外部编译器越成熟,外部客户越愿意迁移;第三层是 edge AI,Qualcomm Snapdragon 和 Kneron KL730 这类端侧 NPU 一直面临"模型适配慢"的问题,自动编译对端侧碎片化的硬件尤其有价值,这一点可以挂到 edge AI板块。对 AI板块整体而言,这依然是在算力基础设施层内部的重新分配,而不是需求的增减。

不过要克制看待:"首个通用编译器"的说法在 Luminal、Spectral Compute、开源 OneAPI 等多家都在做类似事情的背景下很难成立,Infinity 的融资规模、客户名单原文也都没有提到。值得关注的是有没有芯片厂商或云厂商公开采用 Ignition,以及第三方基准测试能否复现这些加速数据。
