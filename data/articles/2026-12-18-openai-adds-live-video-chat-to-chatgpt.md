# OpenAI adds live video chat to ChatGPT
https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/

这条新闻本身很短,但它指向的命题是:AI 助手的主要交互方式正在从"打字聊天"变成"实时看着你身边的世界说话"。一旦模型能持续理解摄像头画面并以全双工语音回应,它的落脚点就不再只是手机 App,而是任何带摄像头和麦克风的设备——眼镜、音箱、机器人。

文章指出,OpenAI 发布了新版全双工模型 GPT-Live-1.2,可以理解视频,用户可以把手机摄像头对准周围环境,或者共享手机屏幕,让 ChatGPT 根据看到的内容回答问题,文章举的例子是翻译菜单、弄清家电里某个备件的作用、一步步指导组装家具。同时发布的还有 GPT-Live-1.2-Quip 版本:GPT-Live-1.2 成为 Plus、Pro、Business 和 Enterprise 用户语音模式的默认模型,Quip 版本则是免费和 Go 用户的默认模型。OpenAI 还新增了 15 种声音,覆盖多种英语口音以及埃及阿拉伯语、普通话、西班牙语和土耳其语;新模型通过 API 向开发者开放,视障辅助应用 Be My Eyes 等机构正在测试。文章认为这让 ChatGPT 与 Google 的 Gemini Live 直接竞争,并提到如果 OpenAI 即将推出的硬件带有摄像头,这类模型将对它有帮助。

拆开看,"实时视频对话"要同时解决三件事:第一是延迟,全双工意味着模型要边听边说、可以被打断,任何一秒的卡顿都会破坏体验;第二是多模态的持续理解,视频不是一张张照片,而是需要模型在时间上保持对场景的记忆;第三是成本,持续的视频流推理比文本问答贵得多,这也是为什么 OpenAI 要分出一个 Quip 版本给免费用户。

个人看法:这和之前的 [Google 发布 Gemini 4 Live 与 Gemini 4 Live Translate](2026-12-02-google-s-gemini-4-live-and-gemini-4-live-translate-models-are-much-faster-and-sm.md)、[Google 的 Gemini agent 与 Gemini Live 大升级](2026-12-14-google-releases-new-gemini-agent-major-gemini-live-upgrade.md) 是同一场竞赛的两边,两家在一个月内轮番更新实时语音和视觉能力。先找瓶颈:实时多模态的瓶颈是推理成本和端侧延迟,而不是模型能不能看懂画面。解决这个瓶颈的那一层,受益的层次会是:第一层仍然是 AI 推理算力,持续视频流把单次交互的 token 消耗放大了几个数量级,利好 AI 板块里的推理 GPU 与数据中心(NVIDIA、AMD 以及云厂商);第二层是 edge AI 板块,如果这类能力要搬到 OpenAI 自己的硬件、智能眼镜或音箱上,端侧的 NPU、低功耗视觉处理芯片和摄像头模组(比如 Qualcomm、Arm 生态、索尼的图像传感器)会是真正卡住体验的那一层;第三层更远一些,是机器人——"看着现场一步步教你装家具"的能力,本质上就是具身智能里的视觉-语言理解,只是现在执行动作的还是人。

需要克制的是,这是一次产品迭代,文章没有给出任何准确率、延迟或价格数据,也没有提到 OpenAI 硬件的具体时间;SiliconANGLE 本周的综述还提到 OpenAI 的智能音箱据报道推迟发布。现阶段只能观望,值得跟踪的是 API 的定价和 Be My Eyes 这类真实场景的使用反馈,以及 OpenAI 硬件是否最终带摄像头。
