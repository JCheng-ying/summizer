# Foundation Friday: Google, OpenAI and Meta release new AI models
https://siliconangle.com/2026/12/18/foundation-friday-google-openai-and-meta-release-new-ai-models/

同一天三家头部公司各发一个模型,表面上是新闻扎堆,背后的命题其实很清楚:大模型竞争的主战场已经从"谁的旗舰最强"下沉到了三个更具体的位置——中端模型的单位成本、实时多模态交互、以及能在个人电脑上本地跑的开源模型。三个模型刚好各占一个位置,放在一起看,比分开看更能说明算力需求正在往哪里流。

文章指出,第一个是 Google 的 Gemini Helium,定位是兼顾输出质量和成本的中端通用模型。典型用法是驱动一群 bug 检测 agent,再由更贵、更强的前沿模型来协调它们的工作。Google 称 Helium 在部分编程任务上的成本效率比上一代中端模型高最多 30%,而成本下降部分来自模型做了更少的"多余改动":内部测试中"未被要求的操作"减少了 50% 以上,文件读取也更少,省掉了相应的 token 消耗。Google DeepMind 高级副总裁、Google 首席 AI 架构师 Koray Kavukcuoglu 在博客里写道,Helium 支持调试、根因排查、SQL 和 API 任务等多步工程工作流,并能并行批量发起工具调用。非技术任务方面,它在衡量跨应用业务任务能力的 AutomationBench v1.5 上拿到 52%,Google 称这一成绩超过了上一代中端模型,也超过了 GPT-6.1 Terra、Claude Sonnet 5.5 以及几个未具名的"更大的前沿模型"。API 还新增了一个"最低思考档位",用一部分输出质量换取更快的响应和更低的推理成本,用来接手开发者过去交给入门级模型的任务。需要说明的是,这些数字全部来自 Google 自己的测试,未经独立验证。

第二个是 OpenAI 的 GPT-Live-1.2,这部分在今天的 [OpenAI 给 ChatGPT 加入实时视频对话](2026-12-18-openai-adds-live-video-chat-to-chatgpt.md) 里已经写过,这里只补充 SiliconANGLE 多给的信息:新模型在嘈杂环境或多人同时说话时更能分辨出用户的指令;核心能力是 OpenAI 所说的"全双工视频",也就是边看视频边生成语音,比如通过屏幕共享观察用户操作某个应用并实时给出导航提示;OpenAI 称它在四个常用视频 AI 基准上与竞品持平或更好,同样是厂商自报。

第三个是 Meta 的 Muse Glimmer 1.5,也是三者中唯一以开源许可证发布的。文章指出它只有 300 亿参数,小到可以在消费级个人电脑上运行;除标准版外还有两个量化版本,量化版可以处理 100 万 token 的提示,内存需求原文写的是"32 gigawatts of RAM",这显然是单位笔误,推测指的是 32GB 内存。Meta 同时开源了两类配套工具:第一是推理引擎 muse-inference,让模型更高效地利用消费级显卡;第二是一组 DFlash-2 drafter,也就是轻量级的草稿模型,替主模型分担一部分工作以降低硬件开销(从描述看,这和推测解码里小模型先起草、大模型再校验的思路一致)。功能上它支持视频输入、代码生成和多步业务任务自动化,并提供在质量、速度和硬件占用之间取舍的多种模式。Meta 拿它和四个同尺寸模型在 18 个基准上比较,只有一项没有领先,Meta 的说法是在"单张消费级 GPU 的 Mac 或 PC 上"提供同级最佳的 agent 和编程表现——同样是 Meta 自己的评测。

个人看法:这三个模型可以对应到我之前给 agent 成本结构画的三层框架里。Helium 和之前的 [Gemini 4 Neon](2026-11-18-google-s-latest-midtier-model-gemini-4-neon-is-three-times-faster-than-carbon-an.md)、Meta 的 [Muse Ember 1.1](2026-12-08-meta-launches-muse-ember-1-1-with-major-efficiency-improvements.md) 打的都是执行层,"贵模型做规划、便宜模型做执行"已经成了三家共同的产品叙事。Helium 有一点值得注意:它的降本不全是单价下降,而是来自"少做多余的事",未被要求的操作减少一半以上,这其实也是在回应之前写过的大模型在长任务里偏离目标的问题——agent 越跑偏,烧的 token 越多。GPT-Live-1.2 代表的是实时多模态这一路,和 Google 的 Gemini Live 轮番更新。Glimmer 1.5 则是三者里最有新意的一个:它不是在云端 API 上压价,而是直接把"足够好的 agent 模型"搬到用户自己的显卡上,和之前写的 [Ollama、LM Studio 背后的开源软件包发布 1.0](2026-11-29-open-software-package-behind-ollama-and-lm-studio-gets-1-0-release.md) 是同一条本地推理的线索。

投资角度先找瓶颈。云端这两路的瓶颈仍然是推理成本:Helium 的最低思考档位和 GPT-Live 的持续视频流,一个把单价往下压、一个把单次交互的 token 量往上推,但两者的净效果都是调用量增加,所以 AI 板块里的推理基础设施(NVIDIA、AMD 的 GPU、HBM 供应商 SK 海力士和美光、云厂商的数据中心)依然是确定性受益的那一层;反过来,对靠 API 单价撑估值的独立模型公司,Google 公开拿 GPT-6.1 Terra 和 Claude Sonnet 5.5 做对比,说明中端价位的压力还在加大。本地这一路的瓶颈则是消费级硬件的显存和内存带宽:一个 300 亿参数、要吃满 100 万 token 上下文的模型,卡住体验的不是算法,而是一台 PC 有多少显存、统一内存有多大。解决这个瓶颈的那一层才是 edge AI 板块真正受益的地方:第一层是消费级 GPU 和大统一内存的 SoC(NVIDIA 的 GeForce/RTX 系列、AMD 的 Radeon 和 Ryzen AI、Apple Silicon 的 Mac);第二层是 DRAM 本身,本地跑长上下文意味着 PC 的标配内存需要往上走,三星、SK 海力士、美光同样在这一层;第三层是本地推理软件生态,muse-inference、Ollama、LM Studio 这类工具决定了开源模型能否被普通用户真正用起来,但这一层目前大多是开源项目,很难直接投资。

需要克制的是,三家的成绩全部是自家基准,Glimmer 1.5 的硬件门槛也只有一个疑似笔误的数字,"单卡 PC 上的同级最佳"在实际使用中能做到什么程度还要看社区的独立测试。现在还只能观望,但值得跟踪的是两个信号:一是 Glimmer 1.5 在 Hugging Face 和 Ollama 上的下载量与社区评测,二是明年 PC 厂商的标配内存是否因为本地大模型开始上调。
