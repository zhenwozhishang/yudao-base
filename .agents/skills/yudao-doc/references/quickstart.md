# 快速上手

## 环境要求

- JDK 8；Maven 3.6+；Node 20+ / pnpm（前端各工程要求不同：vben 要求 Node ^22.18 || ^24.12 + pnpm 11）
- MySQL 5.7+、Redis 5.0+；cloud 另需 Nacos

## 数据库初始化

- SQL 位置：`sql/{方言}/ruoyi-vue-pro.sql`（MySQL 已包含 Quartz；其他方言仍有单独 `quartz.sql`）；支持 mysql/postgresql/oracle/sqlserver/db2/dm/kingbase/highgo/opengauss/oceanbase 共 10 方言
- MySQL 初始化统一使用 `sql/mysql/ruoyi-vue-pro.sql`，包含 584 张表及原基础/Quartz 初始化数据，其中 187 张为已标记的源码推导结构，推断限制见 SQL 文件顶部。其他数据库方言仍保留原覆盖范围，本次未同步扩充。
- 工具：`sql/tools/convertor.py`（MySQL 转其它方言）、`sql/tools/docker-compose.yaml`（一键起各测试库并导入）

## 后端启动（boot）

1. 建库并导入 `sql/mysql/ruoyi-vue-pro.sql`
2. 修改 `yudao-server/src/main/resources/application-local.yaml`：`spring.datasource.dynamic.datasource.master.{url,username}`（url 示例 `jdbc:mysql://127.0.0.1:3306/ruoyi-vue-pro?...`）与 `spring.redis.{host,port}`
3. 根 pom 确认启用的模块（默认 system + infra；启用其他模块需取消 `<modules>` 注释并加 yudao-server 依赖）
4. 启动 `YudaoServerApplication`，端口 48080；接口前缀 `/admin-api`、`/app-api`
5. 文档：springdoc `/swagger-ui`；详细文档站 https://doc.iocoder.cn/quick-start/

## 后端启动（cloud）

1. 先起 Nacos（配置与注册中心）；导入各模块 `-server` 的 application-local.yaml 所需配置
2. 按需启动各模块 `XxxServerApplication`（如 system-server 48081）或合并启动 yudao-server
3. 网关 yudao-gateway（48080）统一入口；前端/调用方走网关，RPC 走 /rpc-api 直连

## 前端启动

| 工程 | 命令 | 说明 |
|---|---|---|
| yudao-ui-admin-vue3 | `pnpm i` 后 `pnpm dev`（vite --mode env.local） | `.env.local`：VITE_BASE_URL='http://localhost:48080' + VITE_API_URL=/admin-api（直连后端） |
| yudao-ui-admin-vben | `pnpm i` 后 `pnpm dev:antdv-next` | 默认 web-antdv-next；代理 /admin-api → 48080；VITE_APP_TENANT_ENABLE=true |
| yudao-ui-admin-uniapp | `pnpm i` 后 `pnpm dev:h5` / `dev:mp-weixin` / `dev:app` | env 的 VITE_SERVER_BASEURL 含 /admin-api |
| yudao-mall-uniapp | HBuilderX 或 uni 标准命令 | env：SHOPRO_DEV_BASE_URL + SHOPRO_API_PATH |

## 常用验证命令

- 后端按模块编译：`mvn compile -pl yudao-module-xxx -am`（cloud 用 -server 模块）
- vue3：`pnpm ts:check`、`pnpm lint:eslint:check`；vben：`pnpm check:type`；uniapp admin：`pnpm type-check`

## 默认账号

演示系统默认管理员 admin / admin123（以导入 SQL 的 system_users 数据为准）。
