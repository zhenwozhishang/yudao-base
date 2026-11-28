# 芋道项目技能

已从 `E:\yudao-skills` 整理 13 个技能及其配套 references，统一存放于本项目 `.agents/skills/`。来源版本与适配边界见 [PROJECT.md](PROJECT.md)。源仓库的 `.git` 未复制。

## 使用

在任务中指定技能名（如 `$yudao-dev`），或要求读取对应 SKILL.md。项目根 [AGENTS.md](../../AGENTS.md) 提供任务路由。使用前读取 PROJECT.md，再按需读取技能和相关参考资料。

| 技能 | 用途 |
|---|---|
| [yudao-init](yudao-init/SKILL.md) | 初始化项目文档与 Agent 基座 |
| [yudao-brain](yudao-brain/SKILL.md) | 需求构思与设计探索 |
| [yudao-plan](yudao-plan/SKILL.md) | 单次会话的任务规划与执行 |
| [yudao-spec](yudao-spec/SKILL.md) | 复杂功能的规范与任务状态 |
| [yudao-roadmap](yudao-roadmap/SKILL.md) | 跨会话路线图与进度恢复 |
| [yudao-dev](yudao-dev/SKILL.md) | 后端、前端及 SQL 开发 |
| [yudao-vuemod](yudao-vuemod/SKILL.md) | Vue3 与 Vben 功能迁移 |
| [yudao-vbenmod](yudao-vbenmod/SKILL.md) | Vben 不同 UI 模式转换 |
| [yudao-doc](yudao-doc/SKILL.md) | 芋道架构、规范与问题排查 |
| [yudao-audit](yudao-audit/SKILL.md) | 代码与设计审查 |
| [yudao-compare](yudao-compare/SKILL.md) | 两个工程或版本的代码对比 |
| [yudao-sync](yudao-sync/SKILL.md) | 官方上游增量适配 |
| [yudao-commit](yudao-commit/SKILL.md) | 用户要求的 Git 提交与提交信息 |

## 本项目适配

- 单 Git 仓库、cloud 的 -api/-server 结构，默认后端类型已改为 cloud。
- 基线改为 Java 8 / Spring Boot 2.7.18 / Flowable 6.8.0，校验与注入示例改为 javax。
- 前端目录只有仓库说明，前端技能保留备用，源码到位后再执行。
- 保留源技能的模板和分栈资料；涉及其他工程的说明只用于对比，不代表本地存在这些工程。
- 后续从源目录更新时审阅差异，保留 PROJECT.md 和项目适配内容；不要直接覆盖项目内副本。
