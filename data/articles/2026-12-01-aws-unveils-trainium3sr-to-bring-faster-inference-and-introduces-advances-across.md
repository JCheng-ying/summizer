# AWS unveils Trainium3SR to bring faster inference and introduces advances across infra suite
https://siliconangle.com/2026/12/01/amazon-unveils-trainium3sr-to-bring-faster-inference-and-introduces-advances-across-infra-suite/

这篇文章讨论的是推理芯片设计里一个越来越清晰的分工：大模型推理分成 prefill 和 decode 两个阶段，它们的瓶颈完全不同，一颗芯片同时做好两件事很难，于是硬件开始按阶段拆分。AWS 这次的 Trainium3SR 就是把这个思路做成了产品。

文章指出，prefill 阶段把整个提示词和上下文一次性载入，是计算密集型的，这正是 Trainium3 擅长的；decode 阶段则是一个 token 一个 token 地生成，每一步都要在对话的缓存和模型权重之间反复读写，瓶颈在内存带宽和访问延迟。即使是高端 AI 芯片用的 HBM，数据仍然要离开芯片、穿过基板去访问内存。Trainium3SR 的做法是给 Trainium3 配一颗 Amazon 自研的专用 SRAM 芯片，把 decode 交给它，让数据尽量不离开芯片：Trainium 负责 prefill，SRAM 芯片接手 decode。文章用 Ergo 做演示：只用 Trainium3 时每秒约 400 个输出 token（文章称同等规模模型通常不到一半），配上 Trainium3SR 峰值可到每秒 2200 个。Trainium3SR 目前是有限预览。

同一场发布里还有三件事：第一是 Graviton5 新实例，其中 G9gn 搭配 Nitro v7 提供最高 600Gbps 网络；第二是 Nitro 本身，负责卸载网络与安全，设计上包括 Amazon 员工在内都无法访问客户数据；第三是 Trainium4，去年发布时目标是相对 Trainium3 至少 6 倍算力和 4 倍内存带宽，现在 AWS 称有望达到 10 倍算力、5 倍内存带宽和 2 倍内存容量，并引入一种叫 Computed Permutation Trellis Coding 的量化技术，内部测试中把 KV cache 缩小 3.5 倍而不损失模型质量，计划 2027 年下半年上市。

个人看法：这篇要和 [Amazon releases its first open-weight model, Ergo](2026-12-01-amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust.md) 一起看，Ergo 的 2200 token/s 本质上是 Trainium3SR 的硬件演示。"prefill/decode 分离 + 用片上 SRAM 加速 decode"这个路线，读者熟悉的类比是 Groq、Cerebras 这类以 SRAM 为核心的推理芯片——它们证明了 decode 阶段对内存延迟极其敏感，现在超大规模云厂商把这个思路整合进自己的体系。先找瓶颈的话，agent 时代推理的瓶颈越来越集中在 decode 速度和 KV cache 占用上：agent 一次任务要连续生成大量 token，每秒 token 数直接决定任务时长和成本。所以受益的层次会是：第一层是做定制推理芯片的一方和它的设计、代工伙伴，SRAM 是很吃先进制程面积的东西，TSMC 先进制程需求会继续上升；第二层是减小 KV cache、提高显存利用率的技术，Trainium4 的量化方案说明这块正在变成硬件差异化的来源；第三层对 HBM 厂商是一个需要观察的变量——SRAM 承担更多 decode 并不意味着 HBM 需求下降，Trainium4 仍在提升内存带宽和容量，但它说明"内存层级"正在被重新设计。对 AI 板块整体是利好算力层，同时也说明 Nvidia 在推理端面对的定制芯片竞争在加剧。

另外，decode 速度和每 token 能耗的提升，长期看也会传导到 edge AI——同样的 SRAM 近存计算思路在端侧芯片上早就是主流，但这篇本身是云端产品，这个联系目前还只是推测。所有性能数字都是 AWS 自述，Trainium3SR 仍是有限预览，值得跟踪的是它什么时候大规模开放、以及第三方模型在上面的实测 token 速度。
