# 安全与权限（security starter）

## @ss 权限表达式

- `@ss` 是 Bean 名：`SecurityFrameworkServiceImpl`（实现 SecurityFrameworkService），内部委托 `PermissionCommonApi`（system 模块实现）
- 可用方法：`hasPermission / hasAnyPermissions / hasRole / hasAnyRoles / hasScope / hasAnyScopes`
- 语义：登录用户为 null 直接 false；跨租户访问场景（skipPermissionCheck）直接 true
- 用法：`@PreAuthorize("@ss.hasPermission('system:notice:create')")`；权限串格式 `{module}:{biz}:{action}`，标准动作 query/create/update/delete/export

## 放行机制

- `@PermitAll`（javax.annotation.security）：启动时扫描所有 HandlerMethod 的方法级/类级注解，按 HttpMethod 归类注册 permitAll（未写 method 全六种放行）
- 配置放行：`yudao.security.permit-all-urls`
- 规则顺序：静态资源 → @PermitAll → permit-all-urls → 各模块 AuthorizeRequestsCustomizer → anyRequest().authenticated()
- Session STATELESS、CSRF 关闭

## 双端用户体系

- `UserTypeEnum`：MEMBER(1 会员，/app-api) / ADMIN(2 管理员，/admin-api)，按 URL 前缀判定
- 同一 token 不能跨端使用：TokenAuthenticationFilter 校验 userType 不匹配抛 AccessDeniedException("错误的用户类型")

## Token 流程

`TokenAuthenticationFilter`（OncePerRequestFilter，置于 UsernamePasswordAuthenticationFilter 之前）：

1. 取 token：Header `Authorization`（默认，剥 Bearer 前缀）或参数 `token`（WebSocket 场景，参数名可配 yudao.security.token-parameter）
2. `OAuth2TokenCommonApi.checkAccessToken(token)` 校验（实现位于 system 模块 oauth2 域）
3. 构建 `LoginUser`（id/userType/info/tenantId/scopes/expiresTime）写入 SecurityContext；mock-enable 时支持模拟登录
4. cloud 网关侧：TokenAuthenticationFilter（网关自己的）校验后写 `login-user` 头转发，下游先移除该头防伪造

## 常用工具

- `SecurityFrameworkUtils.getLoginUserId()`（也是 creator/updater 自动填充的来源）
- 异常输出：AuthenticationEntryPointImpl / AccessDeniedHandlerImpl 返回 CommonResult（401/403）
- SecurityContext 策略为 TTL（异步透传）

## 数据权限

基于 MyBatis Plus 拦截器自动过滤，支持部门/个人两级隔离（规则由 system 模块配置驱动）。

- **表字段要求**：需数据权限的表包含 `dept_id`（部门隔离）或 `user_id`（个人隔离）
- **关闭某方法/类的数据权限**：`@DataPermission(enable = false)`
- **代码块级忽略**：`DataPermissionUtils.executeIgnore(() -> { /* 全局查询 */ })`（biz-data-permission starter 的 util）

```java
// 关闭数据权限（boot 的 AdminUserApiImpl 有此用法）
@DataPermission(enable = false)
public List<AdminUserRespDTO> getUserList(Collection<Long> ids) { ... }
```

## 配置项（yudao.security.*）

| key | 默认 | 说明 |
|---|---|---|
| token-header | Authorization | token 请求头 |
| token-parameter | token | token 参数名（WS） |
| mock-enable / mock-secret | false / test | 模拟登录 |
| permit-all-urls | 空 | 免登录 URL |
| password-encoder-length | 4 | BCrypt 强度 |
