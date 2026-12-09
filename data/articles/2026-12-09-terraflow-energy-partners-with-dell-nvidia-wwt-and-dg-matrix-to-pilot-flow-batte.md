# TerraFlow Energy partners with Dell, Nvidia, WWT, and DG Matrix to pilot flow battery power and modular data center infrastructure for AI
https://www.datacenterdynamics.com/en/news/terraflow-energy-partners-with-dell-nvidia-wwt-and-dg-matrix-to-pilot-flow-battery-power-and-modular-data-center-infrastructure-for-ai/

(说明:内容基本来自 TerraFlow 及合作方的公告,LDUPS 的性能和"让数据中心反过来加强电网"等说法属于公司自述,未经独立验证。)

这篇文章背后的命题是:AI 数据中心的电源系统正在从"计算设施的附属品"变成和 GPU 一起设计的一层。过去数据中心的供电链是电网 → 变压器 → UPS(几分钟的电池或飞轮)→ 柴油备用发电机 → 机柜,UPS 的任务只是撑到柴油机启动;而 AI 训练负载功率大、波动剧烈,电网和社区越来越不愿意直接承受这种负载,于是"在电网和计算设施之间放一大块长时储能"开始变成一种架构选项。

文章指出,德州的全钒液流电池公司 TerraFlow Energy 宣布建设一个"AI 基础设施卓越中心",用来试点新的供电系统和模块化数据中心基础设施,合作方包括 Dell、Nvidia、World Wide Technology(WWT)和 DG Matrix。按 TerraFlow 的说法,这个项目会把第一是 Dell AI Factory 与 Nvidia 的计算堆栈,第二是一套 250MWh 的全钒液流电池系统,第三是智能电源管理,第四是模块化数据中心基础设施,整合成一个面向下一代 AI 工厂的统一架构。电池系统会集成 TerraFlow 自有的"长时 UPS"(LDUPS)技术,定位就是放在电网和计算设施之间、提供长时储能和电源管理。其余分工是:DG Matrix 提供 Interport Flex 固态变压器,Nvidia 提供加速计算和数字孪生能力,WWT 负责系统集成和运维。文章还提到,这个项目建立在 TerraFlow 电池已经与 Dell AI 基础设施和 Nvidia GPU 联合部署的基础上,但中心选址没有披露。

技术上值得解释一下为什么是液流电池。锂电池能量和功率绑定在同一个电芯里,做 4 小时以上的长时储能成本上升很快,而且热失控风险让数据中心在大规模部署时很谨慎;全钒液流电池把能量存在电解液罐里,功率由电堆决定,两者可以分开放大,循环寿命长、不易燃,代价是能量密度低、占地大、初始成本高。所以它适合"占地不太敏感、需要长时间稳定放电"的场景,这和传统 UPS 只撑几分钟是两回事。

个人看法:这篇和之前写的 [Tesla PowerCore 固态变压器](2026-11-19-tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers.md)、[Intersect 与 Heron Power 的变压器供应协议](2026-11-17-intersect-signs-1-5gw-transformer-supply-deal-with-heron-power.md) 是同一条线:AI 数据中心的电源链正在被重新设计,固态变压器替代传统变压器做更灵活的电压转换,长时储能替代"短时 UPS + 柴油机"的组合。按"先找瓶颈"的方法,当下的瓶颈不是 GPU,而是电网接入的速度和电网对波动负载的容忍度;谁能让一个 AI 园区"对电网更友好、更快拿到接入",谁就站在解决瓶颈的那一层。受益的层次会是:第一层是电力电子和配电,固态变压器(DG Matrix、Tesla 这类新进入者,以及 Eaton、Schneider、Vertiv 这些传统配电/UPS 厂商)正在被重新定价;第二层是长时储能,液流电池(TerraFlow,以及 Invinity、Sumitomo Electric 这些做全钒液流的公司)和钒原料供应商有机会进入数据中心这个新场景,而不只是电网侧储能;第三层仍然是算力本身,Dell 和 Nvidia 在这里是把"AI 工厂"往下延伸到供电,背景性利好 AI 板块的基础设施层。板块上主要利好能源板块,机制是 AI 负载把储能从"电网辅助服务"拉成"数据中心必选配置";对 AI 板块是间接利好,因为供电方案的成熟会加快数据中心落地。

但要克制地看:250MWh 是规划规模,中心选址都还没公开,Dell 和 Nvidia 在这类公告里通常是生态伙伴而不是买家,所以这更像一个技术验证平台,而不是订单。值得跟踪的信号是 TerraFlow 能否拿到真正的数据中心运营商或 hyperscaler 作为付费客户,以及 LDUPS 在实际 AI 训练负载下的效率和每千瓦时成本有没有公开数据。
