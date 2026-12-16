# MemStera Raises €2.5 Million to Build Photonic Memory Technology
https://thequantuminsider.com/2026/12/16/memstera-raises-e2-5-million-to-build-photonic-memory-technology/

(说明:原文是 MemStera 的融资新闻稿,"比 HBM 快 1000 倍以上"是公司自述的实验室结果,没有说明测试条件,也没有独立验证;文章虽然刊登在量子媒体上,但内容与量子计算无关,是 AI 硬件。)

这篇融资新闻背后的命题是 AI 硬件里一个越来越显眼的矛盾:数据在芯片之间已经可以用光来传,但一到存储环节就必须转回电。如果"内存墙"是下一阶段 AI 算力的主要约束,那么光子计算和光互联的整条路线最后可能都要卡在存储这一层。

文章指出,荷兰初创公司 MemStera 完成 250 万欧元种子前轮融资,由 Positron Ventures 领投,PhotonVentures、Oost NL 和 PhotonDelta 参与,资金用于把技术从实验室推进到计划于 2027 年底的试点。它的思路是用磁性存储数据位、用光来读写:磁性意味着断电后数据仍然保持(非易失),光读写意味着数据全程不需要转换成电信号。技术来源是埃因霍温理工大学的研究——Bert Koopmans 和 Yuqing Jiao 所在的团队首次演示了单个光脉冲通过氮化硅芯片翻转一个纳米级钴-钆磁性比特,这就是"全光开关"(all-optical switching)。文章称实验室测试速度比 HBM 快 1000 倍以上;一个可能支持这种速度规模化的片上激光器原型已经在欧洲光子代工厂 Ligentec 制造出来。光子 AI 处理器公司 Akhetonics 已经下单试点,要把 MemStera 的技术集成到下一代光子芯片设计中。文章还引用了先进存储市场的数据:2025 年约 480 亿美元,预计 2034 年达到 1330 亿美元。

需要谨慎看待"快 1000 倍"这个数字。HBM 的核心指标是带宽(每秒能搬多少数据)和容量,而全光开关演示的通常是单个比特的翻转速度,两者不是同一个维度;一块存储器要和 HBM 比,还需要密度、容量、读出信噪比、耐久度和可制造性。原文没有给出这些指标,所以它现在是一个有潜力的物理机制,还不是一个能和 HBM 同台比较的产品。

个人看法:这篇和 [AI 的隐性能源税:超过 80% 的 scale-up 流量只是在搬内存](2026-11-18-ai-s-hidden-energy-tax-more-than-80-of-scale-up-traffic-is-just-memory-moving-ar.md)、[AI 内存短缺也是一个架构问题](2026-12-14-the-ai-memory-shortage-is-also-an-architecture-problem.md) 是同一个瓶颈。目前解决"内存墙"有三种思路:1. 把更多 DRAM 堆近计算单元,HBM 和 [d-Matrix 的堆叠 DRAM](2026-11-19-d-matrix-bets-stacked-dram-can-solve-inference-s-memory-bandwidth-problem.md) 都在这一类,这是今天的主流,受益者是 SK Hynix、Samsung、Micron;2. 减少数据搬运,用近存计算、存内计算或更好的调度;3. 换物理介质,MemStera 的光-磁存储属于这一类,离量产最远、但上限最高。和之前写的 [Ceres 光子推理芯片](2026-12-08-silicon-photonics-startup-ceres-raises-65m-to-accelerate-ai-inference-at-light-s.md)、[Q.ANT 的光子-GPU 混合系统](2026-11-17-q-ant-demonstrates-hybrid-photonic-gpu-system-for-language-models.md) 放在一起看,光子计算这条路线正在补齐"计算—互联—存储"三块拼图,而存储是最晚开始的一块。

先找瓶颈:AI 硬件今天确定性的瓶颈是 HBM 的产能和功耗,这一层的确定性受益方仍然是三大 DRAM 厂商以及先进封装(TSMC CoWoS)。MemStera 这种技术如果成立,首先受益的是光子计算生态——Akhetonics 这类光子处理器公司、Ligentec 这类光子代工厂、以及 PhotonDelta 支持的荷兰集成光子产业链;其次才可能进入 GPU 系统。落到板块上,这是 AI 板块的远期期权,机制是缓解存储搬运的能耗和带宽瓶颈;它在原理上也和能源板块有关,因为数据搬运的能耗是数据中心电力需求的一部分,但在 2027 年试点之前这个影响只是理论上的,所以能源板块我暂时不挂。

250 万欧元的种子前轮,离产品还很远,只能观望。值得跟踪的信号是 2027 年底的 Akhetonics 试点能否公布存储密度、读写能耗和耐久度这几个能和 HBM 直接比较的数字。
