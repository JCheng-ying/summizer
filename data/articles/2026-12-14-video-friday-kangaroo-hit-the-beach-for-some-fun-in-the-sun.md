# Video Friday: Kangaroo Hit the Beach for Some Fun in the Sun
https://spectrum.ieee.org/video-friday-pal-robotics-kangaroo

这周的 Video Friday 依旧以演示视频为主，没有财务或合同数据。值得记下的几条，背后其实都指向同一个问题：机器人离开实验室平整地面之后，靠什么在非结构化环境里继续工作。

第一条是标题里的 PAL Robotics 人形机器人 Kangaroo。文章指出，团队把它带出实验室，在巴塞罗那的柏油路、草地、土路和沙滩上行走、往下跳和慢跑，没有铺垫子，也没有布置专门的场地。PAL 自己强调重点不在表演，而在平台本身：一是硬件足够耐用，能离开受控环境；二是开源的 pal_mjlab 训练管线，任何研究团队都可以用它为 Kangaroo 训练和测试自己的行为，从仿真走到真实应用。这是厂商自己的视频说明，耐用程度没有独立数据支撑。第二条是 Serve Robotics 发布的"共享空间基础模型"。文章转述 Serve 的说法：道路有驾照、车道、限速这些明确规则，而走廊和人行道主要靠社交默契来约束，Serve 把大型自动驾驶公司使用的端到端技术搬到了这类人群混杂的空间。这同样是公司宣传，没有给出任何性能指标。第三条是 Agility Robotics CTO Pras Velagapudi 讲操作（manipulation）的一期节目，核心观点有三点：操作本质上是对物体施加恰当力的物理问题；末端要有足够的模块化，能直接使用人类已经在用的工具；以及没有哪一种机械手适合所有工作。同一期里，TRI 的研究员 Lukas Kaul 也提出类似观点，对很多工业任务来说最有用的末端执行器不一定是五指手，反而更像章鱼的吸盘。

其余几条篇幅很短：Sunday Robotics 发布了家用机器人 Memo 走向 Beta 版的幕后故事，自称从数据、模型、评测、硬件到"角色"每一层都自己做；Disney Research 的 StyleWarp 让动画师设计的少量步态在不同形态的机器人上保持风格的同时实现精确的速度控制；TU Delft 与荷兰国家警察 AI 实验室（National Police Lab AI）四年合作开发能在未知环境中自主飞行的无人机，用于进入危险或难以到达的地方；Pollen 的四只 Microduck 通过蓝牙自动组网同步合唱，此前 [Video Friday: Meet Microduck](2026-09-01-video-friday-meet-microduck.md) 已介绍过这款小机器人。文章作者对 Figure 的新视频评价是"人形机器人又一次只当了橱窗摆设"。

个人看法：这一期里最有信息量的是 Agility 和 TRI 在末端执行器上的共识。和 [Video Friday: The Robot You’ll Want to Hug](2026-12-04-video-friday-the-robot-you-ll-want-to-hug.md) 里 MoiréSkin 讲的是同一个瓶颈：机器人能不能干活，卡在"施加恰当的力"这一层，而不是外形像不像人。如果连人形机器人公司的 CTO 都在说"一个机械手不可能适合所有工作"，那机器人板块里的价值分布可能是：第一层是能低成本更换的模块化末端执行器和工具接口，包括吸盘、夹爪这类工业上早已成熟的方案；第二层是力控与触觉传感，决定抓取成功率；第三层才是整机。Agility 已经通过 SPAC 在纳斯达克上市（见 [Humanoid robot maker Agility Robotics debuts on the Nasdaq after SPAC merger](2026-11-05-humanoid-robot-maker-agility-robotics-debuts-on-the-nasdaq-after-spac-merger.md)），它的公开表态在一定程度上也是在为"任务导向而非形态导向"的产品路线做铺垫，需要结合这一利益相关来看。PAL 的开源训练管线和 Serve 的人行道基础模型则说明，"仿真训练 + 基础模型 + 真实部署"的范式正在从工厂和公路延伸到沙地、人行道这种规则不清的环境，这对机器人板块是方向上的利好，但两者都还只是厂商视频，没有部署规模或成功率数据。现在还处在看演示的阶段，值得跟踪的是 Serve 的共享空间模型有没有带来配送车队规模或单车效率上的公开数字。
