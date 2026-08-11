# Matt Pocock Skills — 项目全景梳理

## 一、项目定位

这是 **Matt Pocock**（Total TypeScript 创始人）维护的一套 **AI 编程代理技能集**，核心理念是"为真正的工程师服务，而非 vibe coding（随性编码）"。它针对 AI 辅助开发中的 **四大失败模式** 提供系统性解决方案：

| 失败模式 | 对应技能 | 解决思路 |
|---------|---------|---------|
| ① 理解错位 — 代理没做你想要的 | `grill-me` / `grill-with-docs` | 盘问式对话，在动手前对齐理解 |
| ② 过度啰嗦 — 代理不懂项目术语 | `grill-with-docs` + `domain-modeling` | 建立共享语言（CONTEXT.md + ADR） |
| ③ 代码跑不通 — 缺乏反馈循环 | `tdd` / `diagnosing-bugs` | 红-绿-重构循环 + 纪律化调试 |
| ④ 架构腐化 — 造了一个"泥球" | `improve-codebase-architecture` / `codebase-design` | 深模块设计，定期架构扫描 |

## 二、仓库结构总览

本项目包含**两个技能源**：原始技能库 `skills/` 和 Qoder 原生插件 `mattpocock-skills/`。

```
d:\work\code\1\skills\
├── skills/                          # ← 原始技能库（source of truth）
│   ├── engineering/                 #    工程类（14 个目录，12 已发布 + 2 未发布）
│   ├── productivity/                #    生产力类（5 个目录，全部已发布）
│   ├── misc/                        #    偶尔使用（4 个，仅在 README 中列出）
│   ├── in-progress/                 #    开发中（5 个，未发布）
│   ├── personal/                    #    个人专用（2 个，未发布）
│   └── deprecated/                  #    已废弃（4 个）
│
├── mattpocock-skills/               # ← Qoder 原生插件版本（22 项技能）
│   ├── .qoder-plugin/plugin.json    #    Qoder 插件清单
│   ├── plugin.json                  #    Marketplace 注册元数据（marketplaceName: qoder-bundler）
│   ├── skills/                      #    22 个技能副本（适配 Qoder frontmatter 格式）
│   └── assets/avatar.svg            #    插件图标
│
├── .claude-plugin/                  # ← Claude Code 插件配置
│   └── plugin.json                  #    插件清单（17 项技能路径）
│
├── docs/                            # ← 项目级文档
│   ├── invocation.md                #    用户调用 vs 模型调用的权威定义
│   └── adr/                         #    架构决策记录
│       └── 0001-explicit-setup-pointer-only-for-hard-dependencies.md
│
├── .changeset/                      # ← 版本管理（@changesets/cli）
│   ├── config.json
│   └── README.md
├── .github/workflows/release.yml    # ← CI/CD 发布流程
├── scripts/                         # ← 开发脚本
│   ├── link-skills.sh               #    将技能符号链接到 ~/.claude/skills 等
│   └── list-skills.sh               #    列出所有 SKILL.md
│
├── .out-of-scope/                   # ← 已拒绝功能的知识库（3 个文件）
│
├── CLAUDE.md                        # ← 代理工作指南（核心约束文件）
├── CONTEXT.md                       # ← 领域模型 / 共享语言词汇表
├── README.md                        #    英文 README（技能索引）
├── README.zh-CN.md                  #    中文 README
├── CHANGELOG.md                     #    变更日志
├── LICENSE                          #    MIT
└── package.json                     #    npm 包定义（v1.0.1）
```

## 三、技能分类体系

### 3.1 核心设计轴：调用方式二分法

每个 `SKILL.md` 通过 YAML frontmatter 中的一个字段分为两类（定义见 [docs/invocation.md](docs/invocation.md)）：

```
用户调用型 (User-invoked)
│  frontmatter: disable-model-invocation: true
│  只有人类键入 /name 才触发
│  description 面向人类（一句话摘要，无触发短语）
│  职责：编排流程入口
│
└── 可调用模型调用型，但绝不调用另一个用户调用型

模型调用型 (Model-invoked)
   frontmatter: 无 disable-model-invocation 字段
   人类可键入，代理也可在任务匹配时自动取用
   description 面向代理（含丰富触发短语）
   职责：承载可复用的"纪律"
```

**核心规则**：user-invoked 可以调用 model-invoked，但**永远不能调用另一个 user-invoked**。原因：如果一个 user-invoked 技能能被另一个技能调用，它就不再是"只有人才能触发"的了。这实现了**控制权的清晰分离**——用户调用技能是"门控"，模型调用技能是"能力"。

### 3.2 原始技能库完整清单

#### engineering/（14 个目录）

| 技能 | 调用方式 | 发布状态 | 一句话说明 |
|------|---------|---------|-----------|
| `ask-matt` | 用户 | 已发布 | 技能路由器 — 根据情况推荐该用哪个技能/流程 |
| `grill-with-docs` | 用户 | 已发布 | 盘问式访谈 + 就地构建领域模型（CONTEXT.md / ADR） |
| `triage` | 用户 | 已发布 | Issue 分流状态机（7 种角色，含 PR 支持） |
| `improve-codebase-architecture` | 用户 | 已发布 | 扫描架构"加深"机会 → HTML 可视化报告 → 深挖 |
| `setup-matt-pocock-skills` | 用户 | 已发布 | 一次性配置（Issue 跟踪器、分诊标签、文档布局） |
| `to-prd` | 用户 | 已发布 | 对话 → PRD，发布到 Issue 跟踪器（不做访谈，仅合成） |
| `to-issues` | 用户 | 已发布 | 计划 → 示踪弹式垂直切片 Issue（带阻塞依赖） |
| `prototype` | 用户 | 已发布 | 一次性原型：终端逻辑验证 或 多变体 UI 探索 |
| `implement` | 用户 | **未发布** | 按 PRD/Issue 构建，驱动 TDD + 代码审查 |
| `diagnosing-bugs` | 模型 | 已发布 | 6 阶段调试循环（构建反馈循环 → 复现 → 假设 → 修复） |
| `tdd` | 模型 | 已发布 | 红-绿-重构 TDD，垂直切片逐步构建 |
| `domain-modeling` | 模型 | 已发布 | 主动构建/打磨领域模型（唯一可修改 CONTEXT.md 的技能） |
| `codebase-design` | 模型 | 已发布 | 深模块设计词汇表（module/interface/depth/seam/adapter） |
| `resolving-merge-conflicts` | 模型 | **未发布** | 逐块解决 git 合并/变基冲突（独立，无依赖） |

#### productivity/（5 个目录，全部已发布）

| 技能 | 调用方式 | 一句话说明 |
|------|---------|-----------|
| `grill-me` | 用户 | 无情访谈打磨计划/设计（无代码库时使用） |
| `handoff` | 用户 | 压缩对话为交接文档，供另一个代理继续 |
| `teach` | 用户 | 多会话教学，当前目录作为有状态工作区 |
| `writing-great-skills` | 用户 | 编写高质量技能的参考手册（词汇 + 原则） |
| `grilling` | 模型 | grill-me / grill-with-docs 背后的可复用访谈循环 |

#### misc/（4 个，全部 model-invoked，仅在 README 中列出）

> **注**：misc/README.md **未按** User-invoked / Model-invoked 分组（违反 CLAUDE.md 的规则），因为 4 个技能全部是 model-invoked（无 `disable-model-invocation`）。

| 技能 | 调用方式 | 辅助文件 | 说明 |
|------|---------|---------|------|
| `git-guardrails-claude-code` | 模型 | `scripts/block-dangerous-git.sh` | 设置 Claude Code PreToolUse hook 阻止危险 git 命令（push/reset --hard/clean -f/branch -D 等），支持项目级或全局安装 |
| `migrate-to-shoehorn` | 模型 | — | 将测试文件从 `as` 类型断言迁移到 `@total-typescript/shoehorn`（`fromPartial` / `fromAny` / `fromExact`） |
| `scaffold-exercises` | 模型 | — | 创建练习目录结构（`XX-section/XX.YY-exercise/{problem,solution,explainer}`），配合 `pnpm ai-hero-cli internal lint` 验证 |
| `setup-pre-commit` | 模型 | — | 设置 Husky v9+ pre-commit hooks（lint-staged + Prettier + typecheck + test），自动检测包管理器 |

#### in-progress/（5 个，未发布）

| 技能 | 调用方式 | 说明 |
|------|---------|------|
| `decision-mapping` | 用户 | wayfinder 的前身。将松散想法变为调查工单的顺序地图（Markdown 文件，非 Issue 跟踪器）。三种工单类型：Research / Prototype / Discuss |
| `review` | 模型 | code-review 的前身。双轴并行审查：Standards（代码规范）+ Spec（规格符合度） |
| `writing-beats` | 模型 | 选择你自己的冒险式写作：逐拍写下文章，每次提供 2-3 个下一步方向供选择 |
| `writing-fragments` | 模型 | 盘问式挖掘写作碎片（声明/片段/锐利句子/半成品想法），追加到单一文档作为未来文章的原料 |
| `writing-shape` | 模型 | 将原料文档逐段塑形为文章，每一步争论格式选择（散文 vs 列表 vs 表格 vs 引用 vs callout） |

> **写作技能管线**：`writing-fragments`（挖掘原料）→ `writing-shape` 或 `writing-beats`（将原料组织成文章）。

#### personal/（2 个，未发布）

| 技能 | 调用方式 | 说明 |
|------|---------|------|
| `edit-article` | 用户 | 文章编辑改善：按标题分节 → DAG 依赖排序 → 逐节重写（每段 ≤240 字符） |
| `obsidian-vault` | 模型 | Obsidian 笔记管理（搜索/创建/链接），硬编码到 `/mnt/d/Obsidian Vault/AI Research/`，使用 `[[wikilinks]]` 和索引笔记 |

#### deprecated/（4 个）

| 技能 | 说明 | 被什么取代 |
|------|------|------------|
| `design-an-interface` | 并行子代理生成多个接口设计方案 | `codebase-design` 的 DESIGN-IT-TWICE.md |
| `qa` | 交互式 QA 会话，用户报告 bug，代理提交 GitHub Issue | 无直接继任者 |
| `request-refactor-plan` | 通过访谈创建详细重构计划并提交为 GitHub Issue | 无直接继任者 |
| `ubiquitous-language` | 从对话中提取 DDD 风格的通用语言词汇表 | `domain-modeling` |

> **演化关系**：deprecated 中的技能并非简单删除，而是其核心思想被拆解并融入了更通用的新技能。

### 3.3 Qoder 插件版本的差异

`mattpocock-skills/skills/` 包含 **22 个技能**（13 个 user-invoked + 9 个 model-invoked），与原始库的差异：

| 差异类型 | 技能 | 说明 |
|---------|------|------|
| **Qoder 独有** | `code-review` | 从 in-progress/review 毕业的完整版 |
| **Qoder 独有** | `research` | 后台代理调研，产出带引用的 Markdown |
| **Qoder 独有** | `wayfinder` | 超大工作量的决策地图（从 in-progress/decision-mapping 演化） |
| **重命名** | `to-spec` | 原始库中的 `to-prd`，术语统一为 "spec" |
| **重命名** | `to-tickets` | 原始库中的 `to-issues`，术语统一为 "ticket" |
| **Qoder 包含** | `implement`、`resolving-merge-conflicts` | 原始库中存在但未正式发布 |
| **调用方式变更** | `prototype` | 原始库中为 user-invoked（`disable-model-invocation: true`），Qoder 版改为 model-invoked |

Qoder 版的 [README.md](mattpocock-skills/README.md) 还记录了**适配说明**：
- 子代理引用（如 `subagent_type=Explore`）需映射到 Qoder 的等效能力
- 跨技能 `/skill-name` 引用保持不变
- 源仓库的 `agents/openai.yaml`（Codex UI 元数据）、`.claude-plugin/`、`docs/`、`.changeset/`、`.github/`、`scripts/` 以及非 promoted 技能目录均**未包含**在 Qoder 插件中

Qoder 版还使用了**不同的 frontmatter 格式**：

```yaml
# 原始版（Claude Code）
disable-model-invocation: true   # 用户调用
# 或省略该字段                      # 模型调用

# Qoder 版
user-invocable: true              # 用户调用
user-invocable: false             # 模型调用
version: 1.2.0                    # 技能版本号
description_zh: "中文描述"         # 中文翻译
```

**两处仓库一致性问题**：

1. `misc/` 下的 4 个技能虽在 README 中列出，但**未出现在** `.claude-plugin/plugin.json` 中。CLAUDE.md 规则说 misc 应与 engineering/productivity 一样出现在 plugin.json，但实际尚未同步。
2. Qoder README 记录的源版本为 `1.1.0 (package.json)`，但实际 `package.json` 版本为 `1.0.1`——可能源仓库已更新但本克隆未同步。

### 3.4 其他 frontmatter 字段

除 `disable-model-invocation` 外，部分技能还使用：

| 字段 | 用途 | 使用者 |
|------|------|--------|
| `argument-hint` | 在 slash command 后显示参数提示 | `handoff`（"What will the next session be used for?"）、`teach`（"What would you like to learn about?"） |

## 四、核心架构模式（深度分析）

### 4.1 三层分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                  用户调用入口层（编排）                        │
│  /grill-me  /grill-with-docs  /triage  /to-prd  /to-issues  │
│  /ask-matt  /implement  /prototype                          │
│  （精简，自身不定义流程，通过调用 model-invoked 组合能力）      │
└──────────┬──────────────────────────────┬───────────────────┘
           │ /skill-name 散文式调用        │
           ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  模型调用能力层（纪律）                        │
│  /grilling  /domain-modeling  /tdd  /diagnosing-bugs        │
│  /codebase-design                                            │
│  （承载所有实质性的流程、步骤和质量纪律）                       │
└──────────┬──────────────────────────────┬───────────────────┘
           │ 读取 / 写入                   │
           ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  共享文档层（持久状态）                        │
│  CONTEXT.md     — 领域词汇表（被动消费 + 主动构建）            │
│  docs/adr/      — 架构决策记录                                │
│  docs/agents/   — 运行时配置（issue tracker / 标签 / 文档布局）│
│  .out-of-scope/ — 已拒绝功能的知识库                          │
└─────────────────────────────────────────────────────────────┘
```

**极简编排入口的设计**：user-invoked 技能可以极其精简。例如 `/grill-with-docs` 的完整实现只有一行：

> `Run a /grilling session, using the /domain-modeling skill.`

`/grill-me` 同样只有一行：

> `Run a /grilling session.`

所有实质性逻辑都下沉到 model-invoked 技能中。

### 4.2 跨技能调用语法

技能间依赖**不使用文件路径引用**，而是使用 `/skill-name` 风格的散文式调用：

| 调用者 | 调用语句 | 出处 |
|--------|---------|------|
| `/grill-with-docs` | `Run a /grilling session, using the /domain-modeling skill.` | SKILL.md 第 7 行 |
| `/grill-me` | `Run a /grilling session.` | SKILL.md 第 7 行 |
| `/triage` | `run the /grilling and /domain-modeling skills together` | SKILL.md 第 76 行 |
| `/diagnosing-bugs` | `hand off to the /improve-codebase-architecture skill` | SKILL.md 第 134 行 |
| `/implement` | `Use /tdd where possible` / `use /review to review the work` | SKILL.md 第 9/13 行 |
| `/improve-codebase-architecture` | `Run the /codebase-design skill` / `run the /grilling skill` | SKILL.md 第 13/59 行 |
| `/tdd` | `run the /codebase-design skill for the vocabulary` | SKILL.md 第 53 行 |

**设计原则**（来自 [docs/invocation.md](docs/invocation.md)）：
- 依赖表达为 `/skill`-style prose invocation，**不做** `../other-skill/FILE.md` 深层路径引用
- 共享的参考文档**内聚在拥有它的技能内部**；其他技能通过调用该技能获取能力
- 辅助文件（如 `AGENT-BRIEF.md`、`CONTEXT-FORMAT.md`）通过技能内部的相对链接引用，属于该技能的私有资源

### 4.3 架构决策记录（ADR）：硬依赖 vs 软依赖

项目自身的 ADR（[docs/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md](docs/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md)）将技能与 `/setup-matt-pocock-skills` 配置的关系分为两类：

| 类型 | 技能 | 行为 |
|------|------|------|
| **硬依赖** | `to-issues`、`to-prd`、`triage` | 无配置时输出**错误**（不是模糊）；包含显式提示 `"should have been provided to you — run /setup-matt-pocock-skills if not"` |
| **软依赖** | `diagnosing-bugs`、`tdd`、`improve-codebase-architecture` | 无配置时仍可工作，输出仅**不够锐利**；以模糊散文引用 `"the project's domain glossary"` |

这条决策避免了在软依赖技能中 cargo-cult 式地添加 setup 指针，保持它们 token 轻量。

### 4.4 领域模型的三层维护机制

领域模型是项目中最精妙的设计，通过三层机制维护：

#### 第 1 层：被动消费（任何技能可做）

任何技能在探索代码库时都可以**读取** `CONTEXT.md` 获取词汇表。这是一行习惯性动作，**不算**调用 `domain-modeling` 技能。

- `/diagnosing-bugs`：`read CONTEXT.md (if it exists) to get a clear mental model`
- `/triage`：`Explore the codebase using the project's domain glossary`
- `/tdd`：`read CONTEXT.md (if it exists) so that test names match the domain language`
- `/to-prd`：`Use the project's domain glossary vocabulary throughout the PRD`

#### 第 2 层：主动构建（`/domain-modeling` 技能独占）

`/domain-modeling` 是**唯一负责修改领域模型**的技能。核心纪律：

| 行为 | 说明 |
|------|------|
| **挑战词汇冲突** | 用户术语与 CONTEXT.md 冲突时立即指出 |
| **打磨模糊语言** | 含糊/多义词 → 提出精确规范术语 |
| **具体场景压力测试** | 发明边界场景测试领域关系 |
| **与代码交叉验证** | 检查代码是否同意用户的陈述 |
| **即时更新 CONTEXT.md** | 术语确定后立即更新，不批量 |
| **克制地提供 ADR** | 仅当同时满足三个条件才建议写 ADR |

ADR 的三个门槛：**① 难以逆转** + **② 缺乏上下文会令人惊讶** + **③ 真实权衡的结果**。任一缺失则跳过。

#### 第 3 层：文件结构与格式规范

**单上下文布局**（大多数项目）：
```
/
├── CONTEXT.md          ← 纯词汇表，无实现细节
├── docs/adr/           ← 架构决策记录
│   ├── 0001-xxx.md     ← 极简格式：标题 + 1-3 句话
│   └── 0002-xxx.md
```

**多上下文布局**（单体仓库）：
```
/
├── CONTEXT-MAP.md      ← 指向各子上下文 + 关系说明
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/adr/
```

**CONTEXT.md 格式规范**（见 [domain-modeling/CONTEXT-FORMAT.md](skills/engineering/domain-modeling/CONTEXT-FORMAT.md)）：
- 每个术语：1-2 句定义 + `_Avoid_:` 列出应弃用的同义词
- 只包含项目特有的领域概念，通用编程概念不收录
- 绝不包含实现细节（不是 spec、不是草稿纸）
- 惰性创建——只在有内容要写时才创建文件

**ADR 格式规范**（见 [domain-modeling/ADR-FORMAT.md](skills/engineering/domain-modeling/ADR-FORMAT.md)）：
- 极简：一个标题 + 1-3 句话（上下文 + 决定 + 原因）
- 顺序编号：`0001-slug.md`
- 可选部分（Status / Considered Options / Consequences）仅在真正有价值时添加

#### 配置层：`/setup-matt-pocock-skills` 的桥梁作用

一次性配置，将以下信息写入 `docs/agents/` 目录（从技能内置的 5 个种子模板复制）：

| 输出文件 | 种子模板 | 说明 |
|---------|---------|------|
| `docs/agents/issue-tracker.md` | `issue-tracker-github.md` / `issue-tracker-gitlab.md` / `issue-tracker-local.md` | Issue 跟踪器类型 + CLI 命令参考（如 `gh issue create`）+ PR 是否为请求面 |
| `docs/agents/triage-labels.md` | `triage-labels.md` | 五个规范角色 → 实际标签字符串的映射表 |
| `docs/agents/domain.md` | `domain.md` | 领域文档布局 + 消费规则（何时读 CONTEXT.md、何时检查 ADR 冲突） |

同时在 `CLAUDE.md`/`AGENTS.md` 中注入 `## Agent skills` 引用块，让所有后续技能都知道去哪里找配置。

## 五、核心工作流

### 主流程：idea → ship

来自 `ask-matt` 路由器的定义（[SKILL.md](skills/engineering/ask-matt/SKILL.md)）：

```
/grill-with-docs          ← 有代码库时从这里开始（无代码库用 /grill-me）
     │
     ├── [需要可运行答案?] ──→ /handoff 出 → /prototype → /handoff 回
     │
     ├── [多会话构建?]
     │     ├─ 是 → /to-prd → /to-issues → 清上下文 → 每个 Issue 一个 /implement
     │     └─ 否 → 直接 /implement（同一上下文窗口）
     │
     └── /implement 内部：/tdd（红绿循环）+ /review（提交前审查）
```

**上下文卫生**：步骤 1-3 保持在一个不间断的上下文窗口中（不 compact/clear），直到 `/to-issues` 完成。每个 `/implement` 然后全新开始，从 Issue 内容工作。受 **smart zone**（约 120k token）限制。

### 入口匝道（On-ramps）

- **Bug 和请求堆积** → `/triage`（产出 agent-ready Issues → 后续 `/implement` 拾取）
  - 注意：`/to-issues` 产出的 Issue 已经是 agent-ready，**不要再 triage**

### 代码库健康（非功能工作）

- **`/improve-codebase-architecture`** — 有空闲时运行，发现深化机会，选一个深入后产出的"想法"可以带入主流程的 `/grill-with-docs`

### 独立技能

- `/grill-me` — 无代码库时的访谈（无状态，不保存任何东西）
- `/teach` — 多会话学习概念
- `/writing-great-skills` — 编写技能的参考

### 跨会话

- `/handoff` — 分叉：压缩对话为文件，开新会话引用该文件
- `/compact`（内置）— 继续：同对话内摘要，在有意识的阶段间断点使用

## 六、核心技能实现详解

### 6.1 `/triage` — 分流状态机

**7 种角色**（2 个分类 + 5 个状态）：

```
分类角色: bug | enhancement
状态角色: needs-triage → needs-info → ready-for-agent → ready-for-human → wontfix
                                    ↑_________ reporter replies _________|
```

**5 步流程**：
1. **收集上下文** — 读 Issue 全文 + 代码库 + 两个检查（冗余实现 / 既往拒绝）
2. **推荐** — 给出分类和状态建议 + 代码库摘要，等待指示
3. **验证声明** — Bug 要复现，PR 要 checkout 跑测试
4. **盘问（如需）** — 调用 `/grilling` + `/domain-modeling`
5. **应用结果** — 根据状态发 Agent Brief / needs-info 笔记 / 关闭

**关键辅助文件**：
- [AGENT-BRIEF.md](skills/engineering/triage/AGENT-BRIEF.md) — Agent Brief 的写作规范（耐用性 > 精确性，行为描述 > 过程描述）
- [OUT-OF-SCOPE.md](skills/engineering/triage/OUT-OF-SCOPE.md) — `.out-of-scope/` 知识库的工作方式

### 6.2 `/diagnosing-bugs` — 6 阶段调试循环

| 阶段 | 核心动作 | 完成标准 |
|------|---------|---------|
| **Phase 1** 构建反馈循环 | 10 种构建方式，按优先级尝试；然后**收紧**循环 | 一条命令：red-capable + deterministic + fast + agent-runnable |
| **Phase 2** 复现 + 最小化 | 跑循环看红色 → 逐个削减输入直到最小 | 每个剩余元素都是 load-bearing |
| **Phase 3** 假设 | 生成 3-5 个**可证伪**的排序假设 | 每个假设有明确预测 |
| **Phase 4** 工具化 | 每个探针映射到 Phase 3 的一个预测，**一次只改一个变量** | 排除假设 |
| **Phase 5** 修复 + 回归测试 | 先写回归测试（如有正确的 seam），再修复 | 测试红→绿→原循环也绿 |
| **Phase 6** 清理 + 复盘 | 移除所有 `[DEBUG-xxx]` 日志，删除原型 | 记录正确假设到 commit message |

**核心洞察**：Phase 1 是整个技能的精髓——"如果你有一个针对这个 bug 的紧密 pass/fail 信号，你就会找到原因"。**没有 red-capable 命令，不许进入 Phase 2。**

### 6.3 `/tdd` — 垂直切片 TDD

**反模式警告**：不要先写所有测试再写所有实现（水平切片），这会产生"垃圾测试"。

```
正确方式（垂直切片）:
  RED→GREEN: test1→impl1
  RED→GREEN: test2→impl2
  RED→GREEN: test3→impl3
```

**辅助文件**：
- [tests.md](skills/engineering/tdd/tests.md) — 好测试 vs 坏测试示例
- [mocking.md](skills/engineering/tdd/mocking.md) — Mock 使用指南
- [refactoring.md](skills/engineering/tdd/refactoring.md) — 重构候选清单

### 6.4 `/codebase-design` — 深模块设计词汇表

7 个规范术语（不可用 component/service/API/boundary 替代）：

| 术语 | 定义 |
|------|------|
| **Module** | 有接口和实现的任何东西（函数/类/包/切片） |
| **Interface** | 调用者必须知道的一切（类型 + 不变量 + 错误模式 + 性能特征） |
| **Implementation** | 模块内部的代码本体 |
| **Depth** | 每单位接口学习量能驱动的行为量 |
| **Seam** | 可以不改原地就改变行为的位置（Michael Feathers） |
| **Adapter** | 在 Seam 处满足 Interface 的具体实现 |
| **Leverage / Locality** | Depth 给调用者的收益 / 给维护者的收益 |

**辅助文件**：
- [DEEPENING.md](skills/engineering/codebase-design/DEEPENING.md) — 给定依赖如何加深集群
- [DESIGN-IT-TWICE.md](skills/engineering/codebase-design/DESIGN-IT-TWICE.md) — 并行子代理探索多种接口设计

### 6.5 `/prototype` — 一次性原型

根据问题类型分两个分支：

| 分支 | 触发问题 | 辅助文件 | 产出 |
|------|---------|---------|------|
| **Logic** | "这个状态模型/业务逻辑对不对？" | [LOGIC.md](skills/engineering/prototype/LOGIC.md) | 交互式终端 TUI：纯逻辑模块 + 轻量 TUI 外壳（每 tick 清屏重绘） |
| **UI** | "这个界面应该长什么样？" | [UI.md](skills/engineering/prototype/UI.md) | 同一路由的 N 个激进不同的 UI 变体（`?variant=A/B/C` 切换 + 浮动底栏） |

两种子形状：Sub-shape A（在现有页面上调整，优先）vs Sub-shape B（全新抛away路由，最后手段）。

### 6.6 `/handoff` — 跨会话交接

将当前对话压缩为 Markdown 文件保存到系统临时目录（非工作区），包含：
- 对话摘要（不重复已有 artifact 如 PRD/ADR/commit 中的内容，用路径/URL 引用）
- "建议技能" 部分（告诉下一个代理该调用哪些技能）
- 脱敏（API key、密码等）
- 支持 `argument-hint` 参数定制（"下一次会话用来做什么"）

### 6.7 `/teach` — 多会话教学

将当前目录作为有状态教学工作区，维护多种持久文件：

| 文件/目录 | 说明 |
|---------|------|
| `MISSION.md` | 学习使命（为什么学这个主题） |
| `./reference/*.html` | 参考文档（压缩的知识，可打印的速查表） |
| `RESOURCES.md` | 高质量外部资源列表 |
| `./learning-records/*.md` | 学习记录（类似 ADR，记录非显而易见的洞见） |
| `./lessons/*.html` | 课程（自包含的 HTML，每个教一个紧密范围的东西） |
| `./assets/*` | 可复用组件（样式表、测验 widget、模拟器——v1.0.1 引入的组件复用优先模式） |
| `NOTES.md` | 用户偏好和临时笔记 |

教学理念基于 Fluency vs Storage strength 的区分：流利度给人虚假的掌握感，长期存储才是真正目标。通过检索练习、间隔重复、交错练习来构建存储强度。

### 6.8 `/improve-codebase-architecture` — 架构扫描

3 步流程：
1. **探索** — 用 Agent 工具（`subagent_type=Explore`）有机地走查代码库，标记浅模块和摩擦点
2. **HTML 报告** — 写入 OS 临时目录的独立 HTML 文件（[HTML-REPORT.md](skills/engineering/improve-codebase-architecture/HTML-REPORT.md) 规范：Tailwind CDN + Mermaid CDN + 手绘 CSS/SVG）；每个候选含 before/after 可视化 + 推荐强度徽章
3. **盘问循环** — 用户选一个后，调用 `/grilling` + `/domain-modeling` 深挖

### 6.9 `/writing-great-skills` — 技能编写参考

定义了技能写作的核心词汇：

| 概念 | 说明 |
|------|------|
| **Predictability** | 技能的根本价值——代理每次走相同的过程，而非产出相同的结果 |
| **Information hierarchy** | 三级：in-skill step > in-skill reference > external reference |
| **Progressive disclosure** | 将内容下推到链接文件，保持顶层可读 |
| **Leading words** | 压缩概念到模型预训练中已有的词（如 _tight_, _red_, _tracer bullet_） |
| **Granularity** | 两种拆分：按调用（distinct leading word）或按序列（防 premature completion） |
| **5 种失败模式** | premature completion, duplication, sediment, sprawl, no-op |

**辅助文件**：[GLOSSARY.md](skills/productivity/writing-great-skills/GLOSSARY.md)（182 行，技能质量领域模型的完整定义，每个术语含 _Avoid_ 同义词列表）

## 七、两种发布形态

| 形态 | 目录 | 目标平台 | 特点 |
|------|------|---------|------|
| **Claude Code 插件** | `.claude-plugin/plugin.json` | Claude Code | 17 项技能路径；通过 `npx skills@latest add mattpocock/skills` 安装 |
| **Qoder 原生插件** | `mattpocock-skills/` | Qoder | 22 项技能；v1.2.0；`marketplaceName: qoder-bundler`；支持中文描述 |

> **注**：`.claude-plugin/plugin.json` 目前未包含版本字段，版本以 `package.json`（v1.0.1）为准。

## 八、技术栈与工具链

| 维度 | 内容 |
|------|------|
| 语言 | Markdown（技能内容）+ JSON（清单配置）+ Bash（脚本） |
| 包管理 | npm 10.9.4（`packageManager` 字段指定） |
| 版本管理 | `@changesets/cli` ^2.30.0 + `@changesets/changelog-github` ^0.7.0 |
| 当前版本 | package.json `1.0.1` / Qoder plugin `1.2.0` |
| CI/CD | `.github/workflows/release.yml` — push 到 main 时触发，Node.js 22，用 `changesets/action@v1` 创建 **Version PR**（非直接发布），commit message `"chore: version skills"` |
| Changeset 配置 | `access: "restricted"`、`baseBranch: "main"`、`commit: false` |
| 本地脚本 | `scripts/link-skills.sh`（符号链接到 `~/.claude/skills`，排除 deprecated，内置 symlink-in-repo 防护）、`scripts/list-skills.sh`（`find` 所有 SKILL.md 并排序） |

## 九、关键约束规则（CLAUDE.md）

来自 [CLAUDE.md](CLAUDE.md) 的项目级规则：

1. **已发布技能**（`engineering/` + `productivity/` + `misc/`）必须在顶层 `README.md` 中有引用，且在 `.claude-plugin/plugin.json` 的 `skills` 数组中有条目
2. **未发布技能**（`personal/` + `in-progress/` + `deprecated/`）不得出现在上述任何位置
3. README 中每个技能条目必须链接到其 `SKILL.md`
4. 每个桶文件夹有自己的 `README.md`，列出该桶所有技能并分为 User-invoked / Model-invoked 两组
5. 技能间依赖以 `/skill-name` 散文式调用表达，不做跨文件夹深引用
6. `CONTEXT.md` 是领域语言的权威来源 — 被动阅读它不算 `domain-modeling` 技能

## 十、项目自身的领域语言（CONTEXT.md）

项目自身维护了一套精炼的领域术语（见 [CONTEXT.md](CONTEXT.md)）：

| 术语 | 定义 | 避免使用 |
|------|------|---------|
| **Issue tracker** | 托管 Issue 的工具（GitHub Issues、Linear、本地 `.scratch/` 等） | backlog manager, issue host |
| **Issue** | 追踪器中的一个工作单元（bug、任务、PRD、切片） | ticket（除非引用外部系统） |
| **Triage role** | 分流时打的状态机标签（如 `needs-triage`、`ready-for-agent`） | — |

## 十一、`.out-of-scope/` 知识库

项目自身实践了 triage 技能所定义的 `.out-of-scope/` 知识库模式，记录了 3 个已拒绝的功能请求：

| 文件 | 拒绝内容 | 原因 |
|------|---------|------|
| [mainstream-issue-trackers-only.md](.out-of-scope/mainstream-issue-trackers-only.md) | 不支持小众 Issue 跟踪器 | 每个后端硬编码 CLI 形状，维护成本只对主流工具值得 |
| [question-limits.md](.out-of-scope/question-limits.md) | 不限制 grilling 的提问数量 | 有些计划需 3 个问题，有些需 50 个；固定上限会截断有用探索 |
| [setup-skill-verify-mode.md](.out-of-scope/setup-skill-verify-mode.md) | 不为 setup 技能添加验证模式 | 现有的 prompt-driven 技能已可通过自然语言限定为验证模式 |

## 十二、技能间依赖关系图

```
ask-matt（路由器 — 指向所有用户调用技能）
  │
  ├── grill-me ───────────→ grilling
  ├── grill-with-docs ────→ grilling + domain-modeling
  ├── implement ──────────→ tdd + review(in-progress)
  ├── improve-codebase-arch→ codebase-design + domain-modeling + grilling
  ├── to-prd ─────────────→ [依赖 setup-matt-pocock-skills 配置]
  ├── to-issues ──────────→ [依赖 setup-matt-pocock-skills 配置]
  ├── triage ─────────────→ grilling + domain-modeling
  ├── prototype ──────────→ [独立，产出可被 grill-with-docs 消费]
  ├── handoff ────────────→ [独立，跨会话桥梁]
  └── resolving-merge-conflicts → [完全独立]
```

## 十三、版本演进时间线

| 版本 | 关键变化 |
|------|---------|
| **1.0.0** | 初始发布。引入 `ask-matt` 路由器、`codebase-design`、`domain-modeling`；重命名 `diagnose` → `diagnosing-bugs`，`write-a-skill` → `writing-great-skills`；引入 User-invoked / Model-invoked 分类体系；新增 `resolving-merge-conflicts`；移除 `caveman` 和 `zoom-out`；`grilling` 暴露为 model-invoked 技能 |
| **1.0.1** | `teach` 技能改为组件复用优先（从 `./assets/` 构建课程） |
| **待发布** | `.changeset/triage-pull-requests.md` — 扩展 `triage` 技能以分流外部 PR（PR 视为附带代码的 Issue，走同一状态机；`setup-matt-pocock-skills` 新增 PRs-as-request-surface 开关） |

---

## 十四、技能辅助文件完整索引

每个技能可包含私有辅助文件（通过相对链接引用），这些文件是技能的 disclosed reference：

| 技能 | 辅助文件 | 用途 |
|------|---------|------|
| `triage` | `AGENT-BRIEF.md` | Agent Brief 写作规范（耐用性 > 精确性） |
| `triage` | `OUT-OF-SCOPE.md` | `.out-of-scope/` 知识库工作方式 |
| `diagnosing-bugs` | `scripts/hitl-loop.template.sh` | 人工介入的调试循环模板（step/capture 辅助函数） |
| `domain-modeling` | `CONTEXT-FORMAT.md` | CONTEXT.md 格式规范（术语 + _Avoid_ + 惰性创建） |
| `domain-modeling` | `ADR-FORMAT.md` | ADR 格式规范（极简 + 三门槛 + 顺序编号） |
| `tdd` | `tests.md` | 好测试 vs 坏测试示例 |
| `tdd` | `mocking.md` | Mock 使用指南 |
| `tdd` | `refactoring.md` | 重构候选清单 |
| `codebase-design` | `DEEPENING.md` | 依赖分类（in-process / local-substitutable / remote-owned）+ 测试策略 |
| `codebase-design` | `DESIGN-IT-TWICE.md` | 并行子代理探索多种接口设计 |
| `prototype` | `LOGIC.md` | 逻辑原型分支（终端 TUI + 纯逻辑模块） |
| `prototype` | `UI.md` | UI 原型分支（多变体 + 浮动切换器） |
| `improve-codebase-architecture` | `HTML-REPORT.md` | HTML 报告脚手架（Tailwind + Mermaid + 自定义 CSS/SVG） |
| `writing-great-skills` | `GLOSSARY.md` | 技能质量领域模型完整定义（182 行） |
| `teach` | `MISSION-FORMAT.md` | 学习使命格式 |
| `teach` | `RESOURCES-FORMAT.md` | 资源列表格式 |
| `teach` | `LEARNING-RECORD-FORMAT.md` | 学习记录格式 |
| `teach` | `GLOSSARY-FORMAT.md` | 术语表格式 |
| `setup-matt-pocock-skills` | `issue-tracker-github.md` | GitHub 种子模板 |
| `setup-matt-pocock-skills` | `issue-tracker-gitlab.md` | GitLab 种子模板 |
| `setup-matt-pocock-skills` | `issue-tracker-local.md` | 本地 Markdown 种子模板 |
| `setup-matt-pocock-skills` | `triage-labels.md` | 标签映射种子模板 |
| `setup-matt-pocock-skills` | `domain.md` | 领域文档布局种子模板 |
| `git-guardrails-claude-code` | `scripts/block-dangerous-git.sh` | 拦截危险 git 命令的 bash 脚本（PreToolUse hook） |

---

> **总结**：这是一个设计严谨、层次分明的 AI 工程技能集 — 以"调用方式二分法"为核心架构轴（user-invoked 编排入口 / model-invoked 可复用纪律），以"四大失败模式"为设计驱动，通过三层领域模型维护机制（被动消费 / 主动构建 / 格式规范）保持共享语言的一致性，以 ADR 记录硬/软依赖等架构决策，通过 22 个辅助文件承载各技能的 disclosed reference，同时支持 Claude Code 和 Qoder 两种发布渠道。
