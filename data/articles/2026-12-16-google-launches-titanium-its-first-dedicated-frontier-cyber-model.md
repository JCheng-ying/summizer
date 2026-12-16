# Google launches Titanium, its first dedicated frontier cyber model
https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/

这篇文章背后的命题是:网络安全正在成为前沿模型第一个被单独切出来、做成"专用前沿模型"的垂直领域。过去几家头部实验室的做法是在通用旗舰模型里加强网络安全能力,再挑一小批合作方先用;现在 Google 把它拆成一个独立产品线,配一套独立的准入分层。如果这条路被验证,前沿模型的商业化就不只是"一个通用模型卖给所有人",而是在高风险、高付费意愿的领域做分级授权的专用模型——而网络安全恰好是攻防两边都在被 AI 加速的那个领域。

文章指出,Google 周三把 Titanium 开放给一小批合作机构,称其为"state-of-the-art"的网络安全专用前沿模型。它针对七类具体工作设计:第一是漏洞发现,第二是漏洞利用,第三是渗透测试,第四是漏洞修补,第五是恶意软件逆向工程,第六是安全运营辅助,第七是 AI 红队测试。Google 称,把模型交给五个网络安全研究者和研究团队后,他们在 48 小时内在"互联网上的关键系统"中发现了 100 多个零日漏洞;同时声称 Titanium 在 WebExploitBench、SRE Bench 和 SEC-bench Pro 等几个基准上超过了 OpenAI 的 GPT Astra 和 Anthropic 的 Claude Fable。需要说明的是,这些零日数量和基准成绩都是 Google 自己公布的,文章没有给出独立验证,只能当作厂商口径来看。

文章还交代了 Titanium 的位置:它接在 10 月底发布的 Gemini 4 Carbon 之后。Carbon 不是专用网络安全模型,但已经在找漏洞、修漏洞上表现出很强的能力——这和之前 [Gemini 4 Carbon 登顶智能指数和网络安全基准](2026-11-08-google-gemini-4-carbon-tops-intelligence-index-cybersecurity-benchmarks.md) 那篇说的是同一条线,当时 Carbon 也是先只给 Google 挑选的网络安全公司用,三个安全基准同样是自报分数。这次的变化在于分发方式:Google 扩大了它的 Fairwind 项目(允许使用其 AI 安全软件的受信任合作方群体),新增了一个叫 Fairwind Beacon 的层级,专门面向关键基础设施防御和专业安全测试,参与者只限于部分政府机构、红队以及基础设施运营方。Google 在博客里的说法是,攻击者已经开始用 agent 自动化网络攻击,标准防御不够了,Titanium 要做的是通用模型"无法安全提供"的端到端能力。

文章最后把它放进一个更大的市场里:过去一年已经出现了一批专用网络安全模型,包括 OpenAI 的 GPT Astra 和 Anthropic 的 Claude Fable;网络安全也是生成式 AI 商业化最成功的行业之一,部分原因恰恰是 AI 同时在放大威胁本身。最近几个月已经出现多起 AI 辅助黑客工具被实际使用的事件,监管方担心新一波自动化攻击即将到来。

个人看法:我觉得这件事要拆成三个层次看。第一,模型能力层面,网络安全是少数"能力即风险"的领域——同一个会找零日的模型,换个人用就是攻击工具,所以这里真正的瓶颈不是模型能不能找到漏洞(从 [GPT-6 Astra 安全版按每个约 1,280 美元批量利用 Linux 内核漏洞](2026-11-13-openai-s-security-tuned-version-of-gpt-6-astra-closed-root-level-linux-holes-for.md) 那篇就能看出,这一点已经被证明了),而是谁有资格用、怎么控制扩散。Fairwind Beacon 这种按政府、红队、基础设施运营方分层授权的方式,本质上是把"准入"本身做成了产品,这和 OpenAI 的 Daybreak Red 要求客户满足多因素认证、受管设备等条件是同一个思路。第二,需求层面,[Allstate 承认大规模停机由 AI 驱动的网络攻击造成](2026-12-15-allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks.md) 说明 AI 攻击已经进了上市公司的 SEC 文件,防御方的付费意愿是真实的,而且是被攻击方逼出来的刚需,不是企业 AI 转型那种还在找 ROI 的需求。第三,监管层面,同一天 [四州总检察长起诉十家前沿 AI 公司](2026-12-16-state-ags-say-they-don-t-need-new-laws-to-rein-in-frontier-ai.md) 的理由之一正是 AI 驱动的黑客攻击威胁到电力、水、医疗、金融等基础服务,Google 在这个时间点把 Titanium 定位成"关键基础设施防御",某种程度上也是在给自己的前沿能力找一个监管上站得住的用途。

从投资角度,先找瓶颈:网络安全这条链上当下卡住的不是算力,而是"安全地把攻击级能力交给防御方"的分发和信任机制,以及防御方能不能跟上漏洞被发现的速度——100 多个零日在 48 小时内被找出来,真正的压力会落在修补和运维那一端。所以利好 AI板块,但要分层看:第一层是有能力训练并分级授权专用前沿模型的头部实验室,Alphabet、OpenAI、Anthropic 都在这个位置上,专用模型给了它们一条比通用聊天订阅更高单价、客户更刚性的收入线;第二层是能把模型能力接进企业安全运营流程的安全平台公司,比如 CrowdStrike、Palo Alto Networks 这类掌握终端和网络数据的厂商,模型找到漏洞之后的检测、响应、修补都要落到它们的平台上,之前 [CrowdStrike 收购 Zscaler](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md) 和今天 [Cyera 融资 10 亿美元做 agent 安全](2026-12-16-cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b.md) 都说明资本在往这一层集中;第三层仍然是推理算力,攻防双方都用 agent 持续扫描,意味着网络安全会变成一个长期、全天候的推理负载,这对 TPU/GPU 和数据中心是确定性但边际较小的增量。

但现在还早。Titanium 只开放给一小批合作方,成绩全部来自 Google 自报,也没有价格和收入数据,短期看更多是三家实验室之间的能力竞赛和监管叙事。值得跟踪的信号是:Fairwind Beacon 里会不会出现具名的政府机构或电网、水务等基础设施运营方,以及第一批独立机构对 Titanium 零日发现的复核结果——如果出现付费的政府或基础设施合同,这条线才算从展示走到了收入。
