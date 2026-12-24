# Palo Alto Networks to buy cybersecurity testing startup Terra for reported $550M
https://siliconangle.com/2026/12/23/palo-alto-networks-to-buy-cybersecurity-testing-startup-terra-for-reported-550m/

这笔收购背后的命题是:当攻击方已经用 AI agent 全天候寻找漏洞时,每隔几个月才做一次的渗透测试就失去了意义。防守方要跟上,只能让自己的 agent 先把自己攻击一遍。安全测试因此从一项按次收费的服务,变成一种持续运行的软件。

文章指出,Palo Alto Networks 宣布收购特拉维夫的 Terra Security,双方没有披露价格,CTech 援引消息人士称约为 5.5 亿美元。Terra 此前共融资 3,800 万美元,投资方包括 Dell Technologies Capital 和 Felicis。它用一群 AI agent 持续模拟攻击,企业的基础设施一有变化,agent 就相应调整策略,覆盖网页应用、网络和 AI 工具。它的产品可以拆成三个环节:第一是发现,大部分扫描由自动运行的 Ambient Agents 完成,安全团队也可以手动操控另一类 agent;第二是修复,软件能写补丁并交给开发团队的编程工具,也能先生成"虚拟补丁",例如用防火墙规则临时挡住外部访问;第三是验证,修完之后重新发动同一次攻击,确认漏洞真的关上了。收购后 Terra 会并入 Cortex 平台,客户也可以让 Unit 42 团队代为管理。

个人看法:三个环节里我觉得最有价值的是第三个。找漏洞的工具已经很多,而多数企业的问题是漏洞清单太长,修不过来,也不知道修好了没有。能自动复测,并且记录每个补丁花了多长时间,等于把"修复速度"变成一个可以管理的指标。昨天写 [事件响应公司开始拒绝客户](2026-12-22-incident-response-firms-turn-away-clients-as-ai-powered-cyberattacks-outstrip-ca.md) 时提到三种缓解方式,其中一种是把支出前移到预防,这笔收购正好落在这里:Palo Alto 自己的响应部门每天接到 50 多个求助电话,人手已经是瓶颈,减少事故比多接电话更划算。

不过效果和误报率目前都来自 Terra 自己的描述,没有独立数据。让 agent 在生产环境里真的发动攻击,本身也有风险,文章提到测试可能引发技术故障,Terra 为此准备了中止机制,但这个机制有多可靠,同样需要客户去验证。

从价格看,5.5 亿美元相对 3,800 万美元的累计融资是很高的回报。再加上上个月 [45 亿美元收购 Applied Compute](2026-11-18-palo-alto-networks-bets-4-5b-on-ai-startup-applied-compute-as-earnings-top-forec.md),Palo Alto 的思路已经比较清楚:Applied Compute 是保护企业自己的模型,Terra 是用 agent 检验企业的防线,两边都在往一个平台里装。[CrowdStrike 收购 Zscaler](2026-11-23-crowdstrike-to-buy-zscaler-in-record-setting-43-9b-cybersecurity-deal.md) 是同样的平台化逻辑,只是规模大得多。

投资角度,瓶颈是防守方的人力和修复速度。在 **AI板块** 的安全应用这一层,受益的层次会是:第一层是有平台、有客户、也有响应团队的大型安全公司,Palo Alto Networks 和 CrowdStrike 可以把测试、修复和响应打包成订阅;第二层是同类的自动化渗透测试初创公司,例如 Horizon3.ai、XBOW、Pentera,这笔交易给了它们一个估值参照;第三层是推理算力,持续运行的攻防 agent 会成为稳定的 token 消耗来源。承压的是按次收费、以人工为主的渗透测试服务商。

交易规模对 Palo Alto 来说不大,对板块是温和利好,更多是方向上的确认。值得关注的是 Terra 并入 Cortex 之后是单独收费还是免费附带,前者说明持续测试是新的收入来源,后者说明它只是用来留住客户的功能。
