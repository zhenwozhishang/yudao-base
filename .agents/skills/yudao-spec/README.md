# yudao-spec — 规范 · 规范驱动开发（SDD）

将复杂需求拆解为「需求分析 → 技术设计 → 任务拆解」三阶段规范文档，再逐任务驱动自动开发，支持断点续做。

## 核心能力

- **五阶段**：初始化 → 需求分析（用户故事 R-xxx + GIVEN/WHEN/THEN 验收）→ 技术设计（数据模型/API/权限串/Mermaid）→ 任务拆解（依赖拓扑，任务关联需求 ID）→ 逐任务执行
- **门控推进**：交互模式每阶段需审批；`--auto` 全流程贯通
- **状态即文件**：spec.json / tasks.json 是唯一进度事实来源，先更新文件再汇报；断点续做靠 `continue`
- **构建检查点**：每组任务后按工程执行验证命令，失败自动修复 ≤2 轮后中断报告
- 产物在目标工程 `docs/specs/{name}/`（文档与状态文件同目录）

## 使用示例

```
/yudao-spec 多模型对话管理功能，支持多轮会话与模型切换
/yudao-spec --auto 开发通知公告功能
/yudao-spec continue chat-management      # 跨会话续做
/yudao-spec status
```

## 文件结构

```
yudao-spec/
├── SKILL.md
├── README.md
└── references/
    ├── phase-guide.md      # 各阶段详细指南（含风格对齐检查点）
    └── templates.md        # spec.json / tasks.json / 三阶段文档模板
```
