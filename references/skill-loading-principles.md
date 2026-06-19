# Skill Loading Principles（skill 文件分布的第一性原则）

> 这是给"想魔改本 skill 的你"看的。
> 如果你的 AI agent 系统支持分级 skill 加载（如 Hermes Agent、某些 Claude/MCP 设置），按这套原则维护本 skill 就不会越扩越胖。

## 三级渐进加载

不同 AI agent 系统的 skill 加载机制略有差异，但通常有这三级：

| 级别 | 触发 | 内容 | 成本 |
|---|---|---|---|
| **Level 0**：索引层 | 每次会话开启自动加载 | 所有 skill 的 `name` + `description`（YAML frontmatter） | 全库共固定 token 预算 |
| **Level 1**：主文件 | 用户/AI 主动调用本 skill | 整个 SKILL.md 全文 | 看主文件长度，全塞入上下文 |
| **Level 2**：支持文件 | AI 根据需要加载 references | 指定 references/templates/scripts 文件 | 按需加载 |

## 核心约束

1. **主文件没有节流**——一旦 skill 被调用，整个 SKILL.md 全塞。所以主文件越胖，每次调用越贵。
2. **description 是入口**——Level 0 阶段 LLM 只看到这一行，决定要不要 Level 1 加载。description 写糟，主文件再好也无人问津。
3. **references 是仓库**——可以放任意多内容，只在被精确点名时才进上下文。

## 推论：本 skill 的文件分布原则

**主文件 SKILL.md 必须包含的（每次都用得到）**：

- 触发条件 / Decision tree（什么时候用这个 skill）
- 4 步通用流程（核心方法论骨架）
- Disease → Cure 表（高频查阅的诊断字典）
- 招式分类与角色边界（决定 AI 该不该出手）
- HOW TO USE 简明版

**references/ 应承载的（按需调用）**：

- `examples-en.md` / `examples-zh.md`——按语言切换
- `title-craft.md`——只在标题环节用
- `jargon-translation-zh.md`——只在技术术语翻译时用
- 你自己的真实改稿样本（建议你自己加一份 `my-revisions.md`，逐渐积累）

## 主文件膨胀的判断尺子

**红线信号**：

- 主文件超过 15k 字符 → 优先把范例移到 references
- 同类内容（如多个英文范例）超过 3 个 → 第 4 个起进 references
- 内容只在某种特定场景用得上（语言切换、特殊体裁） → 直接进 references

**保留信号**：

- 该内容是其他规则的**判定依据**，必须留主文件
- 该内容是**必查清单**（5 步流程、铁律列表）
- 删了之后下游逻辑断链

## 反模式

- ❌ 把所有学到的东西都加到主文件——会把 SKILL.md 撑爆
- ❌ 每次加新范例就堆进主文件——5 个够用，第 6 个起进 references
- ❌ 用 references 装"以后可能用得到"的速记——references 应该有明确触发条件
- ❌ 删主文件内容时不留指针——主文件应保留一行"详见 references/X.md"让下游知道仓库存在

## 给二次开发者的建议

如果你想把这个 skill 适配到自己的写作场景：

1. **保留主文件骨架**——5 步流程 + 招式分类是核心，别动
2. **加你自己的"本地铁律"**——你的写作环境里有什么必守规则？写自己的语言禁区、自己的视角约定
3. **建你自己的真实改稿样本库**（references/my-revisions.md）——通用范例讲不清你自己的语感，活字典才行
4. **每次踩坑都回流**——改稿后觉得"这个修法以后还用得上"，立即追加到对应 references

你最终用的 skill，应该是**通用骨架 + 你的私货**。
