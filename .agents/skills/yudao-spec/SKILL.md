---
name: yudao-spec
description: 芋道（yudao / ruoyi-vue-pro）规范驱动开发工作流（Spec-Driven Development）。将复杂需求自动拆解为「需求分析 → 技术设计 → 任务拆解」三阶段规范文档，然后逐任务驱动自动开发，全程状态可追踪、支持断点续做。当用户说"帮我规划一下"、"先设计再开发"、"这个功能比较复杂"、"我要做一个新功能"、"帮我拆解一下需求"、"spec"、"SDD"、"规范驱动"等时触发。也可直接使用 /yudao-spec 调用。不适用于简单修改、单个 bug 修复或快速问答。文档产物存放在项目 docs/specs/ 目录。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# Yudao Spec — 规范驱动开发工作流

先谋定，后行动。将一句话需求转化为结构化的工程规范，再逐任务驱动自动开发。

## 核心理念

直接"边聊边写"容易导致上下文丢失和逻辑冲突。Yudao Spec 将规划与执行分离：

- **规划阶段**（人机协作）：AI 生成结构化文档，人类审查把关方向
- **执行阶段**（AI 驱动）：以规范文档为锚点，逐任务自动开发

规范文档是整个开发过程的「单一事实来源」，防止 AI 在长对话中偏离需求。

## 铁律

- **先规划后执行**：交互模式下，未经用户审批的阶段不得跳到下一阶段；自动模式下阶段间自动推进但文档仍然完整生成
- **文档即契约**：生成的文档是开发准则，不得自行偏离
- **可追溯性**：每个任务关联具体需求编号，每行代码有据可循
- **遵循项目规范**：所有生成代码必须严格遵循目标工程的既有分层与命名约定（以当前仓库代码为准，向同模块现有代码看齐）
- **状态即文件**：spec.json 和 tasks.json 是进度的唯一事实来源，每次状态变更必须立即写入文件

## 状态管理

spec.json 和 tasks.json 是恢复执行的唯一依据。`/yudao-spec continue` 完全依赖这两个文件判断断点位置。

**核心规则：先更新文件，再报告进度。**

⚠️ **严禁只用内置 TodoWrite 任务系统替代 tasks.json 文件更新。** TodoWrite 只存在于当前对话内存中，下次对话就消失了；tasks.json 是磁盘上的持久文件，恢复执行时只认它。如果只更新了 TodoWrite 而没有写 tasks.json，等于没有记录任何进度。

⚠️ **禁止批量更新。** 每完成一个任务，必须立即重写 tasks.json。`completed` 计数应随执行逐步递增（0 → 1 → 2 → ...），不得从 0 直接跳到终值。

⚠️ **Write 时保留完整结构。** 重写 tasks.json 时必须保留所有任务的全部字段（description、requirement_ids、depends_on 等），只更新变更字段（status、started_at、completed_at、result、files_created、files_modified）。

### 更新时机

| 事件 | 更新对象 | 更新字段 |
|---|---|---|
| 阶段文档生成完成 | spec.json | `phase` → 当前阶段，`phases.{phase}.status` → in_progress，`updated_at` |
| 用户审批通过 / 自动模式推进 | spec.json | `phases.{phase}.status` → approved，`phase` → 下一阶段，`updated_at` |
| 开始执行某个任务 | tasks.json + spec.json | 任务 status → in_progress、started_at；顶层 current_task |
| 某个任务完成 | tasks.json + spec.json | 任务 status → completed、completed_at、result、files_*；顶层 completed +1，current_task → null |
| 全部完成 | spec.json | `phase` → completed，`phases.execution.completed_at` |

一个有 N 个任务的 Spec，执行阶段 tasks.json 至少被重写 `2N + 1` 次（初始化 1 次 + 每任务开始/完成各 1 次）。

## 使用方式

```
/yudao-spec <需求描述>           # 启动新 Spec（交互模式，每阶段需审批）
/yudao-spec --auto <需求描述>    # 启动新 Spec（自动模式，全流程一次性完成）
/yudao-spec continue [name]     # 继续未完成的 Spec
/yudao-spec next [name]         # 执行下一个任务
/yudao-spec status              # 查看所有 Spec 状态
```

## 路由逻辑

1. **带子命令**：`continue`、`next`、`status` → 执行对应操作
2. **带 `--auto`**：提取参数后剩余文本作为需求描述 → 启动新 Spec（自动模式）
3. **带需求描述** → 启动新 Spec（交互模式）
4. **无参数**：扫描 `docs/specs/` 已有 Spec，有进行中的询问是否继续，否则提示输入需求
5. **阶段审批**：当前有进行中的 Spec（非自动模式）且用户回复"可以"/"通过"/"没问题"等，视为当前阶段审批通过

## 文件结构

所有产物存放在**目标工程**的 `docs/specs/` 下（多仓工作区，须先确认目标工程）：

```
{project}/docs/specs/{name}/
├── spec.json            # Spec 元数据与阶段状态（唯一进度事实来源）
├── requirements.md      # 阶段一：需求分析文档
├── design.md            # 阶段二：技术设计文档
├── tasks.json           # 任务清单与执行状态（唯一进度事实来源）
└── tasks.md             # 阶段三：任务拆解文档（人读版）
```

## 五阶段工作流

### 阶段〇：初始化

1. 确认目标工程（boot / boot-mini / cloud / cloud-mini + 前端目标）
2. 生成 spec 目录与 spec.json（字段结构见 `references/templates.md`）

### 阶段一：需求分析

产出 `requirements.md`：用户故事（R-001、R-002...）、验收标准（GIVEN/WHEN/THEN）、范围排除、约束条件。

### 阶段二：技术设计

产出 `design.md`：架构概览、模块归属、数据模型（含租户字段）、API 设计（含权限标识）、Mermaid 流程图、技术决策、影响分析。设计必须向目标工程现有模块的分层与风格看齐，`references/phase-guide.md` 有各阶段详细指南。

### 阶段三：任务拆解

产出 `tasks.json` + `tasks.md`：按依赖拓扑排序，每个任务关联需求 ID，粒度 = 一个类/组件/页面。构建检查点（后端按 Maven 模块编译、前端按工程脚本）。

### 阶段四：自动执行

逐任务编码：

1. **STEP-A**：从规范文档重建上下文（Read 该任务关联的设计章节 + 目标文件现状），更新 tasks.json 为 in_progress
2. **STEP-B**：执行修改（新文件按 yudao-dev 的模板规范；改动向现有代码风格看齐）
3. **STEP-C**：构建验证（失败先自动修复，无法修复则中断报告），更新 tasks.json 为 completed
4. 全部完成后输出总结（同 yudao-plan Step 3 格式）

## 自动模式（--auto）

- 跳过所有审批门控，需求 → 设计 → 拆解 → 执行一路贯通
- 保留进度输出、构建检查点、错误中断
- 自动模式记录在 spec.json 的 `auto_mode: true`，`continue` 恢复时沿用

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/phase-guide.md` | 各阶段详细指南（含设计判据与风格对齐检查点） |
| `references/templates.md` | spec.json / tasks.json / 三阶段文档模板 |
