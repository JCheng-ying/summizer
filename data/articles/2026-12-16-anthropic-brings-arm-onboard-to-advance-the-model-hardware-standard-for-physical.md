# Anthropic brings Arm onboard to advance the Model Hardware Standard for physical AI devices
https://siliconangle.com/2026/12/16/anthropic-brings-arm-onboard-to-advance-the-model-hardware-standard-for-physical-ai-devices/

这篇文章背后的命题是:AI Agent 从"操作电脑"走向"操作物理设备"时，真正卡住的可能不是模型能力，而是接口。今天的 Agent 已经能写代码、处理发票、填表格，但工厂、实验室和数据中心里的设备各自说着不同的"语言",每接一台机械臂或一台显微镜，开发者都要花几周写定制集成。如果有一个通用协议把这件事标准化，物理 AI 的部署成本结构会被改写，就像 MCP 曾经对软件工具接入做的那样。

文章指出，Anthropic 拉来 Arm 作为联合开发方，共同推进开源的 Model Hardware Standard(MHS)。MHS 在 8 月首次公布，最初来自 Anthropic 和霍华德·休斯医学研究所 Janelia 研究园区的合作，定位是"物理 AI 的 MCP":MCP 给 Agent 提供了一种与模型无关的方式去连接第三方软件和数据源，MHS 则对物理设备做同样的事，让 Agent 能够发现并控制陌生的机器，同时受设备特定的严格安全规则约束。按 Anthropic 的说法，申请参与的机构数量是预期的 46 倍;早期用户已经在用它让 Claude 驱动的 Agent 统一多厂商的显微镜设备用于药物发现，以及自动化量子计算机中的激光稳定。

Arm 加入后承担的工作可以拆成两块。第一是网络能力，让 MHS 能编排大规模的设备群，比如在工厂里让 Agent 不论设备由谁制造，都能发现和管理机器人与摄像头;第二是向下延伸到低功耗嵌入式系统，例如直接跑在温度传感器内部的芯片上。文章还列出了生态里的其他参与者:Infineon Technologies 在让自家芯片兼容这个标准;NXP Semiconductors 在探索把 MHS 嵌入其汽车设备的 AI 管理软件;Amazon Web Services 已经在开源 Agent 开发工具包 Strands Agents 里加入了 MHS 支持;Oracle 在研究如何用 MHS 让云端 Agent 协调其数据中心里的机器人。MHS 目前仍处于研究预览阶段，Anthropic 希望在未来几个月把它作为开源标准正式发布。需要注意，这篇报道的信息主要来自 Anthropic 自己的博客，"46 倍"之类的热度数据属于公司口径。

个人看法：这件事和之前写过的 [AMD 收购机器人测试公司 Robotec.ai](2026-12-07-amd-buys-robot-testing-startup-robotec-ai-to-push-further-into-physical-ai.md)、[Huma 转型做物理 AI](2026-12-15-ai-health-unicorn-huma-pivots-to-physical-ai-with-robotics-startup-narvo.md) 可以放在一起看：大家都在往物理 AI 走，但切入的层不一样。目前来看进入物理 AI 大概有三种方式:1. 做机器人本体和基础模型(Figure、Tesla Optimus、NVIDIA GR00T 这一路);2. 做仿真和测试工具链(Isaac Sim、Robotec.ai);3. 做"Agent 和设备之间的协议层",也就是 MHS 这次在抢的位置。第三种的特点是不需要自己造硬件，只要标准被足够多的芯片和设备厂商采纳，就能把模型的影响力延伸到所有接入的设备上——这正是 MCP 当初让 Claude 在软件生态里占住入口的逻辑。Arm 的加入之所以重要，是因为绝大多数嵌入式设备和传感器本来就跑在 Arm 架构上，标准能否"下沉到芯片里"决定了它是实验室工具还是工业基础设施。

从投资角度，先找瓶颈：物理 AI 落地的瓶颈之一是集成成本——每台设备都要定制对接，Agent 再聪明也没法规模化。解决这个瓶颈的层次会是：第一层是嵌入式芯片和 IP 提供方，Arm 作为指令集授权方，Infineon、NXP 这样的 MCU 和汽车芯片厂，如果 MHS 成为标准，"原生支持 MHS"会变成芯片的一个卖点，这利好 edge AI 板块，因为它意味着 AI 控制逻辑会被推到传感器和端侧芯片上;第二层是工业设备和机器人厂商，接入成本下降后，多厂商设备的混合部署更容易，这利好机器人板块，不过受益的前提是厂商愿意开放接口，而大型工业自动化厂商(比如 Siemens、Rockwell、FANUC)历来倾向于封闭生态，这一层的阻力需要观察;第三层是模型和云平台,Anthropic 通过协议层把 Claude 带进物理设备，AWS 和 Oracle 则把它带进云端编排，这利好 AI 板块。另外文章提到的量子计算机激光稳定只是一个早期用例，对量子计算板块谈不上实质利好，这里不硬挂。现在 MHS 还在研究预览，离成为真正的工业标准还早，安全规则是否可靠、竞争对手(OpenAI、Google、NVIDIA)会不会推自己的协议都是变数。值得关注的是正式开源发布时签约的芯片和机器人厂商名单，尤其是有没有大型工业自动化厂商加入。
