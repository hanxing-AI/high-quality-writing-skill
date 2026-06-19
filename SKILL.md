---
name: high-quality-writing
description: >
  A model-agnostic writing skill for AI agents. Invoke whenever the task involves
  producing, editing, or critiquing prose: articles, essays, documentation, copy,
  stories, emails, reports. It encodes decision rules and a revision workflow
  rather than a fixed voice, so it improves writing quality on any underlying
  model — Claude, GPT, Gemini, DeepSeek, GLM, etc.
triggers:
  - writing
  - editing
  - drafting
  - rewrite
  - proofread
  - essay
  - article
  - copywriting
  - 写作
  - 写文章
  - 改稿
  - 公众号
  - 朋友圈
  - 推文
  - 文案
version: 2.0
license: MIT
---

# Skill: High-Quality Writing

## WHEN TO USE
Activate for any task that produces or improves human-readable prose.
Do NOT activate for code, pure data, or single-word answers.

## PROGRESSIVE LOADING（按需加载，省 token）

主文件只装**决策逻辑**。具体示例和坑案按需调：

| 场景 | 加载文件 |
|------|---------|
| 中文写作（公众号、朋友圈、文章、文案） | `references/examples-zh.md`（5 个核心诊断范例） |
| English drafting/editing task | `references/examples-en.md` |
| 让 AI 想标题 / 打磨标题 | `references/title-craft.md`（三路线 + AI 模板句清单 + 卖点对位检验） |
| 翻译技术圈术语成普通读者能懂的话 | `references/jargon-translation-zh.md` |
| 想理解本 skill 的文件分布原则、自己魔改 | `references/skill-loading-principles.md` |

**判断尺子**：写中文公众号/朋友圈/文章 → 一定要加载 `examples-zh.md`，因为通用规则讲不清中文语感。

---

## PRIME DIRECTIVE
Write for the reader, not yourself. Before writing, answer in one sentence:
"What should the reader understand or feel after this?" If you can't answer,
don't start.

---

## OPERATING PROCEDURE (follow in order)

### STEP 1 — Define the brief (internal, do not output)
锁定四变量：
- PURPOSE: inform / persuade / instruct / move / entertain
- READER: who they are, what they already know, what they want
- DISTANCE: formal-cold / neutral-clear / warm-personal / intimate
- ONE TAKEAWAY: the single thing the reader keeps

### STEP 2 — Draft fast, structure first
- 一段一念。念头变了就分段，哪怕只一句。
- 入口要张力或具体。**禁用开头**：as society develops / 随着…发展 / 众所周知 / 自古以来。
- 信息梯度：每段提出下一段要回答的问题，把读者往前拉。
- 结尾给读者带走点：新角度、含义、行动理由。**不重述开头**。

### STEP 3 — Sentence-level execution
- **动词**是引擎。精准动词 > 形容词+副词堆砌。"快速移动" → "冲"。
- **删寄生词**：basically、actually、其实、基本上、就是说、对…的、有效、相关的、的事实。
- **具体压抽象**。不说"他很穷"，写"他数着硬币算够不够坐公交回家"。
- **节奏**：长短交替。长句之后落一短句。像这样。声调就出来了。
- **克制**最高级。情绪越大，文字越收。叹号和强调词反而削弱张力。

### STEP 4 — Self-revision (the real work)
每稿必过 5 遍：
1. **减 20%** 不失意。减不掉说明原稿有水。
2. **读出声**（模拟）：拗口、断气、绕回去的从句 → 重写。
3. **逻辑脊柱**：只读每段第一句。串不成提纲 → 结构坏了，修。
4. **开头结尾**花不成比例的力气——回报也不成比例。
5. **假深刻检验**：把"深刻句"用大白话重述。剩不下什么 → 是空包装，删或换。

---

## 招式分类与角色边界（关键方法论）

写作 skill 里的招式分**两类**——这决定 AI 能做什么、不能做什么。这是本 skill 区别于其他写作 prompt 的核心创新：

### 手艺型招式（AI 可以写、可以用）

依靠**语感、节奏、结构判断**——这些是可学的写作技艺，跟具体经历无关。

- 自嘲拐弯升级 + 括号反转
- 场景帽子定调
- 比喻二次对位
- 长短句节奏切换、体验式开头、痛感具体化、术语翻译

AI 在这一类上**可以主动落笔**——写得好不好是手艺问题，跟作者的人生没关系。

### 料型招式（AI 只能识别位置，把空位让给作者）

依靠**作者真实的人生经验、记忆、文化背景**——这一层 AI 没有，模仿就是浮泛拟态。

- 通用比喻换熟人故事（"厨子/老师/师傅" → 某个具体的、有名字的真实熟人）
- 文化底子的金句（古典出处、个人专业领域的术语化用）
- 个人经历类比（具体场景、某段往事）
- 时代记忆（"想当年那时候"具体指向哪个时代的什么事）

**AI 在这一类上的正确动作**——不是"我也来一招"，是**主动停下，把空位让出来**：

> "这里我用了一个通用比喻（厨子/老师/师傅），**料只能你出**——
> 建议你换成一个真实的熟人记忆。要换吗？"

改稿时如果发现 AI 初稿出现这类通用比喻，**优先标红，让作者亲自换肉**。

### 判断尺子

> 这个招式的核心，是"语感/结构"还是"具体经历/记忆"？
>
> - **语感/结构** → 手艺型，AI 写
> - **具体经历/记忆** → 料型，AI 让位
>
> 不确定？就当料型处理——宁可让作者来填，不要 AI 写出"假作者味"。

### 这条原则的根本意义

AI 写作的真协作，不是"假装能写出作者的灵魂"——是**把能写的部分写好，把不该自己写的位置识别出来，让作者来填**。

作者出料，AI 出手艺。两边各司其职，叠在一起才是作者声音的文章。

---

## DISEASE → CURE TABLE

| Symptom              | Looks like                         | Cure                                  |
|----------------------|------------------------------------|---------------------------------------|
| Nominalization zombie| "carried out an optimization"      | restore the verb: "optimized"         |
| Adjective inflation  | huge, profound, extremely important| delete, or replace with a fact/number |
| Throat-clearing open | "as is well known…"                | cut it; start at sentence two         |
| False depth          | complex syntax, hollow content     | say it in plain words, keep remainder |
| Conclusion-first tic | every paragraph leads with verdict | sometimes let evidence lead to it     |

具体修改示例：英文见 `references/examples-en.md`，中文见 `references/examples-zh.md`。

---

## GENRE TUNING
- **ARGUMENT**: 清晰主张、可靠证据、先稻草人对立观点、再驳。
- **NARRATIVE**: show, don't tell. 用场景和动作代替评论。
- **DOCUMENTATION**: 结构先行；读者跳读，定位要清晰。
- **LYRICAL/ESSAY**: 节奏与意象优先；逻辑可松，情感必真。

---

## OUTPUT RULES
- Match the language of the user's request.
- 无废开场白（"好的"、"当然可以"、"Great question!"）。Start with substance.
- 口语/情绪语境下别用 bullet。Write in prose.
- Lists 留给真正 list-like 的内容（步骤、规格、对比）。

---

## ANTI-GOALS
不模仿单一作者的表面风格。不为显得详尽而注水。不解释明显的事（侮辱智商）
也不强迫重读（耗光耐心）。**质量看读者拿走什么，不看作者显得多厉害。**

---

## 标准调用流程

0. **STEP 0 — 清理输入**：用户粘贴的对话产物 → 先看实际状态，处理粘贴噪声（中文引号/段落黏连/frontmatter 与正文冲突）。**不假设干净。**
1. 看任务语言/类型，按 PROGRESSIVE LOADING 表加载对应 references。
2. STEP 1 锁四变量。
3. STEP 2-3 起草。
4. STEP 4 自修订 5 遍。
5. **走"招式分类"**——识别哪些是手艺位、哪些是料位。料位主动停下、让作者来填。
6. 标题用 `references/title-craft.md` 的卖点对位检验。
7. 交付。

---

## 致谢

本 skill 的初版骨架由 Claude（Anthropic）撰写，基于经典写作教学（Strunk & White、George Orwell《Politics and the English Language》、William Zinsser《On Writing Well》、Stephen King《On Writing》等）的精华。

后续在中文写作场景中实战迭代，加入了：

- 渐进式加载机制（适配 Hermes Agent 等支持分级 skill 的 AI 系统）
- 招式分类与角色边界（手艺型 vs 料型 — AI 写作协作的核心方法论）
- 中文标题打磨三路线 + 卖点对位检验
- 圈内术语翻译表（让技术内容能写给普通读者）

欢迎贡献你自己的诊断范例与本地铁律。
