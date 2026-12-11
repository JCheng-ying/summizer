# SpaceX is building a 64-foot wall around its data center. Will it stop complaints?
https://techcrunch.com/2026/12/11/spacex-is-building-a-64-foot-wall-around-its-data-centers-will-it-stop-complaints/

这条新闻篇幅不长,但它把"表后自建发电"这条路线的隐性成本摆到了台面上:当一个 AI 园区选择用现场燃气轮机抢时间时,它省下的是排队并网的一两年,付出的却是一份长期、持续、而且很难用工程手段完全消除的社区成本。先说明一点,标题写的是"围着数据中心建墙",但正文说得很清楚,这堵墙围的是为 Colossus 数据中心供电的 Southaven 电厂,而不是数据中心本身——噪音源是发电设施,不是服务器。

文章指出,SpaceX 计划在密西西比州 Southaven 的电厂周围建一堵约 64 英尺(相当于六层楼)高的墙,据 Southaven 市长 Darren Musselwhite 的说法,预计 1 月底前投入使用,目的是降低噪音。场地边界上原本已经有一段较矮的墙,但看起来并不比燃气轮机的排气烟囱高。文章回顾了这件事的来龙去脉:早在 2025 年 11 月,市长还对当地媒体表示噪音"主要是临时施工噪音,几天内就会消失",并转述 xAI 的承诺会在几天内做出必要调整;但一年多过去,居民的投诉一直没有停,并且已经起诉公司,指控其让居民"承受几乎不间断的噪音"。

文章认为,公司的应对方式本身值得注意,可以拆成三个层面。第一是法律层面,SpaceX 的抗辩主要依赖市政噪音条例里的一条规定:居民不能自行执法("private enforcement"),只能由警察局长执行,这等于把问题从"噪音是否超标"转成"谁有资格追究"。第二是工程层面,也就是这堵 64 英尺的墙,它能削弱一部分噪音传播。第三是经济层面,有报道称公司在向周边居民提出收购房屋,但至少一位居民说报价只有房屋价值的一半。文章还引用了《英国医学杂志》的研究,额外 10 分贝的噪音就与睡眠障碍、抑郁、焦虑、中风以及更高的二型糖尿病风险相关。

更关键的是文章最后一段:墙也许能挡住一部分声音,但挡不住空气污染。文章引用 MIT 的一项近期研究,Colossus 2 数据中心周边的氮氧化物(一种会形成雾霾的污染物)排放平均为每小时 870 公斤,是配备标准排放控制的燃气轮机预期排放量的 19 倍。

个人看法:这件事要放在之前几篇一起看才有分量。[Tennessee Valley Authority connects SpaceXSI's 1.2GW Colossus 2 data center to its grid](2026-12-01-tennessee-valley-authority-connects-spacexsi-s-1-2gw-colossus-2-data-center-to-i.md) 里梳理过这个园区"先上车后补票"的三个阶段——未获许可的燃气轮机、补办空气许可、再过渡到永久电厂,当时我把 GW 级 AI 园区的供电方式分成纯电网、纯表后自建、混合三种,并说纯表后自建要承担许可、排放和诉讼的全部风险。这条新闻就是这个风险的具体样子:即便已经并网,现场燃气发电的噪音和排放并没有因此消失,公司只能在法律条款、物理隔离和买断住户这三条路上同时花钱。[MIT scientists reveal the hidden death toll of America's data centers](2026-12-06-mit-scientists-reveal-the-hidden-death-toll-of-america-s-data-centers.md) 讨论的是全国尺度上由电网边际机组带来的健康成本,而这里引用的是针对单个园区现场排放的测量,两者角度不同,但指向同一个结论:AI 算力的外部成本正在被越来越精确地量化,而一旦被量化,它就会进入监管和选址决策。再结合 [A taxonomy of American data center opposition](2026-11-01-a-taxonomy-of-american-data-center-opposition-politics-misinformation-and-conspi.md) 和 [Data Center Coalition adds community conditions for membership](2026-12-09-data-center-coalition-adds-community-conditions-for-membership.md),行业本身也开始意识到"社区许可"已经是一种和电力、土地并列的稀缺资源。

先找瓶颈:Southaven 这个案例里,瓶颈不是 GPU,也不是资金,而是"现场发电的社会许可"。电力可以靠燃气轮机快速补上,但每多一台低排放控制水平的燃气轮机,就多一份诉讼、监管和舆论风险,而这类风险最终会以延期、整改或限产的形式反映到算力的实际上线时间上。所以真正解决这个瓶颈的层次,我认为是:第一层是排放控制和监测,也就是燃气轮机的脱硝(SCR)装置、连续排放监测系统,这和 [Securing the turbine is only half the battle](2026-11-21-securing-the-turbine-is-only-half-the-battle-the-emissions-monitoring-path-to-da.md) 讲的合规路径是同一件事;第二层是更低排放的现场电源替代,比如燃料电池(SpaceX 自己在 Starbase 也在用 Bloom 的燃料电池)和大规模储能,Tesla Megapack 这类储能能减少燃气机组频繁启停和调峰运行;第三层是电网接入本身,TVA 这类公用事业和上游输变电设备商(GE Vernova、Siemens Energy、Hitachi Energy、Eaton 等),因为长期来看把负载更多地交给电网,是降低现场排放最直接的方法。这条新闻对能源板块是利好,机制是它进一步证明了"快速自建燃气发电"并不是免费的捷径,低排放电源、排放控制和电网扩容会被更早、更多地采购;对 AI 板块则是一个偏利空的信号,不是需求变弱,而是算力上线速度会越来越多地受到社区和环保约束,单个园区的扩张节奏可能比资本市场预期的更慢。

目前看,一堵墙并不能解决排放问题,诉讼也还没有结果,很难判断它会不会实质影响 Colossus 的扩建进度,只能观望。但值得关注的是两个后续信号:一是法院如何看待"居民不能自行执法"这条抗辩,如果被推翻,类似的噪音诉讼可能在其他园区复制;二是 Southaven 永久电厂最终采用什么样的排放控制配置,这会是判断表后燃气路线合规成本的一个直接样本。
