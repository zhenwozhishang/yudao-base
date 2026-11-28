# Vben 5 模式总览与识别

> 样板：`yudao-ui-admin-vben` 根 pom（vben-admin-monorepo v5.7.0，yudao-version 2026.09.0-snapshot）与 apps/*/package.json、同功能页面 system/notice 五模式对照。

## 工程定位

- monorepo：pnpm 11 + turbo，所有第三方版本走 pnpm-workspace 的 `catalog:`
- 工作区：`internal/*`、`packages/*`（@core/effects/顶层包）、`apps/*`、`scripts/*`、`docs`、`playground`
- **默认开发模式：`web-antdv-next`**

## 5 模式清单

| 目录 | UI 库（catalog 版本） | 消息提示写法 | adapter 特点 |
|---|---|---|---|
| `apps/web-antdv-next` | `antdv-next ^1.4.5`（新 fork 包） | `import { message } from 'antdv-next'` | component/ + form.ts + vxe-table.ts |
| `apps/web-antd` | `ant-design-vue ^4.2.6` | `import { message } from 'ant-design-vue'` | 同构 |
| `apps/web-ele` | `element-plus ^2.14.3` | `import { ElMessage, ElLoading } from 'element-plus'` | 同构 |
| `apps/web-naive` | `naive-ui ^2.44.1` | `import { message } from '#/adapter/naive'`（本地包装） | 多 naive.ts |
| `apps/web-tdesign` | `tdesign-vue-next ^1.20.3` | `import { message } from '#/adapter/tdesign'`（本地包装） | 多 tdesign.ts |

antd 两模式差异：web-antd 用 `ant-design-vue ^4.2.6`，web-antdv-next 用 `antdv-next ^1.4.5`（新 fork 包；form-create 生态也分为 `@form-create/ant-design-vue` 与 `@form-create/antdv-next` + `@form-create/antd-designer`）。

## 关键事实：五模式业务代码高度同构

同功能页面（system/notice）在五模式均存在且结构完全相同（index.vue + data.ts + modules/form.vue）。核心表格/表单/弹窗全走 Vben 封装（`#/adapter/vxe-table`、`#/adapter/form`、`@vben/common-ui` 的 useVbenForm/useVbenModal），**页面主体代码逐字一致，差异集中在：**

1. 消息提示的 import 源（上表）
2. `src/adapter/` 目录的 UI 库适配层（component 注册映射、modelPropNameMap 等）
3. package.json 的 UI 库依赖

→ 模式互转的主要工作量在 adapter 层理解与消息 API 替换，而非页面重写。

## 模式识别

| 依据 | 优先级 |
|---|---|
| 文件所属 `apps/web-*` 目录 | 第一依据（唯一可靠） |
| 消息 import 源（antdv-next / ant-design-vue / element-plus / #/adapter/naive / #/adapter/tdesign） | 第二依据 |
| 组件前缀（a- / el- / n- / t-） | 辅助（antd 两模式无法区分） |

## 共享层边界（转换禁区）

- `packages/@core/*`：Vben 底座（base/composables/preferences/ui-kit）
- `packages/effects/*`：access（权限）、common-ui（useVbenForm/useVbenModal/confirm/Page）、hooks（getDictOptions/isTenantEnable）、layouts、plugins（vxe-table）、request（RequestClient）
- 顶层包：constants（DICT_TYPE、CommonStatusEnum）、icons、locales、preferences、stores、styles、types、utils
- `internal/*`：lint/vite/tsconfig 工程化
- **转换只发生在 `apps/web-*` 之间；禁止修改共享层**

## 命令清单（根目录）

| 命令 | 作用 |
|---|---|
| `pnpm dev` | turbo-run 交互选 app |
| `pnpm dev:antdv-next`（dev:antd / dev:ele / dev:naive / dev:tdesign） | 指定模式开发 |
| `pnpm build:antdv-next` 等 | 指定模式构建（turbo build + filter） |
| `pnpm check:type` | 全量类型检查（app 级 vue-tsc --noEmit --skipLibCheck） |
| `pnpm check` | circular + dep + type + cspell |
| `pnpm test:unit` | vitest（--dom） |

env（web-antdv-next/.env.development）：`VITE_PORT=5999`、`VITE_BASE_URL=http://127.0.0.1:48080`、`VITE_GLOB_API_URL=/admin-api`、`VITE_APP_TENANT_ENABLE=true`。
