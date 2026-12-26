# 变更说明

本文件记录 **WorkBuddy 适配分支**的每次变更：同步了上游哪些东西、适配改了哪里、本地安装与验证结果。写作规则本身的更新日志见[上游 Releases](https://github.com/PenglongHuang/chinese-novelist-skill/releases)。

版本号规则：`<上游版本>-wb.<适配版本>`。

---

## 2.4.0-wb.2 — 2026-12-26

### 一、同步上游 `master`（`2d37dee`，2026-12-19）

上游只有 2 个提交、3 个文件：

| 变更 | 说明 |
|---|---|
| 交流区二维码更换 | README「交流」区由**作者个人微信二维码**改为**「chinese-novelist 官方吹水群」二维码**（新增 `assets/wechat-group-qr.png`，删除 `assets/wechat-personal-qr.png`） |
| 合并方式 | `git merge upstream/master`，无流程文件 / 脚本 / 参考资料改动，无适配冲突需要重放 |

### 二、WorkBuddy 适配跟进

- README「致谢与许可」新增「上游社区」入口（Discussions / Issues / 官方吹水群二维码），二维码沿用上游 `assets/wechat-group-qr.png`；fork 自身问题仍走本仓库 Issues
- 更新「这个 fork 改了什么」：赞助 banner 与 `.github/FUNDING.yml` 仍移除，官方群二维码保留（官方渠道，非个人微信）；补充说明仓库自有文件 `CHANGELOG.md` / `AI-PROHIBITED.md` / `.github/workflows/test.yml`
- 版本标识：README badge 与 `SKILL.md` 上游基线更新为 `v2.4.0`（`2d37dee`）
- 合并时已存在的前两次提交（`a3c3b30` CI 测试工作流、`c5b9286` AI-PROHIBITED.md）原样保留

### 三、验证

- `node scripts/visual/tests/run.mjs` 与写作脚本测试（`validate_project` / `init_chapter_summaries`）全绿
- 与上游 `master` 的差异仍只见适配面（3 个流程/说明文件 + README / ROADMAP / `.gitignore` + 资产替换）
- 本地技能目录 `~/.workbuddy/skills/chinese-novelist-workbuddy/` 已同步本次改动（README / ROADMAP / CHANGELOG / 群二维码）

---

## 2.4.0-wb.1 — 2026-12-11

### 一、同步上游 `v2.4.0`（master `15b6100`，含 11-25 的审读分析修复）

| 变更 | 说明 |
|---|---|
| **小说书房**（新增） | `scripts/visual/`：本地只读工作台，书架 / 章节进度 / 正文 / 创作资料 / 审读报告；SSE 随文件刷新；后台默认端口 5112，`--detach` 启动、已有实例自动复用 |
| **章节状态机**（新增） | `scripts/writing/chapter-state.mjs`：`pending → in_progress → validating → completed`（失败 `failed`），加锁后重读再原子写回，自动回填实测字数；另有 `--reconcile [--apply]` 全书对账 |
| **全书校验**（改写） | `scripts/writing/validate_project.mjs`：按写作计划检查状态与字数，回填 `wordCount` / `wordCountPass` / `validation`，问题派回原写作 worker，最多 3 轮，未过标 `needs_attention` |
| **摘要骨架**（新增） | `scripts/writing/init_chapter_summaries.mjs`：规划阶段预建 `99-章节摘要.md` 全部章标题，重跑只补缺失 |
| **脚本目录** | `scripts/check_chapter_wordcount.mjs` → `scripts/writing/check_chapter_wordcount.mjs` |
| **输出目录** | `./chinese-novelist/` → `./.chinese-novelist/`（旧项目无需搬家） |
| **文档调整** | 删除 `references/flows/shared-infrastructure.md`（拆入 `SKILL.md`、`chapter-checklist.md`）；新增 `chapter-state.md`、`guides/summary-template.md`；`SKILL.md` 重写阶段说明并加入「只读书房入口」 |
| **其他** | 上游新增赞助 banner、作者个人微信二维码、`.github/FUNDING.yml`、`docs/` 忽略项 |

### 二、WorkBuddy 适配（保留，并跟到新流程）

| 改动点 | 上游写法 | 本 fork |
|---|---|---|
| Agent Teams 实现 | 抽象描述（“用环境提供的团队/任务机制”） | WorkBuddy Agent 工具：`team_name` 组队、`SendMessage` 通讯、`bypassPermissions` 免确认、`max_turns` 防失控 |
| 章节认领与提交 | 主 Agent / worker 自行处理 | 统一走 `chapter-state.mjs`（旧版手改 JSON `status` 的做法，在 v2.4 状态机下等于绕过门槛） |
| `{skillBaseDir}` 示例 | `~/.claude/skills/...` | `~/.workbuddy/skills/chinese-novelist-workbuddy/`；因上游删掉了 `shared-infrastructure.md`，这条说明并入 `SKILL.md` |
| 书房启动 | 通用说明 | 补 WorkBuddy 落法：`--detach` 后台起、地址直接发给用户、内置浏览器预览可开 localhost、不要反复重启换端口 |
| 赞助内容 | banner / 作者微信 / FUNDING | 移除，避免把用户引到上游作者的个人渠道 |

适配只动 **3 个流程/说明文件**（`SKILL.md`、`references/flows/phase2-planning.md`、`references/flows/phase3-writing.md`）与 README / ROADMAP / `.gitignore`；其余文件与上游 `v2.4.0` 逐字节一致。

### 三、本地安装

- 目录改名：`~/.workbuddy/skills/chinese-novelist-skill` → **`~/.workbuddy/skills/chinese-novelist-workbuddy`**，与仓库命名、文档里的 `{skillBaseDir}` 示例对齐
- 旧目录（v2.3.1 + 旧适配）已逐文件比对：差异均为旧版适配与上游旧文件，无本地独有内容 → 归档到 `~/.workbuddy/_skill_archive_2026-12-11/chinese-novelist-skill`
- 安装方式：整仓内容（不含 `.git`）覆盖到技能目录，`SKILL.md` 位于目录根层

### 四、验证（2026-12-11，Windows / Node v22.23.4）

| 项目 | 结果 |
|---|---|
| 脚本单测 `validate_project.test.mjs` | 6/6 通过 |
| 脚本单测 `init_chapter_summaries.test.mjs` | 6/6 通过 |
| 真实项目「锈水」（25 章 / 83,004 字）副本上跑 `validate_project --json` | `25/25 通过`，退出码 0 |
| `check_chapter_wordcount --all` | 全章达标（第 1 章 3,316 字） |
| `chapter-state --reconcile`（只读） | `missingSummaries: []`、`conflicts: []`、`issues: []` |
| `init_chapter_summaries` | `action: unchanged`，保留既有摘要内容 |
| 书房 `workbench.mjs --detach` | 首页 200（5,852 B）、`/api/projects` 200（读到「锈水」25/25 章）、`app.js` / `styles.css` / vendor 静态资源全部 200 |

### 五、已知差异与注意

- `init_chapter_summaries` 会对旧项目的 `99-章节摘要.md` 报「标题与计划不一致」（旧项目标题写法与新版计划不同）。它**只提示不修改**文件，需要人工决定是否对齐。
- Windows 工作树是 CRLF、仓库是 LF，逐字节比对前必须先做行尾归一化，否则会看到「所有文件都变了」的假 diff。
- 仓库历史已重建为「上游历史 + 适配提交」的合并结构，首个适配版本保留了 `v2.3.2-wb.1` 标签，便于回溯。

---

## 2.3.2-wb.1 — 2026-10-30

- 基于上游 `v2.3.2` 重建，只保留 4 处适配改动
  - Agent Teams 落到 WorkBuddy Agent 工具（`team_name` / `SendMessage` / `bypassPermissions` / `max_turns`）
  - 写作模式选择、字数脚本路径改为 `~/.workbuddy/skills/chinese-novelist-workbuddy/`
  - 补充 `.gitignore`
  - 重写 README：fork 声明、兼容性矩阵、FAQ、Mermaid 流程图
