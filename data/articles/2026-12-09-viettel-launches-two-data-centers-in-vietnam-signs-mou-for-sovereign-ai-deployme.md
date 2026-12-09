# Viettel launches two data centers in Vietnam, signs MoU for sovereign AI deployment
https://www.datacenterdynamics.com/en/news/viettel-launches-two-data-centers-in-vietnam-signs-mou-for-sovereign-ai-deployment/

这篇文章是"主权 AI"叙事在东南亚的又一个落地样本。它背后的命题是:当一个国家把 AI 算力定义为国家安全基础设施,数据中心的建设主体就不再只是商业云厂商,而是军队、国企和国家电信运营商,这会让 GPU 的需求方从少数几家美国 hyperscaler 扩散到几十个国家级买家。

文章指出,越南军队电信集团 Viettel 在河内和胡志明市同时启用了两座面向 AI 负载的数据中心,合计 60MW,单机柜功率密度最高 60kW,2025 年 8 月动工。启用后 Viettel 在越南共有 17 座数据中心,总容量 141.5MW,公司自称约占越南全国数据中心容量的 40%,目标是到 2030 年达到 20 座、350MW。新数据中心会以云服务的形式向越南企业提供 Nvidia H200、B200 和 B300 GPU。同时,Viettel 和 GreenNode 签了协议,GreenNode 将在河内的 An Khanh 数据中心租用 2MW 容量,部署包括 Nvidia Blackwell B300 在内的 GPU 集群,2027 年投入运营,对越南国内客户提供主权 AI 基础设施。文章还提到,越南国防部副部长在启用仪式上把这件事定义为国家数字基础设施和军队技术基础设施的战略一步。

几个数字放在一起看会更清楚:第一,60kW 的机柜密度在今天的 Blackwell 时代其实只是中等水平,一个满配 GB200 NVL72 机柜在 120kW 以上,所以这批设施更适合 H200、B200 这类风冷或混合散热的配置,而不是最顶级的整柜液冷方案;第二,GreenNode 只租 2MW,说明越南本土的 AI 云需求规模还很小,更多是"先有"的意义;第三,一家军队背景企业占了全国约四成的数据中心容量,这本身就说明越南的 AI 基础设施是国家主导的。

个人看法:主权 AI 的建设主体目前大致有三种:1. 国家电信运营商牵头,比如这次的 Viettel,以及之前写过的 [阿联酋电信 du 推出主权 AI 平台](2026-11-23-uae-telco-du-launches-sovereign-ai-platform.md);2. 工业集团和本国云厂商合作,比如 [三菱重工和 Sakura Internet 的主权数据中心 MoU](2026-11-19-mitsubishi-heavy-industries-and-sakura-internet-sign-mou-to-establish-sovereign-.md);3. 国家基金直接投资,比如英国的主权 AI 基金。不管哪种,共同点是买的 GPU 都还是 Nvidia。

先找瓶颈:越南这类市场卡住的不是电,而是有能力运营 GPU 云的本土团队和足够的本土需求。所以受益层次是:第一层仍然是 Nvidia,主权 AI 等于给它增加了一批不依赖美国 hyperscaler 资本开支周期的买家,对 AI 板块是需求分散化的利好;第二层是服务器整机和数据中心设备厂商,比如 Supermicro、Dell、HPE 这些能交付整机柜的 OEM,以及配电和散热厂商;第三层是 GreenNode 这类本土 GPU 云,它们是把算力变成服务的那一层,但目前体量太小、也不是公开市场标的。需要提醒的是,结合之前写过的 [美国起诉三人向 Megaspeed 转运 Nvidia GPU](2026-12-08-us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed.md) 那篇,高端 GPU 流向新兴市场的出口合规审查正在收紧,这对这类主权 AI 项目的供货节奏是一个潜在变量。

现在这个项目对整个 AI 板块的边际影响很小,更多是趋势的验证。值得关注的是 Viettel 2030 年 350MW 的目标能否按期推进,以及后续是否有更大规模的 GPU 采购订单公布。
