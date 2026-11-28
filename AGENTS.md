# yudao-base 开发指引

## 项目事实

本项目是单个 Git 仓库，后端为 cloud 结构（模块拆分 -api/-server），使用 Java 8、Spring Boot 2.7.18，具体版本与启用模块以 pom.xml 为准。业务参考样板位于 `yudao-module-system/yudao-module-system-server/`。`yudao-ui/` 目前仅有前端仓库说明文件。

## 开发技能

任务匹配下表时读取相应 SKILL.md；仅加载相关 references。使用芋道技能前读取 [.agents/skills/PROJECT.md](.agents/skills/PROJECT.md)，校准源模板的多仓、版本和路径假设。用户明确要求优先，不因技能模板自动执行初始化、提交或上游同步。

| 技能 | 适用任务 |
|---|---|
| [yudao-init](.agents/skills/yudao-init/SKILL.md) | 初始化项目文档与 Agent 基座 |
| [yudao-brain](.agents/skills/yudao-brain/SKILL.md) | 需求构思与设计探索 |
| [yudao-plan](.agents/skills/yudao-plan/SKILL.md) | 单次会话的任务规划与执行 |
| [yudao-spec](.agents/skills/yudao-spec/SKILL.md) | 复杂功能的规范与任务状态 |
| [yudao-roadmap](.agents/skills/yudao-roadmap/SKILL.md) | 跨会话路线图与进度恢复 |
| [yudao-dev](.agents/skills/yudao-dev/SKILL.md) | 后端、前端及 SQL 开发 |
| [yudao-vuemod](.agents/skills/yudao-vuemod/SKILL.md) | Vue3 与 Vben 功能迁移 |
| [yudao-vbenmod](.agents/skills/yudao-vbenmod/SKILL.md) | Vben 不同 UI 模式转换 |
| [yudao-doc](.agents/skills/yudao-doc/SKILL.md) | 芋道架构、规范与问题排查 |
| [yudao-audit](.agents/skills/yudao-audit/SKILL.md) | 代码与设计审查 |
| [yudao-compare](.agents/skills/yudao-compare/SKILL.md) | 两个工程或版本的代码对比 |
| [yudao-sync](.agents/skills/yudao-sync/SKILL.md) | 官方上游增量适配 |
| [yudao-commit](.agents/skills/yudao-commit/SKILL.md) | 用户要求的 Git 提交与提交信息 |

## 验证

后端从根目录按实际模块路径验证，例如 `mvn -pl yudao-module-system/yudao-module-system-server -am compile`，按变更选择相关测试。前端源码未获取前不运行 pnpm 检查。文档和技能调整检查 frontmatter、相对引用与目录完整性。
