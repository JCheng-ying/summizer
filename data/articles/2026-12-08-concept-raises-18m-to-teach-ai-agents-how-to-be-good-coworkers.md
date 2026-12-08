# Concept raises $18M to teach AI agents how to be good coworkers
https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/

这篇文章背后的命题是企业 AI 目前最尴尬的一个落差：模型已经聪明到可以去啃百年数学难题，但放进公司里当一个"同事"却经常不好用。如果这个落差的根源不在智力而在"对组织的理解"，那么企业 Agent 的下一轮竞争就不只是比谁的底座模型更强，而是比谁能把公司的使命、目标、角色边界这些上下文真正灌进 Agent 里。

文章指出，Concept 这家自称"applied AI research company"的初创公司周二结束隐身，拿到 1800 万美元种子轮，由 Andreessen Horowitz 领投，Abstract、Definition、Conviction 跟投，Ramp 的两位联合创始人 Eric Glyman 和 Karim Atiyeh 以天使身份参与。它上来就带着一个可用产品 Operator，定位是"替代一个人类员工"的 AI Agent,目前已经部署在一些早期创业公司里，文章点名的是机器人数据公司 Mecka。这笔钱的主要用途是扩大客户覆盖。

Operator 和主流 Agent 最大的不同在于它反其道而行：别人追求即插即用，它要求一套完整的入职流程。CEO 兼联合创始人 TK Kong 的说法是"像招一个新人一样 onboard 它"——第一给它一个使命，第二给它一份岗位描述，第三给它工具和权限，第四告诉它入职第一周要拿到哪些成果。文章认为，Concept 的核心方法是"企业对齐"(corporate alignment):把对齐训练的那套工具用来让 Agent 理解一家具体的公司，而它判断当前这一代企业 Agent 失败的主要原因，恰恰就是缺少这种技能和上下文。具体做法有两层：一是预训练阶段刻意强化沟通能力，把沟通当成当代模型的一个关键能力缺口；二是在 harness 层面设计成能捕捉细微反馈、记住很多 Agent 会漏掉的小细节。文章最后也很克制地说，任何企业 Agent 产品最终都要看用户实际表现来证明。

个人看法：这篇和之前那篇《Even the best AI agents struggle with everyday life》([链接](2026-11-24-even-the-best-ai-agents-struggle-with-everyday-life.md))其实在讲同一个瓶颈的两面——Agent 在真实环境里失败，往往不是因为推理不够，而是因为缺少上下文、记不住约束、理解不了"这件事在这个场景里算不算做好"。这也和之前讨论 Stroop Test 那篇的逻辑一脉相承：Transformer 的注意力不等于人类的执行控制，长期保持目标需要在模型外面加 Memory、Planner 这一层。目前来看解决这个瓶颈大概有三种路线：1.在模型外面做 Agent 框架和编排层，比如 LangChain([链接](2026-11-13-ai-agent-startup-langchain-hits-3b-valuation.md))这类；2.做独立的记忆层/上下文层，比如 Mem0、Letta、Zep,以及 Salesforce 给 Agent 加集体记忆([链接](2026-12-03-salesforce-gives-ai-agents-identities-of-their-own-and-a-collective-memory.md))这类；3.像 Concept 这样回到训练层，把"理解组织"做成模型本身的能力。第三条最重，也最难被验证，1800 万种子轮放在今天动辄几亿的 AI 融资里不算大，更像是 a16z 对一个新训练范式的期权。

投资角度，先找瓶颈：企业 Agent 当下卡住的不是算力，也不是模型智商，而是"可靠地在一个具体组织里完成工作"的能力，这个瓶颈在 AI 板块内部更偏软件层和数据层。受益的层次会是：第一层仍然是底座算力，无论哪条路线胜出，onboarding 式的长期上下文、持续记忆都意味着更长的推理上下文和更多推理调用，NVIDIA、AMD 以及云厂商仍是确定性受益方；第二层是真正持有企业上下文的系统，也就是 Salesforce、ServiceNow、Workday、Microsoft 这类掌握组织结构、岗位、权限数据的平台，Agent 要"像新人一样入职"，入职材料大概率要从这些系统里拿；第三层才是 Concept 这样的应用层/训练层创业公司，风险最高，目前也只是一级市场标的。总体对 AI板块偏正面但力度有限，主要是佐证"企业 Agent 落地难"正在吸引资本用新方法去解，而不是证明问题已经被解决。另外值得一提的是它的早期客户是机器人数据公司 Mecka,说明机器人创业公司本身也在用 Agent 替代运营岗位，但这和机器人板块的直接关系很弱，不单独算信号。

现在还早，Operator 有没有真的比即插即用的 Agent 更好用，只能等客户数据。值得关注的是 Concept 后续会不会披露可量化的留存或替代岗位数据，以及大平台会不会也开始推出类似"Agent 入职流程"的产品形态——如果后者出现，说明这个方向被认可，但初创公司的护城河反而会变薄。
