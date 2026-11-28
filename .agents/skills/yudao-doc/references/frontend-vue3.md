# 前端 vue3 管理后台（yudao-ui-admin-vue3）

> 生成模板详见 yudao-dev/references/frontend-vue3.md；本文是知识速查。

## 技术栈与结构

Vue 3.5 + TS + Element Plus 2.13 + Vite 8 + UnoCSS + Pinia + pnpm。src：api / components / config(axios) / directives / hooks / layout / router / store / styles / utils / views。

## 请求层（src/config/axios）

- baseURL = VITE_BASE_URL + VITE_API_URL（.env.local：http://localhost:48080 + /admin-api，直连不走代理）
- 请求头：Authorization Bearer + tenant-id（开关 VITE_APP_TENANT_ENABLE）+ visit-tenant-id
- 响应：解包 CommonResult（code 0/200 成功），get/post/put/delete 返回 data；401 无感刷新（队列+单飞）；download 返回 blob
- 上传 request.upload；不解包用 postOriginal

## 路由与菜单（重要机制）

- **后端菜单驱动**：本地路由仅 remaining.ts（Login/Home/Profile/404 等）；业务路由来自登录时缓存的后端菜单（CACHE_KEY.ROLE_ROUTERS → store/modules/permission.generateRoutes → utils/routerHelper.generateRoute）
- 组件解析：import.meta.glob('../views/**/*.{vue,tsx}') 按菜单 component（如 `system/notice/index`）匹配 → **新页面必须配菜单 SQL 才可达**
- keepAlive：路由 name = 菜单 componentName（如 SystemNotice），页面 defineOptions({name}) 必须一致
- 按钮权限：v-hasPermi="['system:notice:create']"（数组；无权限移除 DOM）；函数式 hasPermission

## 页面范式

- 列表页：ContentWrap（el-form inline 搜索区）+ ContentWrap（el-table + 操作列 slot）+ Pagination + 表单组件 ref
- 表单：Dialog 封装 + el-form + rules；open(type, id) 双模式 + defineExpose；emit('success') 后刷新
- 字典：DICT_TYPE 常量 + getIntDictOptions/getStrDictOptions + <dict-tag>
- 时间列 :formatter="dateFormatter"；日期范围 el-date-picker daterange（queryParams.createTime: []）
- auto-import：ref/reactive/onMounted/useI18n/useMessage/DICT_TYPE 免 import；el 组件自动导入

## 常用组件

ContentWrap / Dialog / Pagination / DictTag / Icon(iconify) / UploadFile / UploadImg / UploadImgs / Editor(wangEditor) / UserSelectForm / DeptSelectForm / OperateLogV2 / Crontab / Echart

## 命令

pnpm dev（env.local 模式）/ dev-server；pnpm ts:check（vue-tsc）；pnpm lint:eslint(:check) / lint:style / lint:format；build:local/dev/test/stage/prod

## 常用工具与规范

| 工具 | 位置 | 用法 |
|---|---|---|
| download | `src/utils/download.ts` | `download.excel(data, '文件名.xls')`（配合 request.download 的 blob） |
| useCache | `hooks/web/useCache` | `wsCache.set/get(key, value)`（登录缓存 CACHE_KEY 即用它） |
| useMessage | hooks（auto-import） | `message.success(...)` / `message.delConfirm()`（删除二次确认） |

**国际化**：文案一律 `t('xxx')`（useI18n），禁止页面硬编码中文（tabbar/公共文案在 `src/locales` 维护）；动态切换用 `useLocale().changeLocale('en')`。业务页面允许直接中文时以工程现状为准。
