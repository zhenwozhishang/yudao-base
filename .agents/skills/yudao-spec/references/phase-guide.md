# 阶段详细指南

## 阶段一：需求分析指南

### 用户故事提取

- 从需求描述切出「角色 / 动作 / 价值」三元组，编号 R-001 起逐条登记
- 每条故事一句式：`作为 {管理后台用户/用户端会员/租户管理员}，我希望 {动作}，以便 {价值}`
- 隐含的非功能需求（性能、多租户、权限隔离）单独编号，不混入功能故事

### 验收标准编写（GIVEN/WHEN/THEN）

```markdown
### R-001
- GIVEN 已存在启用状态的通知公告 WHEN 管理员按标题模糊查询 THEN 分页返回匹配记录且总数正确
- GIVEN 公告标题为空 WHEN 提交创建 THEN 返回校验错误（NOTICE 标题不能为空）
```

每条故事至少 1 个正向 + 1 个异常分支验收。

### 范围排除与约束

- 范围排除明确"不做什么"（不做导入导出、不动 app 端……），防止执行期蔓延
- 约束模板：目标工程（boot/cloud）、租户要求（过滤默认全表生效，全局表需 @TenantIgnore）、权限模型、性能阈值、兼容（数据库方言）

## 阶段二：技术设计指南

### 必填章节与判据

| 章节 | 判据 |
|---|---|
| 架构概览 | 目标工程、模块归属（新模块 or 并入现有）、是否跨模块调用（走 api 包） |
| 数据模型 | 表名 `{module}_{biz}`、字段含审计五件套（业务表含 tenant_id、全局表标注 @TenantIgnore）、索引；对照 yudao-dev/references/database.md 的 DDL 约定 |
| API 设计 | 每个接口：method + 路径（`/{module}/{biz}/{action}`）+ 入出参 VO 三件套 + 权限串 `{module}:{biz}:{action}` |
| 核心流程 | Mermaid 流程图/时序图（审批、支付回调等跨模块场景必画） |
| 前端设计 | 目标前端（vue3/vben/uniapp）+ 页面清单 + 菜单项（component 路径与 componentName） |
| 影响分析 | 受波及的现有文件、ErrorCodeConstants 追加段、菜单 SQL |

### 设计对齐要求

- 分层与命名以目标工程同模块现有代码为准（样板：system 的 notice 全套）
- 复用官方能力优先：多租户、RBAC、bpm（流程接入见 yudao-doc/references/bpm.md）、pay（见 pay.md）、字典、Excel、WebSocket——设计文档中写明复用点，不自研
- 对话式设计产出后 Read 一个同模块样板页对照，避免设计出工程里不存在的写法

## 阶段三：任务拆解指南

- 粒度标准：一个任务 = 一个类 / 一个组件 / 一个页面 / 一个 SQL 文件
- 依赖拓扑（后端 boot）：DO → Mapper → Service → Controller → ErrorCode（可与 DO 同任务）→ 前端 api → 前端页面 → 菜单 SQL
- cloud 工程在 DO 前加 `-api 契约`任务（接口 + DTO + ApiConstants），Service 后加 RPC 实现任务
- 构建检查点：每组强相关任务后设置；命令查 yudao-plan 的构建验证表（mvn -pl / pnpm ts:check / pnpm check:type）
- requirement_ids 必填；depends_on 只依赖已定义任务

## 阶段四：执行指南

### 上下文重建协议（STEP-A）

执行每个任务前必读：
1. design.md 中该任务关联章节
2. 目标文件现状（已存在则 Read 原文）
3. 同模块样板（生成类任务：yudao-dev 对应 references 的模板）

### 构建失败处理

- 自动修复尝试 ≤ 2 轮；仍失败则中断，报告失败任务 ID + 错误摘要 + 已尝试的修复
- 禁止为通过编译删除校验/弱化类型

### 代码风格对齐检查点（提交任务前自查）

- Controller：@Tag/@Operation/@PreAuthorize/@Validated 齐全，静态导入 success
- VO：SaveReqVO 校验注解、PageReqVO 继承 PageParam、RespVO 含 createTime
- Mapper：LambdaQueryWrapperX *IfPresent + orderByDesc(id)
- Service：BeanUtils.toBean、exception(ERROR_CODE)、@Resource 注入
- 前端：defineOptions name 与菜单 componentName 一致、权限串与后端一致
