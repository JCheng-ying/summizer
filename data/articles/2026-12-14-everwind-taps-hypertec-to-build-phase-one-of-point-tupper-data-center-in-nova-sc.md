# EverWind taps Hypertec to build phase one of Point Tupper data center in Nova Scotia
https://www.datacenterdynamics.com/en/news/everwind-taps-hypertec-to-build-phase-one-of-point-tupper-data-center-in-nova-scotia/

这条新闻篇幅不长，但它和同一天 Nscale Monarch 的消息放在一起看很有意思：同样是给 Anthropic 提供算力的数据中心，一个在西弗吉尼亚因为项目融资没落地而放慢施工，另一个在加拿大新斯科舍省正式选定承建商、准备开工。背后的命题是，AI 数据中心扩张进入"筛选期"之后，决定项目能不能动工的已经不是有没有客户，而是资金结构和电力来源是否扎实。

文章指出，EverWind 选定加拿大科技和 AI 基础设施公司 Hypertec 承建 Point Tupper 数据中心园区一期，工程预计很快开始。一期容量 95MW，对应约 15 亿加元（约 10.4 亿美元）私人投资，其中超过 10 亿加元用于建设；首个数据中心建在约 14 英亩土地上，Anthropic 目前是最终用户，采用闭环液冷。一期施工预计带来超过 100 万工时的电工、管道、焊接等工种就业，工人规模今冬增长，预计在 2027 年春季达到约 600 人峰值，场地平整、土方和物料供应已经由当地公司在做。资金方面，EverWind 由资管公司 Nuveen 旗下的能源基础设施信贷部门支持；按 EverWind 的说法，整个园区预计吸引 100 亿美元私人投资，其中 80 亿美元直接用于数据中心开发和运营，20 亿美元用于推进它在新斯科舍省的陆上风电组合。

文章还交代了两层背景。第一是场地本身：EverWind 2022 年从 NuStar Energy 手里买下 Point Tupper 燃料码头，这里曾是 1970 年代建成又关闭的炼油厂；附近有一座 1973 年投运的 150MW 燃煤电厂，Nova Scotia Power 计划从 2029 年起把它改为燃气发电。第二是承建方：Hypertec 1984 年起家于 IT 系统和硬件制造，现在既有数据中心建设业务（Hypertec Construction），也运营自己的数据中心和云业务 5C Group。这和之前那篇 [AMD 将租用 5C 在宾夕法尼亚的规划数据中心](2026-11-20-amd-set-to-lease-planned-5c-data-center-in-pennsylvania.md) 对上了——Hypertec 一边通过 5C 当运营商，一边给别人当总包，正在成为北美 AI 数据中心里一个横跨建设和运营的角色。

Point Tupper 本身在之前 [Anthropic 招聘数据中心社区参与经理那篇](2026-12-07-anthropic-is-recruiting-data-center-community-engagement-managers-across-austral.md) 里出现过：当时文章提到 Anthropic 10 月被披露为 EverWind 这个项目的最终用户，加拿大岗位多次提到与原住民社区建立关系。这次 Hypertec 高管在表态里反复强调"负责任地建设""让社区变得更好"，以及大量本地就业，也说明社会许可这一关在项目推进中被放到了很显眼的位置。

个人看法：把这篇和 [Nscale Monarch 停工那篇](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md) 放在一起，可以看出现在给模型公司供算力的项目大概分两类：1. 高杠杆、超大规模的 GW 级园区，靠单一开发商借钱买地、买 GPU、建电站，一旦信用增级方收缩就容易卡住；2. 中等规模、能源资产打底的项目，像 Point Tupper 一期只有 95MW，开发商本身是能源公司，背后有 Nuveen 这样的基础设施信贷，还把风电开发写进了总投资里。前者弹性大但脆弱，后者慢但更可能按时落地。

先找瓶颈：Anthropic 这样的模型公司当下最缺的是"能按期交付的 MW"，而不是意向书。这篇文章里解决这个瓶颈的层次是：第一层是能源和场地，旧炼油厂码头、附近电厂和规划中的风电，意味着电力接入有现成基础，这对能源板块是利好，机制是数据中心需求把老旧工业用地和本地风电开发重新变成可融资资产；第二层是工程总包和液冷，Hypertec 拿到的是一期建设合同，闭环液冷也意味着冷却设备（比如 Vertiv、Schneider Electric 这类供应商）会是建设阶段的直接受益方，但原文没有点名具体设备商；第三层是 AI 板块里的模型公司本身，Anthropic 正在用多元化的开发商和地区分散算力交付风险，单个园区延期对它的冲击会被摊薄。需要注意的是，原文没有说明一期的电力具体来自电网、燃气还是风电，也没有披露 Anthropic 的租约条款，这些都只能等后续披露。

现在项目还在开工前夜，只能观望。值得跟踪的是：施工能否如期在 2027 年春季达到用工峰值，EverWind 的风电组合何时拿到并网许可，以及 Anthropic 会不会在 Point Tupper 追加后续期的容量——这会直接说明"中等规模、能源打底"这条路线是否正在替代高杠杆的 GW 级园区。
