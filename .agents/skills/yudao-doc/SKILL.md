---
name: yudao-doc
description: 芋道（yudao / ruoyi-vue-pro）全栈开发框架知识库。覆盖 Spring Boot 2.7 + MyBatis Plus + Vue3（Element Plus）+ Vben（5 模式，默认 antd-next）+ uniapp（unibest/shopro）全体系：模块化架构、多租户、RBAC 与数据权限、工作流（bpm）、支付（pay）、商城（mall）、CRM/ERP、消息队列、定时任务、Excel/文件/OSS、代码生成等。当用户提问涉及 yudao、芋道、ruoyi-vue-pro、yudao-cloud、yudao-boot、admin-api/app-api、CommonResult、BaseMapperX、LambdaQueryWrapperX、TenantBaseDO、@ss.hasPermission、数据权限、多租户、bpm 工作流、pay 支付、mall 商城、任意芋道官方模块如何使用或在芋道项目中遇到错误、需要配置帮助时，必须使用此 skill。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# 芋道全栈开发框架知识库（yudao-doc）

芋道（ruoyi-vue-pro / yudao）是基于 Spring Boot 2.7 + MyBatis Plus 的企业级快速开发平台。本项目为 cloud 结构的单仓后端，前端目录仅含仓库说明；其他工程形态用于参考对比。

## 范围声明

- **只覆盖官方体系**：system、infra、member、bpm、report、mp、pay、mall、crm、erp、iot、ai 及官方前端工程
- **定制模块不覆盖**：mes / wms / fms / hrm / pms / oa / im / ai1-springai 为本工作区定制模块，无官方文档；问及时如实说明，建议直读代码或由用户提供资料
- **版本基准**：以当前仓库代码为准（2026.10-jdk8-SNAPSHOT / Spring Boot 2.7.18 / JDK 8）。旧资料与代码冲突时，以代码为准

## 快速参考

### 技术栈

- 后端：Java 8、Spring Boot 2.7.18、MyBatis Plus、MapStruct 1.7、Redis/Redisson、Spring Security
- 前端 vue3：Vue 3 + TS + Element Plus 2.13 + Vite + UnoCSS + Pinia
- 前端 vben：monorepo，5 模式（web-antd / web-antdv-next 默认 / web-ele / web-naive / web-tdesign）
- 前端 uniapp：admin 端 unibest 4.1 + Wot-UI + z-paging；mall 端 shopro
- cloud：yudao-gateway 网关，模块拆 `-api` / `-server` 两子模块

### 核心分层（回答规范类问题的基准）

```
cn.iocoder.yudao.module.{module}/
├── controller/admin/{biz}/   # 管理后台接口（+ vo/ 三件套）
├── controller/app/{biz}/     # 用户端接口（+ vo/）
├── service/{biz}/            # 业务逻辑
├── dal/dataobject|mysql|redis
├── api/                      # 模块间调用契约
├── enums/ convert/ framework/ job/ mq/ util/
```

### 关键约定速答

| 问题 | 答案 |
|---|---|
| 响应包装 | `CommonResult<T>` + `CommonResult.success()` |
| 分页 | 入参继承 `PageParam`，返回 `PageResult<T>`，Mapper 用 `LambdaQueryWrapperX` |
| 权限 | `@PreAuthorize("@ss.hasPermission('{module}:{biz}:{action}')")` |
| 对象转换 | `BeanUtils.toBean()`（复杂映射 MapStruct convert） |
| 多租户 | 过滤默认对所有表生效；`@TenantIgnore` 才忽略；`TenantBaseDO` 仅用于读写 tenantId 字段 |
| 异常 | `throw exception(ErrorCodeConstants.XXX)` |
| URL 前缀 | `/admin-api/`（管理端）、`/app-api/`（用户端） |

## 知识索引（references）

> 根据用户问题方向读取对应参考文件。

| 用户问题方向 | 参考文件 | 包含内容 |
|---|---|---|
| 架构、模块划分、启动流程 | `references/architecture.md` | 四工程差异、模块清单、依赖关系 |
| 环境搭建、初始化 | `references/quickstart.md` | 数据库初始化、配置、启动 |
| 后端开发规范 | `references/backend.md` | 分层、VO/DO/Mapper/Service/Controller 全套约定（与 yudao-dev 联动）、文件存储、日志审计、多数据源、缓存规范、单测基类、WebSocket、官方代码生成器 |
| 中间件 | `references/middleware.md` | Quartz 定时任务、五种消息队列选型、幂等/限流/Sentinel/分布式锁 |
| 多租户 | `references/tenant.md` | 原理、TenantBaseDO、忽略租户的方式 |
| RBAC 与数据权限 | `references/security.md` | @ss、菜单权限、数据权限注解 |
| 工作流 bpm | `references/bpm.md` | Flowable 6.8.0、两种接入模式、业务表单开发、任务分配策略、多人审批、任务管理、监听器、流程表达式 |
| 支付 pay | `references/pay.md` | 支付渠道、订单、退款 |
| 商城 mall | `references/mall.md` | product / trade / promotion 模块 |
| 前端 vue3 | `references/frontend-vue3.md` | 工程结构、页面范式 |
| 前端 vben | `references/frontend-vben.md` | monorepo、5 模式 |
| 前端 uniapp | `references/frontend-uniapp.md` | 双端工程 |
| 部署 | `references/deployment.md` | 打包、配置、常见部署形态 |
| FAQ | `references/faq.md` | 常见报错与排查 |

## 补充查法（references 未覆盖时）

1. **优先读代码**：以当前仓库代码为唯一事实来源（规范类问题大多可从 system/infra 模块找到答案）
2. **遗留资料**：`.agent/skills/ruoyi-vue-pro/` 旧版知识库的主要内容已吸收进本知识库（bpm 深度接入、中间件、数据权限、防护注解、单测基类等）；其原文存在版本代差（写于 Boot 3.3.1 时代，如旧 `XxxCreateReqVO` 命名、MapStruct 主导、Flowable 7），仅作历史参考
3. **官方文档站**：doc.iocoder.cn（联网时可用 WebFetch 查询，同样需版本校准）
