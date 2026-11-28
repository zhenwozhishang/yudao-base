---
name: yudao-roadmap
description: 芋道（yudao / ruoyi-vue-pro）跨会话长期项目路线图管理工具。把数月、200+ 任务、10+ 会话的大型工程压缩到单文件 docs/roadmap.md，让 AI 在每次新会话中自动从上次断点接续，跑「规划 → 执行 → 审计 → 修复 → 收尾」5 步循环，把整段工程持续推进到完成。当用户说"上次开发到哪了"、"继续上次的工程"、"连续跑几个 sprint"、"这个大功能分阶段做"、"roadmap"等，或使用 /yudao-roadmap 时触发。填补 yudao-plan（单会话）与 yudao-spec（单功能）之间的空缺。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# Yudao Roadmap — 跨会话长期路线图

把大型工程压缩到单文件 `docs/roadmap.md`，跨会话自动断点续传，跑「规划 → 执行 → 审计 → 修复 → 收尾」5 步循环。

## 产物落点自适应

- **看板模式**（默认优先检测）：目标项目存在 `docs/00-文档说明.md` 编号文档体系（yudao-init 生成的项目）时，进度与断点登记到 `00-进行中/01-当前工作任务与进度.md` 看板，**不生成 roadmap.md**——看板是进度唯一入口（映射约定见该项目的 00-文档说明「技能产物落点映射」）
- **单文件模式**：其余项目默认 `docs/roadmap.md`（本文后续章节以单文件模式描述；看板模式下 11 章节信息映射为看板任务行 + 关联文档链接）

## 铁律（六大防呆）

1. **禁误删 checkbox**：维护 roadmap.md 时只允许改状态标记（`[ ]` ↔ `[x]`、⏳ → ✅），禁止删除任务行
2. **禁审计编造**：审计阶段调 `yudao-audit --auto`，问题清单必须来自真实审计输出，禁止凭空生成
3. **禁跨会话扩张**：执行阶段发现规划外需求时只登记到「待规划」区，不在本轮私自开做
4. **禁 commit 暴露内部进程**：提交信息用 `yudao-commit` 简单模式，不写" roadmap 第 N 轮"之类的过程性描述
5. **单一权威源**：进度只认 docs/roadmap.md，禁止另建进度文件
6. **占位永不丢失**：`待补` / `TODO_COMMIT` 占位符回填后原位置必须留有内容，不得留空

## 子命令

```
/yudao-roadmap <path>                       # 默认：自动衔接执行下一批 3 轮循环
/yudao-roadmap <path> --rounds N            # 指定循环轮数（1 ≤ N ≤ 10）
/yudao-roadmap <path> --dry-run             # 只规划不执行
/yudao-roadmap <path> --status              # 只展示进度
/yudao-roadmap <path> --backfill            # 只回填占位 commit hash
/yudao-roadmap init [path]                  # 生成新 roadmap 模板
```

## 典型用法

```
/yudao-roadmap init docs/roadmap.md    # 启动新工程：生成 11 章节骨架
# 手工填入 §2.X 会话切片任务清单
/yudao-roadmap docs/roadmap.md         # 自动跑 3 轮循环
# 一周后回来：
/yudao-roadmap docs/roadmap.md         # 自动识别上次断点并继续
```

## roadmap.md 结构（11 章节）

```
§0 速览区      0.1 目标 / 0.2 会话与进度速览 / 0.3 当前断点 / 0.4 统计 / 0.5 决策点速览
§1 背景与目标
§2 会话切片    每个会话一批任务（checkbox 清单）—— 执行的主战场
§3 数据模型变更汇总
§4 API 变更汇总
§5 前端变更汇总
§6 依赖与顺序
§7 决策点      7.1 待决策登记（⏳ 强制暂停询问）/ 7.2 已决策归档
§8 变更日志（Changelog）
§9 风险与待办
§10 验收清单
§11 提交记录（commit hash 登记，支持 TODO_COMMIT 占位回填）
```

完整模板见 `references/roadmap-template.md`。

## 5 步循环 Protocol

每轮循环（详细规则见 `references/loop-protocol.md`）：

1. **规划**：读 §0.2 找到第一个 ⏳ 会话作为本轮起点，生成本轮执行清单
2. **执行**：逐任务编码，跳过所有 `[x]` 已完成任务；每任务前重建上下文
3. **审计**：调 `yudao-audit --auto` 审计本轮变更，输出问题清单
4. **修复 + 验证**：修复审计问题，直到构建验证通过（后端按 Maven 模块编译 / 前端按工程脚本，0 errors）
5. **收尾**：同步 §0 / §2-§5 / §8 / §11 章节数据 → 调 `yudao-commit` 简单模式提交 → 回填 commit hash 到 §11

## 状态机与断点续传

- **断点识别**：§0.2 中第一个 ⏳ 会话即本轮起点；已 ✅ 会话整段跳过
- **任务跳过**：`- [x]` 的任务一律不重做
- **决策点门控**：遇到 §7.1 中 ⏳ 未决策项，强制暂停询问用户，不得替用户决策
- **占位回填**：扫描 `待补` / `TODO_COMMIT` 占位符，用 `git log` 双向验证后回填真实 commit hash
- **七个不变量**：§0.2 / §0.4 / §2-§5 / §8 / §11 跨章节数据一致性规则，详见 `references/state-machine.md`

## 工程契约自适应

执行前自动读取目标工程的约定与构建命令：

- 后端工程：根 pom.xml（模块列表、启用模块）、`mvn compile -pl <module> -am`
- 前端工程：package.json scripts（ts:check / lint / build）
- 代码风格：向同模块现有代码看齐

## 技能协同

- 审计阶段：调 `yudao-audit --auto`
- 提交阶段：调 `yudao-commit` 简单模式
- 本技能不重复底层能力，只做编排

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/roadmap-template.md` | 完整 11 章节模板 + init 交互流程 |
| `references/loop-protocol.md` | 5 步循环执行细则 |
| `references/state-machine.md` | 状态机识别 / 断点续传 / 7 个不变量 |
| `references/audit-checklist.md` | 六维度审计快速参考（与 yudao-audit 联动） |
