# 前端代码生成规范 — vben 管理后台（yudao-ui-admin-vben）

> 样板：`apps/web-antdv-next/src/{api,views}/system/notice`（CRUD 标准）。技术栈：Vben monorepo v5.7（pnpm 11 + turbo，catalog 统一版本），**开发默认使用 `web-antdv-next`**。

## 工程定位与命令

- 业务代码落位：`apps/web-antdv-next/src/`，路径别名 `#/* → ./src/*`
- 命令（根目录）：`pnpm dev:antdv-next`（开发）、`pnpm build:antdv-next`（构建）、`pnpm check:type`（turbo 全量类型检查，app 级为 `vue-tsc --noEmit --skipLibCheck`）
- env（.env.development）：`VITE_BASE_URL=http://127.0.0.1:48080`、`VITE_GLOB_API_URL=/admin-api`、`VITE_APP_TENANT_ENABLE=true`；vite 代理 `/admin-api` → `http://localhost:48080/admin-api`

## monorepo 共享层（只引用不修改）

- `packages/@core/*`：Vben 底座（base/composables/preferences/ui-kit，含 form-ui/table-ui）
- `packages/effects/*`：`access`（权限指令与 useAccess）、`common-ui`（**useVbenForm / useVbenModal / confirm / Page**）、`hooks`（getDictOptions、isTenantEnable）、`layouts`、`plugins`（vxe-table）、`request`（**RequestClient**，已适配芋道 CommonResult：`{ codeField:'code', dataField:'data', successCode:0 }` 解包 + 401 自动刷新）
- 顶层包：constants（DICT_TYPE、CommonStatusEnum）、stores、utils 等
- `internal/*`：工程化（lint/vite/tsconfig），业务生成不触碰

## 产物结构

```
apps/web-antdv-next/src/api/{module}/{biz}/index.ts
apps/web-antdv-next/src/views/{module}/{biz}/
├── index.vue            # 列表页（Grid + TableAction）
├── data.ts              # schema 与列定义（useFormSchema / useGridFormSchema / useGridColumns）
└── modules/form.vue     # 表单弹窗（useVbenForm + useVbenModal）
```

## api 模块模板（样板：api/system/notice/index.ts）

```ts
import type { PageParam, PageResult } from '@vben/request'
import { requestClient } from '#/api/request'

export namespace SystemNoticeApi {
  export interface Notice {
    id?: number
    title: string
    type: number
    status: number
    // ...
  }
}

export function getNoticePage(params: PageParam) {
  return requestClient.get<PageResult<SystemNoticeApi.Notice>>('/system/notice/page', { params })
}
export function getNotice(id: number) {
  return requestClient.get<SystemNoticeApi.Notice>(`/system/notice/get?id=${id}`)
}
export function createNotice(data: SystemNoticeApi.Notice) {
  return requestClient.post('/system/notice/create', data)
}
export function updateNotice(data: SystemNoticeApi.Notice) {
  return requestClient.put('/system/notice/update', data)
}
export function deleteNotice(id: number) {
  return requestClient.delete(`/system/notice/delete?id=${id}`)   // delete 用 query 参数
}
```

requestClient 已解包 CommonResult，泛型直接是 data 类型（与 vue3 工程行为一致）。

## 列表页模板（样板：views/system/notice/index.vue）

```vue
<script lang="ts" setup>
import type { VxeTableGridOptions } from '#/adapter/vxe-table'
import { Page } from '@vben/common-ui'
import { message } from 'antdv-next'                       // ← 模式差异点：消息导入源
import { ACTION_ICON, TableAction, useVbenVxeGrid } from '#/adapter/vxe-table'
import { getNoticePage, deleteNotice } from '#/api/system/notice'
import { $t } from '#/locales'
import { useGridColumns, useGridFormSchema } from './data'
import Form from './modules/form.vue'
import { useVbenModal } from '@vben/common-ui'

const [FormModal, formModalApi] = useVbenModal({ connectedComponent: Form, destroyOnClose: true })

const handleCreate = () => formModalApi.setData(null).open()      // 新增
const handleEdit = (row) => formModalApi.setData(row).open()     // 编辑（传 row，表单内再取详情）

const [Grid, gridApi] = useVbenVxeGrid({
  formOptions: { schema: useGridFormSchema() },                  // 顶部搜索表单
  gridOptions: {
    columns: useGridColumns(),
    height: 'auto',
    keepSource: true,
    proxyConfig: {
      ajax: {
        query: async ({ page }, formValues) =>
          await getNoticePage({ pageNo: page.currentPage, pageSize: page.pageSize, ...formValues })
      }
    },
    rowConfig: { keyField: 'id', isHover: true },
    toolbarConfig: { refresh: true, search: true }
  } as VxeTableGridOptions<SystemNoticeApi.Notice>,
})

const handleDelete = async (row) => {
  await deleteNotice(row.id)
  message.success($t('ui.actionMessage.deleteSuccess'))
  gridApi.query()
}
</script>

<template>
  <Page auto-content-height>
    <FormModal @success="() => gridApi.query()" />
    <Grid table-title="公告列表">
      <template #toolbar-tools>
        <TableAction :actions="[{
          label: $t('ui.actionTitle.create', ['公告']),
          type: 'primary', icon: ACTION_ICON.ADD,
          auth: ['system:notice:create'], onClick: handleCreate }]" />
      </template>
      <template #actions="{ row }">
        <TableAction :actions="[
          { label: $t('common.edit'), type: 'link', icon: ACTION_ICON.EDIT,
            auth: ['system:notice:update'], onClick: handleEdit.bind(null, row) },
          { label: $t('common.delete'), type: 'link', danger: true, icon: ACTION_ICON.DELETE,
            auth: ['system:notice:delete'],
            ifShow: true,
            onClick: handleDelete.bind(null, row) }]" />
      </template>
    </Grid>
  </Page>
</template>
```

## data.ts 模板（schema 与列定义）

```ts
import { getDictOptions, DICT_TYPE } from ...   // 来自 @vben/hooks / 本地 constants（以样板 import 为准）
import { z } from '#/adapter/form'              // zod 可选校验

/** 弹窗表单 schema */
export function useFormSchema() {
  return [
    { fieldName: 'title', label: '公告标题', component: 'Input',
      componentProps: { placeholder: '请输入' }, rules: 'required' },
    { fieldName: 'status', label: '状态', component: 'RadioGroup',
      componentProps: { options: getDictOptions(DICT_TYPE.COMMON_STATUS, 'number') },
      rules: z.number().default(CommonStatusEnum.ENABLE) },
  ]
}
/** 顶部搜索表单 schema */
export function useGridFormSchema() { return [ ... ] }
/** 表格列 */
export function useGridColumns() {
  return [
    { title: '公告标题', field: 'title' },
    { title: '类型', field: 'type', cellRender: { name: 'CellDict', props: { type: DICT_TYPE.SYSTEM_NOTICE_TYPE } } },
    { title: '创建时间', field: 'createTime', formatter: 'formatDateTime' },
    { title: '操作', field: 'action', fixed: 'right', slots: { default: 'actions' } },
  ]
}
```

component 是注册字符串（Input/Select/RadioGroup/RichTextarea…，注册于 `src/adapter/component`）；字典渲染 `cellRender: { name: 'CellDict', props: { type } }`。

## 表单弹窗模板（modules/form.vue）

```vue
<script lang="ts" setup>
import { message } from 'antdv-next'
import { useVbenModal } from '@vben/common-ui'
import { useVbenForm } from '@vben/common-ui'
import { createNotice, getNotice, updateNotice } from '#/api/system/notice'
import { useFormSchema } from '../data'

const emit = defineEmits(['success'])
const formData = ref()

const [Form, formApi] = useVbenForm({
  commonConfig: { componentProps: { class: 'w-full' }, formItemClass: 'col-span-2', labelWidth: 80 },
  layout: 'horizontal',
  schema: useFormSchema(),
  showDefaultActions: false
})

const [Modal, modalApi] = useVbenModal({
  async onConfirm() {
    const { valid } = await formApi.validate()
    if (!valid) return
    modalApi.lock()
    try {
      const data = await formApi.getValues()
      await (formData.value?.id ? updateNotice(data) : createNotice(data))
      await modalApi.close()
      emit('success')
      message.success($t('ui.actionMessage.operationSuccess'))
    } finally { modalApi.unlock() }
  },
  async onOpenChange(isOpen) {
    if (!isOpen) return
    const data = modalApi.getData()          // index 页 setData 传入
    if (data?.id) {
      formData.value = await getNotice(data.id)
      await formApi.setValues(formData.value)
    }
  }
})
</script>
<template>
  <Modal :title="formData?.id ? '编辑' : '新增'" class="w-1/2">
    <Form class="mx-4" />
  </Modal>
</template>
```

## adapter 层（模式差异的核心）

`src/adapter/`：`component/`（组件注册映射）、`form.ts`（setupVbenForm，antd 系 `baseModelPropName: 'value'` + modelPropNameMap：Checkbox/Radio/Switch→checked、Upload→fileList 等）、`vxe-table.ts`（setupVbenVxeTable + CellDict 渲染器，导出 useVbenVxeGrid / TableAction / ACTION_ICON）。**换 UI 模式时 adapter 是主要改动点**（见 yudao-vbenmod）。

## 路由 / 菜单 / 权限

- `src/preferences.ts` 的 `accessMode: 'backend'` → 后端菜单驱动（与 vue3 工程同机制，菜单 SQL 的 component 路径 `system/notice/index` 同样适用）
- 按钮权限：`TableAction` 的 `auth: ['system:notice:create']`（最常用）；指令 `v-access:code="['xxx']"`；函数式 `useAccess().hasAccessByCodes`
- 另有 `router/routes/modules/*.ts` 本地静态路由（dashboard 等常驻页）

## 字段类型 → 组件映射（antdv-next）

input→Input、textarea→Textarea、select→Select(options 用 getDictOptions)、radio→RadioGroup、switch→Switch、date/datetime→DatePicker、number→InputNumber、upload→Upload、富文本→RichTextarea（以 `src/adapter/component` 实际注册名为准，生成前 Read 样板页确认）
