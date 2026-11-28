# 中间件：定时任务 / 消息队列 / 服务容错

> 覆盖 job、mq、protection 三个 starter 的常用能力。

## 定时任务（Quartz）

基于 **Quartz + MySQL** 的分布式任务调度（MySQL 的表结构已并入 sql/mysql/ruoyi-vue-pro.sql；其他方言仍见各目录 quartz.sql）。

```java
@Component
@TenantJob  // 可选：开启多租户遍历（逐租户执行）
public class OrderTimeoutJob implements JobHandler {
    @Override
    public String execute(String param) throws Exception {
        // 业务逻辑：如取消超时未支付订单
        return "执行成功";
    }
}
```

配置步骤：启动项目 → 管理后台「基础设施 → 定时任务」→ 新增任务，配置 Bean 名称（如 `orderTimeoutJob`）与 Cron 表达式。

注意：`application-local.yaml` 默认禁用定时任务（环境隔离），本地调试需手动开启 Quartz 自动配置。

## 消息队列（mq starter）

按场景选型，抽象统一：

### 1. 内存队列（Spring Event）

适用：单机应用、可靠性要求不高。

```java
// 定义消息（POJO）→ applicationContext.publishEvent(new SmsSendMessage(...))
@EventListener
@Async
public void onMessage(SmsSendMessage message) { /* 处理 */ }
```

### 2. Redis 队列（推荐，中小型分布式）

无需额外部署 MQ。**Stream 实现集群消费、Pub/Sub 实现广播消费**；租户上下文经消息拦截器自动透传。

```java
// 定义：extends AbstractRedisStreamMessage（集群）或 AbstractRedisChannelMessage（广播）
// 发送：
@Resource private RedisMQTemplate redisMQTemplate;
redisMQTemplate.send(new SmsSendMessage().setMobile("138...").setContent("验证码：1234"));

// 消费：
@Component
public class SmsSendConsumer extends AbstractRedisStreamMessageListener<SmsSendMessage> {
    @Override
    public void onMessage(SmsSendMessage message) { /* 处理 */ }
}
```

### 3. RocketMQ / 4. RabbitMQ / 5. Kafka

适用：高并发高可靠（RocketMQ）、已有 Rabbit 基建、极高吞吐（Kafka）。依赖按工程实际启用情况引入；RabbitMQ 有框架自动配置；Kafka 消费者 `@KafkaListener` 必须显式指定 groupId。

## 服务容错（protection starter）

### 幂等

```java
@Idempotent(timeout = 10, message = "请勿重复提交")
public void createOrder(OrderReqVO req) { }
```

### 限流

```java
@RateLimiter(count = 10, time = 60)  // 60 秒内最多 10 次
public List<UserDO> list() { }
```

### Sentinel（流控/熔断降级）

```java
@SentinelResource(value = "getUser", blockHandler = "handleBlock", fallback = "handleFallback")
public User getUser(Long id) { ... }
```

| 对比 | Sentinel | @RateLimiter |
|---|---|---|
| 实现 | Sentinel | Redis |
| 侧重点 | 微服务自我保护、熔断 | 接口层限流 |
| 场景 | RPC 调用、核心接口 | 普通 API 限流 |

### 分布式锁（Lock4j / Redisson）

```java
// 声明式
@Lock4j(keys = {"#orderId"}, acquireTimeout = 1000, expire = 60000)
public void processOrder(Long orderId) { }

// 编程式（Redisson）
RLock lock = redissonClient.getLock("my-lock");
if (lock.tryLock()) {
    try { /* 业务 */ } finally { lock.unlock(); }
}
```
