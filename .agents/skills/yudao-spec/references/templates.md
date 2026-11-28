# 文档模板

## spec.json 模板

```json
{
  "version": 1,
  "spec_name": "{name}",
  "project": "{目标工程相对路径，如 yudao-boot}",
  "requirement": "{一句话需求描述}",
  "auto_mode": false,
  "phase": "requirements | design | tasks | execution | completed",
  "current_task": null,
  "created_at": "ISO 8601",
  "updated_at": "ISO 8601",
  "phases": {
    "requirements": { "status": "pending | in_progress | approved", "completed_at": null },
    "design":       { "status": "pending | in_progress | approved", "completed_at": null },
    "tasks":        { "status": "pending | in_progress | approved", "completed_at": null },
    "execution":    { "status": "pending | in_progress | completed", "completed_at": null }
  }
}
```

## tasks.json 模板

```json
{
  "version": 1,
  "spec_name": "{name}",
  "total": 0,
  "completed": 0,
  "current_task": null,
  "tasks": [
    {
      "id": "T-001",
      "title": "{任务标题}",
      "description": "{做什么、产出什么}",
      "requirement_ids": ["R-001"],
      "depends_on": [],
      "status": "pending | in_progress | completed",
      "started_at": null,
      "completed_at": null,
      "result": "{完成说明}",
      "files_created": [],
      "files_modified": []
    }
  ]
}
```

## requirements.md 模板

```markdown
# {name} 需求分析

## 1. 用户故事
### R-001
作为 {角色}，我希望 {动作}，以便 {价值}。

## 2. 验收标准
### R-001
- GIVEN {前置} WHEN {操作} THEN {结果}

## 3. 范围排除
- 不做：{...}

## 4. 约束条件
- {性能/兼容/安全/租户/合规约束}
```

## design.md 模板

```markdown
# {name} 技术设计

## 1. 架构概览（目标工程 / 模块归属 / 跨模块调用）
## 2. 数据模型（表结构 DDL 草案、租户与审计字段、索引）
## 3. API 设计（接口清单：方法 / 路径 / 入出参 VO / 权限标识）
## 4. 核心流程（Mermaid）
## 5. 前端设计（目标前端工程 / 页面 / api 模块）
## 6. 技术决策（背景 / 候选 / 选择 / 理由）
## 7. 影响分析（受波及的现有文件与接口）
```

## tasks.md 模板

```markdown
# {name} 任务拆解

| ID | 任务 | 关联需求 | 依赖 | 产物 |
|---|---|---|---|---|
| T-001 | ... | R-001 | - | ... |
```
