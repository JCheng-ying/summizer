# Scala Data Centers to host Cerebras infrastructure in Brazil
https://www.datacenterdynamics.com/en/news/scala-data-centers-to-host-cerebras-infrastructure-in-brazil/

这条新闻背后的命题是:推理算力正在像当年的 CDN 一样往用户所在地区下沉,而非 GPU 架构的推理厂商在选址时,首先看的不是哪里便宜,而是哪里能提供它那种特殊硬件需要的功率密度。Cerebras 把南美第一个推理部署放在圣保罗,是"推理本地化 + 高密度机柜"两条趋势叠在一起的结果。

文章指出,拉美数据中心运营商 Scala Data Centers 将在其圣保罗 Tamboré 园区为 Cerebras 托管 32.5MW 的 AI 基础设施,这是 Cerebras 在巴西的首个部署。文章介绍 Cerebras 以晶圆级 AI 芯片闻名,同时也是推理云服务商,用 GPU 处理 prompt、用晶圆级芯片生成回复,并声称这种做法每兆瓦能产出最多五倍的 token(这是公司自己的说法,文中没有给出独立验证)。Cerebras COO Dhiraj Mallick 说,选择 Tamboré 是因为它能提供晶圆级系统需要的电力和机柜密度,而且有扩容空间;Scala COO Cleber Braz 则强调自己的可持续、高密度平台和执行能力。文章还给了 Cerebras 全球扩张的背景:到 2027 年底已锁定约 700MW 交付容量,其中 75% 在美国以外,包括加拿大、法国和挪威;CEO Andrew Feldman 在最近一次财报电话会上已经预告了这笔圣保罗合同。Tamboré 园区目前有七座数据中心,具体用哪一座没有披露;Scala 自称已建和在建容量 200MW,储备组合 6.1GW。

这里的"GPU 做 prompt、晶圆级芯片做生成"正是[此前 Nvidia 与 Cerebras 合作](2026-12-01-nvidia-partners-with-big-chip-co-cerebras-to-boost-agentic-ai-inference.md)那篇讲的分离式推理:prefill 是计算密集型,交给 GPU;decode 受限于内存带宽,交给片上 SRAM 很大的晶圆级芯片。那篇讲的是架构,这篇是这种架构开始在具体地区落地。另外,"每兆瓦 token 数"这个指标被拿来当卖点本身就说明,推理厂商之间比的已经不只是速度,而是单位电力能产出多少 token——电力成了推理业务的计量单位。

个人看法:先找瓶颈。对 Cerebras 来说,瓶颈有两个:第一是能承接晶圆级系统高功率密度的机房资源并不多,所以它在文章里反复强调"功率和机柜密度";第二是全球推理需求分散在各地,低延迟和数据本地化要求推理节点靠近用户。解决第一个瓶颈的是高密度托管运营商和背后的液冷、配电供应商(Vertiv、Schneider Electric 这一层),解决第二个的是愿意在新兴市场先建好电力和园区的开发商,比如 Scala 本身。700MW 里 75% 放在美国以外,也和[之前 Cerebras 营收与微软合同](2026-11-12-surging-ai-chip-revenue-and-microsoft-deal-boost-cerebras-systems-stock-by-17.md)那篇呼应:它的增长越来越依赖海外容量落地,执行风险也随之分散到多个国家的电网和审批上。从板块看,这条主要利好 AI 板块,因为非 Nvidia 的推理架构有了真实的海外部署和容量;其次利好能源板块,因为巴西的可再生能源占比较高,高密度推理园区会进一步拉动当地电力和配电需求。

现在 32.5MW 的规模在全球 AI 基建里还不大,也不知道具体上线时间。值得关注的是 Cerebras 那 700MW 到 2027 年底能兑现多少,以及"每兆瓦五倍 token"这个说法能不能被第三方基准证实——如果能,高密度推理会成为托管运营商新的定价依据。
