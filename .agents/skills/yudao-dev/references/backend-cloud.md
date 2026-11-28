# 后端代码生成规范 — 微服务（cloud / cloud-mini）

> 样板：`yudao-cloud/yudao-module-system`。关键事实：**-server 内的 controller/service/dal 可参考单体分层，但需以本项目 Java 8 代码校准，不假定与外部单体逐字节一致**，差异集中在模块拆分、api 层形态、配置与网关。

## 结构

```
yudao-cloud/
├── yudao-gateway/                        # Spring Cloud Gateway（WebFlux），端口 48080
├── yudao-module-{xxx}/                   # 父 pom（packaging=pom）
│   ├── yudao-module-{xxx}-api/           # 对外契约：@FeignClient 接口 + DTO + ApiConstants（无业务）
│   │   └── cn/iocoder/yudao/module/{xxx}/
│   │       ├── api/{域}/(XxxApi.java, dto/)
│   │       └── enums/（含 ApiConstants.java）
│   └── yudao-module-{xxx}-server/        # 业务实现（含独立启动类）
│       └── cn/iocoder/yudao/module/{xxx}/
│           ├── {Xxx}ServerApplication.java    # @SpringBootApplication 独立微服务入口
│           ├── api/{域}/XxxApiImpl.java       # RPC 实现（与 -api 接口同包名）
│           ├── controller/ service/ dal/ ...  # 与 boot 同构
│           └── resources/application{,-local,-dev}.yaml
└── yudao-server/                         # 合并启动（默认仅启用 system/infra，其余注释）
```

特殊：mall 在 cloud 下拆 8 个子模块（product/promotion/trade/statistics 各 -api + -server）。

## RPC 契约模板（样板：AdminUserApi / DictDataApiImpl）

```java
// -api 子模块：api/user/AdminUserApi.java
@FeignClient(name = ApiConstants.NAME) // TODO fallbackFactory（全项目均未实现）
@Tag(name = "RPC 服务 - 管理用户")
public interface AdminUserApi extends AutoTransable<AdminUserRespDTO> {
    String PREFIX = ApiConstants.PREFIX + "/user";   // = /rpc-api/system/user
    @GetMapping(PREFIX + "/get")
    CommonResult<AdminUserRespDTO> getUser(@RequestParam("id") Long id);
}

// -api 子模块：enums/ApiConstants.java
public interface ApiConstants {
    String NAME = "system-server";                                  // Nacos 服务名
    String PREFIX = RpcConstants.RPC_API_PREFIX + "/system";        // /rpc-api/system（RpcConstants 在 yudao-common）
}

// -server 子模块：api/dict/DictDataApiImpl.java（与接口同包名）
@RestController // 提供 RESTful API 给 Feign 调用
@Validated
@Primary        // 存在 CommonApi 基类（如 DictDataCommonApi）时必须声明，避免 Bean 冲突
public class DictDataApiImpl implements DictDataApi {
    @Resource
    private DictService dictService;
    // 方法返回 CommonResult<T>，内部委托 Service 并 BeanUtils.toBean 转 DTO
}
```

规则：
- 接口用 Spring MVC 注解声明 + `@FeignClient(name = ApiConstants.NAME)`，返回统一 `CommonResult<T>`
- DTO 两种落位：模块私有 → `-api` 的 `api/{域}/dto/`；boot/cloud 共享 → `yudao-common` 的 `common.biz.*`（配 CommonApi 基类，`@FeignClient(primary=false)`，模块 Api 继承）
- RPC（/rpc-api）不走网关，Feign 经服务发现直连

## boot ↔ cloud 差异对照

| 维度 | boot | cloud |
|---|---|---|
| groupId | `cn.iocoder.boot` | `cn.iocoder.cloud`（Java 包名相同，均为 `cn.iocoder.yudao.module.*`） |
| 模块层 | `yudao-module-xxx` 单模块 | 父 pom + `-api`/`-server` 两子模块 |
| api 层 | 纯接口 + `@Service` Impl，返回裸 DTO | `@FeignClient` + MVC 注解 + `CommonResult`；Impl 为 `@RestController`（+`@Primary`），落位 -server 同包名 |
| controller/service/dal | — | **与 boot 完全一致，可直接平移** |
| 配置 | 仅 `yudao-server/application.yaml` | 每模块 -server 自带 yaml：`spring.application.name={xxx}-server`、独立端口（system 48081，网关 48080）、`spring.config.import: optional:nacos:...`、`allow-bean-definition-overriding: true` |
| 启动类 | 仅 YudaoServerApplication | 每模块 `XxxServerApplication` + 合并启动 `yudao-server`（scanBasePackages 含 `.server` 与 `.module`） |
| 网关 | 无 | `yudao-gateway`：路由 `uri: grayLb://{xxx}-server` + `Path=/admin-api/{xxx}/**`；`TokenAuthenticationFilter`（Ordered=-100）先移除 `login-user` 头防伪造 → 调 token 校验 → 写回 `login-user` 转发 |

## 网关路由细节（新模块照此登记）

```yaml
spring.cloud.gateway.server.webflux.routes:
  - id: xxx-admin-api
    uri: grayLb://xxx-server          # 自定义灰度 LoadBalancer scheme
    predicates: [ Path=/admin-api/xxx/** ]
    filters: [ ... ]
knife4j.gateway.routes:
  - { name: xxx-server, service-name: xxx-server, url: /admin-api/xxx/v3/api-docs }
```

## 新增模块登记步骤

1. 根 `yudao-cloud/pom.xml` `<modules>` 加 `<module>yudao-module-xxx</module>`
2. 建 `yudao-module-xxx/pom.xml`（packaging=pom）聚合 `-api`/`-server`
3. `yudao-server/pom.xml` 加 `yudao-module-xxx-server` 依赖（合并启动模式）
4. `yudao-gateway/.../application.yaml`：routes 加 `xxx-admin-api`（有 C 端再加 app-api）+ knife4j 路由
5. 新模块 `-api` 内建 `ApiConstants`：`NAME="xxx-server"`、`PREFIX = RpcConstants.RPC_API_PREFIX + "/xxx"`
6. 消费方：pom 依赖 `-api` artifact，`framework/rpc/config/RpcConfiguration.java` 的 `@EnableFeignClients(clients = {...})` 增加接口类

## 生成策略

- controller/service/dal/VO 全套：参考 `backend-boot.md` 分层模板，按本项目 Java 8 与 javax 导入校准
- 需要暴露给其他模块的能力：在 `-api` 建接口 + DTO，`-server` 建 `@RestController` 实现
- mini 差异：cloud-mini = cloud 裁掉全部业务模块仅留 system+infra+gateway，生成规则不变

## 生成后验证

`mvn compile -pl yudao-module-xxx/yudao-module-xxx-server -am`（契约变更时同时编译消费方）
