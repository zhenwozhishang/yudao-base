# 后端开发规范

> 详细代码模板见 yudao-dev/references/backend-boot.md（单体）与 backend-cloud.md（微服务），本文是知识速查。

## 分层与调用规则

- Controller：参数校验 + VO 转换，不写业务；Service：业务逻辑；DAL：BaseMapperX；跨模块：只走对方 api 包
- Service 返回 DO 给 Controller 是可接受范式（Controller 内 BeanUtils.toBean 转 RespVO，样板 NoticeController）；DO 不得直接作为接口出入参

## 核心工具速查

| 需求 | 用法 |
|---|---|
| 响应 | `CommonResult<T>` + 静态导入 `success()`；成功码 0 |
| 分页 | PageReqVO 继承 PageParam（pageNo/pageSize，@Max 200）；返回 PageResult<T>；导出用 `PageParam.PAGE_SIZE_NONE(-1)` |
| 条件构造 | `LambdaQueryWrapperX` 的 *IfPresent 系列（like/eq/in/between...，空值不拼） |
| 对象转换 | `BeanUtils.toBean(obj/List/PageResult, Class)`（common.util.object） |
| 业务异常 | `throw exception(ErrorCodeConstants.XXX[, args])`（ServiceExceptionUtil.exception，消息 `{}` 占位） |
| 权限 | `@PreAuthorize("@ss.hasPermission('module:biz:action')")` |
| 放行 | `@PermitAll`（javax）或 yudao.security.permit-all-urls |
| Excel | ExcelUtils.write/read（底层 FastExcel，注解 `cn.idev.excel` 包，**非 alibaba**）；字典列 DictConvert + @DictFormat |
| 缓存 | @Cacheable/@CacheEvict（cacheNames 常量集中 RedisKeyConstants；租户自动隔离） |
| 校验 | javax validation + `@InEnum`（框架提供，校验枚举值） |

## 错误码体系

- ErrorCode(code, msg)：全局段 [0,999]（GlobalErrorCodeConstants：0 成功/400/401/403/404/500）；业务段 ≥ 1_000_000_000
- 每模块一个 `enums/ErrorCodeConstants`，编号 `1_{模块段}_{子域段}_{序号}`；system 占 1_002
- ServiceException：final 类（code + message）；GlobalExceptionHandler 统一转 CommonResult（ServiceException 原样透传；其余兜底 500 并记 ApiErrorLog）

## 模块间 api 包

- boot：纯接口（可继承 yudao-common 的 CommonApi）+ `@Service` Impl（与接口同包），返回裸 DTO
- cloud：`-api` 子模块放 @FeignClient 接口 + DTO + ApiConstants（NAME=服务名，PREFIX=/rpc-api/{module}）；`-server` 同包名 @RestController 实现，包 CommonResult
- 跨 boot/cloud 共享契约：yudao-common 的 `common.biz.*`（如 DictDataCommonApi）

## 新增实体 Checklist

DO（默认 BaseDO；需以字段读写 tenantId 才用 TenantBaseDO，全局表标注 @TenantIgnore）→ VO 三件套 → Mapper(BaseMapperX + selectPage) → Service/Impl（validateExists + exception）→ Controller（七方法：create/update/delete/delete-list/get/page[/export])→ ErrorCodeConstants 登记 → 菜单 SQL → 前端

## 测试

- 样板：`src/test/java/.../service/{biz}/{Name}ServiceImplTest.java`（@VisibleForTesting 辅助方法便于单测）
- starter-test 提供基座；模块内 H2 建表脚本在 `src/test/resources/sql/create_tables.sql`

## 定时任务 / 消息 / 容错

见 `middleware.md`（Quartz 定时任务、五种消息队列选型、幂等/限流/Sentinel/分布式锁）。

## 数据翻译（Easy-Trans）

VO 需要展示关联字段（如 `dept_id` → `dept_name`）时使用。BaseDO 已实现 `TransPojo`（`org.dromara.core.trans` 包）；VO 侧实现翻译接口并加 `@Trans` 注解、Controller 方法加 `@TransMethodResult`，具体写法以工程内现有使用处为准（grep `@Trans`）。

## 文件存储

```java
@Resource
private FileApi fileApi;                       // infra 模块提供

// 后端上传
String url = fileApi.createFile("path/file.jpg", content);
// 私有桶预签名访问
String url = fileApi.presignGetUrl(path, expires);
```

前端 S3 直传：配置 `VITE_UPLOAD_TYPE=client`，后端只保存 URL。

## 日志与审计

```java
// 业务操作日志（system 模块 LogRecordConstants 集中管理类型常量）
@LogRecord(type = "USER", subType = "UPDATE_PASSWORD",
           bizNo = "{{#reqVO.id}}", success = "修改密码成功，用户ID：{{#reqVO.id}}")
public void updatePassword(UserUpdatePasswordReqVO reqVO) { }

// API 访问日志
@ApiAccessLog(enable = false)            // 不记录
@ApiAccessLog(sanitizeKeys = "password") // 字段脱敏
```

## 多数据源（dynamic-datasource）

```java
@Slave              // 读从库
@Master             // 强制主库
@DS("sharding")     // 切换指定数据源
@DSTransactional    // 跨库事务
```

数据源在 application-{env}.yaml 的 `spring.datasource.dynamic` 配置（primary: master，可配 slave）。

## Redis 缓存规范

- Key 常量集中在模块 `RedisKeyConstants`（如 `system:user_role_list:%s`）
- 编程式缓存：建 `XxxRedisDAO` 注入封装的 RedisTemplate，**禁止 Service 直接操作 RedisTemplate**
- 声明式：`@Cacheable(cacheNames = "users#3600", key = "#id")` —— `#3600` 语法指定 TTL 秒数（TimeoutRedisCacheManager 支持）；cache name 自动追加租户后缀

## 异步任务

```java
@Async
public void sendNotification(Long userId) { }
```

禁止同类内部调用（AOP 失效）；LoginUser 与 TenantId 经 TTL 自动透传。

## 单元测试（starter-test 三基类）

| 基类 | 用途 |
|---|---|
| BaseMockitoUnitTest | 纯 Mock（推荐） |
| BaseDbUnitTest | H2 数据库（模块内 src/test/resources/sql 建表） |
| BaseRedisUnitTest | Redis |

```java
public class UserServiceTest extends BaseMockitoUnitTest {
    @InjectMocks private UserServiceImpl userService;
    @Mock private UserMapper userMapper;

    @Test
    public void testCreateUser_success() {
        when(userMapper.selectByUsername("test")).thenReturn(null);
        UserSaveReqVO reqVO = new UserSaveReqVO();
        reqVO.setUsername("test");
        userService.createUser(reqVO);
        verify(userMapper).insert(argThat(u -> "test".equals(u.getUsername())));
    }
}
```

## WebSocket

- 连接地址：`ws://{host}/infra/ws?token={token}`（握手从 token 参数取凭证）
- 模块内发送：注入 `WebSocketMessageSender`；跨模块：注入 infra 的 `WebSocketSenderApi`
- 会话取用户：`WebSocketFrameworkUtils.getLoginUser(session)`
- 多实例部署：`yudao.websocket.sender-type` 选 local/redis/rocketmq/kafka/rabbitmq 广播

## 官方代码生成器（infra 模块）

除 AI 生成（yudao-dev）外的替代路径：管理后台「基础设施 → 代码生成」导入已建好的表 → 配置字段（查询/列表/必填/组件）→ 生成代码包解压到对应模块 → 执行生成的菜单 SQL。适合批量起骨架后再人工精修。
