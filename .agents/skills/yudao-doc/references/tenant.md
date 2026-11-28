# 多租户机制（biz-tenant starter）

## 核心概念

- 租户模式：共库共表（tenant_id 字段隔离），SQL 由 MyBatis Plus 的 `TenantLineInnerInterceptor` 自动拼 `WHERE tenant_id = ?`（插件插在分页插件之前，index 0）
- 开关：`yudao.tenant.enable`（默认 true）

## DO 与表

- **租户过滤默认对所有 yudao 表生效，与 DO 基类无关**：普通业务 DO 继承 `BaseDO` 也会被过滤（拦截器在 SQL 层自动拼接 `tenant_id`，DO 无需映射该字段）
- **退出过滤的方式**：在 DO 类上标注 `@TenantIgnore`（全局表采用此方式，如 MenuDO、DictDataDO、NotifyTemplateDO、OAuth2ClientDO）；或把表列入 `yudao.tenant.ignore-tables`
- **TenantBaseDO 的用途**：仅在业务代码需要以对象字段方式读写 `tenantId` 时继承（= BaseDO 五件套 + tenantId）；继承 TenantBaseDO 的表必然执行租户过滤
- DDL：被过滤的表需有 `tenant_id bigint NOT NULL DEFAULT 0` 列；标注 @TenantIgnore 的全局表无此列

## 租户上下文

- `TenantContextHolder`（TransmittableThreadLocal）：getTenantId / getRequiredTenantId（null 抛 NPE）/ setIgnore / isIgnore
- HTTP 传递：请求头 `tenant-id`（常量 WebFrameworkUtils.HEADER_TENANT_ID）；`TenantContextWebFilter` 解析写入上下文；另有 `visit-tenant-id` 跨租户访问头
- 异步/异步线程池：TTL 自动透传；MQ（Redis/Rabbit/Rocket/Kafka）消息拦截器透传 tenantId；定时任务 `TenantJobAspect` 逐租户执行

## 忽略租户的三种方式

| 方式 | 场景 |
|---|---|
| `@TenantIgnore`（方法上，AOP） | 某方法内查询跨租户；支持 SpEL enable 条件；**标注在 DO 类上则该表退出租户过滤** |
| `TenantUtils.executeIgnore(Callable/Runnable)` | 代码块级 |
| `TenantUtils.execute(tenantId, Callable)` | 强制切换到指定租户执行 |

## 表忽略判定顺序（TenantDatabaseInterceptor.computeIgnoreTable）

1. 全局忽略（TenantContextHolder.isIgnore）→ 忽略
2. 配置 ignore-tables（含固定忽略的 Oracle DUAL）→ 忽略
3. 表不在 MP TableInfo 中（非 yudao 表）→ 忽略
4. DO 继承 TenantBaseDO → **不忽略（执行过滤）**
5. DO 类上有 `@TenantIgnore` 注解 → 忽略
6. **其余（BaseDO 且无注解）→ 不忽略（执行过滤）**

## 缓存隔离

`TenantRedisCacheManager`（@Primary）对 cache name 追加 `:{tenantId}` 后缀；`yudao.tenant.ignore-caches` 可豁免（全局性缓存如字典）

## 安全校验

`TenantSecurityWebFilter`：请求必须携带 tenant-id（`yudao.tenant.ignore-urls` 豁免，如支付回调）

## 配置项（yudao.tenant.*）

| key | 默认 | 说明 |
|---|---|---|
| enable | true | 总开关 |
| ignore-urls | 空 | 免租户校验 URL |
| ignore-visit-urls | 空 | 免跨租户访问校验 URL |
| ignore-tables | 空 | 忽略租户过滤的表 |
| ignore-caches | 空 | 忽略租户隔离的 Spring Cache |

## 前端配合

- vue3：`VITE_APP_TENANT_ENABLE=true` 时请求头带 tenant-id（getTenantId()），已登录另带 visit-tenant-id
- vben / uniapp：同机制（requestClient / uni 拦截器注入）
