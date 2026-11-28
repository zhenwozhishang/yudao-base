# 架构与模块体系

> 版本基准：2026.10-jdk8-SNAPSHOT / Spring Boot 2.7.18 / JDK 8（另有 JDK8+SB2.7、JDK25+SB4.x 官方分支）。

## 工作区四后端工程

| 工程 | groupId | 形态 | 模块 |
|---|---|---|---|
| yudao-boot | cn.iocoder.boot | 单体 | 20 个业务模块（默认仅启用 system+infra，其余在根 pom 注释）；含定制模块 mes/wms/fms/hrm/pms/oa/im/ai1-springai |
| yudao-boot-mini | cn.iocoder.boot | 精简单体 | system + infra |
| yudao-cloud | cn.iocoder.cloud | 微服务 | yudao-gateway + 模块拆 `-api`/`-server` 两子模块；mall 拆 8 子模块 |
| yudao-cloud-mini | cn.iocoder.cloud | 精简微服务 | gateway + system + infra |

Java 包名四工程一致：`cn.iocoder.yudao.module.{module}.*`。**controller/service/dal 的分层相近，实际差异需比对目标版本**，差异在模块拆分、api 层（本地 Bean ↔ Feign）、配置与网关。

## 官方业务模块清单（定制模块不在知识库范围）

system（系统管理）、infra（基础设施）、member（会员）、bpm（工作流）、report（报表）、mp（公众号）、pay（支付）、mall（商城 = product + promotion + trade + statistics）、crm、erp、iot、ai

## 模块内分层

```
cn.iocoder.yudao.module.{module}/
├── controller/admin/{biz}/   # 管理后台接口 + vo/（SaveReqVO/PageReqVO/RespVO）
├── controller/app/{biz}/     # 用户端接口 + vo/
├── service/{biz}/            # 业务逻辑（接口 + Impl）
├── dal/dataobject|mysql|redis
├── api/{域}/                 # 模块间调用契约（接口 + Impl + dto）
├── enums/（ErrorCodeConstants）、convert/、framework/、job/、mq/、util/
```

- URL 前缀由 WebProperties 按 controller 包名自动匹配：`/admin-api` ↔ `**.controller.admin.**`、`/app-api` ↔ `**.controller.app.**`
- 跨模块调用必须走对方 `api` 包（boot 直接注入；cloud 走 Feign）

## yudao-framework（17 个 starter）

common、biz-data-permission、biz-ip、biz-tenant、excel、job、monitor、mq、mybatis、protection、redis、security、test、web、websocket（均 `yudao-spring-boot-starter-` 前缀）。各 starter 机制见 tenant.md / security.md / backend.md。

## 启动与配置

- boot：唯一启动类 `yudao-server` 的 YudaoServerApplication；配置集中 `yudao-server/src/main/resources/application{,-local,-dev}.yaml`；端口 48080
- cloud：每模块 `-server` 有独立启动类与 yaml（如 system-server 48081，网关 48080）；配置经 `spring.config.import: optional:nacos:...` 引入
- 数据源：dynamic-datasource（primary: master，可配 slave）；Redis：spring.redis.*

## cloud 网关（yudao-gateway）

- Spring Cloud Gateway（WebFlux）；路由 `uri: grayLb://{xxx}-server`（自定义灰度负载 scheme）+ `Path=/admin-api/{xxx}/**`
- TokenAuthenticationFilter（Ordered=-100）：移除入站 `login-user` 头防伪造 → WebClient 调 token 校验 → 构造 LoginUser JSON 写回 `login-user` 头转发
- RPC（/rpc-api）不走网关，Feign 经服务发现直连

## 模块移除流程

裁掉不需要的模块（如 CRM、ERP）时：

1. **Maven**：根 pom.xml 移除 `<module>` 声明 + yudao-server/pom.xml 移除依赖（或保持注释状态）
2. **数据库**：清理对应前缀的表（如 `crm_`）
3. **系统数据**：`system_menu` 删 component 指向该模块的记录；`system_dict_type`/`system_dict_data` 删对应字典；`system_error_code` 删对应错误码
4. **前端**：删除各前端工程的 `src/views/{module}` 与 `src/api/{module}`（vue3/vben 均按菜单驱动，菜单删除后路由自然消失）

## 常见启动问题

| 问题 | 解决 |
|---|---|
| 新模块接口 404 | YudaoServerApplication 未扫描到新模块包（确认包名在 cn.iocoder.yudao 下且模块已被 yudao-server 依赖） |
| Swagger 分组不显示 | 在配置类注册 `GroupedOpenApi` Bean |
| SQL 日志不打印 | `logging.level.{mapper包}: DEBUG` |
| 日期序列化异常 | 统一用 `LocalDateTime`（Jackson 已定制时间戳序列化），避免 `Date`/`LocalDate` 直接出入参 |
