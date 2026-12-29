# Nvidia’s biggest startup bets since 2023, from AI labs to robots
https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/

这是一篇盘点性质的文章,单条信息大多已经公开过,但把它们排在一起,能看清一件单看新闻不容易看清的事:英伟达已经不只是 AI 产业的芯片供应商,它同时是模型实验室、算力租赁商、数据中心开发商、机器人公司的股东。一家公司既卖产品给整条产业链,又给整条产业链出钱,那么它自己的现金流和治理状况,就会变成全行业共同的风险敞口。

文章指出,英伟达股价从 10 月高点到 2026 年底下跌约 40%,起因是黄仁勋的丑闻以及随后的国家安全争议,黄仁勋本月还在国会作证,但公司市值仍有约 3.4 万亿美元。根据文章引用的 PitchBook 数据,英伟达 2024 年参与了 54 笔投资,2025 年是 67 笔风险投资,2026 年达到 139 笔,而且不包括旗下风投部门 NVentures 的交易。文章没有拿到 2027 年的投资计划,只是判断它大概率会放慢一些,依据是 Kress 短暂担任 CEO 期间在财报会上说过,公司会严格评估未来的投资、承诺和担保。

文章列出的是 2023 年以来英伟达参与、单轮超过 1 亿美元的项目,按性质可以拆成四类。第一类是模型实验室,也是金额最大的一类:2026 年 3 月向 OpenAI 的 1220 亿美元融资投入 300 亿美元,2025 年 11 月承诺向 Anthropic 投资最多 100 亿美元,此外还有 Mistral、Reflection AI、Thinking Machines,以及一批成立不久就融到数亿乃至十亿美元以上的新实验室,比如 AMI Labs、Ineffable Intelligence、River AI、Flapping Airplanes。第二类是算力和数据中心,包括 CoreWeave、Crusoe、Lambda、Nscale、Firmus,其中 Crusoe 9 月完成 39 亿美元 F 轮,估值 309 亿美元。第三类是机器人和自动驾驶,包括 Figure AI、Skild AI、NEURA Robotics、Generalist、Walden Robotics、Wayve、Waabi 和 Nuro。第四类是直接买下或买断技术,包括以 129.3 亿美元收购 Hugging Face、收购 Kumo AI,以及与 Groq 价值 200 亿美元的非独占授权交易和对 Enfabrica 的“授权加挖人”。

文章也顺带记录了这些押注的不同结局。Anthropic 在 11 月上市,xAI 并入 SpaceX 后随合并公司上市,Cursor 在 8 月被 SpaceXAI 以 600 亿美元收购;另一边,Inflection 的创始团队在融资不到一年后就去了微软,Nscale 12 月暂停了西弗吉尼亚 8GW 园区,Nuro 的最新估值也比 2021 年高点低了约 30%。

个人看法:这份名单要和 [英伟达创业公司持股膨胀到 655 亿美元](2026-11-17-nvidia-s-startup-stakes-ballooned-to-65b-but-huang-s-exit-puts-future-deals-in-d.md) 那篇一起看。那篇给的是资产负债表上的总数,这篇给的是名单,两者合起来说明英伟达的投资并不是平均撒网,而是大额资金集中在少数模型公司,其余是大量小额的“占位”。还有一点需要提醒:文章里的数字大多是整轮融资额,不是英伟达自己出的钱,只有 OpenAI、Baseten 等少数几笔写明了英伟达的出资,所以不能把这些轮次加总当成英伟达的投入。名单也不完整,例如 [Perplexity 本月以 350 亿美元估值完成的新一轮](2026-12-14-perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia.md) 有英伟达参与,文中就没有写到。

先找瓶颈。这些被投公司绝大多数卡在同一个地方:算力要先付钱,收入要后面才来。英伟达的股权投资解决的就是这个时间差,而其中一部分钱又会以采购 GPU 的形式流回英伟达,文章在写 Anthropic 时也用了“循环”这个词。这种结构在上行期会互相放大,在收缩期也一样,[Nscale 的 Anthropic 园区停工](2026-12-10-nscale-s-anthropic-data-center-on-hold-as-nvidia-s-austerity-bites.md) 已经是一个实物层面的例子。

所以落到 AI板块,我的判断是混合的,受影响的层次会是:第一层是已经上市或有独立融资渠道的公司,比如 Anthropic、CoreWeave,它们对英伟达股权资金的边际依赖在下降,相对安全;第二层是推理平台和光互联,比如 Fireworks AI、Baseten、Ayar Labs,它们直接解决推理成本和互联功耗的问题,即使英伟达少投,也更容易找到接手的资金;第三层是最脆弱的,也就是还没有产品收入、靠创始人履历拿到十亿美元级种子轮的新实验室,以及高杠杆的数据中心开发商,一旦英伟达这个“信号型”投资人放慢,下一轮的估值锚就会松动。

对机器人板块,这份名单是温和利好。英伟达在 2026 年仍然参与了 Skild AI 的 14 亿美元 C 轮、NEURA 最高 14 亿美元的融资、Walden 的 3 亿美元启动资金和 Generalist 的 B 轮扩展,从基础模型到整机都有布局,说明它把机器人当成下一个 GPU 需求来源在培养。但机器人公司的瓶颈是真实场景的数据和可靠性,钱只能延长试错时间,不能直接解决这个问题,所以这里利好的是融资环境,不是商业化进度。名单里还有核聚变的 Commonwealth Fusion 和太空数据中心的 Starcloud,方向上呼应了 AI 缺电的主线,不过都只是单笔投资,信息量不足以支撑对相应板块的判断。

现在还不能确定英伟达会不会真的收手,139 笔是一个很难再往上走的基数,放慢本身并不等于撤退。值得跟踪的是下一季财报里的股权投资金额,以及名单里那些 2025 到 2026 年拿到大额首轮的实验室,在下一轮融资时英伟达是否还在、由谁来领投。
