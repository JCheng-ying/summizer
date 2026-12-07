# Pasqal Integrates Quantum Processors into qBraid Platform
https://thequantuminsider.com/2026/12/07/pasqal-quantum-processors-qbraid-platform-integration/

这篇是 Pasqal 和 qBraid 的联合新闻稿(公司自述,利益相关,用户数等数据未经独立验证),但它和 Pasqal 最近几周的动作放在一起看,指向的是同一个命题:量子硬件厂商在比特数还没分出胜负之前,正在抢"开发者从哪里进来"这个入口。一台 QPU 的价值不只取决于它能算什么,也取决于有多少人能在自己已经习惯的环境里、用已有的账号和额度去碰到它。

文章指出,Pasqal 的中性原子 QPU 和仿真器已经接入 qBraid 这个量子软件开发云平台,开发者可以直接用现有的 qBraid 账号和 credits 访问 Pasqal 的 Orion Beta 量子处理器 FC1 以及仿真器。按新闻稿的说法,qBraid 社区有超过 35,000 名开发者,分布在 100 多个国家、2,000 多所大学和研究机构。这次合作并不是从零开始:2022 年 Pasqal 就把自己的开源中性原子 SDK Pulser 放到了 qBraid 上,但那时开发者只能设计和仿真实验,现在才能真正把程序跑到硬件上。文章还提到,qBraid 提供 AI 驱动的工具来设计、验证和执行量子实验,新闻稿把它称为"agentic development environment"。发布地点是 qBraid 在芝加哥 Microsoft Innovation Hub 举办的 Quantum Developer Day。

把这件事拆开看,其实是三层东西:第一是硬件访问层,也就是从"只能仿真"变成"能上真机",这对中性原子路线尤其重要,因为它的编程方式更接近模拟量子计算(直接控制原子排布和激光脉冲),仿真和真机之间的差距不小;第二是计费和账号层,用已有的 credits 直接调用,意味着开发者不用再单独和 Pasqal 签约,试用门槛大幅降低;第三是工具层,qBraid 的 AI 辅助工具相当于在 Pulser 这种底层 SDK 上面再加一层"帮你把想法翻译成脉冲序列"的东西。这个思路和读者熟悉的 GPU 生态类似——NVIDIA 当年并不是靠卖卡本身赢下开发者,而是靠 CUDA 和大量现成的库让学生和研究者先在手边就能用起来。

个人看法:这篇和之前的 [Pasqal 把 QPU 接入 Slurm HRES](2026-11-19-pasqal-integrates-quantum-processors-with-slurm-hres.md) 可以放在一起看。那篇解决的是"超算中心愿不愿意天天用",这篇解决的是"开发者愿不愿意第一次试"。我觉得 Pasqal 现在的分发打法可以归纳为三条渠道:1. 超算中心渠道,通过 Slurm、QRMI 和 CINECA 这类 HPC 中心落地;2. 云平台/开发者平台渠道,也就是这次的 qBraid;3. 应用示范渠道,比如之前的 [用中性原子 QPU 改进分子 AI 模型](2026-12-01-pasqal-uses-neutral-atom-quantum-processor-to-improve-molecular-ai-models.md) 和 [牵头欧洲防务基金的容错量子项目](2026-11-24-pasqal-leads-european-defence-fund-project-on-fault-tolerant-quantum-computing.md)。三条渠道同时铺,说明它很清楚自己的瓶颈不在"有没有机器",而在"有没有足够多的人在用这台机器"。

先找瓶颈。量子计算板块现在除了保真度和纠错,最实际的商业瓶颈是 QPU 利用率和收入转化——Pasqal 自己 [第三季度收入下滑、QPU 服务收入增长](2026-11-08-pasqal-reports-third-quarter-revenue-decline-as-qpu-services-revenue-grows.md) 的财报已经说明,硬件销售不稳定,按使用计费的 QPU 服务才是它想做大的那块。那么受益的层次是:第一层是像 qBraid 这样的中立聚合平台(以及 AWS Braket、Azure Quantum 这类原文没提到但处于同一位置的云平台),它们在多种硬件之间做分发,越多厂商接入,平台的议价权越强;第二层是 Pasqal 这类主动开放接入的硬件厂商,开发者基数扩大能直接转化成 QPU 使用时长,但同时也意味着在聚合平台上和其他路线的硬件并排比较,竞争会回到性能和价格;第三层是 NVIDIA 这类掌握经典计算和仿真侧的公司,因为大部分量子程序在上真机前仍然要在 GPU 上大量仿真。这对量子计算板块是偏生态建设的小幅利好,不是业绩层面的催化剂。

需要克制的是,35,000 名开发者是平台注册规模,不等于会在 Pasqal 硬件上付费运行的用户数,新闻稿也没有披露 FC1 的比特数、保真度或排队情况。值得跟踪的信号是 Pasqal 后续财报里 QPU 服务收入能否持续增长,以及 qBraid 上 Pasqal 设备的实际使用量有没有被单独披露。
