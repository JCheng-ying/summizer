# Open Software Package Behind Ollama and LM Studio Gets 1.0 Release
https://www.deeplearning.ai/the-batch/llama-cpp-makes-it-official/

这篇文章表面上是一个开源项目的版本号新闻,背后的命题是:本地推理已经从极客玩具变成了一层成熟的基础软件,而这一层决定了 edge AI 能不能摆脱"每个 token 都要付云厂商钱"的模式。文章指出,在 Hugging Face 的 llama.cpp 团队发布了 llama.cpp 和其底层数学库 ggml 的 1.0.0 版本,距离 Georgi Gerganov 2023 年 3 月(Meta 第一代 LLaMA 泄露后大约一周)启动项目已经三年多。新版本加入了 Kimi-K3.1 Pro 等新模型支持、内置服务器的文字转语音功能和重新设计的聊天界面。

文章解释了 llama.cpp 为什么重要。Meta 当时自己的推理代码需要 Python、PyTorch、CUDA 和 Nvidia GPU,而 Gerganov 用纯 C/C++ 写成、没有依赖,任何机器都能跑。它的技术构成可以拆成四块:第一是 GGUF 文件格式,为快速加载设计,Hugging Face 上有数千个兼容模型;第二是量化,把权重从 32 位压到比如 4 位,降低内存需求、通常也更快,代价是有时损失精度;第三是 ggml 的多后端设计,分别对接 Nvidia 的 CUDA、Apple 芯片的 Metal、跨厂商的 Vulkan 以及普通 CPU,支持"超过 150 种架构变体";第四是内置服务器,接受仿照 OpenAI 和 Anthropic API 格式的请求,让很多为云端模型写的应用可以直接换成本地模型(项目方说"不强求兼容",但足以支撑很多应用)。文章还提到,GitHub Octoverse 把 llama.cpp 列为独立开源项目贡献者增长第五、总体参与度第三;ggml 团队 2026 年 2 月加入 Hugging Face,Nvidia、AMD、Qualcomm、Arm、IBM、Intel 为它的自托管测试机提供硬件。

个人看法:这件事最值得注意的是最后那张硬件厂商名单。芯片厂商愿意给一个开源推理框架送测试硬件,说明它们都认为"能不能被 llama.cpp 良好支持"会影响自己芯片在端侧的销量——这和 CUDA 在数据中心的地位类似,只不过在端侧,软件生态是开放的、跨厂商的。如果先找瓶颈,edge AI 的瓶颈从来不是"有没有模型",而是第一,内存容量和带宽(量化就是在绕这个瓶颈);第二,不同芯片之间的软件碎片化(ggml 多后端在解决这个);第三,应用迁移成本(OpenAI 兼容接口在解决这个)。所以受益的层次会是:第一层是端侧算力芯片和统一内存架构,Apple M 系列、Qualcomm Snapdragon X、AMD 的 APU、以及 Arm 授权体系;第二层是内存,本地跑大模型最吃的是 DRAM 容量和带宽,Micron、SK hynix、Samsung 都在这条线上;第三层是模型分发平台,Hugging Face 作为 GGUF 模型的托管方和 ggml 团队的东家,位置越来越像本地 AI 的"应用商店"。这利好 edge AI 板块,机制是本地推理软件栈成熟降低了端侧部署门槛;对 AI 板块的含义则更复杂,一部分推理需求会从云端回流到个人设备,但从目前看,前沿模型的训练和大部分企业推理仍在数据中心,两者更多是叠加而不是替代。值得关注的是 Qualcomm、AMD 等在 AI PC 发布中是否开始把 llama.cpp/Ollama 性能作为宣传指标。
