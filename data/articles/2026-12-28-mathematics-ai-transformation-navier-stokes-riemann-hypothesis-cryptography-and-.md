# Mathematics’ AI Transformation: Navier-Stokes, Riemann Hypothesis, Cryptography and More
https://www.deeplearning.ai/the-batch/mathematics-ai-transformation-navier-stokes-riemann-hypothesis-cryptography-and-more/

这篇 The Batch 的年终回顾讲的是数学,但背后的命题更大:当 AI 产出结论的速度超过人类理解结论的速度,科研的稀缺资源就会从"发现"转移到"理解和验证"。数学只是最先走到这一步的学科,因为它不需要做实验,密码学和生命科学正在以不同的方式感受到同样的冲击。

文章指出,传统上一个证明的诞生是一段看得懂的思考过程,数学家观察规律、检验假设、建立理论,最后得到答案;AI 参与之后顺序反了过来,先有证明,再由研究者去逆向拆解它的深层结构和用途。文章列举了今年的几个节点。6 月,《纽约时报》报道了一支数学家团队花数年形式化一个证明,结果被 AI 抢先。OpenAI 在 GitHub 上一次放出 722 篇包含完整或部分证明的论文,批评者称之为"数学末日"(mathocalypse),随后公司向 Simons Foundation 的一个项目出资 500 万美元,支持研究者在这些结果上继续工作。下半年,Anthropic 技术人员 Levent Alpöge 和纽约大学的 Tristan Buckmaster 发布了一份 AI 辅助证明,声称无外力的 Navier-Stokes 方程会在有限时间内爆破;不久之后 Alpöge 又宣布了黎曼猜想的证明。

这里需要分清"宣布"和"确认"。文章对 Navier-Stokes 的措辞是"声称解决,尚未经独立验证",对黎曼猜想则说,包括 Alpöge 本人在内,目前没有人能解释这些证明意味着什么。[11 月黎曼猜想那篇](2026-11-21-ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too.md) 提到,当时多位参与讨论的数学家确认黎曼猜想的 Lean 形式化版本可以编译。两件事并不矛盾:编译通过说明推理步骤被机器检查过,但命题的形式化陈述是否准确、证明背后的思想是什么,仍然要靠人来回答。

学界的反应也在分化。文章提到,一批学者成立了 The Association for Human Mathematics,成员超过 1300 人,拒绝与 AI 公司合作,并承诺限制在工作中使用 AI,其中 650 多人加入了完全不用 AI 的小组。另一边,陶哲轩 12 月在国会小组委员会上把这场变化称为"不亚于一场新的工业革命"。文章认为,目前仍然没有解决的是 AI 辅助研究该怎么署名,以及对 AI 结果的人类解读该怎么奖励,奖项和经费可能需要向监督 AI 和逆向解读倾斜。

文章把同样的逻辑延伸到两个领域。第一是生命科学,Anthropic 12 月发布的 Claude Conjectures 从数万条候选中筛出几百条,并提供最高 1 亿美元资助科学家做实验验证,但文章强调生命科学有一个数学没有的瓶颈,就是湿实验。第二是密码学,NSA 和前沿 AI 实验室 12 月警告企业需要更紧迫地迁移到后量子系统,因为 AI 有可能攻破用来保护数字系统的数学难题。

个人看法:把这几件事放在一起,我觉得可以按"验证一个结论要花多少钱"来给学科分类:1.数学和软件,验证可以交给机器,AI 产出最快,瓶颈落在人的理解上;2.密码学,这里最特别,找到一个弱点就足以改变风险判断,而防守方要更换整个系统,攻守的成本完全不对称;3.生物、材料和化学,验证必须落到物理世界,瓶颈是实验产能。这和 [Claude Conjectures 那篇](2026-12-17-anthropic-launches-claude-conjectures-biology-catalog-with-up-to-100m-in-grants.md) 的判断一致,假设生成越便宜,验证环节就越值钱。OpenAI 出资 500 万美元、Anthropic 出资最高 1 亿美元,虽然规模差得很远,但做的是同一件事,都是模型公司掏钱补验证和理解这一环。

投资角度也从这个瓶颈出发。第一层是前沿模型和支撑它们的算力,长时间运行的 agent 做证明、搜索候选,消耗的是真实的推理算力,这利好 AI板块的基础设施部分;不过数学成果本身很难直接变成收入,更多是能力展示,对 Anthropic 和 OpenAI 的估值叙事有帮助,对短期业绩帮助有限。第二层是形式化验证,Lean 这类工具目前没有直接的上市标的,较近的延伸是 Synopsys、Cadence 所在的芯片设计验证。第三层是后量子迁移,Cloudflare 这样能替大量客户统一升级的基础设施方,以及 Thales、NXP、Infineon 这类做密钥管理和安全芯片的公司,面对的是有时间压力的真实预算。

因此这篇对 AI板块是偏利好,机制是科研推理需求和能力叙事,但要扣掉学界抵制以及安全限制带来的摩擦,[NSA 要求 AI 实验室暂停加密研究](2026-12-06-nsa-told-ai-labs-to-halt-ai-enabled-encryption-research-as-it-mulls-tighter-rest.md) 就是这种限制的例子。对量子计算板块,利好集中在后量子密码和量子安全这一支,推动力来自 AI 对现有密码的威胁,而不是量子硬件有了突破,两者不能混为一谈。另外也不能把警告读成密码已经失守,[OpenAI 和 Anthropic 本月的联合声明](2026-12-05-openai-and-anthropic-say-newfound-cryptography-vulnerabilities-aren-t-an-immedia.md) 说的是这些弱点并非直接威胁。生命科学部分没有涉及衰老,所以不挂长寿生物医药板块。

现在下结论还太早,两个千禧年难题的证明都还在等待数学界消化。但值得关注的是 Navier-Stokes 证明能否通过独立验证,以及有没有人能从这些机器证明里提炼出可以复用的新方法。后者如果发生,AI 对科学的贡献才算从给出答案走到了增进理解。
