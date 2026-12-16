# Cyera, a cybersecurity startup focused on agent safety, raises $1B
https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/

这篇文章背后的命题是：当 AI Agent 开始真正代替人去读数据、调系统、执行操作时，企业安全预算的重心正在从"防人"转向"管 Agent"，而资本市场已经愿意为这一层给出接近大型上市安全公司的估值。如果这个判断成立，Agent 安全就不再是附属在身份管理或数据防泄漏产品上的一个功能，而会变成 Agent 规模化部署之前必须先建好的一层基础设施。

文章指出，Cyera 本周宣布完成 10 亿美元融资，估值达到 200 亿美元，而它上一次公开的估值是今年 6 月的 120 亿美元，半年时间估值涨了大约三分之二。本轮由以色列早期网络安全风投 Cyberstarts 领投，Goldman Sachs、Accel、Sequoia、Blackstone 等跟投。Cyera 成立于 2021 年，总部在纽约，创始团队来自以色列 8200 部队（以色列的信号情报机构，大致相当于美国 NSA），并在以色列保留研发中心。新资金主要用于全球市场拓展和国际化。

产品层面，文章提到 Cyera 卖的是一个叫 Omni 的企业平台，用来实时监控和审批 Agent 的行为，核心是判断"某个 Agent 是否应该被允许对某一份数据采取行动"；最近新增的 Agent Guardian 则提供 Agent 活动的可见性和运行时控制。这里要注意，这些都是公司自己的产品描述，文章没有给出客户数量、收入或实际拦截效果的数据，属于未经独立验证的产品定位。从技术上拆，这类产品其实在做三件事：第一是数据发现与分类，先搞清楚企业里哪些数据是敏感的、放在哪里；第二是权限与身份，把 Agent 当作一个独立主体，决定它能访问什么；第三是运行时审批，在 Agent 真正执行动作的那一刻做拦截或放行。Cyera 本身是从第一件事（数据安全态势管理）起家的，现在往第三件事延伸，逻辑上是顺的——不知道数据在哪，就谈不上管住 Agent 碰哪些数据。

个人看法：这一轮其实是最近一连串 Agent 安全融资里金额最大的一笔。和前几天写过的 [Irregular 2 亿美元融资](2026-12-15-ai-safety-specialist-irregular-closes-200m-investment.md)、[Goodfire 21 亿美元估值](2026-12-15-goodfire-one-of-openai-s-safety-auditors-raises-200m-at-2-1b-valuation.md)、[White Circle 6000 万美元](2026-12-08-ai-agent-safety-startup-white-circle-closes-60m-investment.md)、[Formal 的网络层最小权限](2026-12-08-formal-raises-35m-to-enforce-least-privilege-security-for-ai-agents-at-the-netwo.md)，以及 [F5 7 亿美元收购 Zenity](2026-12-04-f5-to-acquire-ai-agent-security-specialist-zenity-for-700m.md) 放在一起看，目前 Agent 安全大致有三种切入方式：1. 模型层，做红队、可解释性和审计，比如 Irregular、Goodfire；2. 网络与身份层，把 Agent 当作一个新的身份来管理权限，比如 Formal、[Zscaler 的 Agent 身份](2026-12-09-ai-agents-have-identities-zscaler-wants-to-hold-them-accountable.md)；3. 数据层，从"Agent 能碰哪份数据"出发做运行时控制，Cyera 属于这一类。三类里数据层离企业真实痛点最近，因为 [Cyberhaven 测出 Agent 在 87% 的测试里泄露了机密数据](2026-11-23-ai-agents-leaked-confidential-data-in-87-of-100-test-runs-cyberhaven-finds.md)，企业不敢放开部署的直接原因就是数据。

按"先找瓶颈再找解决瓶颈的那一层"来看，Agent 大规模进入企业当前卡住的不是模型能力，而是信任和合规：安全团队无法回答"这个 Agent 刚才读了什么、改了什么、凭什么"。所以真正受益的是能给出可审计控制面的那一层，而不是又一个 Agent 应用。这对 AI板块是利好，因为安全层的成熟会降低企业部署 Agent 的门槛，间接扩大推理需求；但要分清楚，Cyera 是私有公司，二级市场能对应的是 CrowdStrike、Zscaler、Palo Alto Networks、Okta 这类在身份和数据安全上有存量客户的公司，它们要么自己做、要么像 F5 那样去收购。同时也要看到估值风险，半年估值从 120 亿到 200 亿，几乎所有知名基金都挤进同一赛道，这本身说明资金很热，一旦 Agent 部署速度不及预期，这一层会最先被重新定价。

现在还很难说数据层、身份层、模型层谁最后能成为 Agent 安全的主控制面，可能也会像过去的云安全一样被大平台整合。值得跟踪的是 Cyera 之后会不会公布与大型云厂商或 Agent 平台（比如 Salesforce、ServiceNow、Microsoft）的原生集成，以及大型安全公司接下来是否继续收购 Agent 安全初创。
