# High-Quality Writing Skill

一套给 AI agent 用的写作 skill。任何支持 skill / system prompt / custom instruction 的 AI 系统都能装——Claude、ChatGPT、Gemini、DeepSeek、Hermes Agent、Cursor、自定义 GPT，都通用。

它不教 AI "写得像某个人"，而是教 AI **怎么诊断病、怎么开药**——把写作降到决策层。任何底座模型，加载了它之后，写出的稿子明显不一样。

## 它解决什么问题

你应该见过 AI 写的这种稿：

> "随着社会的不断发展，时间管理已经成为现代人越来越重要的一项核心能力……"

废话开头、形容词通胀、名词化僵尸、强行升华。这不是模型不够强——是模型没拿到**写作的诊断框架**。

本 skill 把好写作的判断标准翻译成 AI 能执行的步骤：

- **5 步操作流程** — 定 brief → 起草 → 句级执行 → 自修订 → 招式分类把关
- **诊断字典** — Nominalization zombie、形容词通胀、清嗓子开头、假深刻……每种症状一种修法
- **招式分类** — 哪些招 AI 该自己写（手艺型），哪些该停下让作者来填（料型）。这是本 skill 区别于其他写作 prompt 的核心创新。
- **渐进式加载** — 主文件只装决策逻辑，具体范例按需调，省 token

## 怎么装

### 用 Claude（Projects / Custom Instructions）

把 `SKILL.md` 整个粘到 Project 的 Custom Instructions 里。需要用到 references 的时候（比如让它打磨标题），把对应 references/*.md 也粘进去，或单独提供给 Claude 让它读。

### 用 ChatGPT（Custom GPT）

在 GPT 的 Instructions 里粘 `SKILL.md`，把 references/ 里的文件作为 Knowledge files 上传。

### 用 Cursor / Cline / 其他 AI IDE

放到 `.cursorrules` 或 `.cline_custom_instructions.md` 之类的项目根文件，AI 会自动读。

### 用 Hermes Agent

```bash
mkdir -p ~/.hermes/skills/writing/high-quality-writing
cd ~/.hermes/skills/writing/high-quality-writing
git clone https://github.com/hanxing-AI/high-quality-writing-skill.git .
```

或者直接 fork 这个仓库到你自己的 skills 目录，按需修改。

### 用 OpenAI Assistants API / 任何支持 system prompt 的工具

`SKILL.md` 就是 system prompt 的一部分。读取 references/*.md 时按工具的文件加载方式来。

## 文件结构

```
high-quality-writing-skill/
├── SKILL.md                          ← 主文件（每次必加载）
├── README.md                          ← 你正在看的这个
├── LICENSE                            ← MIT
└── references/                        ← 按需加载
    ├── examples-en.md                 ← 5 个英文诊断范例
    ├── examples-zh.md                 ← 5 个中文诊断范例
    ├── title-craft.md                 ← 标题打磨方法论
    ├── jargon-translation-zh.md       ← 圈内术语翻人话对照表
    └── skill-loading-principles.md    ← 想魔改本 skill 的人看这个
```

## 致谢

本 skill 的初版骨架由 Claude（Anthropic）撰写，糅合了经典写作教学的精华——Strunk & White《The Elements of Style》、George Orwell《Politics and the English Language》、William Zinsser《On Writing Well》、Stephen King《On Writing》。

后续在中文公众号写作场景中实战迭代，加入了：
- 渐进式加载机制
- 招式分类与角色边界（手艺型 vs 料型）
- 中文标题打磨三路线 + 卖点对位检验
- 圈内术语翻译表

## 二次开发欢迎

这个 skill 设计成**通用骨架 + 你的私货**。你应该：

1. 保留主文件 5 步流程和招式分类
2. 加你自己的"本地铁律"——你的写作环境里有什么必守规则？
3. 建你自己的真实改稿样本库（在 references/ 下加一个 `my-revisions.md`）
4. 每次踩坑都回流——觉得这个修法以后还用得上，立即追加到对应 references

详见 `references/skill-loading-principles.md`。

## License

MIT — 随便用、改、商用、闭源衍生都行，标个出处就行。

## 反馈

发现 skill 有 bug、有更好的诊断范例、想加新的"症状-治法"对——欢迎 issue 或 PR。
