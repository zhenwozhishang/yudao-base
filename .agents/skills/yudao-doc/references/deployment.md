# 部署与运维

> 基于 yudao-boot/script 目录与配置结构。

## 后端打包

- `mvn clean package -DskipTests`（yudao-server 产出可执行 jar）；cloud 另需逐 -server 打包或用合并启动模式
- script/shell/deploy.sh：配合 Jenkins 的 jar 部署（上传至 /work/projects/yudao-server/build，按 PROFILES_ACTIVE 启动）

## Docker 部署

- `script/docker/`：Docker-HOWTO.md、docker-compose.yml、docker.env（容器化部署后端）
- `sql/tools/docker-compose.yaml`：一键起各数据库测试环境并导入 SQL
- `script/livekit-poc/`：音视频验证用 docker-compose

## CI/CD

- `script/jenkins/Jenkinsfile`：CI 流水线；`script/idea/http-client.env.json`：IDEA HTTP 客户端环境

## 配置结构（部署时关注）

- 公共：application.yaml（spring.profiles.active 默认 local）
- 环境：application-{local,dev}.yaml —— 端口（48080）、dynamic-datasource（master/slave 的 url/username/password，注释内含 8 种方言 url 示例）、redis（host/port/database）、`yudao.web.admin-ui.url` 指向前端地址
- cloud：每模块 -server 自带 yaml + nacos 配置中心（spring.config.import: optional:nacos:{name}-{profile}.yaml）；网关 48080、system-server 48081

## 前端构建

| 工程 | 构建 |
|---|---|
| vue3 | `pnpm build:prod`（--mode prod，产物 dist/） |
| vben | `pnpm build:antdv-next`（turbo，产物 apps/web-antdv-next/dist） |
| uniapp admin | `pnpm build:h5 / build:mp / build:app` |
| mall uniapp | HBuilderX 发行或 uni 标准命令 |

前端产物由 Nginx 等静态服务托管，API 经反代指向后端 48080（/admin-api、/app-api 前缀）；script 目录无 nginx 配置，需自备。

## 无增量 SQL 的升级模式

仓库不含 update/upgrade 增量脚本，升级为全量重导 sql/{方言}/ruoyi-vue-pro.sql；业务模块表需从官方渠道获取。生产环境升级前自行做好数据备份与迁移脚本。
