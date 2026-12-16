# Google launches Gemini Titanium cybersecurity model and two new Gemini Live voice models
https://siliconangle.com/2026/12/16/google-launches-gemini-titanium-cybersecurity-model-and-two-new-gemini-live-voice-models/

这是今天上午 [Google launches Titanium, its first dedicated frontier cyber model](2026-12-16-google-launches-titanium-its-first-dedicated-frontier-cyber-model.md) 那篇的同一事件,所以这里不重复事件本身,只写这篇报道补上的几块关键信息。上一篇结尾留了两个待跟踪的信号——有没有价格和收入数据、有没有独立机构复核——这篇恰好回答了其中一部分,值得单独记一笔:专用安全模型开始有了明确的定价,而且第一次出现了第三方验证过的成绩。

文章指出,Titanium 的定价是每百万输入 token 6 美元、每百万输出 token 30 美元,是 Google 上个月发布的 [Gemini 4 Neon](2026-11-18-google-s-latest-midtier-model-gemini-4-neon-is-three-times-faster-than-carbon-an.md) 的两倍。准入方式和上一篇说的一致,只开放给 Fairwind Beacon 层级中经过增强尽调的关键基础设施运营方、盟国政府以及授权的安全测试者和研究者,但这篇多交代了一个区别:Beacon 层级允许用 Google 的模型做逆向工程,而标准 Fairwind 层级不允许。文章还提到,七个能力方向里的逆向工程、安全运营和 AI 红队三项,是此前任何 Gemini 模型都没有专门训练过的。

基准方面,文章给出了比上一篇更具体的数字,并且区分了哪些是独立验证的。第一是 ExploitBench PLUS,测试 agent 能否把 Chrome JavaScript 引擎里的已知漏洞转化成可用的攻击,Titanium 成功率 63.5%,OpenAI 的 GPT-6.2 Astra 为 40.4%,Anthropic 的 Claude Mythos 5.2 为 36.5%,Google 自己的 Gemini 4 Neon 只有 7.7%;据 Google 称,这个分数经过了基准作者的独立验证。第二是测试漏洞修补能力的 CWE-Bench v2,Titanium 77.1%,Claude Fable 5.2 为 75%,GPT-6.3 Astra 为 72.3%,领先幅度明显小得多。换句话说,Titanium 的优势主要集中在"攻"的一侧,"修"的一侧三家已经很接近。文章也特别指出,Google 的主对比表只拿 Titanium 和 OpenAI 的 Astra 系列比,没有和 OpenAI 11 月给少数客户开放的 GPT-6 Cyber 比——所以"全面领先"这个说法本身还有一块空白。

实战层面,文章提到三组例子。第一,Chrome 安全团队在 Google 的漏洞发现与修补 agent CodeMender 里使用 Titanium,找到的已验证漏洞是同级竞品模型的五倍,其中 140 个此前未知。第二,在 Google 旗下的云安全公司 Wiz,Titanium 被放进 AI 渗透测试工具 Red Agent,对已授权的目标测试,其中一例只用 15 分钟就从初始线索找到了无需登录进入目标云环境的路径,而此前的 AI agent 在同一目标上累计跑了 370 多个小时都没有关键发现。第三,Chainguard、CrowdStrike、Palo Alto Networks 都测试过 Titanium,Chainguard CEO Dan Lorenc 说这是他们漏洞猎捕服务里用过最好的模型,"坏消息"是扫描过的所有东西里多出了大量要修的 bug。需要说明的是,这几个实战案例都来自 Google 自己或其子公司和测试伙伴的口径,只有 ExploitBench PLUS 一项有第三方复核。

语音部分是另一条线。文章指出,Google 同时发布了基于两周前 [Gemini 4 Live](2026-12-02-google-s-gemini-4-live-and-gemini-4-live-translate-models-are-much-faster-and-sm.md) 的两款模型:Gemini Live Duplex 1 是 Google 第一个全双工模型,说话时仍在持续听和看,用户插一句"嗯"不会打断它,它也能在发现用户说错时主动插话,在 Artificial Analysis 语音到语音指数上以 91 分排第一,略高于语音创业公司 Phonic 的 Phonic 1.1(90 分),OpenAI 的 GPT-Live-1 为 84 分;Gemini Live 1 面向大规模部署语音 agent 的企业,支持 70 多种语言,在 Tau-Bench 3.0 Voice 上任务完成率 88%,前代为 79.2%。Duplex 1 的音频价格是每分钟 9 美分。

个人看法:这篇补充信息让我对上一篇的判断做两处修正。第一,上一篇说专用安全模型给头部实验室打开了"更高单价"的收入线,现在有了具体数字——Titanium 是同代中端模型价格的两倍,而且只卖给经过尽调的客户,这说明"准入"确实被定价了,而且是按风险溢价定价。不过 6/30 美元的绝对价格并不夸张,真正决定这条线大小的不是单价,而是 Beacon 层级的客户数和每家客户持续扫描所消耗的 token 量。第二,上一篇把瓶颈落在"修补和运维那一端",这篇的数据进一步支持了这一点:攻击侧 ExploitBench 拉开了二十多个百分点,修补侧 CWE-Bench 三家只差几个点,Chainguard 那句"多出大量要修的 bug"其实就是瓶颈本身。找漏洞的能力在快速变得过剩,修漏洞、发版本、做依赖治理的能力没有同步增长,这和 [Wiz 追查 Microsoft agent 框架软件包被篡改](2026-11-19-wiz-ties-microsoft-agent-framework-package-compromise-to-release-pipeline-certif.md) 那篇反映的供应链发布流程问题是同一个缺口。

所以从投资角度,AI板块里受益的层次需要稍微调整顺序:第一层仍然是能训练并分级授权攻击级能力的前沿实验室,Alphabet 这次的特殊之处在于它同时握有模型(Titanium)、分发通道(Fairwind、CodeMender)和落地平台(Wiz 的 Red Agent),是三家里纵向整合最完整的;第二层是能承接"漏洞洪水"的修补与供应链安全层,Chainguard 这类做加固镜像和依赖治理的公司、以及 CrowdStrike、Palo Alto Networks 这类能把发现转成检测和响应动作的平台,它们既是 Titanium 的测试方,也是下游最直接的需求方,和之前 [Palo Alto Networks 押注 45 亿美元收购 Applied Compute](2026-11-18-palo-alto-networks-bets-4-5b-on-ai-startup-applied-compute-as-earnings-top-forec.md) 的逻辑一致——安全平台在用资本换模型能力;第三层仍然是推理算力,持续扫描是全天候负载。语音模型那条线对 AI板块是边际利好,全双工交互本身是 agent 落地到客服、电话销售等场景的一个具体能力缺口,Duplex 1 在补这个缺口,但 Phonic 只差一分,说明这个赛道还没有护城河,很难说谁会胜出。

还是要克制地看。除了一项基准经过第三方复核,其他数字依然是 Google 口径,也仍然没有任何 Beacon 客户名单或收入数据。值得接着跟踪的是:Titanium 什么时候按文章所说通过 CodeMender 和 Red Agent 开放到 Beacon 层级之外——一旦从"少数尽调客户"走向通过 Wiz 卖给普通企业,这条线才会从能力展示变成规模收入。
