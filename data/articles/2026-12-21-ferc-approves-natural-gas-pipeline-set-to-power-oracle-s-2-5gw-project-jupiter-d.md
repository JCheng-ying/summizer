# FERC approves natural gas pipeline set to power Oracle's 2.5GW Project Jupiter data center in New Mexico
https://www.datacenterdynamics.com/en/news/ferc-approves-natural-gas-pipeline-set-to-power-oracles-25gw-project-jupiter-data-center-in-new-mexico/

这篇文章表面上是一条管道审批新闻,背后的命题是:当一个 2.5GW 级别的 AI 数据中心选择完全"表后自发电"(behind the meter)绕开电网时,它的瓶颈并没有消失,而是从"排队接入电网"转移成了"燃料管道 + 发电设备 + 空气许可"这一串新的审批链条。也就是说,脱网不是脱离监管,只是换了一套监管。

文章指出,美国联邦能源监管委员会(FERC)批准了一条长 17.8 英里、名为"Green Chile Project"的天然气支线管道,由中游天然气公司 Energy Transfer 建设,用来服务 Oracle 位于新墨西哥州 Doña Ana 县的 Project Jupiter 数据中心。FERC 同时驳回了新墨西哥州总检察长 Raúl Torrez 要求先做环境影响分析的请求。这条管道的下游是一座规划 2.45GW 的燃料电池电站,由 Bloom Energy 的固体氧化物燃料电池(SOFC)组成,发出的电在表后直接供给数据中心。数据中心本身规划四栋楼、最高 2.5GW,2025 年 10 月开工,到 2026 年 12 月已经有三栋封顶,Oracle 是在为 OpenAI 建这座设施。

但文章花了更多篇幅讲它的坎坷。第一,今年 7 月 Energy Transfer 新建管道的申请曾被州监管机构否决,理由是大规模用水、二氧化碳排放增加,以及州政府拿不到足够税收。第二,9 月有报道称 Oracle 向 Blue Owl Capital 发出了不可抗力(force majeure)通知,目的是如果设施无法按计划在 2028 年投运,可以推迟付款而不是丧失租赁权——这说明 Oracle 自己也在为延期做法律上的对冲。第三,即使拿到 FERC 批准,项目仍有两道关没过:燃料电池电站的空气质量许可,新墨西哥州环境部尚未签发,原定 12 月 7 日的听证会因电站设计修改被无限期推迟;另外一条把 Green Chile 支线连到园区的五英里管道,也不在这次 FERC 批准范围内,监管上仍不确定。

个人看法:这篇和之前几篇 Oracle 的文章可以连起来看。[Oracle secures funding needed for OpenAI buildout](2026-11-23-oracle-secures-funding-needed-for-openai-buildout.md) 和 [Oracle thumbs its nose at AI bears](2026-12-14-oracle-thumbs-its-nose-at-ai-bears-says-its-fully-funded-through-2030-for-its-ai.md) 讲的是钱的问题已经解决,而这一篇说明真正卡住交付节奏的不是资金,而是电——更准确地说是"燃料能不能合法地送到发电设备门口"。按"先找瓶颈,再找解决瓶颈的那一层"来拆,Project Jupiter 的瓶颈可以分成三层:第一层是燃料输送,也就是管道的路权与审批,这一层的受益者是 Energy Transfer 这类拥有现成管网和审批经验的中游公司,Williams、Kinder Morgan 也属于同一类;第二层是发电设备,这里选的是 Bloom Energy 的 SOFC,而不是燃气轮机,原因很可能是燃料电池模块化、交付周期比大型燃机短,这和之前 [NTT Data 与 Bloom 的 900MW 燃料电池协议](2026-11-08-ntt-data-signs-900mw-fuel-cell-supply-deal-with-bloom-energy.md)、[SpaceX 在 Starbase 部署 Bloom 燃料电池](2026-12-01-spacex-to-deploy-bloom-fuel-cells-at-starbase-data-center-in-texas-report.md) 是同一个趋势——Bloom 正在成为 AI 表后供电的默认选项之一;第三层是许可本身,空气许可和州级水资源审查才是现在真正的瓶颈,这一层没有一家上市公司能"解决",只能靠时间和政治博弈。

所以对能源板块来说,这篇是利好,但利好的是"能把燃料和设备按时送到"的那一层,而不是泛泛的电力股;对 AI 板块来说则是一个中性偏谨慎的信号,OpenAI 的算力扩张节奏实际上被一个州的空气许可听证会卡着,Oracle 发不可抗力通知本身就是在承认 2028 年这个时间点有风险。值得跟踪的具体信号是新墨西哥州环境部空气许可听证会什么时候重新排期,以及那条五英里连接管道的监管归属,这两件事比 FERC 批准本身更能决定 Jupiter 能不能按时上线。
