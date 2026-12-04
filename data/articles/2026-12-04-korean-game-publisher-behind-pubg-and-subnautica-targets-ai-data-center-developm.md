# Korean game publisher behind PUBG and Subnautica targets AI data center development
https://www.datacenterdynamics.com/en/news/korean-game-publisher-behind-pubg-and-subnautica-targets-ai-data-center-development/

一家游戏公司成立数据中心子公司,本身不是什么大新闻,但它反映的是一个越来越普遍的判断:对于想把自有 AI 模型做成核心业务的中型公司来说,长期租用公有云 GPU 的成本和供给不确定性,已经大到值得自己去持有算力。如果这种"非科技巨头也自建算力"的趋势扩散开来,AI 基础设施的需求方就不再只是几家 hyperscaler 和 AI 实验室,而是会出现一长串中等规模的企业买家。

文章指出,韩国游戏公司 Krafton(PUBG 的开发商)本周宣布成立 AI 数据中心子公司 Krafton Grid,计划投入 2500 亿韩元(约 1.89 亿美元)用于中长期 AI 基础设施,另外投入 2770 亿韩元(约 2.1 亿美元)采购 GPU 集群,用于 AI 研发和服务,公司表示新购 GPU 将用于自研 AI 模型的开发和商业化。具体的数据中心项目和 GPU 型号没有公布,但在随后的交易所公告中,Krafton 提到正在与 NHN Cloud 和 Elice Group 合作采购 GPU 集群,预计 2027 年 7 月完成交易。文章还提到,Krafton 在 2025 年 10 月宣布转向"AI First",当时引入了一个价值约 1000 亿韩元(约 8800 万美元)的 Nvidia B300 集群,用于 AI 研发、游戏内 AI 服务和业务自动化;它此前也是 Microsoft Azure、AWS 和腾讯云的客户,并获得过腾讯和韩国国民年金的投资。CEO 金昌汉的说法是分两步走:短期通过采购 GPU 加速研发,中长期通过自建数据中心巩固 AI 竞争力的基础。

这里可以拆成两个不同性质的决定。第一是采购 GPU 集群,这一步是通过韩国本土云厂商 NHN Cloud 和 Elice Group 完成的,本质上还是借助第三方的机房和运维能力;第二是自建数据中心,这才是 Krafton Grid 真正要做的事,但目前没有任何选址、容量或时间表。也就是说,"进军数据中心开发"目前更多是一个方向性声明,真正落地的只有 GPU 采购。

和之前写过的 [Krafton 投资的 Ludo Robotics 发布机器人智能模型](2026-11-01-krafton-backed-ludo-robotics-releases-robot-intelligence-model-designed-around-h.md) 放在一起看,Krafton 的 AI 布局已经不限于游戏 NPC:一边投资具身智能公司,一边囤积自己的算力。

个人看法:这条新闻对应的瓶颈是"中型企业拿不到稳定、便宜的算力"。从投资角度看,目前来说受益的层次会是:第一层是 AI 板块里的 GPU 供应商,Krafton 已经明确在用 Nvidia B300,新一批采购大概率也在 Nvidia 体系内;第二层是像 NHN Cloud 这样的本土 GPU 云/托管服务商,它们在"企业想要专属算力但还没能力自建"的过渡期里吃到的是确定性订单;第三层才是自建数据中心带来的电力和机房需求,但目前规模只有约 1.9 亿美元,和动辄数十亿美元的 hyperscaler 项目不在一个量级,对能源板块几乎没有可见影响。所以我把它只挂在 AI 板块。需要保持克制的是,游戏公司做 AI 模型能否产生足够的商业回报还没有被验证,如果自研模型的商业化不及预期,这类企业买家的算力开支也会最先被削减。值得关注的是 2027 年 7 月 GPU 交易交割前后,Krafton Grid 是否公布具体的数据中心选址和容量。
