# Apple says Siri Recap and Live Rewind won’t ship with its latest software update
https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/

这篇文章表面上是一次功能推迟,背后的命题是:端侧 AI 助手真正难的不是"能做什么",而是"在用户愿意接受的隐私和体验边界之内做什么"。Apple 把两个最有争议的录音类功能撤下,同时把 Siri 调用自家应用的能力推出去,说明它的 AI 路线仍然是"先把系统级 Agent 做稳,再碰敏感场景"。

文章指出,Apple 的 27.3 软件更新带来了新的 Siri AI 功能,但不包括两项音频智能功能 Siri Recap 和 Live Rewind。这两项功能借助 Apple Watch 录制并转写现场音频,原始录音不保存,Recap 可以把一段对话整理成待办事项或要点,Live Rewind 可以回看刚刚说过的话的转写。Apple 的声明称会在继续打磨、处理客户和更广泛社区反馈的同时推迟公开发布,两项功能保留在开发者和公众测试版中。文章认为这说明功能并没有被砍掉,只是还没准备好全球发布;TechCrunch 自己的测试也发现 Recap 的界面在"只保存需要的部分"这一点上还不够好用。文章也提到这两项功能"有一定争议",但没有展开具体争议内容。

这次更新真正推出的部分可以分成三块。第一是语言扩展,iPhone、iPad、Mac、Apple Watch 和 Vision Pro 上新增繁体中文、挪威语、土耳其语和越南语。第二是 Siri 操作应用的能力,这是 Siri AI 最初承诺的核心,27.3 把它落到了 Apple 自家应用上,包括日历、信息、邮件、Safari、照片、备忘录、地图、天气、健康等,比如整理一次旅行的照片、把一部分邮件移到指定文件夹、询问睡眠评分这类健康洞察;Apple 强调这些功能结合了端侧 AI 和 Private Cloud Compute 来保护隐私。第三是入口扩展,Siri 进入 HomePod mini 2 和 iPad 的相机应用,可以结合取景框里的画面提问;另外还有一个类似 Google Circle to Search 的功能,用 Apple Pencil 圈选屏幕上的内容来提问或执行操作。健康应用也重新设计,增加了洞察和"长寿"标签页,会给出一个"健康年龄"。

个人看法:这篇和 [Apple may be developing its own AI agent that runs your Mac](2026-11-19-apple-may-be-developing-its-own-ai-agent-that-runs-your-mac.md) 是同一条线。当时的报道说 27.3 会对第三方 Agent 的完全访问权限加警告,而这次 27.3 的实际内容是让 Siri 先在自家应用里具备跨应用执行能力——平台方的策略很清楚,系统级 Agent 优先给自己的助手,第三方 Agent 的权限收紧。今天同时上线的 [OpenAI’s Skydive](2026-12-14-openai-s-skydive-offers-high-speed-voice-controlled-computer-use.md) 代表的是另一条路线:完全依赖云端大模型、高速但高成本;Apple 走的是端侧加 Private Cloud Compute 的混合路线,能力上更保守,但单次交互的边际成本低得多。

先找瓶颈:Recap 和 Live Rewind 被推迟,瓶颈不在算力,而在"持续录音"这件事的社会接受度和交互设计上——一个可穿戴设备随时转写周围对话,涉及的不只是用户本人,还有被录到的其他人。这也提醒我们,之前写过的 [Apple 明年可能推出智能眼镜](2026-12-13-next-year-apple-could-launch-smart-glasses-and-so-many-iphones.md) 这类常开感知设备,会面临同样的问题。投资角度主要落在 edge AI板块:第一层是端侧推理芯片,Siri 要在 iPhone、Watch、HomePod mini 2 上跑更多 AI 任务,直接依赖 Apple 自研芯片的 NPU 能力,以及背后台积电的先进制程;第二层是端侧内存,端侧模型越大、上下文越长,对手机和穿戴设备 DRAM 容量的要求越高,美光、SK 海力士这类存储厂商会间接受益;第三层是 Private Cloud Compute 这样的"隐私云"基础设施,它本质上是 Apple 自己的数据中心推理层,和 AI板块的算力需求相连,但规模和 OpenAI 那种纯云路线不可比,所以对 AI板块只是边际影响,这里不单独挂。

整体来看这是一次常规的系统更新,信息量有限。值得关注的信号是 Recap 和 Live Rewind 最终以什么形式上线——如果 Apple 加入更强的旁人提示或本地处理限制后才发布,说明常开式端侧 AI 的落地会被隐私规则而不是硬件能力决定,这对整个可穿戴 AI 赛道的节奏判断很关键。
