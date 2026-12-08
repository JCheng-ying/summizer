# Qualla Labs Selected for NSF Programme to Advance Quantum Biosensing
https://thequantuminsider.com/2026/12/08/qualla-labs-nsf-quantum-biosensing-programme/

这是一份新闻稿(NSF、芝加哥大学和伊利诺伊州多方联合口径),平台能力和应用前景都属于项目方自述,未经独立验证。它背后的命题是:量子技术最早真正落地的,可能不是量子计算,而是量子传感;而在量子传感里,一个反直觉的方向是让细胞自己长出传感器。量子比特对环境极度敏感,这对造量子计算机是缺陷,但对测量来说恰恰是优点——文章原话的意思是,在量子生物传感里,这个 bug 变成了 feature。

文章指出,芝加哥大学衍生公司 Qualla Labs 牵头的 Q-BIOM(Quantum Bio-Imaging, Optimization, and Measurement)项目,和芝加哥大学合作、由芝加哥量子交易所(Chicago Quantum Exchange)托管,入选了 NSF X-Labs 计划"传感与成像科学仪器"方向的 Phase 0 谈判,NSF 拟投入最高 150 万美元,伊利诺伊州方面另有配套支持;如果后续推进到 Phase 1,资金规模可能达到每年最高 5000 万美元。同一天 NSF 也公布了这个方向的全部七个团队:除了 Q-BIOM,还有做组织内单分子蛋白质组成像的 Theia Labs、MIT 的 Living Intelligence Observatory、做磁控单蛋白"晶体管"的 Nonfiction Laboratories、用金刚石 NV 色心做可穿戴脑磁传感的 Lucid Matter、科罗拉多大学的相干软 X 射线/电子显微、以及耶鲁的超导单光子成像;Phase 0 总投入最多 1000 万美元,为期九个月,申请超过 300 份。

技术上,Q-BIOM 的核心思路是把荧光蛋白和染料这些生物学里已经天天在用的标记物,变成主动的量子传感器。传统的固态量子传感器(比如金刚石里的 NV 色心)需要被精确放进生物体内,这本身就是一个工程难题;而文章引用 Awschalom 的说法,生物量子比特是由细胞自己合成的,这样就绕开了"把传感器放进身体"这个瓶颈。这和我们熟悉的 GFP 荧光蛋白标记类似:生物学家早就能让细胞自己表达荧光蛋白来"点亮"某个分子,Q-BIOM 想做的是让这些荧光标记不只是被动发光,而是对磁场、自由基或分子状态等变化做出可读出的量子响应。文章列出的潜在应用包括:第一是术中癌症切缘检测,判断肿瘤是否切干净;第二是心梗后心肌组织再生研究;第三是优化生物制造;第四是更早发现阿尔茨海默症等疾病。Peter Maurer 的判断是,今天的量子传感大概相当于 30 年前的单分子生物学。

文章还提到一组地方配套:伊利诺伊州设立了 300 万美元的 X-Labs Fast Fund,专门补贴拿到 Phase 0 的量子团队;由 P33 协调、包括 Illinois Quantum & Microelectronics Park、mHUB、SkyWater Technology 等在内的组织另外提供 25 万美元灵活资金,以及实验室空间和低温、测试测量设备。

个人看法:这篇和最近几篇量子传感相关的文章可以串起来看,比如 [电子如何找到金刚石量子缺陷](2026-11-18-how-electrons-find-their-way-to-diamond-s-quantum-defects.md) 和 [室温"幽灵作用"或带来更高效的量子传感器](2026-12-04-room-temperature-spooky-action-may-lead-to-more-efficient-quantum-sensors.md),以及今天同样出现的 [DeepCyte 和 QT Sense 用荧光纳米金刚石测细胞毒性](2026-12-08-deepcyte-and-qt-sense-partner-to-detect-drug-toxicity-earlier.md)。目前来看,量子生物传感有三种技术路线:1. 固态缺陷传感器(金刚石 NV 色心),在体外或体表测量,Lucid Matter 的可穿戴脑磁、QT Sense 的纳米金刚石都在这一类,优点是物理上成熟,缺点是要把传感器送到正确的位置;2. 生物编码的量子比特(Q-BIOM 的方向),让细胞自己表达传感器,优点是天然在正确位置,缺点是信号弱、读出难,离产品最远;3. 不追求进入生物体,而是用超导单光子相机、相干成像这类量子增强的读出设备提升传统显微镜的极限。另外,伊利诺伊州这一套"联邦拨款 + 州配套 + 园区设施"的打法,和之前 [IBM 在芝加哥部署 Quantum System Two](2026-11-09-ibm-deploys-quantum-system-two-in-chicago-illinois.md) 是同一个逻辑——用基础设施把量子团队吸到本地。

投资角度,先找瓶颈:量子生物传感当下最卡的不是算力,也不是比特数量,而是"从实验室原理验证到可被普通实验室复用的仪器"这一步——缺资金、缺工程化团队、缺可靠的读出硬件。X-Labs 解决的是第一点(而且是里程碑式的分期拨款,Phase 0 金额不大,后续还要看国会拨款)。真正受益的层次会是:第一层是光学与检测硬件,包括单光子探测器、高灵敏相机、激光和微波控制,传统科学仪器公司(Thermo Fisher、Bruker、Zeiss、Hamamatsu 这类)更可能是最终的商业化渠道;第二层是材料和量子传感器件供应,比如合成金刚石材料厂商;第三层是 AI 图像重建和数据分析,七个团队里 MIT 和科罗拉多大学两个团队都明确用"超级智能原生"的计算成像来做重建,这对 AI 板块是一个很小但真实的需求来源。所以这条新闻利好量子计算板块中偏量子传感的一支,机制是联邦和地方资金开始专门为量子传感走出实验室付费;对 AI 板块只是边际利好,不足以单独构成投资逻辑。

现在只是 Phase 0 的谈判阶段,金额以百万美元计,离产品还很远。值得关注的是九个月后哪些团队能进入 Phase 1、能否拿到每年最高 5000 万美元的规模——那时才能判断量子生物传感是否从学术方向变成了一个有资金持续投入的产业方向。
