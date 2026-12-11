# IonQ and Honeywell Aerospace Expand Quantum Navigation Collaboration
https://thequantuminsider.com/2026/12/11/ionq-honeywell-aerospace-quantum-navigation-collaboration/

需要先说明,这是一篇双方联合发布的新闻稿,IonQ 和 Honeywell Aerospace 都是利益相关方,文中关于技术进展的描述都没有给出可以独立验证的性能指标。但它背后的命题值得认真看:量子技术里最先走出实验室、接近商业化的,很可能不是量子计算机本身,而是量子传感——尤其是在 GPS 被干扰或欺骗的环境下仍然能工作的量子惯性导航。

文章指出,两家公司签署了一份新的谅解备忘录(MoU),继续推进面向"GPS 拒止环境"的飞机量子导航技术。这段合作有一条相当清楚的时间线:第一,2020 年 Vector Atomic(IonQ 于 2025 年 10 月收购)和 Honeywell Aerospace 一起参加了国防创新单元(DIU)的 QuIX 项目,目标是把一个单轴量子陀螺仪送上 Boeing X-37B 的 OTV-8 任务,文章称这项工作在 30 个月的加速周期内完成;第二,这项技术随后在 Honeywell 的 Embraer 170 测试机上完成了飞行测试;第三,双方开发了新的硬件单元 CRUISE(Compact Rubidium Unit for Inertial Sensing and Estimation,紧凑型铷原子惯性传感与估计单元),专门针对尺寸、重量和功耗(SWaP)做优化。新的 MoU 下,双方在探讨来年在 E170 上做第二次飞行测试,以及在军用飞机上做一次测试。

技术上需要讲清楚这件事在解决什么问题。传统惯性导航(IMU)依靠加速度计和陀螺仪,不依赖外部信号,但误差会随时间累积漂移,所以今天的飞机基本靠 GPS 不断校正。一旦 GPS 被干扰(jamming)或欺骗(spoofing),惯性导航的漂移就暴露出来。量子惯性传感用冷原子(这里是铷原子)的物质波干涉来测量加速度和转动,原理上可以把漂移压得低得多,让飞机在没有 GPS 的情况下维持更长时间的精确定位。文章里 Honeywell 的高管也明确把动机归结为飞行员面临的干扰和欺骗威胁。真正卡住这类设备的从来不是原理,而是把一套原本放满光学平台的冷原子系统做到能装进飞机、耐得住振动和温度变化,这就是为什么 SWaP 和 CRUISE 是这篇新闻里最关键的词。

文章还提到了分工:Honeywell Aerospace 提供制造和集成光子学能力,IonQ 则拥有时间与频率技术(比如双光梳光谱、光子集成电路),可以集成进 Honeywell 的光学产品线。换句话说,IonQ 出量子传感核心,Honeywell 出航空级工程化和量产能力。

个人看法:这篇和之前几篇 IonQ 的文章放在一起看,能看出 IonQ 越来越不是一家"纯量子计算公司"。从 [Q3 营收上调](2026-11-05-ionq-raises-revenue-forecast-as-quarterly-sales-climb-to-173-8-million.md) 到 [与 IDEMIA 验证 QKD 互操作](2026-11-17-idemia-and-ionq-validate-qkd-interoperability-for-enterprise-security.md)、[入选英国 ProQure 项目](2026-12-05-ionq-selected-for-uk-s-proqure-national-quantum-computing-program.md)、[与 Notch Compute 在犹他州建量子基础设施](2026-12-08-ionq-and-notch-compute-partner-to-build-quantum-infrastructure-in-utah.md),它通过收购把计算、网络、传感拼成了一个平台。目前来看量子板块的商业化路径大概有三种:1.量子计算,长期空间最大,但容错门槛最高;2.量子网络/QKD,受政策和安全需求驱动;3.量子传感,技术成熟度最高、客户(国防、航空)付费意愿最明确。这篇属于第三种。

按"先找瓶颈再找解决瓶颈的那一层"来拆,这个市场当下的瓶颈不是物理原理,而是工程化:小型化、抗振动、能否通过航空和军方认证,以及量产成本。所以受益的层次会是:第一层是能把量子传感核心做出来的公司,IonQ(Vector Atomic)、以及其他做冷原子传感的厂商;第二层是能把它变成航电产品并卖进飞机的一级航电供应商,Honeywell Aerospace 本身就在这一层,同类还有 Collins Aerospace(RTX)、Northrop Grumman 这类惯性导航老牌供应商,它们是这项技术真正落地的渠道;第三层是上游的光子器件和激光器,窄线宽激光器、光子集成电路、真空和原子源,这一层是所有冷原子设备的共同瓶颈。这利好量子计算板块,因为它给量子公司提供了一条不依赖容错量子计算机的近期收入来源;同时也和太空经济板块有关联,QuIX 本身就是把量子陀螺仪送上 X-37B,卫星和深空任务同样需要不依赖 GNSS 的高精度惯性导航。

不过要克制:MoU 不是订单,"探讨"第二次飞行测试也还不是采购合同。值得关注的信号是来年那次军用飞机测试有没有真正落地,以及之后是否出现国防部门的正式采购或项目资金——那才是量子传感从演示走向收入的分水岭。
