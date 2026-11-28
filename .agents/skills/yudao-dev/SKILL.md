---
name: yudao-dev
description: 芋道（yudao / ruoyi-vue-pro）全栈代码生成器。根据模块名、实体名和字段列表，自动生成符合芋道规范的后端代码（boot/boot-mini 单体、cloud/cloud-mini 微服务 -api/-server 拆分）、前端页面（vue3-ElementPlus / vben 默认 web-antdv-next / uniapp）和数据库建表语句（MySQL 等）。当用户说"帮我生成代码"、"创建一个新模块"、"生成 CRUD"、"新建实体"、"建表语句"、"生成前端页面"、"生成后端接口"、"写一个 xxx 管理功能"、"帮我设计 xxx 表"、"yudao-dev"等时触发。即使用户只是描述了业务字段或给出了表结构，也应触发此技能来生成对应的芋道规范代码。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# 芋道全栈代码生成器（yudao-dev）

根据用户需求生成符合芋道规范的完整 CRUD 代码，覆盖后端、前端、数据库三层。生成的代码与目标工程现有模块（如 system 的 notice、notify、dict、post）风格完全一致。

## 信息收集协议

生成代码前从用户需求、会话上下文和当前代码确定以下信息；仅询问仍缺失且影响实现的内容：

### 必需信息

| 参数 | 说明 | 示例 |
|------|------|------|
| **模块归属** | 新建模块或并入现有模块 | 新建 `yudao-module-xxx`，或并入 `system`、`infra`、`bpm` 等 |
| **实体名** | 实体类名（PascalCase，DO 前缀的基础名） | `Notice`、`ProductSpu` |
| **中文名** | 业务描述 | `通知公告`、`商品管理` |
| **字段列表** | 业务字段（不含框架审计字段） | 见下方格式 |

### 可选信息（有默认值）

| 参数 | 默认值 | 可选值 |
|------|--------|--------|
| **后端工程** | `cloud`（本项目） | `boot`、`boot-mini`、`cloud`、`cloud-mini` |
| **实体基类** | `base` | `base`（BaseDO，默认；多租户过滤默认对所有表生效）、`tenant`（TenantBaseDO，仅当业务代码需要以字段方式读写 tenantId 时使用） |
| **前端目标** | `vue3` | `vue3`、`vben`、`uniapp-admin`、`uniapp-mall`、`none`（纯后端） |
| **vben 模式**（前端目标为 vben 时） | `web-antdv-next` | `web-antd`、`web-antdv-next`、`web-ele`、`web-naive`、`web-tdesign` |
| **数据库方言** | `mysql` | 工程实际维护 10 方言：mysql / postgresql / oracle / sqlserver / db2 / dm / kingbase / highgo / opengauss / oceanbase |
| **模板类型** | `crud` | `crud`（基础增删改查）、`tree`（树形）、`sub`（主子表） |
| **生成范围** | `all` | `all`、`backend`、`frontend`、`database` |
| **是否含 Excel 导入导出** | `false` | 按业务需要 |

### 字段定义格式

解析用户输入为以下结构：

| 属性 | 说明 |
|------|------|
| `name` | Java 属性名（camelCase） |
| `column` | 数据库列名（snake_case） |
| `type` | Java 类型：`String`、`Integer`、`Long`、`LocalDateTime`、`BigDecimal`、`Boolean` |
| `jdbcType` | 数据库类型：`varchar(n)`、`int`、`bigint`、`datetime`、`text`、`decimal(m,n)` |
| `comment` | 中文字段说明（生成 Swagger `@Schema` 与 DDL 注释） |
| `required` | 是否必填（默认 false，映射 VO 校验注解） |
| `query` | 是否为查询字段（默认 false，进 PageReqVO） |
| `queryType` | 查询方式：`EQ`、`LIKE`、`BETWEEN`（默认 EQ，对应 LambdaQueryWrapperX 方法） |
| `list` | 是否在列表显示（默认 true） |
| `form` | 是否在表单显示（默认 true） |
| `dictType` | 关联字典类型（用于 select/radio 字段翻译） |
| `component` | 前端组件类型（按前端目标栈各有映射，见 references） |

## 后端四工程核心差异

生成代码时按后端工程自动调整：

| 维度 | boot / boot-mini | cloud / cloud-mini |
|------|------|-------|
| **模块结构** | 单模块 `yudao-module-xxx` | 每模块拆 `yudao-module-xxx-api` + `yudao-module-xxx-server` 两个子模块 |
| **包内分层** | `cn.iocoder.yudao.module.{module}` 下 controller/service/dal/api | 同左（分层一致，但 api 契约在 -api 子模块） |
| **模块间调用** | 直接注入其他模块的 `XxxApi`（同 JVM） | 经 RPC（-api 模块定义接口，-server 提供实现） |
| **网关路由** | 无，`/admin-api` 由应用自身提供 | `yudao-gateway` 统一路由 |
| **新模块启用** | 根 pom.xml `<modules>` 增加一行 + server 聚合依赖 | 根 pom 与 yudao-server 均需登记 -server 模块 |

⚠️ cloud 关键事实：**-server 内的 controller/service/dal 可参考单体分层，需以本项目 Java 8 代码校准**，可直接按单体模板生成；差异集中在 api 契约形态（@FeignClient + CommonResult）、模块登记与网关路由，详见 `references/backend-cloud.md`。

## 命名与分层约定（以当前仓库代码为准）

### 后端产物清单（boot，模块内相对路径）

```
src/main/java/cn/iocoder/yudao/module/{module}/
├── controller/admin/{biz}/
│   ├── {Name}Controller.java
│   └── vo/
│       ├── {Name}PageReqVO.java        # 分页查询入参（继承 PageParam）
│       ├── {Name}RespVO.java           # 响应出参
│       └── {Name}SaveReqVO.java        # 新增/修改共用入参
├── controller/app/{biz}/               # 仅用户端功能需要（结构同 admin）
├── service/{biz}/
│   ├── {Name}Service.java
│   └── {Name}ServiceImpl.java
├── dal/
│   ├── dataobject/{biz}/{Name}DO.java  # 默认继承 BaseDO；跨租户全局表在类上标注 @TenantIgnore
│   └── mysql/{biz}/{Name}Mapper.java   # 继承 BaseMapperX
├── enums/                              # ErrorCodeConstants 增加错误码段
└── api/                                # 仅需暴露给其他模块时
```

### 命名约定

| 维度 | 规则 | 示例（实体名：NotifyTemplate） |
|------|------|------|
| DO 类 | `{Name}DO` | `NotifyTemplateDO` |
| VO 类 | `{Name}PageReqVO` / `{Name}RespVO` / `{Name}SaveReqVO` | — |
| Mapper | `{Name}Mapper extends BaseMapperX` | `NotifyTemplateMapper` |
| Service | `{Name}Service` + `{Name}ServiceImpl` | — |
| Controller | `{Name}Controller` | — |
| 数据库表名 | `{module}_{snake_case}` | `system_notify_template` |
| API 路径 | `/{module}/{biz}`，方法动词 `/create` `/update` `/delete` `/get` `/page` | `/system/notify-template/page` |
| 权限标识 | `{module}:{biz}:{action}` | `system:notify-template:create` |

## 关键规范

1. **响应包装**：统一 `CommonResult<T>`，静态导入 `CommonResult.success`
2. **分页**：入参继承 `PageParam`，返回 `PageResult<T>`；Mapper 用 `LambdaQueryWrapperX`（`eqIfPresent` / `likeIfPresent` / `betweenIfPresent`）
3. **权限**：admin 接口加 `@PreAuthorize("@ss.hasPermission('{module}:{biz}:{action}')")`
4. **文档注解**：OpenAPI3 —— Controller `@Tag(name = "管理后台 - XXX")`、方法 `@Operation`、参数 `@Parameter`
5. **对象转换**：`BeanUtils.toBean(...)` 为主（复杂映射用 MapStruct convert，向同模块现有代码看齐）
6. **参数校验**：VO 加 `@NotNull` / `@NotEmpty` / `@Size` 等，Controller `@Validated` + `@Valid`
7. **批量删除**：提供 `/delete-list` 接口（`List<Long> ids`）
8. **异常**：`throw exception(ErrorCodeConstants.XXX)`，新错误码登记到模块 `ErrorCodeConstants`
9. **逻辑删除**：DO 基类自带 `deleted` 字段，业务代码不做物理删除
10. **Excel**：导入导出用 `ExcelUtils` + `@ExcelProperty` 注解 VO（可选）
11. **租户**：DO 默认继承 `BaseDO` 即可，多租户过滤由框架默认对所有表生效（不依赖基类）；跨租户的全局表（如菜单、字典）需在 DO 类上标注 `@TenantIgnore`；仅当业务代码需要直接读写 `tenantId` 字段时才继承 `TenantBaseDO`
12. **示例基准**：生成前先 Read 目标模块中一个同类实体（推荐 system 的 notice / notify）作为风格对齐样板

## 代码生成工作流

1. **收集信息**：确认全部参数，构建生成上下文
2. **读参考文件**：按生成范围读取对应 references（下表）
3. **对齐样板**：Read 目标工程同类现有模块 1 个，校准风格
4. **输出代码**：按文件维度逐个输出，每个文件含完整路径 + 完整内容 + 必要说明

| 生成任务 | 参考文件 | 说明 |
|----------|----------|------|
| 后端（单体） | `references/backend-boot.md` | 各层代码模板（样板 system/notice）+ 工具速查 |
| 后端（微服务） | `references/backend-cloud.md` | -api/-server 拆分 + Feign 契约模板 + 登记步骤 |
| 前端 vue3 | `references/frontend-vue3.md` | api 模块 + 页面模板（Element Plus + TS） |
| 前端 vben | `references/frontend-vben.md` | 5 模式说明，默认 web-antdv-next |
| 前端 uniapp | `references/frontend-uniapp.md` | admin 端（unibest）与 mall 端（shopro）分别处理 |
| 数据库 | `references/database.md` | 建表 SQL + 菜单/权限 SQL |

## 前端工程定位注意

本项目 `yudao-ui/` 目前只有前端仓库说明文件，无前端源码。前端任务先定位实际源码；仅当目标无法从上下文确定时询问用户。详见 [项目适配](../PROJECT.md)。

## 生成后验证

- 后端：`mvn compile -pl yudao-module-xxx -am`（cloud 用 -server 模块）
- 前端 vue3：`pnpm ts:check`；vben：`pnpm check:type`；uniapp admin：`pnpm type-check`
- 输出产物清单（按文件分组：新增/修改/SQL），并提示菜单 SQL 需手动执行
