# Salesforce’s stock nosedives as soft guidance undermines a stellar quarter
https://siliconangle.com/2026/12/02/salesforces-stock-nosedives-as-soft-guidance-undermines-a-stellar-quarter/

这篇财报新闻背后真正的命题是:AI Agent 到底是在给传统 SaaS 续命,还是在慢慢掏空它按"席位"收费的商业模式。Salesforce 这个季度几乎每一项历史数据都超预期,但股价盘后仍然跌了 10% 以上,说明市场现在给企业软件定价时看的已经不是"AI 用量涨了多少",而是"整体增速有没有因为 AI 重新加速"。

文章指出,Salesforce 第三财季调整后每股收益 4.14 美元,远高于市场预期的 3.44 美元;营收 116.3 亿美元,同比增长 13%,高于预期的 114.7 亿美元;净利润 20.3 亿美元,比去年同期的 20.9 亿美元略有下降。问题出在指引上:第四季度公司预计每股收益 3.39 到 3.41 美元、营收 121.4 亿到 122.9 亿美元,对应增速只有 8% 到 10%,低于分析师预期的每股 3.55 美元和 122.4 亿美元营收,其中汇率预计带来约 5000 万美元的负面影响。更值得注意的是另外两个前瞻指标:第一是自由现金流 14.7 亿美元,明显低于市场预期的 19.4 亿美元;第二是当期剩余履约义务(cRPO,即已签约但尚未确认的收入)第四季度预计增长 9%,低于市场预期的 11%。cRPO 比当季营收更能反映未来一年的订单动能,它跑输预期,比 EPS 超预期更说明问题。

文章同时提到,Benioff 在电话会上坚持核心业务依旧健康,把客户为员工购买的席位形容为"durable"(有韧性的),并称公司在各个业务线都延长了合同期限、AI 产品的采用和消耗正在"惊人地加速"。与财报同时发布的还有 ChatGPTforce 插件,让 OpenAI 的 ChatGPT 直接接入 Salesforce 的 CRM 数据,并连接 OpenAI 的自主 Agent(文章称为 Dots)和语音模式;此前 Salesforce 已经做过 Microsoft Copilot 和 Anthropic Claude 的类似集成。并购方面,本季度完成了 36 亿美元收购客服初创公司 Fin,并宣布以约 56 亿美元收购营销技术公司 Braze、以 27 亿美元收购客服自动化公司 Cresta Intelligence。文章最后提到,Salesforce 股价年初至今已下跌 27%,同期标普 500 上涨 8%。

个人看法:我觉得这份财报其实把企业 AI 软件层目前的处境拆得很清楚,可以从三个角度看。第一是"席位 vs 用量"的矛盾。Benioff 特意强调席位"durable",恰恰说明市场最担心的就是 Agent 替代人工之后,企业需要购买的软件席位会变少;AI 产品用量在涨,但如果它的增量补不上席位端的放缓,总增速就会像这次指引一样下滑到个位数区间。延长合同期限可以让收入更稳,但不等于增长更快。第二是入口之争。ChatGPTforce、Copilot、Claude 三个集成意味着 Salesforce 主动把自己放在"被大模型调用的数据和权限层",而不是用户直接打开的那个界面——文章引用的 Motamedi 的话也是这个意思,价值在于已经建立好的权限、流程和管控能够延续。这是一种防守型的定位:谁掌握用户入口,谁就掌握议价权,而现在入口正在向 OpenAI、Microsoft、Anthropic 这些模型方迁移。第三是用并购买增长。一个季度内三笔合计超过 120 亿美元的收购,全部集中在客服和营销自动化,这本身就说明内生的 AI 增长还不足以撑起估值。

这和前一天写的 [Agentic coding puts enterprise software delivery to the test](2026-12-01-agentic-coding-puts-enterprise-software-delivery-to-the-test.md) 是同一条线索的两面:那篇讲 Agent 正在改变企业软件被"生产"的方式,这篇则显示 Agent 正在改变企业软件被"购买"的方式;也和 style_reference 里第 4 篇提到的"企业 AI 转型还未成功"的担忧呼应——AI 在企业端的真实变现速度,仍然慢于资本市场的期待。

从投资角度先找瓶颈:这里卡住的不是算力,而是应用层的商业模式转换——按人头收费的 SaaS 要切换到按 Agent 用量或按结果收费,中间会有一段收入增速的空窗期。所以对 AI板块的判断要分层:第一层算力基础设施(NVIDIA、云厂商)不受影响,不管客户最终在 ChatGPT 里还是在 Salesforce 里调用 Agent,推理负载都在增加;第二层是模型和入口方(OpenAI、Microsoft、Anthropic),它们在这轮"谁接入谁"的博弈里议价权上升;第三层才是传统 SaaS 应用层(Salesforce、以及 Workday、ServiceNow、HubSpot 这类按席位收费的同类公司),短期是 AI板块里承压的一层,估值逻辑需要从"席位增长"重估到"Agent 消耗增长"。现在判断 Salesforce 能否完成这个切换还太早,值得跟踪的具体信号是下个季度 cRPO 增速能否回到两位数,以及公司是否开始单独披露 Agent 相关收入的规模。
