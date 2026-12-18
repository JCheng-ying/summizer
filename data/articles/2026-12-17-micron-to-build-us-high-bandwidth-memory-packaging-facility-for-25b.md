# Micron to build US high-bandwidth memory packaging facility for $25B
https://siliconangle.com/2026/12/17/micron-to-build-us-high-bandwidth-memory-packaging-facility-for-25b/

这篇新闻背后的命题是:AI 存储的瓶颈正在从"晶圆能不能造出来"往后移到"造出来的晶圆能不能堆叠、封装、接到 GPU 上"。HBM 不是一颗普通的内存芯片,而是一个三维封装出来的系统,封装能力本身就是产能。美光把 250 亿美元砸在一个纯封装工厂上,等于承认在 AI 时代,先进封装已经和前道晶圆厂一样,是需要国家级投资和长周期规划的战略环节。

文章指出,美光宣布将在纽约州 Marcy 建设一座存储封装工厂,预计投资 250 亿美元,这笔钱是在此前承诺的超过 2500 亿美元美国制造与研发投资之外新增的。工厂用于生产 HBM,也就是主要用在 GPU(例如 Nvidia 最新的 Rubin 加速器)上的高带宽内存。CEO Sanjay Mehrotra 称美光是唯一在美国制造先进存储的公司,Marcy 将是它在美国的第一个先进封装基地。正式投产时间是 2031 年。文章同时解释了 HBM 的结构:第一,多个承载存储电路的硅 die 以三维方式垂直堆叠;第二,整个堆叠坐在一块 base die 上,它既是 HBM 模块的地基,也是 HBM 与 GPU 之间数据进出的接口;第三,"封装"既指把 HBM 模块连接到 GPU 逻辑电路的技术,有时也包括把 HBM 内部各层连接起来的硬件。

文章还提到两条正在演进的封装路线。一是 Nvidia 8 月发布的定制 HBM base die 设计 NVHBM,通过缩小 base die 与 GPU 之间的连线,为芯片腾出更多空间放逻辑电路;二是 Samsung 同期推出的 zHBM,把 HBM 模块放在 GPU 逻辑电路上方,而不是像现在这样放在旁边,文章认为如果 Samsung 的方案获得市场认可,其他存储厂可能跟进。因为 Marcy 要到 2031 年才投产,它未来用的可能既有今天的封装方案,也有这些还在开发中的新技术。

另一个值得注意的细节是美光和 Wolfspeed 的合作。文章指出,两家将共同研究把新的"材料和封装创新"引入美光未来的 HBM 产品,重点是碳化硅和氮化镓——这两种材料目前主要用于功率管理芯片。合作也延伸到制造:美光将租用 Wolfspeed 在 Marcy 运营的功率芯片工厂的一部分,建一条小批量的 HBM 封装试点线,计划 2028 年开始生产。整个合作价值约 6 亿美元,其中包括美光对 Wolfspeed 的 2 亿美元投资。此外,美光与纽约州将设立 1.5 亿美元的社区基金,用于劳动力培训、教育、托育和住房等,并开设封装技术员培训设施;美光预计项目带来 3000 个直接岗位和 18000 个间接岗位。

这里有一个很直接的对照:就在十天前,[Solidigm 取消了在同一个 Marcy 的 450 亿美元 NAND 工厂](2026-12-07-solidigm-cancels-planned-45bn-memory-chip-fab-in-marcy-new-york.md),原因是出口许可卡住了 SK Hynix 大连工厂的扩产,进而卡住了美国项目的资金来源。同一块地方,一家走了、一家来了,区别在于美光不需要用中国工厂的现金流来养美国项目。再往前看,[Apple 与美光签下 85 亿美元美国产内存长约](2026-12-16-apple-inks-8-5b-deal-with-micron-to-buy-its-american-made-memory-chips.md) 是终端客户用长约锁定产能,而这一篇则是美光把 AI 侧最赚钱的 HBM 的后段工序也放到美国,两篇合起来就是美光在"美国唯一先进存储厂"这个政策定位上的连续加码。同一天 [Samsung 把德州投资提高到 1330 亿美元、在 Taylor 再加三座晶圆厂](2026-12-17-samsung-to-increase-texas-investment-to-133bn-add-three-more-chip-fabs-to-taylor.md),说明存储和晶圆巨头在美国的资本开支竞赛还在加速。

个人看法:先找瓶颈。[The AI memory shortage is also an architecture problem](2026-12-14-the-ai-memory-shortage-is-also-an-architecture-problem.md) 和 [AI 服务器 OEM 因存储短缺涨价 45%](2026-11-23-ai-server-oems-hiking-prices-by-45-as-memory-shortage-bites-report.md) 讲的是 AI 存储短缺的需求端,而这篇揭示的是供给端一个经常被忽视的环节——HBM 的良率和产能很大程度上取决于堆叠和封装,不只是 DRAM 晶圆数量。而且这个瓶颈不会很快解决:试点线 2028 年,正式量产 2031 年,中间还有 [美光此前因劳资纠纷暂停 45 亿美元存储厂建设](2026-11-08-ongoing-labor-dispute-sees-micron-pause-construction-at-its-4-5bn-memory-fab-in-.md) 这样的执行风险。所以按"谁在解决这个具体瓶颈"来分层,受益的层次会是:第一层是 HBM 原厂本身,美光、SK Hynix、Samsung,封装能力越稀缺,已经有量产封装线的厂商定价权越强,这对 AI 板块里的存储层是中长期利好;第二层是先进封装设备和材料,包括 TSV、混合键合、热压键合相关的设备商(比如 BE Semiconductor、Applied Materials、Hanmi Semiconductor 这类),以及测试设备商(Advantest、Teradyne),美光 2028 年试点线和 2031 年量产线都会转化为它们的订单;第三层是 GPU 厂商,Nvidia 已经通过 NVHBM 把手伸进 base die 设计,说明 GPU 厂商也在试图掌控存储接口这一层,未来 HBM 的定制化程度越高,GPU 厂商和存储厂的绑定就越深。

能源板块的挂钩来自 Wolfspeed 这条线。碳化硅和氮化镓本来是功率半导体材料,用在电动车、光伏逆变器和数据中心电源里;美光愿意为把它们引入 HBM 封装投 6 亿美元,说明 HBM 堆叠越来越高之后,供电和散热已经成为封装层面的工程问题。对 Wolfspeed 来说,2 亿美元投资和厂房租赁收入是在它的功率芯片主业之外找到了一个 AI 侧的新客户,这对能源板块里的功率半导体材料层是一个边际利好——但目前只是联合研究和小批量试点,技术能否真正进入 HBM 量产还完全不确定,不能高估。

需要说明的是,这篇主要基于美光自己的公告,3000 个直接岗位、18000 个间接岗位这些数字是公司预期,250 亿美元会在多少年内投完文章也没有披露。2031 年才投产,中间存储周期可能已经经历一轮起落。值得关注的是 2028 年 Wolfspeed 厂内的试点线能否按时出货,以及美光最终在 Marcy 采用的是传统并排封装,还是跟进 Samsung zHBM 那种堆在逻辑芯片上方的方案——这会决定美国本土的 HBM 封装到底是在追赶今天的技术,还是在押注下一代。
