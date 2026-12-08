# Google’s new image model Nano Banana 3 brings non-destructive editing chops with support for layers
https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/

这次发布背后的命题是:图像生成模型正在从"生成一张图"转向"生成一份可编辑的工程文件"。一旦模型能输出分层、透明背景和 SVG,它争夺的就不再是娱乐用户,而是专业设计工作流——也就是今天 Adobe 和 Figma 守着的那块市场。

文章指出,Google 周二发布了 Nano Banana 3,主打专业图像编辑:模型可以把图像拆成多个图层,能更好地区分图中不同物体,用户可以通过点选、草图或文字提示选中任意物体单独编辑,改颜色或字体风格而不影响图像其他部分;还能生成透明背景、把主体拆成图标和贴纸、导出可编辑文字的 SVG 文件,阴影会随物体形状和位置变化而动态调整。Google 还称新模型对真实世界物体的理解更好、更能遵循风格规范,所有生成图像都带 SynthID 水印。分发上,它进入 Gemini 应用、Google Search、Google Antigravity、Gemini Notebook,Ultra 和 Pro 订阅用户可以在 Docs、Slides 等产品里使用,也会进入创作工具 Flow 和 Google AI Studio 里的 Gemini API;Google 还说 Adobe、Figma、Comfy 和 Unreal Engine 等工具也能用。文章给出的用量数据是:Nano Banana 系列至今已生成超过 500 亿张图像,第一版在 2025 年 8 月发布,第二版在今年早些时候。

技术上,"非破坏性编辑"的关键是把一张像素图重新拆回物体级别的结构:第一要做准确的实例分割,知道哪些像素属于哪个物体;第二要补全被遮挡的部分,否则把物体挪开之后背景会是空洞;第三要保持跨轮编辑的一致性,改一个物体不能让其他部分漂移。这和 Photoshop 的图层思路一样,只是过去图层是设计师手工搭的,现在由模型反推出来。

个人看法:这条主要挂在 AI 板块,但要分清是哪一层受益。先找瓶颈:生成式图像在专业场景里卡住的,从来不是画得好不好看,而是"生成之后改不动"——一张扁平的像素图没法进入设计师的工作流。Nano Banana 3 解决的正是这个可编辑性瓶颈,所以受益的第一层是 Alphabet 自己,它把模型同时塞进搜索、办公套件、API 和第三方工具,分发面远大于单一创作软件;第二层是推理算力,500 亿张图像的累计规模加上多轮编辑,意味着图像推理负载会持续增长,这一层仍然落在 TPU 和 GPU 基础设施上,和[此前 Google 扩展 TPU 家族](2026-11-09-google-advances-agentic-ai-custom-silicon-expanding-tpu-family-with-8tx-and-8i-m.md)那篇的逻辑一致;至于 Adobe、Figma 这类应用层公司,它们既是合作方也是潜在被替代者,目前看是"接入模型、保住工作流入口"的防守姿态,我不认为这算利好。

现在还看不到专业用户的实际采用数据,文章里的能力描述也都是 Google 自己的说法。值得关注的是 Adobe、Figma 里接入后的使用情况,以及 Google 会不会把这类分层编辑能力单独定价——那会是判断它能否真正切进专业设计市场的信号。
