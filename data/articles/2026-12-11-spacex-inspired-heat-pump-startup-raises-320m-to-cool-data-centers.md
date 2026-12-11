# SpaceX-inspired heat pump startup raises $320M to cool data centers
https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/

一家原本想用热泵替代工业天然气的初创公司,两年内转向数据中心冷却,估值做到 16 亿美元。这件事背后的命题是:当单个机架的功耗走向数百千瓦,数据中心的散热已经不再是暖通设备的小修小补,而是一个足以重新吸引热力学和涡轮机械技术进入的独立赛道。

文章指出,热泵初创公司 Karman Industries 完成 3.2 亿美元 B 轮融资,投后估值 16 亿美元,由 Interlagos 和 Riot Ventures 领投,Google、Microsoft、Jane Street 等参投。Karman 两年多前以 400 万美元 pre-seed 起步,最初目标是用基于涡轮机械(与火箭发动机所用的类似)的大功率热泵替代工业领域的天然气;随着数据中心热潮,今年它推出了名为 HPU(heat processing unit)的冷却系统。文章提到,据报道 Nvidia 的 Rubin Ultra 机架明年推出时将达到 600 千瓦功耗,热管理正成为运营商的重大挑战。Karman 宣称单台 HPU 能搬运 10MW 的热量,可以替代五台传统冷水机组,用电少 10%,占地少 80%。原理上,涡轮机械里的压缩机转速通常在每分钟数万转,高转速让它能在很小的体积里搬运大量热量。系统不用水,而是用二氧化碳作为工质;文章指出,CO2 的全球变暖潜能值很低,作为对比,常用制冷剂 R-134a 的升温效应是同等质量 CO2 的 1,430 倍,而且 CO2 不可燃、不含 PFAS。融资将用于在洛杉矶附近建设 Gigawerx-1 工厂,计划 2027 年夏天生产首批商用机组。Karman 称已有超过 3GW 的 HPU 客户需求,约合 3,000 台。

需要说明的是,替代五台冷水机组、省电 10%、占地少 80% 和 3GW 客户需求这些数字都是公司自己的说法,尚无独立验证,而且产品要到 2027 年夏天才量产。

数据中心的散热链条大致可以拆成三段:第一段是芯片级,冷板、浸没或两相液冷,把热量从 GPU 上取走;第二段是机房内的热量输送,CDU、二次侧水回路;第三段是热排放,也就是冷水机组、冷却塔、干冷器,把热量最终排到室外。Karman 做的是第三段,用一台高转速 CO2 热泵替代多台冷水机组。这和同一天 DCD 报道的 ZutaCore 形成了有意思的对照:ZutaCore 的 C 轮扩大到 1.25 亿美元,新增三菱化学(经 Diamond Edge Ventures)、Taikisha、NTT Finance、Banpu 等投资方,它推的 Z₂O 架构是从芯片冷板直接到屋顶散热,不要 CDU、不要设施水回路、不要冷却塔——等于想把第二段和第三段一起简化掉。两家路线不同,但共同点都是"无水"。

个人看法:这和 [三菱化学投资 ZutaCore](2026-12-03-mitsubishi-chemical-invests-in-data-center-cooling-firm-zutacore.md)、[Munters 收购冷水机组优化软件 Exergenics](2026-12-03-munters-acquires-chiller-optimization-software-provider-exergenics.md)、[ABB 收购风扇公司 Ziehl-Abegg](2026-11-24-abb-to-acquire-cooling-fan-company-ziehl-abegg-for-2-65bn.md)、[Phononic 融资做固态冷却](2026-11-19-phononic-raises-100m-debt-facility-to-fund-solid-state-cooling-system.md) 是一条线:散热瓶颈已经被普遍认可,资本从芯片级、介质、设备、软件各个方向往里挤。Karman 有两点特别:一是 Google 和 Microsoft 作为超大规模云厂商直接参投,说明需求方在主动培育供应链;二是它卡在冷水机组这个传统由 Trane、Carrier、Johnson Controls 主导的环节,是对既有巨头的正面挑战。目前来看数据中心无水散热有三种思路:1. 芯片级两相液冷 + 干式排热,如 ZutaCore;2. 高效热泵替代冷水机组,如 Karman;3. 余热回收,把"散热"变成"卖热"。这三种并不互斥,未来很可能是组合使用。

投资角度,先找瓶颈:当前瓶颈是机架功率密度上升带来的排热能力和用水限制,其次是冷却设备本身的产能。受益的层次会是:第一层是能把热量从芯片取走的液冷硬件,Vertiv 这类厂商仍是确定性受益方;第二层是排热设备,传统冷水机组厂商面临 Karman 这类新技术的竞争,但新技术要到 2027 年才量产,短期内存量市场仍属于老玩家;第三层是上游的高速电机、压缩机和功率电子,涡轮机械热泵对这些部件要求很高。冷却用电是数据中心仅次于计算设备的能耗,能效提升直接降低电网压力,所以这篇同时挂能源板块和 AI板块。但 3GW 需求能否转化为订单、工厂能否按期投产都还是未知数,值得跟踪的是 Gigawerx-1 的建设进度和首个公开的超大规模客户部署。
