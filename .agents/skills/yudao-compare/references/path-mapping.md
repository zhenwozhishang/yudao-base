# 工程间路径映射矩阵

> 本表来自 yudao-boot 与 yudao-cloud 的结构比对；未覆盖项使用前先确认。

## 后端工程映射

### 模块层

| boot / boot-mini | cloud / cloud-mini |
|---|---|
| `yudao-module-system/` | `yudao-module-system/yudao-module-system-api/` + `yudao-module-system/yudao-module-system-server/` |
| `yudao-module-infra/` | 同上模式 |
| `yudao-module-mall/`（单体含 product/trade/promotion 子包）【boot 侧 mall 为独立模块，内部子域为包】 | 拆 8 个 Maven 子模块：product/promotion/trade/statistics 各 `-api` + `-server` |

### 包内层

- Java 包名两侧完全一致（`cn.iocoder.yudao.module.{module}.*`）；groupId 不同（boot/cloud）不影响包路径映射
- boot：`api/controller/service/dal/...` 平铺在模块内
- cloud：业务实现平铺在 `-server`；对外契约（XxxApi 接口 + DTO + ApiConstants）在 `-api`；RPC 实现（XxxApiImpl，@RestController）在 `-server` 的**同包名** api 目录
- **controller/service/dal/VO 分层相近**，跨版本时逐文件核对，不假定逐字节一致

### 配置与启动

| 项 | boot | cloud |
|---|---|---|
| application.yaml | `yudao-server/src/main/resources/`（唯一） | 各 `-server/src/main/resources/`（含 nacos import、独立端口、应用名 xxx-server） |
| 启动类 | `yudao-server` 的 YudaoServerApplication | 各 `-server` 的 XxxServerApplication + 合并启动 yudao-server |
| 网关 | 无 | `yudao-gateway/`（路由 + TokenAuthenticationFilter） |

### 模块存在矩阵（使用前先确认双侧模块情况）

- 定制模块（mes/wms/fms/hrm/pms/oa/im/ai1-springai）：boot 与 cloud 目录均存在（cloud 顶层见过 mes/wms/im/hrm/fms/pms/oa），各 *-mini 均无
- mini 工程 = 全量裁掉业务模块，仅 system + infra（cloud-mini 另有 gateway）

## 前端工程映射

### 副本关系

| 顶层工程 | 内嵌副本（yudao-boot/yudao-ui/） |
|---|---|
| `yudao-ui-admin-vue3` | `yudao-ui/yudao-ui-admin-vue3` |
| `yudao-ui-admin-vben` | `yudao-ui/yudao-ui-admin-vben` |
| `yudao-ui-admin-uniapp` | `yudao-ui/yudao-ui-admin-uniapp` |
| `yudao-mall-uniapp` | `yudao-ui/yudao-ui-mall-uniapp`（⚠️ 命名不同） |
| `yudao-ui-admin-vue2` | `yudao-ui/yudao-ui-admin-vue2` |
| （无 go-view） | — |

对比前先判定同源性：比较 README/package.json 版本号与 git log 最新提交时间；不同步时按独立工程处理并在报告标注。

### 跨栈功能级映射（无文件级对应）

| 功能 | vue3 | vben（web-antdv-next） | uniapp-admin | uniapp-mall |
|---|---|---|---|---|
| api 模块 | `src/api/{module}/{biz}/index.ts` | `apps/web-antdv-next/src/api/{module}/{biz}/index.ts` | `src/api/{module}/{biz}/index.ts` | `sheep/api/{域}/*.js` |
| 列表页 | `src/views/{module}/{biz}/index.vue` | `apps/web-antdv-next/src/views/{module}/{biz}/index.vue` | `src/pages-{域}/{biz}/index.vue` | `pages/{域}/*.vue` |
| 表单 | 同目录 `{Name}Form.vue` | 同目录 `modules/form.vue`（+data.ts） | 分包内 form 页 | 页面内弹层 |

跨栈对比输出「功能覆盖矩阵」而非文件 diff（见 diff-classification.md）。

## 类文件定位三步法（回退策略）

1. **全限定类名匹配**：包名两侧一致，直接按映射路径对齐
2. **类名搜索**：对方工程全局搜同名类（处理包微调）
3. **模块推断**：按 import 与业务域推断归属，标"疑似对应"待人工确认
