# Physical Intelligence, a startup building AI brains for real-world robots, raises $1.5B in funding
https://siliconangle.com/2026/12/16/physical-intelligence-a-startup-building-ai-brains-for-real-world-robots-raises-1-5b-in-funding/

这篇文章背后的命题是:机器人产业链里,"大脑"能不能像 PC 时代的操作系统、手机时代的 Android 一样,成为一个独立于硬件、可以横向卖给所有本体厂商的层。如果这件事成立,机器人行业的价值分配会从"谁造出最好的本体"转向"谁拥有通用的机器人基础模型",硬件厂商会被逐渐商品化。资本市场显然在押注这个方向,而且押得越来越重。

文章指出,总部在旧金山的 Physical Intelligence 完成了 15 亿美元新融资,由老股东 Avenir 和 Lux Capital 领投,累计融资约 35 亿美元,估值 206 亿美元;此前约 20 亿美元的投资者包括 Jeff Bezos、Thrive Capital 和 CapitalG。公司 2024 年由来自 Google DeepMind、斯坦福和 UC Berkeley 的研究者创立,目标是做一个能装进几乎任何机器人的通用 AI "大脑",机器人开发者把它打包进自己选择的硬件里,机器人就能直接获得工作所需的能力。

和融资一起发布的是新模型 π1。文章提出了几点值得注意的技术细节:第一,π1 被定义为"action-native multi-modal model",也就是动作不是在语言模型外面接一个输出头,而是从一开始就作为原生模态之一;第二,此前 Physical Intelligence 的模型是建立在现有基础模型之上的,而 π1 是公司从零开始设计的,参数量 80 亿;第三,训练数据由图像、视频、文本以及遥操作员控制真实机器人产生的数据组成;第四,它能遵循复杂指令、在多个层级上推理,去完成卸货、做菜、制作线束这类长时程任务,公司在 X 上发布的视频里机器人在做意式浓缩、组装电线和切西葫芦。文章说 π1 在任务规划、grounding 和空间理解的基准测试中表现很强,但具体分数原文没有给出,这些成绩目前来自公司自己的发布,我按未经独立验证处理。

文章还把这次融资放进了整个赛道里:Genesis AI 为仓库和工厂里的通用机器人融了 5 亿美元,Path Robotics 10 月拿到 3 亿美元做工业焊接自动化,Neura Robotics 今年夏天从 Amazon、Nvidia、Qualcomm 等处融了 14 亿美元做人形机器人——这些本体或应用公司都可能从通用智能中受益。但竞争者同样资金充足:同样有 Bezos 支持的 Skild AI 在 1 月完成了 14 亿美元融资,Generalist AI 在 8 月融了 2 亿美元做控制机械臂的通用算法。最关键的一点是,文章指出 Physical Intelligence 目前几乎没有商业化动作,虽然和一些机器人硬件伙伴合作,但主要目的是收集数据、了解模型在哪里需要改进。

个人看法:把这篇和之前写过的 [Genesis AI 融资 5 亿美元](2026-11-17-general-purpose-robot-maker-genesis-ai-reels-in-500m-at-3-5b-valuation.md)、[Path Robotics 融资 3 亿美元](2026-11-10-industrial-automation-startup-path-robotics-raises-300m-in-funding.md) 和 [agentic robotics 能否解决数据规模问题](2026-11-09-can-agentic-robotics-solve-robotics-data-scaling-problem.md) 放在一起看,现在机器人"大脑"这一层大致有三种路线:1. 纯软件横向平台,Physical Intelligence、Skild AI、Generalist 属于这一类,不造本体,赌的是模型通用性;2. 软硬一体,比如 Figure、Tesla Optimus,自己的模型只服务自己的本体;3. 平台型大厂,比如 NVIDIA GR00T、Google DeepMind 的 Gemini Robotics,用基础模型加仿真工具链去绑定生态。π1 这次从零自研而不再基于现成 VLM,说明第一类公司开始认为通用语言/视觉模型的底座并不足以承载动作,这和之前 RoboReward 那篇里提到的"视觉语言模型看不到力和触觉"其实是同一个问题的两面。

那么瓶颈在哪里?不是资金——206 亿估值、累计 35 亿美元说明资本已经不缺;也不完全是算法,而是真实机器人交互数据。π1 的训练数据里明确包括遥操作数据,而公司和硬件伙伴合作的主要目的也是收集数据,这说明谁能低成本、大规模地获得真实世界的动作数据,谁就在解决这个赛道真正的瓶颈。所以受益的层次会是:第一层仍然是算力,一个 80 亿参数、多模态、要不断扩数据重训的动作模型需要大量 GPU,NVIDIA 是确定性受益方,而且它同时在 Neura 的投资人名单里;第二层是数据采集与遥操作基础设施,包括遥操作设备、动作捕捉、数据标注和机器人仿真平台,这一层是当前瓶颈所在;第三层是能够承接通用大脑的本体和关键零部件厂商,灵巧手、关节执行器、力/触觉传感器会随着"做菜、做线束"这种精细操作需求变得更重要;第四层才是 Physical Intelligence 这类大脑公司本身,但它尚未上市,而且没有收入验证。这对机器人板块是利好,因为通用模型一旦真的可用,本体厂商的软件门槛会大幅下降;对 AI 板块也是利好,因为它把"物理 AI"变成了又一个吞吐算力的训练负载。至于 edge AI 板块,π1 最终要在机器人本地推理,80 亿参数的模型对端侧芯片(比如 NVIDIA Jetson Thor、Qualcomm 的机器人平台)提出了实际需求,但文章没有谈部署方式,这一点我先不下结论。

需要冷静的地方是,这个赛道目前是一个"融资先行、收入缺位"的阶段,Physical Intelligence 自己也没有急着商业化,估值完全建立在对未来通用性的预期上。值得跟踪的信号是,π1 是否会出现第一批付费的工业客户,尤其是在线束制造这种原文明确展示过、又确实是劳动力密集的工序上——那会是"机器人大脑"从实验室视频走向产线的第一个可验证的证据。
