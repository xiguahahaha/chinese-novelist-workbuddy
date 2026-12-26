<div align="center">

# chinese-novelist · WorkBuddy 适配版

### 让 AI 为你写完一整部中文小说

[![Version](https://img.shields.io/badge/version-2.4.0--wb.2-blue)](../../releases)
[![WorkBuddy Skill](https://img.shields.io/badge/WorkBuddy-Skill-blue)](https://www.workbuddy.cn)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

上游版本：[PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) · `v2.4.0`（`2d37dee`）

</div>

> **这是 fork，不是原项目。**
>
> 创作流程、写作规则和参考资料来自上游（MIT 许可），本仓库只做一件事：**把 Agent Teams、小说书房、状态机这些能力落到 WorkBuddy 的实际工具和目录上**。写作规则与上游保持一致，因此上游每次发版都能低成本合并过来。

---

## 目录

- [它解决什么问题](#它解决什么问题)
- [这个 fork 改了什么](#这个-fork-改了什么)
- [快速开始](#快速开始)
- [兼容性](#兼容性)
- [使用过程](#使用过程)
- [创作记忆](#创作记忆)
- [小说书房](#小说书房)
- [创作流程](#创作流程)
- [输出结构](#输出结构)
- [状态机与脚本](#状态机与脚本)
- [常见问题](#常见问题)
- [内置参考资料](#内置参考资料)
- [与上游同步](#与上游同步)
- [变更说明](CHANGELOG.md)
- [致谢与许可](#致谢与许可)

---

## 它解决什么问题

脑子里有个故事，却总卡在“然后呢”？

这个 Skill 让 Agent 按「问答定方向 → 出大纲 → 逐章写 → 自动校验」走完一部长篇，而不是写两章就散架：

| 能力 | 说明 |
|------|------|
| **三层递进问答** | 核心定位必答 3 问，深度定制可选 5 问，支持随机生成或整段跳过 |
| **创作记忆** | 记住你偏好的题材、视角和文风，下次少问几轮 |
| **中断续写** | 意外中断后重开对话即可，自动从断点章节继续 |
| **三种写作模式** | 串行 / 子 Agent 并行 / Agent Teams，按篇幅和环境选 |
| **状态机** | 章节状态由脚本统一提交（加锁 + 原子写回），并行写作不互相覆盖 |
| **小说书房** | 本地只读工作台：书架、进度、正文、审读报告，写的时候就能看 |
| **自动校验** | 脚本校验状态与字数，问题派回原写作 Agent 修复，最多 3 轮 |
| **章节衔接** | 摘要记录「事件后果 + 人物当前处境 + 未了事项」，后章不靠猜 |

---

## 这个 fork 改了什么

适配只动了 **3 个流程/说明文件**（`SKILL.md` + 两个 phase 文档）和 README / ROADMAP / `.gitignore`；其余上游文件与 `v2.4.0`（`2d37dee`）逐字节一致。本仓库另有自有的 `CHANGELOG.md`、`AI-PROHIBITED.md` 和 `.github/workflows/test.yml`；去掉了上游的赞助 banner 和 `.github/FUNDING.yml`。

| 改动点 | 上游写法 | 本 fork |
|--------|----------|---------|
| **Agent Teams 实现** | 抽象描述（“用环境提供的团队/任务机制”） | 落到 WorkBuddy Agent 工具：`team_name` 组队、`SendMessage` 通讯、`bypassPermissions` 免确认、`max_turns` 防失控；认领与提交走 `chapter-state.mjs` |
| **写作模式选择** | 需手动开启的通用说明 | 直接给出 WorkBuddy 的派生参数与成员 prompt |
| **安装目录示例** | `~/.claude/skills/...` | `~/.workbuddy/skills/chinese-novelist-workbuddy/...` |
| **书房启动** | 通用说明 | 补 WorkBuddy 落法：`--detach` 后台起、地址发给用户、内置浏览器预览开 localhost |
| **安装方式** | `npx skills add` | 放进 WorkBuddy 技能目录（见下一节） |
| **上游赞助与推广** | Infistar banner / `.github/FUNDING.yml` / 个人微信二维码 | banner 与 FUNDING 移除；官方吹水群二维码保留在[致谢区](#致谢与许可)（官方群，非个人渠道） |

适配涉及的流程文件：

```
SKILL.md
references/flows/phase2-planning.md
references/flows/phase3-writing.md
```

> 上游 `v2.4.0` 删掉了 `references/flows/shared-infrastructure.md`（内容拆进 `SKILL.md` 与 `chapter-checklist.md`），所以原来那处路径适配改写进 `SKILL.md` 的 `{skillBaseDir}` 说明里。

> 换句话说：**上游负责写得更好，本 fork 负责在 WorkBuddy 里跑得起来。** 如果你用的是 Claude Code / Codex / Cursor，请直接用[上游仓库](https://github.com/PenglongHuang/chinese-novelist-skill)。

---

## 快速开始

### 1. 安装

把整个目录放进 WorkBuddy 的技能目录：

```bash
# 用户级：所有项目可用
~/.workbuddy/skills/chinese-novelist-workbuddy/

# 项目级：仅当前项目可用
<项目根目录>/.workbuddy/skills/chinese-novelist-workbuddy/
```

Windows 下用户级目录是 `C:\Users\<你的用户名>\.workbuddy\skills\`。

放入后新开一个会话，WorkBuddy 会按 `SKILL.md` 的 `description` 自动匹配。

### 2. 触发

```
使用 chinese-novelist 帮我写一部小说
```

写一段你想看的故事方向即可，剩下的问答由 Skill 引导。

### 3. 升级 / 卸载

- **升级**：用仓库最新内容覆盖整个技能目录，已写的小说不会被影响（它们在 `./.chinese-novelist/` 下）
- **卸载**：删除该技能目录即可

---

## 兼容性

三种写作模式对宿主能力的要求不同，达不到就自动降级，不会失败：

| 能力要求 | 串行 | 子 Agent 并行 | Agent Teams |
|----------|------|---------------|-------------|
| 单 Agent 即可 | ✅ | — | — |
| 需要派生子 Agent | — | ✅ | ✅ |
| 需要 Agent 间通讯 | — | — | ✅ |
| 中断续写 | ✅ | ✅ | ✅ |
| 适用篇幅 | 短中篇 / 求稳 | 中长篇 / 求快 | 长篇 / 多线并进 |

本 fork 的 Agent Teams 按 WorkBuddy 的 `team_name` + `SendMessage` 实现；宿主不具备团队能力时，`phase3-writing.md` 会回退到「子 Agent 并行」，创作质量不受影响。

所有脚本（字数、状态、校验、书房）都依赖 **Node.js ≥ 16**，零第三方依赖，不需要 `npm install`。

---

## 使用过程

<p align="center">
  <img src="assets/creation-flow-q.png" width="820" alt="创作流程：初始化 → 三层问答 → 规划确认 → 写作模式选择 → 全自动创作与校验修复 → 全稿完成；小说书房全程伴读"/>
</p>

<table align="center">
  <tr>
    <td align="center"><b>Phase 1 — 交互问答</b></td>
    <td align="center"><b>Phase 2 — 规划确认</b></td>
  </tr>
  <tr>
    <td><img src="assets/phase1-qa.png" width="400"/></td>
    <td><img src="assets/phase2-plan.png" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Phase 3 — 逐章创作</b></td>
    <td align="center"><b>Phase 4 — 完稿输出</b></td>
  </tr>
  <tr>
    <td><img src="assets/phase3-writing.png" width="400"/></td>
    <td><img src="assets/phase4-done.png" width="400"/></td>
  </tr>
</table>

---

## 创作记忆

偏好保存在 `user-preferences.json`，跨项目复用：题材类型、叙事风格、章节数量倾向、文字密度。第二次创作时，已确认过的习惯不再追问。

<p align="center">
  <img src="assets/memory-demo.png" width="600"/>
</p>

---

## 小说书房

上游 `v2.4.0` 的本地只读工作台。写完的章节不再是散落的文件：书架、章节进度、正文与创作资料一目了然，文件变动实时刷新；审读报告还会对全书做机械比对——节奏突变、人物断档、口头禅落实，尽收眼底。

<table>
  <tr>
    <td align="center"><b>书架 · 全部作品与进度</b></td>
    <td align="center"><b>审读报告 · 全书体检</b></td>
  </tr>
  <tr>
    <td><img src="assets/workbench-shelf.png" width="400"/></td>
    <td><img src="assets/workbench-report.png" width="400"/></td>
  </tr>
</table>

**怎么打开**：进入第三阶段时 Skill 会自动在后台启动（`--detach`），把地址发给你；你也可以随时说「打开书房」「看看我写的小说」。手动启动：

```bash
node {skillBaseDir}/scripts/visual/workbench.mjs --workspace <作品集合目录> --detach
```

- 地址默认 `http://127.0.0.1:5112/`，端口被占用时用 `--port` 指定；已有实例会自动复用，不会重复启动
- WorkBuddy 下把打印出的地址直接发给用户即可，内置浏览器预览能开 localhost
- 页面**只读**，唯一的写入是「设置」里保存工作区偏好；不需要时只关掉本次启动的进程，别按名字杀所有 Node

---

## 创作流程

```mermaid
flowchart TD
    A["Phase 0 初始化<br/>加载偏好 · 检测未完成项目"] --> B["Phase 1 三层问答<br/>L1 核心定位 · L2 深度定制 · L3 标题"]
    B --> C["Phase 2 规划 + 确认<br/>大纲 · 人物档案 · 写作计划 JSON · 文风基准 · 预建章节摘要"]
    C --> D{"Phase 2.5 写作模式"}
    D -->|"串行"| E
    D -->|"子 Agent 并行"| E
    D -->|"Agent Teams"| E
    E["Phase 3 逐章创作<br/>写前分析 → 撰写 → 去 AI 味 → 字数检查 → 摘要<br/>状态：pending → in_progress → validating → completed"]
    E --> F["Phase 4 脚本校验与修复<br/>validate_project.mjs · 别人为改写 · 最多 3 轮"]
    F -->|"全部通过"| G["全稿完成"]
    F -->|"3 轮仍不通过"| H["needs_attention<br/>报告未通过章节"]
    E -.->|"后台常驻"| W["小说书房<br/>只读 · SSE 实时刷新"]
```

### Phase 0：初始化

读取 `user-preferences.json`，扫描是否有 `in_progress` 章节可续写，给出个性化开场。

### Phase 1：三层问答

- **Layer 1（必答，3 问）**：题材创意、主角设定、核心冲突
- **Layer 2（可跳过）**：世界观、叙事视角、核心主题、读者定位、章节数量、每章字数
- **Layer 3**：根据创意元素生成候选标题，选一个或自定义

每个问题都能随机生成，也能直接说「跳过」「都用默认」。

### Phase 2：规划 + 确认

生成 `01-大纲.md`（含设定与事实词典）、`00-人物档案.md`、`03-文风基准.md`、`02-写作计划.json`，并用 `init_chapter_summaries.mjs` 预建 `99-章节摘要.md` 的全部章节标题，展示给你确认后才动笔。

### Phase 2.5：选择写作模式

确认规划后选择串行、子 Agent 并行或 Agent Teams。

### Phase 3：逐章创作

不再逐章确认，按 [chapter-checklist.md](references/flows/chapter-checklist.md) 的阶段 A–D 连续写作；每章的状态流转都交给 `chapter-state.mjs`，收尾写入摘要与进度，可随时中断。开写第一章前书房自动启动。

### Phase 4：校验与修复

主 Agent 调用 `validate_project.mjs` 检查章节状态与字数，把未通过项**派回原写作 Agent**修复（最多 3 轮），而不是自己动手重写；三轮后仍不通过则标 `needs_attention` 并如实报告。**连贯性与文字质量由 Agent 审读，最终仍需作者把关**——这不是一键出书的魔法。

---

## 输出结构

```
.chinese-novelist/
├── user-preferences.json              # 用户偏好（跨项目共享）
└── 20260412-143000-午夜列车/
    ├── 00-人物档案.md                  # 主角、反派、配角档案
    ├── 01-大纲.md                      # 故事概述、章节规划 + 设定与事实词典
    ├── 02-写作计划.json                # 章节状态、字数、重试次数、写作模式
    ├── 03-文风基准.md                  # 文风指纹、基准段落、AI 味负面清单
    ├── 99-章节摘要.md                  # 预建全章标题，每章收尾原位填写摘要
    ├── 第01章-最后一班列车.md
    ├── 第02章-消失的乘客.md
    └── ...
```

> 上游 `v2.4` 起默认输出到 `./.chinese-novelist/`（旧版是 `./chinese-novelist/`）。旧项目不需要搬家，`chapter-state.mjs --reconcile` 会先报告缺口再按需补记。

---

## 状态机与脚本

全部是零依赖 Node 脚本，位于 `scripts/writing/`（书房在 `scripts/visual/`）。`{skillBaseDir}` 指技能安装目录的绝对路径，必须用绝对路径调用——相对路径 `scripts/...` 只存在于源码目录，用户项目解析不到。

### chapter-state.mjs — 章节状态统一提交

状态流：`pending → in_progress → validating → completed`，失败进 `failed`（重试计数 +1），修复时回到 `in_progress`。

```bash
node {skillBaseDir}/scripts/writing/chapter-state.mjs --project <小说目录> --chapter 1 --status in_progress
node {skillBaseDir}/scripts/writing/chapter-state.mjs --project <小说目录> --chapter 1 --status validating
node {skillBaseDir}/scripts/writing/chapter-state.mjs --project <小说目录> --chapter 1 --status completed

# 全书对账：先只报告缺章/冲突，--apply 才备份并回填
node {skillBaseDir}/scripts/writing/chapter-state.mjs --project <小说目录> --reconcile
node {skillBaseDir}/scripts/writing/chapter-state.mjs --project <小说目录> --reconcile --apply
```

脚本加锁后重读、原子写回，并自动填入实测字数与通过标记——并行写作时不会互相覆盖，也**不允许手工改 `completed` 绕过门槛**。

### validate_project.mjs — 全书校验（Phase 4）

```bash
node {skillBaseDir}/scripts/writing/validate_project.mjs <小说目录> --json
```

按写作计划逐章检查状态并统计字数，回填 `wordCount` / `wordCountPass` / `validation`，保留 `status` 与 `retryCount`。退出码：`0` 通过 / `1` 未通过 / `2` 脚本或读取错误。

### check_chapter_wordcount.mjs — 字数检查

```bash
# 单章
node {skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs <章节文件> 3000 --json

# 全部章节（按章号数值排序，第 10 章不会排在第 2 章前面）
node {skillBaseDir}/scripts/writing/check_chapter_wordcount.mjs --all <小说目录> --json
```

退出码：`0` 达标 / `1` 不足 / `2` 错误。若环境没有 Node，脚本会明确报错而**不会退化成模型估算**——模型数字数不可靠，这正是脚本存在的理由。

### init_chapter_summaries.mjs — 预建章节摘要骨架

```bash
node {skillBaseDir}/scripts/writing/init_chapter_summaries.mjs <小说目录> --json
```

按写作计划在 `99-章节摘要.md` 里预建全部 `## 第{XX}章 {标题}` 小节，重跑只补缺失标题、保留已有内容；框架冲突时退出码为 `1`。

---

## 常见问题

<details>
<summary><b>装好了但不会触发？</b></summary>

检查 `SKILL.md` 是否在技能目录的**根层**（不是多包了一层文件夹），然后新开会话。触发语也可以更直接：`用 chinese-novelist 写小说`。
</details>

<details>
<summary><b>中断了怎么接着写？</b></summary>

直接说「继续上次的小说」。Phase 0 会扫描 `02-写作计划.json` 中的未完成章节并续写，不需要你指认写到第几章。
</details>

<details>
<summary><b>报错 `node: command not found` / “不是内部或外部命令”？</b></summary>

安装 [Node.js](https://nodejs.org/) ≥ 16 后再跑。没有 Node 时字数校验、状态提交和书房都不可用，写作可以继续，但报告会注明「未经脚本校验」。
</details>

<details>
<summary><b>书房打不开 / 端口被占用？</b></summary>

默认端口 5112。先看 Skill 打印的日志（系统临时目录 `novel-workbench-<端口>.log`）；端口冲突时用 `--port` 换一个再启动。已在运行会自动复用并打印地址，不要重复起进程。
</details>

<details>
<summary><b>章节卡在 `validating` 或项目变成 `needs_attention`？</b></summary>

`validating` 表示正文写完但摘要/字数记录还没收尾，让 Agent 补完再提交 `completed`；`needs_attention` 表示三轮修复后仍有未通过项，报告里会列出具体章节和失败类型，按提示补写即可继续。
</details>

<details>
<summary><b>Agent Teams 起不来？</b></summary>

确认当前会话支持多 Agent 团队模式。不支持时改用「子 Agent 并行」，连贯性由大纲和摘要保证，质量不受影响。
</details>

<details>
<summary><b>写出来的文风不是我想要的？</b></summary>

Phase 1 的 Layer 2 里提供你喜欢的作品片段，Phase 2 会生成 `03-文风基准.md`（文风指纹 + 基准段落 + AI 味负面清单），后续章节按它对齐。
</details>

<details>
<summary><b>能改篇幅吗？</b></summary>

可以。在 Layer 2 指定章节数量和每章字数；每章下限写在写作计划的 `minWordsPerChapter`（缺省 3000），Phase 3/4 按它判定。
</details>

<details>
<summary><b>旧项目（v2.3 时代）能直接续写吗？</b></summary>

能。`03-文风基准.md` 缺失会按已有章节或题材补生成；大纲里的「章节摘要」区会迁移到 `99-章节摘要.md`；`chapter-state.mjs --reconcile` 先给你缺口清单，`--apply` 才回填。旧章节不会自动标 `completed`，仍需核对内容。
</details>

---

## 内置参考资料

<details>
<summary><b>流程文档（references/flows/）</b></summary>

| 文件 | 内容 |
|------|------|
| `phase0-initialization.md` | Phase 0：初始化与偏好加载 |
| `phase1-layer1-core.md` | Phase 1 Layer 1：核心定位问答（Q1–Q3） |
| `phase1-layer2-customize.md` | Phase 1 Layer 2：深度定制问答 |
| `phase1-layer3-title.md` | Phase 1 Layer 3：标题生成 |
| `phase2-planning.md` | Phase 2：规划与写作计划生成 |
| `phase3-writing.md` | Phase 3：疯狂创作（三种写作模式） |
| `phase4-validation.md` | Phase 4：自动校验与修复 |
| `chapter-checklist.md` | 逐章清单（阶段 A–D，所有模式共用） |
| `chapter-state.md` | 章节状态与落盘契约（状态机唯一事实源） |

</details>

<details>
<summary><b>写作指南（references/guides/）</b></summary>

| 文件 | 内容 |
|------|------|
| `chapter-guide.md` | 章节写作指南、中文文学技法、质量检查 |
| `hook-techniques.md` | 13 种结尾钩子 |
| `character-building.md` | 人物塑造技法 |
| `dialogue-writing.md` | 对话写作规范 |
| `plot-structures.md` | 情节结构模板 |
| `content-expansion.md` | 内容扩充技巧（含分题材策略、实例对比） |
| `outline-template.md` | 大纲与设定词典模板 |
| `character-template.md` | 人物档案模板 |
| `chapter-template.md` | 章节文件模板 |
| `summary-template.md` | 章节摘要模板 |
| `title-guide.md` | 小说标题生成指南 |

</details>

---

## 与上游同步

版本号规则：`<上游版本>-wb.<适配版本>`，例如 `2.4.0-wb.2` 表示基于上游 `v2.4.0` 的第 2 次 WorkBuddy 适配（`-wb.1` 是首版适配）。

同步用三方合并，不再逐文件手抄：

```bash
git remote add upstream https://github.com/PenglongHuang/chinese-novelist-skill.git
git fetch upstream

# 以旧版上游为基线重放适配，再把上游新版合进来
git checkout -b sync v2.4.0        # 换成当前适配所基于的上游 tag
# 把适配改动提交成一个 commit，然后：
git merge upstream/master
```

冲突预期只出现在上表那 3 个流程文件 + README / ROADMAP / `.gitignore`；如果上游动了 `chapter-state.mjs` 的状态语义或脚本入参，合并后要顺手复核 `phase3-writing.md` 里 WorkBuddy 那一段。

Roadmap 见 [ROADMAP.md](ROADMAP.md)，版本变更与本地安装/验证记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 致谢与许可

- 原项目：[PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill)，作者 **PenglongHuang**
- 本仓库是其在 WorkBuddy 上的适配分支，写作规则与参考资料均来自原项目

代码与文档以 [MIT](LICENSE) 许可发布，原始版权声明保留在 `LICENSE` 中。示例截图来自上游仓库。

**上游社区**（写作规则、上游功能相关）：[Discussions](https://github.com/PenglongHuang/chinese-novelist-skill/discussions) · [Issues](https://github.com/PenglongHuang/chinese-novelist-skill/issues) · 或扫码加入上游官方吹水群：

<p align="center">
  <img src="assets/wechat-group-qr.png" width="240" alt="chinese-novelist 官方吹水群二维码"/>
</p>

关于本 fork 的问题请提到本仓库 [Issues](../../issues)；关于写作规则本身的问题，欢迎回到[上游仓库](https://github.com/PenglongHuang/chinese-novelist-skill)反馈。
