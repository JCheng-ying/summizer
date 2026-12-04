# Google unveils MedGemma 2 to power AI agents in healthcare
https://siliconangle.com/2026/12/04/google-unveils-medgemma-2-to-power-ai-agents-in-healthcare/

这篇新闻表面上是一个医疗模型的版本更新,背后的命题其实是:垂直领域的 AI 正在从"问答模型"转向"能在本地跑的 Agent"。医疗是对数据隐私、可验证性要求最苛刻的行业之一,如果开放权重的小模型能在本地工作站甚至手机上完成多步骤的临床数据检索和计算,那么"Agent 必须依赖云端大模型"这个默认前提就会被动摇。

文章指出,Google 发布了基于开源大模型 Gemma 4 的 MedGemma 2,在匿名病历、医学文献和诊断影像上做了后训练。Google Research 的工程师称它是"面向健康 AI 开发者最先进的开放模型",但它真正的目的不是回答医学问题,而是驱动医疗场景中的 Agent 应用。与去年主要面向问答的第一代 MedGemma 相比,文章认为 MedGemma 2 的变化主要有三点。第一是推理和函数调用能力,模型能判断自己何时需要更多信息、调用外部工具,并在多个步骤中处理结果;第二是对医疗数据接口的直接支持,它能生成 SQL 和 FHIR(Fast Healthcare Interoperability Resources)查询从电子病历里取数,还能生成 Python 代码计算临床评分和公式,由开发者在隔离环境中执行验证;第三是可追溯性,回答会基于提供的医疗数据并引用相关段落,便于核对。

部署形态上,文章提到有两个版本:MedGemma 2 26B 是混合专家(MoE)模型,推理时只激活 260 亿参数中的 40 亿,适合本地工作站;更小的 MedGemma 2 E4B 可以装在手机、平板和笔记本上离线运行。文章还提到,几天前 Google DeepMind 刚发布了面向癌症研究的 CellGemma,同样设计为本地运行,可测试候选药物对人类细胞的反应。

个人看法:医疗 AI Agent 落地的瓶颈一直不是模型"懂不懂医学",而是三件事:第一,病历数据不能随便出医院,隐私和合规让云端调用很难;第二,医院的数据分散在各种 EHR 系统里,模型必须能真正去查;第三,结论必须可审计。MedGemma 2 恰好分别对应这三点——本地/离线运行、FHIR/SQL 查询、引用出处,所以它的意义更在于给出了一个可部署的范式,而不是又一个 benchmark 更高的模型。这和之前 [Apple 研究人们怎样用 AI 看健康问题](2026-11-15-apple-launches-new-app-to-study-how-people-use-ai-for-health.md)、[Boltz 融资加速小分子研究](2026-11-19-medical-ai-startup-boltz-raises-110m-to-speed-up-small-molecule-research.md)放在一起看,医疗 AI 正在分成"消费端健康助手"和"临床/科研端工具"两条线,而 Google 用开放权重同时押注后者。

从投资角度看,受益的层次会是:第一层是 edge AI 板块,MoE 只激活 4B 参数、E4B 可在手机离线运行,意味着医院工作站和终端设备上的 NPU、端侧推理芯片有了一个具体的高价值应用场景,高通、苹果的终端芯片以及 NVIDIA 的工作站级 GPU 都在这条链上;第二层是 AI 板块中的数据与互操作层,Epic、Oracle Health 这类 EHR 厂商以及做 FHIR 接口和医疗数据治理的公司,会成为 Agent 能否落地的关键闸门;第三层才是模型本身,开放权重意味着 Google 不直接靠模型收费,更像是用 Gemma 生态把开发者绑定在自家云和 TPU 上。需要注意的是,文中关于"最先进开放模型"的说法来自 Google 自己,临床效果尚未经独立验证,医疗场景的监管审批也会拉长落地周期。

现在还早,值得关注的是有没有医院或 EHR 厂商公开宣布基于 MedGemma 2 的本地化部署案例——那会是"本地医疗 Agent"从演示走向真实工作流的第一个信号。
