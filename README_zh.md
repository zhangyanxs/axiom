**[English](./README.md)** | **中文**

# Axiom — 第一性原理拆解器

**把任何问题强制剥离到"不可再拆的最小真相单元"，再从那里重建。**

Axiom 是一个 AI 智能体技能（Agentic Skill），用于对任何决策或信念进行严格的第一性原理思考。不同于泛泛的"深入思考"提示词，Axiom 引入了结构化的 5 阶段流程，包含**假设性质强制分类**（事实/惯例/信念/利益驱动）、**脆弱性×影响力风险评分**，以及**反谄媚硬约束**——阻止 AI 简单地附和你的观点。

> Strip any question down to its irreducible truths, then rebuild from there.
> This is not framework fill-in-the-blank — it is assumption prosecution.

## 和现有竞品的核心差异

| 现有工具 | Axiom |
|---------|-------|
| 套模板："问题→假设列表→重建" | **强制分类**每个假设的性质 — 不同类型需要不同的质疑策略 |
| 全英文示例（SpaceX、微服务架构） | **中英双语**：中文+英文场景，含文化本地化的假设挖掘清单 |
| 输出一堆假设，没有优先级 | **风险矩阵**：脆弱性×影响力评分 → "最危险假设 Top 3" |
| AI 倾向于认同用户的原始结论 | **反谄媚规则**：硬约束阻止奉承，强制进行真正的智力挑战 |

## 拆解流程 — 5 阶段

```
┌─────────────────────────────────────────────────────────────────┐
│  阶段 1：问题澄清                                                │
│  确认问题本身没有被误定义                                          │
├─────────────────────────────────────────────────────────────────┤
│  阶段 2：假设挖掘                                                │
│  系统性挖掘 8-12 个隐含假设，分三个深度层                           │
├─────────────────────────────────────────────────────────────────┤
│  阶段 3：假设分类                                                │
│  🔵 物理事实  🟡 历史惯例  🔴 主观信念  ⚫ 利益驱动               │
├─────────────────────────────────────────────────────────────────┤
│  阶段 4：优先级排序                                              │
│  脆弱性 (1-5) × 影响力 (1-5) → 最危险 Top 3                     │
├─────────────────────────────────────────────────────────────────┤
│  阶段 5：重建                                                    │
│  从验证过的前提重建结论 → 展示认知位移                              │
└─────────────────────────────────────────────────────────────────┘
```

## 安装

选择你的 AI 工具，一条命令即可安装。所有方式都会将技能克隆到工具对应的技能目录。

### Claude Code

```bash
# 项目级别（推荐）
git clone https://github.com/zhangyanxs/axiom.git .claude/skills/axiom

# 或全局安装（所有项目可用）
git clone https://github.com/zhangyanxs/axiom.git ~/.claude/skills/axiom
```

安装后在 Claude Code 中输入 `/axiom`，或直接说"帮我用第一性原理分析一下"。

### Cursor

```bash
# 项目级别
git clone https://github.com/zhangyanxs/axiom.git .cursor/skills/axiom
```

也可以通过 **设置 → Rules → Add Rule → Remote Rule (GitHub)** 粘贴仓库 URL。

### Gemini CLI / Antigravity

```bash
git clone https://github.com/zhangyanxs/axiom.git ~/.gemini/antigravity/skills/axiom
```

安装后说 `Use @axiom to analyze my decision` 即可触发。

### Codex CLI

```bash
git clone https://github.com/zhangyanxs/axiom.git .agents/skills/axiom
```

### Kiro

```bash
git clone https://github.com/zhangyanxs/axiom.git ~/.kiro/skills/axiom
```

### OpenCode / 其他 Agent

```bash
# 克隆到你的 Agent 读取技能的任意路径
git clone https://github.com/zhangyanxs/axiom.git /your/skills/path/axiom
```

### 手动安装（任意 LLM）

直接将 [`SKILL.md`](./SKILL.md) 的内容复制到你的 AI 系统提示词或自定义指令中，无需安装。

---

### 触发词

安装完成后，用自然语言触发即可：

**中文触发词：**
> 第一性原理 / 帮我想清楚 / 拆解一下 / 从底层分析 / 底层逻辑 / 这个假设对吗 / axiom

**英文触发词：**
> first principles / break it down / question my assumptions / think from scratch / audit my reasoning / axiom

## 示例输出

**用户：** "我觉得我应该辞职去创业，帮我第一性原理分析一下"

**Axiom 阶段4 输出（节选）：**

```
🔴 A4（脆弱性4 × 影响力5 = 20）
   "我的想法有足够的市场需求"
   → 你有没有付费用户或真实验证过需求？

🔴 A2（脆弱性3 × 影响力5 = 15）
   "我有足够的能力独立做成一件事"
   → 你独立做成过什么事，规模多大？

🟡 A5（脆弱性4 × 影响力3 = 12）
   "失败了可以重来（风险可控）"
   → 具体的"可以重来"是什么意思？
   → 年龄/负债/家庭在你的情况下成本是多少？
```

## 文件结构

```
axiom/
├── SKILL.md                          # 主入口文件
├── references/
│   ├── scenarios.md                  # 8 类场景挖掘清单（中文4 + 英文4）
│   └── assumption-types.md           # 假设分类手册
├── examples/
│   ├── walkthrough-zh.md             # 中文完整示例（辞职创业）
│   └── walkthrough-en.md             # 英文完整示例（辍学加入创业公司）
├── README.md                         # 英文说明
└── README_zh.md                      # 中文说明（本文件）
```

## 覆盖场景

| # | 中文场景 | English Scenario |
|---|---------|-----------------|
| 1 | 职业决策（换工作、创业方向） | Career Decisions (pivot, promotion) |
| 2 | 产品方向验证（新功能、转型） | Business & Product Validation |
| 3 | 消费选择（买房、投资） | Financial & Life Decisions |
| 4 | 认知信念质疑（价值观、方法论） | Belief & Worldview Audit |

每个场景包含 10-15 个文化本地化的"高频隐藏假设"和定制化的挖掘提问。

## 反谄媚规则

Axiom 包含硬约束规则，防止 AI 成为附和者：

- 🚫 拆解阶段禁止认同用户的原始结论
- 🚫 禁止用"这是个好问题"等奉承话开头
- 🚫 重建阶段如果结论和原来完全一致，必须说明为什么拆解没有带来偏移
- ✅ 阶段4必须输出至少一个用户可能不喜欢听的假设
- ✅ 面对用户反驳时，必须像 devil's advocate 一样坚持，直到用户提供真实证据

## 兼容性

适用于任何支持 `SKILL.md` 或自定义指令的 AI 编码助手和聊天界面：

- Claude Code / Claude.ai
- Gemini CLI / Antigravity
- Cursor
- Codex CLI
- OpenCode
- GitHub Copilot
- 任何 LLM 聊天工具（将 SKILL.md 粘贴为系统提示词）

## 参与贡献

欢迎贡献！以下方向特别有价值：

- 新增场景挖掘清单（如：育儿决策、健康选择、学术方向）
- 更多语言的完整示例文档
- 分类系统的边界案例补充
- 特定 AI 工具的集成指南

## 许可证

MIT

---

**灵感来源：** Elon Musk 的第一性原理思维、Charlie Munger 的多元思维模型，以及一个关键观察 — 大多数"第一性原理"工具停留在列出假设，却从不真正**审判**假设。
