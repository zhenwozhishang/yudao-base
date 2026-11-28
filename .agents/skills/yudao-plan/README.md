# yudao-plan — 规划 · 轻量规划执行

中等复杂度需求（5~15 文件变更）的三步工作流：**分析规划 → 逐任务执行 → 完成总结**。零文件开销，进度用内置任务系统管理。

## 核心能力

- **三步流程**：扫描代码圈定改动面 → TodoWrite 任务清单（确认后执行）→ 变更/验证/遗留总结
- **复杂度路由**：<5 文件直接做；5~15 用本技能；>15 或复杂单功能升级 `yudao-spec`；跨会话数月升级 `yudao-roadmap`；需求模糊前置 `yudao-brain`
- **上下文锚定**：每个任务执行前重新 Read 相关代码
- **构建验证**：按目标工程选择命令（boot/cloud 按模块 mvn compile、vue3 `pnpm ts:check`、vben `pnpm check:type`、uniapp `pnpm type-check`）
- **多仓感知**：开工前确认目标工程仓库

## 使用示例

```
/yudao-plan 新增通知公告功能模块            # 交互模式，规划后确认再执行
/yudao-plan --auto 重构用户权限模块         # 自动模式，规划后直接执行
"plan 一下这个需求"                         # 自然语言触发
```

## 文件结构

```
yudao-plan/
├── SKILL.md
└── README.md
```
