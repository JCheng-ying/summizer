# State of Florida contracts Lonestar for orbital data storage pilot
https://www.datacenterdynamics.com/en/news/florida-contracts-lonestar-for-taxpayer-funded-orbital-data-storage-pilot/

这篇新闻背后的命题,是"太空数据基础设施"最先找到的付费客户可能不是 AI 算力,而是政府的数据主权和灾备需求。过去几周围绕轨道数据中心的讨论大多集中在算力上,而这次佛罗里达州政府买单的,是一个更朴素的功能:把最关键的信息在地球之外再存一份。

文章指出,佛罗里达州政府下属的商业机构 Space Florida 选中 Lonestar Data Holdings 开展一次轨道数据存储试点,使用 Lonestar 的 StarVault 服务,合同金额未披露。试点要演示的是托管加密密钥的安全交付、存储和取回,并满足相关的数据主权与安全要求。参与方有三类:第一是 Lonestar 自己,在州内设施(包括杰克逊维尔的 Cecil Spaceport)运行演示;第二是 Sidus Space,StarVault 搭载在它的 LizzieSat 卫星上;第三是地面数据中心运营商 Flexential 和 EdgeConneX。Lonestar 的长期设想是一个美国的"Space Data Reserve",把政府关键信息与地面风险隔离。文章还提到,佛州此前已经在 2024 年 2 月和 Intuitive Machines 的 Odysseus 任务、2025 年的 Athena 航天器 Freedom 任务中,与 Lonestar 一起测试过月面数据中心技术。

需要注意两点。第一,这条消息主要来自 Lonestar 和 Space Florida 的联合声明,金额没披露,"保护数据免受地面环境威胁"的说法属于公司叙事,未经独立验证。第二,文章本身也给出了反面意见:网络安全评论者长期认为卫星恰恰有独特的脆弱性,一旦被攻破无法"拔掉电源",而且通信链路可能被侦听;如果公开宣布某颗卫星上存了敏感信息,反而等于给它贴了标签。这是一个不能忽略的结构性质疑。

个人看法:如果把太空数据基础设施的商业化路径拆开看,目前大概有三条:第一是在轨算力,也就是 [SpaceX 定制 Vera Rubin 机架](2026-11-12-spacex-developing-custom-nvidia-vera-rubin-rack-dubbed-kessel-for-its-orbital-da.md)、[Nvidia 与 SpaceX 的轨道计算平台](2026-12-01-nvidia-and-spacex-collaborate-on-orbital-data-center-compute-platform-dubbed-spa.md)那条线,瓶颈是散热、电力和维护;第二是在轨边缘处理,比如 [Sophia Space 在 Kepler 星座上部署轨道计算软件](2026-11-20-sophia-space-launches-orbital-computing-software-across-kepler-satellite-constel.md),瓶颈是卫星上的功耗和芯片;第三就是这篇的轨道存储/灾备,它对算力几乎没有要求,只存加密密钥这种体积极小但价值极高的数据,所以技术门槛最低,反而最可能先拿到政府订单。这和风格参考里第一篇 SpaceX 太空数据中心文章的判断一致——第一批客户是政府和国防,而不是普通互联网用户。

从"先找瓶颈"的角度,这类业务现在的瓶颈不是技术,而是信任和采购:政府愿不愿意为"多一份异地备份"付费,以及能否证明卫星存储比地面隔离存储更安全。受益的层次会是:第一层是卫星平台和托管载荷提供方,比如这次的 Sidus Space,还有 Intuitive Machines 这类承接州政府和 NASA 任务的公司;第二层是发射和地面站,数据要上下行,天线、地面站网络服务商(比如 AWS Ground Station、KSAT 这类)都会受益;第三层才是和地面数据中心的接口,也就是 Flexential、EdgeConneX 这种把轨道存储当作"附加保护层"卖给自己客户的运营商。这对太空经济板块是一个小的正面信号,因为它说明州政府开始用财政资金购买太空数据服务;对 AI 板块几乎没有直接影响。

不过金额没披露,只是试点,规模很可能非常小。值得跟踪的是试点结束后有没有转成正式采购,以及有没有其他州或联邦机构跟进——如果"每个州都需要一份太空数据储备"这个说法开始出现第二个、第三个付费客户,才说明这是一个市场而不是一次宣传。
