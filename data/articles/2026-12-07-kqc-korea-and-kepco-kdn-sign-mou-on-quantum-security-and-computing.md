# KQC Korea and KEPCO KDN Sign MoU on Quantum Security and Computing
https://thequantuminsider.com/2026/12/07/kqc-korea-kepco-kdn-quantum-security-computing-mou/

需要先说明:这篇是 KQC 方面发布的新闻稿(PRESS RELEASE),KQC 正在与 SPAC 公司 Charlton Aria Acquisition Corporation(Nasdaq: CHAR)推进合并上市,发布方有明显的利益相关;而且合作本身是一份不具约束力的谅解备忘录,文中提到的产品能力都属于未经独立验证的厂商表述。

这篇新闻背后真正值得关注的命题,不是又一份量子 MoU,而是后量子密码(PQC)迁移正在从"国家安全系统"扩散到"关键基础设施",而电网是其中最典型、也最难改造的一类。文章指出,韩国已经把关键基础设施完成 PQC 过渡的目标从 2035 年提前到 2031 年。这和最近几篇连续出现的信号是同一条线:美国 NSA 敦促国家安全系统加速 PQC 迁移([NSA 那篇](2026-12-02-nsa-urges-national-security-systems-to-accelerate-post-quantum-cryptography-migr.md))、多家科技公司支持加快迁移([科技公司联名那篇](2026-12-03-leading-tech-companies-back-faster-shift-to-post-quantum-cryptography.md))、阿布扎比启动政府 PQC 准备计划([阿布扎比那篇](2026-12-04-abu-dhabi-launches-government-post-quantum-security-readiness-programme.md))。各国几乎在同一个月里把时间表往前拉,说明监管层面的"截止日期"正在变成 PQC 市场最直接的需求来源。

文章提出,KQC Korea(KQC Quantum 的全资子公司)和 KEPCO KDN(韩国电力公社 KEPCO 旗下负责能源信息通信的子公司)的合作框架主要有四块:第一是后量子密码,在能源 ICT 系统上联合研究和做 PQC 与认证技术的概念验证;第二是量子计算应用,包括电网优化等能源场景的算法开发;第三是争取参与政府和公共部门的研发项目;第四是探索联合商业模式和成果商业化。KQC 方面希望评估自家 QuantumSpan、MAQOR Sign、MAQOR Approval 等量子安全产品在能源 ICT 系统里的适用性。

这里需要把两件事分开看。PQC 本质上是一套在经典计算机上运行、能抵抗未来量子计算机攻击的新密码算法,部署它不需要任何量子硬件,真正的难点在于工程迁移:电网里大量变电站控制器、智能电表、SCADA 系统的生命周期动辄十几二十年,固件和通信协议都要换,这是一个替换存量设备的问题。而"用量子计算做电网优化"则是另一回事,它依赖量子硬件本身的成熟度,目前大多还停留在算法探索阶段。新闻稿把这两件事放在同一个框架里,但商业上它们的成熟度差了好几年。

个人看法:如果用"先找瓶颈,再找解决瓶颈的那一层"来拆,PQC 迁移当下的瓶颈不是算法(NIST 标准已经定了),而是存量基础设施的改造能力和合规期限,所以真正受益的层次会是:第一层是能做大规模密码资产盘点、迁移咨询和集成的安全公司,比如 Palo Alto Networks、Thales 这类本来就在关键基础设施安全领域有存量客户的厂商;第二层是硬件安全模块(HSM)和安全芯片厂商,因为电网终端设备的密钥管理最终要落到硬件上,Infineon、NXP 这类公司会跟着换代;第三层才是 KQC 这类小型量子安全公司,它们能拿到 MoU 说明有入场机会,但能否转化成正式合同还需要观察。对量子计算板块来说,这类新闻的意义在于 PQC 是目前"量子"概念里唯一已经有确定性监管需求的那部分,但它利好的并不是量子硬件本身;对能源板块来说,电网数字化安全的投入会被合规期限推着走,是一笔确定但不性感的开支。

还需要提醒的是,KQC 正在走 SPAC 合并,这个时间点密集发布合作新闻是 SPAC 公司常见的做法,不具约束力的 MoU 不应被当成收入信号。值得跟踪的是 KEPCO KDN 后续是否签署正式协议,以及韩国 2031 年的期限是否会出台具体的采购或认证要求。
