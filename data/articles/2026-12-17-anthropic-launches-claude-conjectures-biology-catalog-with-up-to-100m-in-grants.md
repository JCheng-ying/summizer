# Anthropic launches Claude Conjectures biology catalog with up to $100M in grants
https://siliconangle.com/2026/12/17/anthropic-launches-claude-conjectures-biology-catalog-with-up-to-100m-in-grants/

这篇文章背后的命题是:AI for Science 的瓶颈正在从"生成假设"转移到"验证假设"。当几千个 agent 两个月就能在公开数据里翻出几万条候选发现时,稀缺的不再是想法,而是湿实验的产能、经费和愿意花时间去证伪的科学家。Anthropic 这次的做法,本质上是自己出钱去买验证这一环。

文章指出,Anthropic 发布了 Claude Conjectures,一个由 Claude agent 发现的潜在生物学发现的公开目录,并配套最高 1 亿美元的资助。这个目录来自 Anthropic 分子生物学团队两个月的工作:在公开的基因组和蛋白质结构数据上运行数千个 Claude agent,得到数万条候选发现,首发收录 270 条。Anthropic 把 conjecture 定义为"证据充分但尚未被实验证实"的论断,每条都附有证据、重要性说明和后续研究建议,但都没有经过同行评审。

文章举了几个例子:有迹象表明某些病毒的基因可能以八个碱基为一组来读取,挑战了"三联密码子"这一基本规则;还有一个此前被忽略的人脑活跃基因、一类新的鲨鱼嗅觉受体家族,以及专门一章关于天然存在的基因编辑器,Anthropic 认为其中一些可能被开发成医疗工具。方法之一叫 genome gazing:给 Claude 最多 64,000 个碱基的原始 DNA,不借助专业软件,让它直接找出值得注意的模式,再由其他 agent 对照已发表研究核查并尝试复现,最后由 Anthropic 的科学家决定哪些成为 conjecture。Anthropic 自己 9 月公布的生物实验室已经开始测试部分 conjecture,称对其中四条有初步支持证据,包括一类新的 RNA 引导、可切割 DNA 的酶家族,以及可能是首次在动物中描述的自剪接蛋白;同时它也承认有些 conjecture 会被证伪,有些可能早已为人所知。资助只面向学术和非营利机构,每个项目获得 12 万美元现金加 10 万美元 Claude 额度,每条 conjecture 只资助一个项目,实验室拥有结果,但需在六个月内公开,包括否定结果;申请者必须通过 Enterprise 或 Team 计划使用 Claude。文章还提到竞争对手 OpenAI 10 月收购了药物开发软件公司 Orchestra Bio,并入其 Rosalind 部门。

把这个流程拆开看,它其实是三层:第一层是大规模、低成本的假设生成,也就是 agent 在原始序列上"凝视"出模式;第二层是 agent 之间的交叉核查和复现,相当于自动化的初筛审稿;第三层才是湿实验验证,这一层无法用算力替代。前两层的成本随推理价格下降而下降,第三层的成本基本是刚性的——这也是为什么 Anthropic 要用"每条只资助一个项目、必须公开否定结果"这种设计,尽量让有限的实验预算覆盖更多假设。这和之前 [NVIDIA 在 SC26 上说"agent 是新的科学家,它们需要一个实验室"](2026-11-17-nvidia-at-sc26-agents-are-the-new-scientists-and-they-need-a-lab.md)、[AI 驱动化学发现指向"外星科学"](2026-11-30-new-ai-driven-chemistry-discovery-points-the-way-to-alien-science.md) 是同一条线索:AI 负责把搜索空间压缩,实验室负责最后一公里。

个人看法:这篇和我之前写"各个领域正在转向 AI for Science"时的判断一脉相承——就算企业端 AI 转型还没有证明大规模生产力提升,科研端对 AI 推理的需求已经是真实的,而且是"几千个 agent 跑两个月"这种量级。先找瓶颈:这里的瓶颈是湿实验验证的产能和经费,不是模型。所以受益层次是:第一层仍然是算力,数千 agent 长时间在基因组数据上推理,这是纯粹的推理负载,利好 GPU/TPU 和数据中心这一层,也就是 AI 板块的基础设施部分;第二层是能把验证做快做便宜的实验自动化和测序/合成工具,比如 Illumina 的测序、Twist Bioscience 的 DNA 合成、Thermo Fisher 这类试剂与仪器供应商,以及云实验室、自动化湿实验平台,每多一条值得验证的 conjecture 就多一份它们的订单;第三层是模型厂商自身——要求申请者必须用 Enterprise/Team 计划,本质上也是在把顶尖学术实验室变成付费企业客户,这对 Anthropic 和 OpenAI(Rosalind)之间的 AI for biology 竞争是一个获客动作。至于长寿生物医药板块,这批 conjecture 里的天然基因编辑器、新的 RNA 引导 DNA 切割酶如果被证实,长期可能成为基因治疗和细胞重编程的新工具,但目前它们离衰老干预还很远,文章本身也没有提到衰老,所以我不把它算作长寿板块的信号。现在还早,270 条里只有 4 条有初步证据、全都没有同行评审;值得关注的是明年 1 月开始评审后的第一批验证结果,尤其是否定结果的比例——这才是衡量 AI 生成假设到底有多少含金量的真实指标。
