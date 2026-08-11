<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 为真正的工程师打造的技能集

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

我每天用来做真正工程开发的代理技能集——不是那种随性的"氛围编码"。

开发真正的应用很难。像 GSD、BMAD、Spec-Kit 这类方案试图通过"接管整个流程"来帮忙，但这样做的代价是夺走了你的控制权，并且让流程中的 bug 变得难以排查。

这些技能被设计成**小而精、易于调整、可组合**。它们兼容任何模型，基于几十年的工程实践经验。你可以随意改造它们，变成自己的工具。尽情享受吧。

如果你想跟进这些技能的更新以及我新创作的技能，可以加入我的时事通讯，那里已有约 60,000 名开发者：

[订阅时事通讯](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒搞定）

两种安装方式，两种理念。**[Claude Code 插件](https://code.claude.com/docs/en/plugins)** 会把整套技能作为托管式、只读的捆绑包安装进来，当我发布更新时它会自动同步——你是在"订阅"而非"分叉"。**[skills.sh](https://skills.sh/mattpocock/skills)** 则会把可编辑的技能文件复制到你的项目里，让你能随意修改，变成自己的东西。**二选一即可——如果两个都装，你会得到每项技能的双份副本。**

### 1. 获取技能

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugins install mattpocock-skills
```

或者在会话中执行：

```
/plugin install mattpocock-skills
```

它已在 Claude Code 的官方市场中，无需预先添加任何东西，更新会自动送达。

</details>

<details>
<summary><strong>Codex 及其他代理</strong></summary>

```bash
npx skills@latest add mattpocock/skills
```

选择你想要的技能，以及要安装到哪些编码代理上。**安装程序允许你挑选要安装的技能——请务必确保 `setup-matt-pocock-skills` 是其中之一。**

原生 Codex 插件已在路线图中——参见 [`.agents/adr/0002-ship-as-a-claude-code-plugin.md`](./.agents/adr/0002-ship-as-a-claude-code-plugin.md)。

</details>

<details>
<summary><strong>给喜欢折腾的人</strong></summary>

用同一个安装程序，适配任何代理——包括 Claude Code：

```bash
npx skills@latest add mattpocock/skills
```

它会把技能以普通文件的形式写入你的仓库，文件归你所有、可自由编辑。不会在背后自动更新；想拉取最新改动时，执行 `npx skills update` 即可。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的代理中，每个仓库运行一次。它会：

- 询问你想使用哪个议题追踪器（GitHub、Linear 或本地文件）
- 询问你在对工单做分流（triage）时会打哪些标签（`/triage` 依赖标签）
- 询问你想把创建的文档保存到哪里

### 3. 完成——你已经准备好了

## 为什么会有这些技能

我构建这些技能，是为了修复我在使用 Claude Code、Codex 等编码代理时常见的失败模式。

### #1：代理没做我想要的

> "没有人能完全说清楚自己想要什么。"
>
> David Thomas & Andrew Hunt，《[程序员修炼之道](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)》

**问题所在。** 软件开发中最常见的失败模式就是理解错位。你以为开发者知道你要什么，等你看到他做出来的东西——才发现他完全没理解你。

在 AI 时代同样如此。你和代理之间存在沟通鸿沟。解决之道是一场**盘问式对话（grilling session）**——让代理就你要构建的东西提出详尽的细节问题。

**解决方案**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) —— 用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) —— 与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 类似，但增加了更多功能（见下文）

这些是我最受欢迎的技能。它们帮助你在动手之前与代理对齐理解，并深入思考你要做的改动。**每一次**想做改动时都应该用上它们。

### #2：代理太啰嗦了

> "拥有统一的语言（ubiquitous language）后，开发者之间的交流以及代码的表达，都源自同一个领域模型。"
>
> Eric Evans，《[领域驱动设计](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)》

**问题所在：** 在项目初期，开发者和软件的使用者（领域专家）通常说着不同的语言。

我在用代理时也感受到了同样的张力。代理通常被丢进一个项目里，被要求边干边摸索项目里的术语。于是它用 20 个词来表达本该 1 个词就够的事。

**解决方案**是一份共享语言——一份帮助代理解码项目行话的文档。

<details>
<summary>
示例
</summary>

这是我 `course-video-manager` 仓库中的一个 [`CONTEXT.md`](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md) 示例。哪句更容易读？

- **改之前**："当课程某个章节里的一节课被'实体化'（即在文件系统中分配了位置）时，会出现问题"
- **改之后**："materialization 级联出了问题"

这种简洁性会在一次又一次的会话中持续受益。

</details>

这已内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一场盘问式对话，同时帮你与 AI 建立共享语言，并将难以解释的决策记录在 ADR（架构决策记录）中。

很难用语言形容这有多强大。它可能是这个仓库里最酷的一项技术。试试看就知道了。

> [!TIP]
> 共享语言除了减少啰嗦，还有许多其他好处：
>
> - **变量、函数和文件的命名保持一致**，都使用共享语言
> - 因此，**代码库对代理来说更容易导航**
> - 代理**花在思考上的 token 也更少**，因为它有了更简洁的语言可用

### #3：代码跑不通

> "永远迈小而审慎的步伐。反馈的速度就是你的速度上限。永远不要承担太大的任务。"
>
> David Thomas & Andrew Hunt，《[程序员修炼之道](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)》

**问题所在：** 假设你和代理已经对齐了要构建的内容。当代理**仍然**产出一堆垃圾时怎么办？

是时候审视你的反馈循环了。如果没有对代码实际运行情况的反馈，代理就是在盲飞。

**解决方案：** 你需要常规的那一套反馈循环：静态类型、浏览器访问能力，以及自动化测试。

对于自动化测试，红-绿-重构（red-green-refactor）循环至关重要。也就是让代理先写一个失败的测试，再去修复它。这能给代理提供一致的反馈水平，从而产出好得多的代码。

我做了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 技能**，可以插入任何项目。它鼓励红-绿-重构，并为代理提供了大量关于"什么是好测试、什么是坏测试"的指导。

至于调试，我还做了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** 技能，把最佳调试实践封装成一个简单的循环。

### #4：我们造了一个"泥球"

> "每一天都要对系统的设计进行投资。"
>
> Kent Beck，《[解析极限编程](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)》

> "最好的模块是深的。它们通过简单的接口提供大量功能。"
>
> John Ousterhout，《[软件设计哲学](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)》

**问题所在：** 大多数用代理构建的应用都很复杂、难以修改。因为代理能极大加速编码，它们也加速了软件熵增。代码库以前所未有的速度变得越来越复杂。

**解决方案**是一种针对 AI 驱动开发的全新思路：**关心代码的设计**。

这一点已贯穿到这些技能的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 会在创建规格之前，先考问你要触及哪些模块

而至关重要的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 能帮你拯救一个已经变成"泥球"的代码库。我建议每隔几天在你的代码库上跑一次。

### 小结

软件工程的基本功比以往任何时候都更重要。这些技能是我将这些基本功浓缩为可重复实践的最佳尝试，帮助你交付职业生涯中最好的应用。尽情享受吧。

## 参考手册

这些技能按一个维度划分——**谁能调用它们**。**用户调用型**技能只有在你键入时才能触发（例如 `/grill-me`），它们的职责是编排流程。**模型调用型**技能既可以由你触发，也可以在任务匹配时由代理自动取用，它们承载着可复用的纪律。用户调用型技能可以调用模型调用型技能，但绝不会调用另一个用户调用型技能。

### 工程类

我每天用于代码工作的技能。

**用户调用型**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)** —— 询问哪种技能或流程适合你的场景。是本仓库中用户调用型技能的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** —— 盘问式对话，同时构建项目的领域模型，打磨术语并就地更新 `CONTEXT.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)** —— 将议题推进经过一套分流角色的状态机。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** —— 扫描代码库寻找"加深"机会，以可视化 HTML 报告呈现，然后针对你选中的那一个进行盘问式深挖。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** —— 为工程类技能配置仓库（议题追踪器、分流标签、领域文档布局）。每个仓库在使用其他工程类技能前运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)** —— 将当前对话转成规格并发布到议题追踪器。不做访谈——只综合你已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)** —— 将任何计划、规格或对话拆解为一组"示踪弹"工单，每个工单声明其阻塞边——以本地文件中的文本形式，或在真实追踪器上以原生阻塞链接形式。
- **[implement](./skills/engineering/implement/SKILL.md)** —— 根据规格或一组工单构建工作，在预先约定的接缝处驱动 `/tdd`，并在提交前以 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)** —— 将一大块超出单个代理会话容量的工作，规划成议题追踪器上共享的"调研工单地图"——逐一解决，直到通往目的地的路径清晰。

**模型调用型**

- **[prototype](./skills/engineering/prototype/SKILL.md)** —— 构建一次性原型来回答设计问题——针对状态/逻辑问题做一个可运行的终端应用，或针对 UI 做若干截然不同的变体，可从一个路由切换。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)** —— 针对疑难 bug 和性能回退的纪律化诊断循环：复现 → 最小化 → 假设 → 插桩 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)** —— 以高可信度的原始来源调研某个问题，并将结论以带引用的 Markdown 文件形式保存到仓库，以后台代理方式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)** —— 以红-绿-重构循环进行测试驱动开发。一次构建一个垂直切片的功能或修复一个 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)** —— 主动构建和打磨项目的领域模型——对照词汇表质询术语、用边界场景做压力测试，并就地更新 `CONTEXT.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)** —— 设计"深模"的共享纪律与词汇表：大量行为隐藏在小巧的接口背后，放置在干净的接缝处，可通过该接口测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)** —— 自某固定点以来差异的两轴审查：**标准**（是否遵循仓库的编码规范，外加 Fowler 代码坏味基线？）与**规格**（是否忠实地实现了来源议题/PRD？），以并行子代理运行，互不污染。
- **[resolving-merge-conflicts](./skills/engineering/resolving-merge-conflicts/SKILL.md)** —— 逐块处理进行中的 git 合并或变基冲突，依据追溯至双方原始来源的意图来解决，然后完成操作——绝不使用 `--abort`。

### 生产力类

通用工作流工具，不限于代码场景。

**用户调用型**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)** —— 被 relentless 地就某个计划或设计接受访谈，直到决策树的每个分支都被解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)** —— 将当前对话压缩成交接文档，以便另一个代理继续工作。
- **[teach](./skills/productivity/teach/SKILL.md)** —— 跨多个会话教授用户一项新技能或概念，以当前目录作为有状态的教学工作区。
- **[writing-great-skills](./skills/productivity/writing-great-skills/SKILL.md)** —— 写好和编辑好技能的参考手册：让技能可预测的词汇和原则。

**模型调用型**

- **[grilling](./skills/productivity/grilling/SKILL.md)** —— relentless 地就某个计划、决策或想法访谈用户，直到决策树的每个分支都被解决。它是 `grill-me` 和 `grill-with-docs` 背后的可复用循环。
