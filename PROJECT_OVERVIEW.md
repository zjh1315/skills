# Matt Pocock Skills — 项目全景梳理

## 一、项目定位

这是 **Matt Pocock**（Total TypeScript 创始人）维护的一套 **AI 编程代理技能集**，核心理念是"为真正的工程师服务，而非 vibe coding（随性编码）"。它针对 AI 辅助开发中的 **四大失败模式** 提供系统性解决方案：

| 失败模式 | 对应技能 | 解决思路 |
|---------|---------|---------|
| ① 理解错位 — 代理没做你想要的 | `grill-me` / `grill-with-docs` | 盘问式对话，在动手前对齐理解 |
| ② 过度啰嗦 — 代理不懂项目术语 | `grill-with-docs` + `domain-modeling` | 建立共享语言（CONTEXT.md + ADR） |
| ③ 代码跑不通 — 缺乏反馈循环 | `tdd` / `diagnosing-bugs` | 红-绿-重构循环 + 纪律化调试 |
| ④ 架构腐化 — 造了一个"泥球" | `improve-codebase-architecture` / `codebase-design` | 深模块设计，定期架构扫描 |

## 二、目录结构总览

```
d:\work\code\skills\
├── skills/                          # ← 核心技能源（按成熟度分桶）
│   ├── engineering/                 #    工程类（已发布，17 项）
│   ├── productivity/                #    生产力类（已发布，5 项）
│   ├── in-progress/                 #    开发中（9 项，未发布）
│   ├── misc/                        #    偶尔使用（4 项，未发布）
│   ├── personal/                    #    个人专用（2 项，未发布）
│   └── deprecated/                  #    已废弃（4 项）
│
├── mattpocock-skills/               # ← Qoder 原生插件版本（22 项已发布技能）
│   ├── .qoder-plugin/plugin.json    #    Qoder 插件清单
│   ├── plugin.json                  #    Marketplace 注册元数据
│   ├── skills/                      #    22 个技能副本（从 skills/ 复制并适配）
│   └── assets/avatar.svg            #    插件图标
│
├── .claude-plugin/                  # ← Claude Code 插件配置
│   ├── plugin.json                  #    插件清单（21 项技能路径）
│   └── marketplace.json             #    单插件市场声明
│
├── docs/                            # ← 人类面向文档（镜像 engineering/ + productivity/）
│   ├── engineering/                 #    发布于 aihero.dev/skills-<name>
│   └── productivity/
│
├── .agents/                         # ← 代理行为规范
│   ├── invocation.md                #    用户调用 vs 模型调用定义
│   ├── writing-docs.md              #    文档页面写作规范
│   └── adr/                         #    架构决策记录
│
├── .changeset/                      # ← 版本管理（@changesets/cli）
├── .github/workflows/release.yml    # ← CI/CD 发布流程
├── scripts/                         # ← 开发脚本
│   ├── link-skills.sh               #    将技能符号链接到 ~/.claude/skills 等
│   └── list-skills.sh               #    列出所有 SKILL.md
│
├── .out-of-scope/                   # ← 明确排除的范围
├── .scratch/                        #    临时草稿
│
├── CLAUDE.md / AGENTS.md            # ← 代理工作指南（核心约束文件）
├── CONTEXT.md                       # ← 领域模型 / 共享语言词汇表
├── README.md                        #    英文 README
├── README.zh-CN.md                  #    中文 README
├── CHANGELOG.md                     #    变更日志
└── package.json                     #    npm 包定义
```

## 三、技能分类体系

### 按调用方式划分（核心设计轴）

```
用户调用型 (User-invoked)
│  只有人类键入 /name 才触发，职责是编排流程
│  设置: disable-model-invocation: true
│
└── 可调用 → 模型调用型，但绝不调用另一个用户调用型

模型调用型 (Model-invoked)
   人类可键入，代理也可在任务匹配时自动取用
   承载可复用的"纪律"
│
└── description 保留丰富的触发短语
```

### 22 项已发布技能全览

#### 工程类（17 项）

| 技能 | 调用方式 | 一句话说明 |
|------|---------|-----------|
| `ask-matt` | 用户 | 技能路由器 — 告诉你该用哪个技能 |
| `grill-with-docs` | 用户 | 盘问 + 就地构建领域模型 / CONTEXT.md / ADR |
| `triage` | 用户 | 议题分流状态机 |
| `improve-codebase-architecture` | 用户 | 扫描架构"加深"机会 → HTML 报告 → 深挖 |
| `setup-matt-pocock-skills` | 用户 | 初始化配置（每个仓库运行一次） |
| `to-spec` | 用户 | 对话 → 规格，发布到议题追踪器 |
| `to-tickets` | 用户 | 规格 → 示踪弹工单（带阻塞边） |
| `implement` | 用户 | 按规格/工单构建，驱动 TDD + 代码审查 |
| `wayfinder` | 用户 | 超大工作量的决策地图规划 |
| `prototype` | 模型 | 一次性原型回答设计问题 |
| `diagnosing-bugs` | 模型 | 6 阶段调试循环 |
| `research` | 模型 | 后台代理调研，产出带引用的 Markdown |
| `tdd` | 模型 | 红-绿-重构测试驱动开发 |
| `domain-modeling` | 模型 | 主动构建/打磨领域模型 |
| `codebase-design` | 模型 | 深模块设计词汇表 |
| `code-review` | 模型 | 双轴审查（标准 + 规格），并行子代理 |
| `resolving-merge-conflicts` | 模型 | 逐块解决 git 合并/变基冲突 |

#### 生产力类（5 项）

| 技能 | 调用方式 | 一句话说明 |
|------|---------|-----------|
| `grill-me` | 用户 | relentless 访谈打磨计划/设计 |
| `handoff` | 用户 | 压缩对话为交接文档 |
| `teach` | 用户 | 多会话教学，当前目录作为工作区 |
| `writing-great-skills` | 用户 | 写好技能的参考手册 |
| `grilling` | 模型 | grill-me / grill-with-docs 背后的可复用循环 |

### 未发布技能（另外 19 项）

- **in-progress/**（9 项）：`loop-me`、`wizard`、`writing-beats`、`writing-fragments`、`writing-shape`、`claude-handoff`、`setup-ts-deep-modules`、`to-questionnaire`、`batch-grill-me`
- **misc/**（4 项）：`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises`、`setup-pre-commit`
- **personal/**（2 项）：`edit-article`、`obsidian-vault`
- **deprecated/**（4 项）：`design-an-interface`、`qa`、`request-refactor-plan`、`ubiquitous-language`

## 四、核心工作流

```
idea → /grill-with-docs → /to-spec → /to-tickets → /implement
                                   │                    │
                                   │                    ├── /tdd（红-绿循环）
                                   │                    └── /code-review（提交前审查）
                                   │
                        /wayfinder（超大工作量时替代入口）
```

**分支场景：**

- 遇到 bug → `/diagnosing-bugs`
- 不确定设计 → `/prototype`
- 需要调研 → `/research`（后台运行）
- 定期维护 → `/improve-codebase-architecture`（每隔几天）

## 五、三种发布形态

| 形态 | 目录 | 目标平台 | 特点 |
|------|------|---------|------|
| **Claude Code 插件** | `.claude-plugin/` | Claude Code | 托管式、只读、自动更新；`claude plugins install mattpocock-skills` |
| **skills.sh 安装** | `skills/` | Codex 等所有代理 | 可编辑文件写入仓库；`npx skills@latest add mattpocock/skills` |
| **Qoder 原生插件** | `mattpocock-skills/` | Qoder | 本项目自行适配的版本；marketplaceName: `qoder-bundler` |

## 六、技术栈与工具链

| 维度 | 内容 |
|------|------|
| 语言 | Markdown（技能内容）+ JSON（清单配置）+ Bash（脚本） |
| 包管理 | npm 10.9.4，Node.js >= 18 |
| 版本管理 | `@changesets/cli` + `@changesets/changelog-github` |
| 当前版本 | package.json `1.1.0` / plugin.json `1.2.0` |
| CI/CD | `.github/workflows/release.yml` |
| 本地链接 | `scripts/link-skills.sh` → 符号链接到 `~/.claude/skills`、`~/.agents/skills` |

## 七、关键约束规则（CLAUDE.md）

1. **已发布技能**（`engineering/` + `productivity/`）必须同时出现在三处：顶层 `README.md`、`.claude-plugin/plugin.json` 的 `skills` 数组、`docs/<bucket>/` 文档页面
2. **未发布技能**不得出现在上述任何位置
3. 版本号需同步：`.claude-plugin/plugin.json` 的 `version` 与 `package.json` 保持一致
4. 改动技能行为时必须同步更新 `ask-matt` 路由器（否则路由器会"说谎"）
5. 技能间依赖以 `/skill-name` 散文式调用表达，不做跨文件夹深引用
6. `CONTEXT.md` 是领域语言的权威来源 — 被动阅读它不算 `domain-modeling` 技能

## 八、领域语言（CONTEXT.md）

项目自身维护了一套精炼的领域术语：

| 术语 | 定义 | 避免使用 |
|------|------|---------|
| **Issue tracker** | 托管议题的工具（GitHub Issues、Linear、本地文件等） | backlog manager, issue host |
| **Issue** | 追踪器中的一个工作单元 | ticket（除非引用外部系统） |
| **Decision ticket** | wayfinder 的单元 — 持有一个待决策的问题 | — |
| **Triage role** | 分流时打的状态机标签 | — |

## 九、技能间依赖关系

```
ask-matt（路由器）
  ├── grill-me ──→ grilling
  ├── grill-with-docs ──→ grilling + domain-modeling
  ├── to-spec
  ├── to-tickets
  ├── implement ──→ tdd + code-review
  ├── wayfinder
  ├── improve-codebase-architecture ──→ codebase-design + domain-modeling
  └── resolving-merge-conflicts（独立）
```

**依赖规则：**

- 用户调用型技能可以调用模型调用型技能
- 用户调用型技能**绝不**调用另一个用户调用型技能
- 模型调用型技能之间通过 `/skill-name` 散文式引用

## 十、版本演进时间线

| 版本 | 关键变化 |
|------|---------|
| **1.0.0** | 初始发布；引入 `ask-matt` 路由器、`codebase-design`、`domain-modeling`；重命名 `diagnose` → `diagnosing-bugs`，`write-a-skill` → `writing-great-skills`；引入 User-invoked / Model-invoked 分类 |
| **1.0.1** | `teach` 技能改为组件复用优先 |
| **1.1.0** | `code-review` 从 in-progress 毕业到 engineering；`wayfinder` 从 in-progress 毕业并重命名（原 `decision-mapping`）；合并 `to-prd` → `to-spec`，`to-plan` + `to-issues` → `to-tickets`；新增 `research` 技能；`prototype` 改为 model-invoked；`grilling` 增加确认门 + 事实/决策分离 |

---

> **总结**：这是一个设计严谨、层次分明的 AI 工程技能集 — 以"调用方式"为核心分类轴，以"四大失败模式"为设计驱动，通过严格的同步约束规则（README ↔ plugin.json ↔ docs ↔ ask-matt）保证一致性，同时支持 Claude Code、skills.sh、Qoder 三种发布渠道。
