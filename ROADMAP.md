# Roadmap

> 这里是 **WorkBuddy 适配分支**的路线图：只跟踪与上游不同的部分。
>
> 写作规则本身的功能规划请看[上游 Roadmap](https://github.com/PenglongHuang/chinese-novelist-skill/blob/master/ROADMAP.md)。
>
> 变更记录见 [CHANGELOG.md](CHANGELOG.md)。

## 已完成

- **2.4.0-wb.2** — 跟随上游 `master`（`2d37dee`，2026-12-19）
  - 上游交流区由个人微信二维码改为「chinese-novelist 官方吹水群」二维码（`assets/wechat-group-qr.png`）；README 致谢区补上游社区入口与官方群二维码
  - 合并上游 `master`（`git merge upstream/master`），流程文件与脚本零改动

- **2.4.0-wb.1** — 跟随上游 `v2.4.0`（含 `master` 上的审读分析修复）重建适配
  - Agent Teams 仍落到 WorkBuddy Agent 工具（`team_name` / `SendMessage` / `bypassPermissions` / `max_turns`），并把认领与提交接到上游新的 `chapter-state.mjs` 状态机（加锁 + 原子写回，并行不互相覆盖）
  - 小说书房在 WorkBuddy 下的启动说明补齐：`--detach` 后台起、地址发给用户、内置浏览器预览开 localhost
  - `{skillBaseDir}` 示例改为 `~/.workbuddy/skills/chinese-novelist-workbuddy/`（上游删掉了 `shared-infrastructure.md`，示例并入 `SKILL.md`）
  - 去掉上游的赞助商 banner、个人微信二维码与 `.github/FUNDING.yml`
  - 重写 README / ROADMAP：fork 声明、兼容性矩阵、书房章节、状态机与脚本说明、FAQ、Mermaid 流程图
- **2.3.2-wb.1** — 基于上游 `v2.3.2` 重建，只保留 4 处适配改动
  - Agent Teams 落到 WorkBuddy Agent 工具（`team_name` / `SendMessage` / `bypassPermissions` / `max_turns`）
  - 写作模式选择、字数脚本路径改为 `~/.workbuddy/skills/chinese-novelist-workbuddy/`
  - 补充 `.gitignore`
  - 重写 README：fork 声明、兼容性矩阵、FAQ、Mermaid 流程图

## 进行中

- **上游跟随** — 上游每发一版，以三方合并（`v<旧版>` → 适配提交 → `master`）方式重放适配，不再逐文件手抄

## 计划中

- **无 Node 环境的兜底** — 字数检查、状态提交、书房都依赖 Node ≥16；若确实遇到无 Node 的 WorkBuddy 环境，再评估等价实现
- **实操 FAQ 扩充** — 收集 WorkBuddy 下的真实踩坑：超长上下文、并行写入冲突、书房端口占用、偏好重置
- **多开与并发** — 同一项目同时开两个会话写作的互斥策略
