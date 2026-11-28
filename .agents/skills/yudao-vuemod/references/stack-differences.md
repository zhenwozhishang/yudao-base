# 双栈对照表 — vue3（Element Plus）↔ vben（web-antdv-next）

> 样板：两工程同功能的 `system/notice` 全套（api + 列表页 + 表单）。两栈消费同一后端，接口 URL/参数/权限串完全一致。

## 总体架构对照

| 维度 | yudao-ui-admin-vue3 | yudao-ui-admin-vben（web-antdv-next） |
|---|---|---|
| 工程 | 平铺 src/，别名 `@/*` | monorepo，业务在 apps/web-antdv-next/src，别名 `#/*` |
| api 目录 | `src/api/{module}/{biz}/index.ts` | `apps/web-antdv-next/src/api/{module}/{biz}/index.ts` |
| 页面目录 | `src/views/{module}/{biz}/{index.vue, {Name}Form.vue}` | `src/views/{module}/{biz}/{index.vue, data.ts, modules/form.vue}` |
| 请求实例 | `import request from '@/config/axios'`，`request.get({url, params})` | `import { requestClient } from '#/api/request'`，`requestClient.get<T>(url, {params})` |
| 响应解包 | 拦截器解包 CommonResult，get/post 返回 data | RequestClient `defaultResponseInterceptor`（code/data/successCode:0）解包，泛型即 data |
| token/租户头 | Authorization Bearer + tenant-id（VITE_APP_TENANT_ENABLE） | 同（含 visit-tenant-id、Accept-Language；401 自动刷新） |
| UI 库 | Element Plus（el-） | antdv-next（a-，经 Vben 封装） |
| 表格 | el-table + el-pagination + Pagination 封装 | useVbenVxeGrid（vxe-table 封装，proxyConfig 分页代理） |
| 表单弹窗 | Dialog 封装 + el-form + rules 数组 + defineExpose({open}) | useVbenForm（schema 驱动）+ useVbenModal（connectedComponent / getData / onConfirm） |
| 消息/确认 | useMessage()（auto-import：message.success / delConfirm） | `import { message } from 'antdv-next'` + `confirm`（@vben/common-ui）或 popConfirm 配置 |
| 字典 | DICT_TYPE + getIntDictOptions + `<dict-tag>` | 同名常量在 packages/constants；`getDictOptions(DICT_TYPE.XXX, 'number')`；列渲染 `cellRender: {name:'CellDict'}` |
| 搜索区 | el-form inline 直写于 index.vue | Grid 的 `formOptions.schema`（data.ts 的 useGridFormSchema） |
| 按钮权限 | `v-hasPermi="['system:notice:create']"` | TableAction 的 `auth: ['system:notice:create']`（或 v-access:code） |
| 时间格式化 | `:formatter="dateFormatter"`（@/utils/formatTime） | 列 `formatter: 'formatDateTime'` |
| 日期范围查询 | el-date-picker daterange，queryParams `createTime: []` | 搜索 schema 的 DatePicker 组件（componentProps 对应配置） |
| 路由/菜单 | 后端菜单驱动（component 路径 + componentName） | 同机制（accessMode: 'backend'），菜单 SQL 通用 |
| 页面 name | defineOptions({name: 'SystemNotice'}) | 同（keepAlive 一致） |
| i18n | useI18n 的 t() | $t（#/locales） |

## api 层转换对照（同一实体）

| 项 | vue3 写法 | vben 写法 |
|---|---|---|
| 类型定义 | `export interface NoticeVO {...}`（直接导出） | `export namespace SystemNoticeApi { export interface Notice {...} }` |
| 函数 | `export const getNoticePage = (params: PageParam) => request.get({url, params})` | `export function getNoticePage(params: PageParam) { return requestClient.get<PageResult<...>>(url, {params}) }` |
| delete | `request.delete({url: '.../delete?id=' + id})` | `requestClient.delete(\`.../delete?id=${id}\`)` |
| 批量删除 | `params: { ids: ids.join(',') }` | 同（query 参数） |

## 页面结构转换（列表页）

```
vue3：ContentWrap(搜索 el-form) + ContentWrap(el-table + 操作列 slot) + Pagination + Form 组件 ref
  ↓ 重写为
vben：<Page> + useVbenVxeGrid(formOptions + gridOptions.proxyConfig.ajax.query) + #toolbar-tools/#actions 插槽 + FormModal(useVbenModal)
```

关键语义对应：
- getList/handleQuery/resetQuery → Grid 的 proxyConfig 自动分页查询 + toolbar 刷新/搜索开关
- el-table-column 列定义 → data.ts 的 useGridColumns（field/title/cellRender/formatter/slots）
- 搜索字段 → useGridFormSchema 的 schema 项
- selection-change 批量 → gridEvents 的 checkboxAll/checkboxChange + Grid checkbox 列
- `openForm(type, id)` → `formModalApi.setData(row).open()`（编辑传 row，表单内 getNotice 取详情）

## 页面结构转换（表单弹窗）

| vue3 | vben |
|---|---|
| Dialog v-model + el-form :model :rules | useVbenModal + useVbenForm（schema 即字段） |
| formData ref + open(type, id) + defineExpose | modalApi.getData()（index 侧 setData）+ onOpenChange |
| formRef.validate() + submitForm 手写提交 | formApi.validate() + onConfirm 内 getValues + create/update 分支 |
| emit('success') | emit('success')（同） |
| rules 数组 `{required, message, trigger}` | schema `rules: 'required'` 或 zod（`z.number().default(...)`） |

## 权限串与菜单

- 按钮权限串两栈完全一致（`{module}:{biz}:{action}`），转换时**原样保留**
- 菜单 SQL 通用：component 路径 `system/notice/index`、componentName `SystemNotice` 两栈同用，**转换功能无需新菜单 SQL**（除非新增页面路由）

## 组件映射速查（Element Plus → antd/Vben 方案）

| 用途 | Element Plus | antd/Vben 对应 |
|---|---|---|
| 输入 | el-input | schema component 'Input' |
| 下拉 | el-select + el-option | 'Select'（componentProps.options = getDictOptions(...)） |
| 单选 | el-radio-group | 'RadioGroup' |
| 开关 | el-switch | 'Switch' |
| 日期 | el-date-picker | 'DatePicker' |
| 数字 | el-input-number | 'InputNumber' |
| 上传 | UploadImg/UploadFile | 'Upload'（adapter 映射 fileList） |
| 富文本 | Editor（wangEditor） | 'RichTextarea' |
| 确认弹窗 | message.delConfirm() | confirm（@vben/common-ui）或 popConfirm |

> 组件注册名以 `apps/web-antdv-next/src/adapter/component` 实际注册为准，转换前 Read 目标栈同类页面确认。
