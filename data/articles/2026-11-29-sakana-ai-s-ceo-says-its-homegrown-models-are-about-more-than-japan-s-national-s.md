# Sakana AI’s CEO says its homegrown models are about more than Japan’s national security
https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/

这篇采访背后的命题是"主权 AI"正在从口号变成具体的产品需求:可审计的训练数据、可定制的模型、可以本地部署的推理。如果这些需求在各国政府里普遍存在,基础模型市场就不会只被几家美国和中国实验室瓜分。文章指出,日本 AI 创业公司 Sakana AI 上个月宣布开发自有基础模型 Sawara,联合创始人兼 CEO David Ha 告诉 TechCrunch,这个模型服务于用 AI 增强日本工业和制造业的长期目标,同时短期内日本确实需要安全相关的能力,尤其是在对外国模型的访问可能受限的情况下。Sakana 本月开始训练 Sawara,计划 2027 年初发布一个小规模模型,之后再推出更大的版本。

文章梳理了 Sakana 现有的三层产品。第一是 Fugu,约五个月前推出的 AI 编排系统,可以调用包括美国实验室在内的其他大模型,按任务组装 agent;第二是 Namazu,基于 Meta 和 DeepSeek 的开源权重模型微调的日语模型,面向翻译、政治问题和 agent 任务;第三就是 Sawara,Ha 说"成为全栈公司唯一剩下的就是预训练"。Ha 的理由是,开源权重模型"通常偏向它们的创造者",可能拒绝回答关于日本或日本政治的问题。他也承认,国产基础模型并不能完全消除对外国 AI 技术的依赖,日本仍会使用美国系统,但国防领域会想要自己的系统;在网络安全上,日本要求定制模型本地部署,小模型尤其适合本地方案。

文章提到,Sakana 今年 7 月与日本防卫省签了研究合同,探索用 AI 分析和整合多来源信息,也与总务省合作过虚假信息检测系统。政府客户比商业客户要求更严格,包括审计训练数据、定制模型、本地部署,Ha 说这些经验塑造了 Sawara 的开发方式,他认为很多政府都有类似要求。关于 Nikkei 和 Bloomberg 报道的 IPO 传闻,Ha 说近期没有上市计划,估值和时间都是猜测,但预计最终会在日本上市。他把公司增长与日本制造商的全球化绑定:不是卖模型,而是帮本土企业用 AI 提升全球竞争力。

个人看法:这和 [Mitsubishi Heavy Industries and Sakura Internet sign MoU to establish sovereign AI infrastructure](2026-11-19-mitsubishi-heavy-industries-and-sakura-internet-sign-mou-to-establish-sovereign-.md)、[UAE telco du launches sovereign AI platform](2026-11-23-uae-telco-du-launches-sovereign-ai-platform.md) 是同一个趋势:主权 AI 的需求已经从数据中心层延伸到模型层。目前来看,主权 AI 有三种做法:1. 只做主权基础设施,在本国数据中心跑外国模型;2. 微调开源模型,像 Namazu 那样;3. 从头预训练,像 Sawara。越往后越昂贵,但可审计性越强。先找瓶颈,第三种的瓶颈是算力和高质量本地语料,Sakana 的规模不可能和前沿实验室比拼大模型,所以它强调"小模型、本地部署、工业场景"是理性的选择。受益的层次会是:第一层仍是算力,日本本土的 GPU 云(Sakura Internet、SoftBank、KDDI)会承接主权模型的训练需求,Nvidia 依旧在最底层;第二层是本地部署硬件,小模型本地部署意味着企业和政府机房需要推理服务器和端侧加速卡,这和 edge AI 是同一个方向;第三层是 Physical AI 与制造业,Ha 明确说长期愿景是 physical AI 和制造业,如果 Sawara 真用在工业场景,会和 Fanuc、Yaskawa 这类日本工业机器人企业产生交集。这利好 AI 板块(主权需求让基础模型市场多元化,拉动本土算力)和 edge AI 板块(本地部署小模型);机器人板块的联系目前只是愿景,还没有具体合作。值得关注的是 2027 年初的小模型实际表现,以及它是否进入防卫省或大型制造商的采购。
