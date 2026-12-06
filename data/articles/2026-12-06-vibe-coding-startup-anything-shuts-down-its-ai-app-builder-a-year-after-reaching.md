# Vibe-coding startup Anything shuts down its AI app builder a year after reaching $100M valuation
https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/

这篇文章是 vibe coding 赛道"出清"线索上的又一个点。一周之内,先是 [Rocket 关停](2026-11-29-rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down.md),接着是 [Replit、Emergent 转向广告找收入](2026-12-03-vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom.md),现在一家一年前估值 1 亿美元、号称两周做到 200 万美元收入 run rate 的公司也放弃了 AI 应用构建器这门生意。如果这个趋势成立,它说明的不是"大家不需要用自然语言做 app",而是这件事很难单独撑起一家独立公司的商业模式。

文章指出,总部在旧金山的 Anything 上周末通过邮件通知用户关停:12 月 11 日停用应用编辑器,2027 年 1 月 4 日停止托管服务,平台上运行的应用随之下线;用户在 3 月 4 日前可以导出或迁移项目,之后代码、数据库和其他资产会被永久删除。Anything 在网站上推荐用户迁移到竞争对手 Replit,也可以把代码、数据库、资产和密钥打包成一个 ZIP 导出,并把域名转到其他注册商。公司由 Dhruv Amin 和 Marcus Lowe 创立,去年以 1 亿美元估值融资 1100 万美元,投资方包括 Footwork、Uncork Capital、Bessemer Venture Partners 和 M13;去年 12 月还花了 200 万美元买下 Anything.com 域名。网站上宣称有 150 万"builder"社区。

文章还提到两段插曲。第一,今年 Apple 两次把 Anything 的应用从 App Store 下架,Anything 在 4 月公开批评 Apple,并开始尝试通过 iMessage 等替代路径让用户构建 iPhone 应用。第二,公司 8 月推出了让用户构建和部署 AI agent 的平台 Skydive,但上周 Skydive 也宣布"换方向",将在 1 月 4 日关停现有平台,退还未用完的预付额度。Anything 在给用户的邮件里说公司会"走向新方向,不再是 AI 应用构建器",但没有说新方向是什么,也没有披露财务状况是否是原因;联合创始人和 Footwork、Bessemer 都没有回应置评。

个人看法:把这件事和前几篇放在一起,vibe coding 应用层的瓶颈其实很清楚,我觉得可以拆成三个。第一是同质化,Anything、Lovable、Replit、Rocket 做的事情差不多,Anything 自己都把用户推荐给 Replit,说明迁移成本低到可以直接写在关停公告里。第二是分发,做出来的 app 要上 iPhone 就得过 App Store 这道关,Anything 和 Apple 的冲突说明,一个"帮别人生成 app 的 app"在平台方眼里是有政策风险的,分发入口不在自己手里。第三是单位经济,和 Rocket 那篇说的一样,每次生成都要付模型推理费,毛利被上游吃掉,早期的 run rate 数字(这里是"两周 200 万美元")本身也没法说明留存。而它往 agent 平台 Skydive 延伸也很快放弃,说明"换个更时髦的形态"并没有解决这三个问题。

从投资角度看,先找瓶颈再找解决瓶颈的那一层。对 AI板块来说,受益的层次会是:第一层仍然是模型和算力,不管用户最后留在 Replit 还是别处,推理调用照样流向模型厂商和 GPU 云,应用层公司的更替不改变这一层的需求;第二层是拥有分发入口或客户基础的平台,一方面是 Apple 这种掌握 App Store 的平台方,另一方面是赛道里活下来的头部玩家,Replit 直接接收 Anything 的迁移用户,属于出清中的被动受益者;第三层才是独立的 vibe coding 应用公司,这一层正在经历估值压缩。这和 [Cognition 30 亿美元融资](2026-12-03-cognition-raises-3b-in-funding-for-its-devin-vibe-coding-platform.md) 那篇说的分化是同一件事的两面:资金正在从面向个人和小团队的"一句话做 app"流向面向企业开发者、能控制推理成本的少数几家。因此这篇对 AI板块应用层是一个小的利空信号,对基础设施层基本中性。

Anything 没有说明关停原因,单凭这一家也不能说整个赛道有问题,毕竟 Replit、Lovable 还在。值得关注的是接下来几个月:Anything 的"新方向"是什么,以及 Replit 这类头部平台会不会借这一轮出清披露更可信的留存和经常性收入数据;如果头部公司也只给 run rate,应用层的估值重估可能还没走完。
