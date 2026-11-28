# yudao-doc — 参考 · 框架知识库

芋道（yudao / ruoyi-vue-pro）全栈框架知识库，任何芋道相关技术问题均可直接询问。

## 知识覆盖（14 个专题）

| 领域 | 内容 |
|---|---|
| 架构 | 四工程差异（boot/cloud/mini×2）、17 个 starter、模块分层、cloud 网关 |
| 快速上手 | 环境要求、数据库初始化（10 方言）、四后端 + 四前端启动、验证命令 |
| 后端规范 | 分层调用规则、文件存储、日志审计、多数据源、缓存规范、异步任务、单测基类、WebSocket、官方代码生成器 |
| 多租户 | 租户过滤默认全表生效、@TenantIgnore 忽略机制、上下文传递、缓存隔离 |
| 安全权限 | @ss 实现语义、@PermitAll、双端用户体系、Token 流程、数据权限 |
| 中间件 | Quartz 定时任务、五种消息队列选型、幂等/限流/Sentinel/分布式锁 |
| 工作流 bpm | Flowable 6.8.0、两种接入模式、业务表单开发全流程、任务分配策略、多人审批模式、任务管理、监听器、流程表达式 |
| 支付 pay | 支付单/退款/转账/钱包 api、notifyUrl 回调接入流程 |
| 商城 mall | product/promotion/trade/statistics 子域、对外 api 清单、与 pay 的链路 |
| 前端三栈 | vue3 / vben（5 模式）/ uniapp（unibest + shopro）结构与范式 |
| 部署 | 打包、Docker/Jenkins 脚本、配置结构、无增量 SQL 的升级模式 |
| FAQ | 前缀/401/租户/自动填充/Excel 包名/菜单不出现等高频问题 |

## 范围声明

- 只覆盖官方体系；定制模块（mes/wms/fms/hrm/pms/oa/im/ai1-springai）不在范围
- 版本基准 2026.10-jdk8-SNAPSHOT / Boot 2.7.18，旧资料与代码冲突时以代码为准

## 文件结构

```
yudao-doc/
├── SKILL.md               # 知识索引（问题方向 → 参考文件路由）
├── README.md
└── references/            # 13 个专题
    ├── architecture.md / quickstart.md / backend.md
    ├── tenant.md / security.md
    ├── bpm.md / pay.md / mall.md / middleware.md
    ├── frontend-vue3.md / frontend-vben.md / frontend-uniapp.md
    └── deployment.md / faq.md
```
