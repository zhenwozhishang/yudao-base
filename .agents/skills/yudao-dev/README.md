# yudao-dev — 实现 · 全栈 CRUD 代码生成器

按芋道规范一键生成后端、前端、数据库三层代码，产物与工程现有模块风格一致（样板基准：system 的 notice 全套）。

## 核心能力

- **后端四工程**：boot / boot-mini（单模块）；cloud / cloud-mini（-api/-server 拆分，业务层与 boot 逐字节兼容，自动生成 Feign 契约与网关登记步骤）
- **前端三栈**：vue3（Element Plus + TS）、vben（默认 web-antdv-next：useVbenVxeGrid + useVbenForm 范式）、uniapp（admin 端 unibest / mall 端 shopro 分别适配）
- **数据库**：标准 DDL（审计五件套 + bit(1) 逻辑删除 + tenant_id）+ 三级菜单 SQL（权限串与前端对齐）
- **信息收集协议**：模块归属/实体名/字段表；可选租户模式、模板类型（crud/tree/sub）、生成范围、Excel 导入导出
- **模板来源**：模板取自工程现有代码（DO/VO 三件套/MapperX/Service/Controller/Excel/api 契约/错误码段）

## 使用示例

```
帮我生成一个通知公告模块，实体名 Notice，字段：标题、内容、类型、状态、发布时间
/yudao-dev 生成 oa 请假模块（后端 cloud + 前端 vben）
"建表语句 + 后端接口 + vue3 页面，字段如下：..."
```

## 文件结构

```
yudao-dev/
├── SKILL.md
├── README.md
└── references/
    ├── backend-boot.md       # 单体后端全套模板 + 工具速查    ├── backend-cloud.md      # 微服务差异 + Feign 契约模板 + 登记步骤    ├── frontend-vue3.md      # api/列表页/表单模板 + 菜单机制    ├── frontend-vben.md      # antdv-next 范式模板 + adapter 说明    ├── frontend-uniapp.md    # unibest 与 shopro 双端模板    └── database.md           # DDL/菜单 SQL 模板 + 方言事实```
