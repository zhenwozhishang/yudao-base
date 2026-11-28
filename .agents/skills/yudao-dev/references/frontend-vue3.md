# 前端代码生成规范 — vue3 管理后台（yudao-ui-admin-vue3）

> 样板：`src/api/system/notice` + `src/views/system/notice`（CRUD 标准）+ `src/views/system/loginlog`（时间范围查询）。技术栈：Vue 3.5 + TS + Element Plus 2.13 + Vite 8 + UnoCSS + Pinia，pnpm。

## 工程定位

- 本项目 `yudao-ui/yudao-ui-admin-vue3/` 仅含 README.md，先定位实际前端源码，不假定顶层副本存在
- 验证：`pnpm ts:check`、`pnpm lint:eslint:check`
- 请求直连后端：`.env.local` 的 `VITE_BASE_URL='http://localhost:48080'` + `VITE_API_URL=/admin-api`（vite 代理已注释，不走 proxy）

## 产物结构

```
src/api/{module}/{biz}/index.ts          # api 模块（interface + 请求函数）
src/views/{module}/{biz}/
├── index.vue                            # 列表页
└── {Name}Form.vue                       # 表单弹窗（大驼峰，与 index 同目录）
```

## api 模块模板（样板：src/api/system/notice/index.ts）

```ts
import request from '@/config/axios'

export interface NoticeVO {
  id: number | undefined
  title: string
  type: number
  status: number
  remark: string
  creator: string
  createTime: Date
}

// 查询公告列表
export const getNoticePage = (params: PageParam) => {
  return request.get({ url: '/system/notice/page', params })
}
export const getNotice = (id: number) => {
  return request.get({ url: '/system/notice/get?id=' + id })
}
export const createNotice = (data: NoticeVO) => {
  return request.post({ url: '/system/notice/create', data })
}
export const updateNotice = (data: NoticeVO) => {
  return request.put({ url: '/system/notice/update', data })
}
export const deleteNotice = (id: number) => {
  return request.delete({ url: '/system/notice/delete?id=' + id })
}
export const deleteNoticeList = (ids: number[]) => {
  return request.delete({ url: '/system/notice/delete-list', params: { ids: ids.join(',') } })
}
```

范式：`export interface` 定义 VO；`export const` 函数式导出，命名 `get{X}Page / get{X} / create{X} / update{X} / delete{X} / delete{X}List`；返回不标泛型（request 层已解包 CommonResult，调用方直接拿 data）。

## 列表页模板（样板：src/views/system/notice/index.vue）

```vue
<script lang="ts" setup>
defineOptions({ name: 'SystemNotice' })   // 必须与后端菜单 componentName 一致（keepAlive 依赖）
                                        // 命名规则：菜单 componentName 或路径驼峰，见下方"路由与菜单"
import { DICT_TYPE, getIntDictOptions } from '@/utils/dict'
import { dateFormatter } from '@/utils/formatTime'
import * as NoticeApi from '@/api/system/notice'

const message = useMessage()              // auto-import，无需 import
const { t } = useI18n()

const loading = ref(true)
const total = ref(0)
const list = ref([])
const queryFormRef = ref()
const queryParams = reactive({ pageNo: 1, pageSize: 10, title: '', type: undefined, status: undefined })

const getList = async () => {
  loading.value = true
  try {
    const data = await NoticeApi.getNoticePage(queryParams)
    list.value = data.list
    total.value = data.total
  } finally { loading.value = false }
}
const handleQuery = () => { queryParams.pageNo = 1; getList() }
const resetQuery = () => { queryFormRef.value.resetFields(); handleQuery() }

/** 新增/编辑操作 */
const formRef = ref()
const openForm = (type: string, id?: number) => { formRef.value.open(type, id) }

/** 删除操作 */
const handleDelete = async (id: number) => {
  try {
    await message.delConfirm()
    await NoticeApi.deleteNotice(id)
    message.success(t('common.delSuccess'))
    await getList()
  } catch {}
}

onMounted(() => { getList() })
</script>

<template>
  <ContentWrap>
    <!-- 搜索区：el-form inline 直写（不使用 Search 组件，全工程无引用） -->
    <el-form :inline="true" :model="queryParams" ref="queryFormRef">
      <el-form-item label="公告标题">
        <el-input v-model="queryParams.title" placeholder="请输入公告标题" clearable class="!w-240px" />
      </el-form-item>
      <el-form-item label="状态">
        <el-select v-model="queryParams.status" placeholder="请选择状态" clearable class="!w-240px">
          <el-option v-for="dict in getIntDictOptions(DICT_TYPE.COMMON_STATUS)"
                     :key="dict.value" :label="dict.label" :value="dict.value" />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button @click="handleQuery"><Icon icon="ep:search" class="mr-5px" />搜索</el-button>
        <el-button @click="resetQuery"><Icon icon="ep:refresh" class="mr-5px" />重置</el-button>
      </el-form-item>
    </el-form>
  </ContentWrap>

  <ContentWrap>
    <el-button type="primary" plain @click="openForm('create')" v-hasPermi="['system:notice:create']">
      <Icon icon="ep:plus" class="mr-5px" />新增
    </el-button>
    <el-table v-loading="loading" :data="list" :stripe="true" :show-overflow-tooltip="true">
      <el-table-column label="公告类型" prop="type" width="80">
        <template #default="scope">
          <dict-tag :type="DICT_TYPE.SYSTEM_NOTICE_TYPE" :value="scope.row.type" />
        </template>
      </el-table-column>
      <el-table-column label="创建时间" align="center" prop="createTime" width="180" :formatter="dateFormatter" />
      <el-table-column label="操作" align="center" width="160">
        <template #default="scope">
          <el-button link type="primary" @click="openForm('update', scope.row.id)"
                     v-hasPermi="['system:notice:update']">编辑</el-button>
          <el-button link type="danger" @click="handleDelete(scope.row.id)"
                     v-hasPermi="['system:notice:delete']">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
    <Pagination :total="total" v-model:page="queryParams.pageNo" v-model:limit="queryParams.pageSize"
                @pagination="getList" />
  </ContentWrap>

  <NoticeForm ref="formRef" @success="getList" />
</template>
```

要点：
- 时间范围查询（样板 loginlog）：`el-date-picker type="daterange" value-format="YYYY-MM-DD HH:mm:ss"`，queryParams 对应 `createTime: []`
- 批量操作：`el-table @selection-change` 收集 ids，调 `deleteNoticeList`
- auto-import 生效：ref/reactive/onMounted/useI18n/useMessage/DICT_TYPE 等无需 import（见 build/vite 配置）

## 表单弹窗模板（样板：src/views/system/notice/NoticeForm.vue）

```vue
<script lang="ts" setup>
defineOptions({ name: 'SystemNoticeForm' })
import * as NoticeApi from '@/api/system/notice'

const { t } = useI18n()
const message = useMessage()

const dialogVisible = ref(false)
const dialogTitle = ref('')
const formLoading = ref(false)
const formType = ref('')
const formData = ref<any>()
const formRef = ref()

const formRules = reactive({
  title: [{ required: true, message: '公告标题不能为空', trigger: 'blur' }],
  status: [{ required: true, message: '状态不能为空', trigger: 'change' }]
})

/** 打开弹窗（新增/编辑双模式） */
const open = async (type: string, id?: number) => {
  dialogVisible.value = true
  dialogTitle.value = t('action.' + type)
  formType.value = type
  resetForm()
  if (id) {
    formLoading.value = true
    try { formData.value = await NoticeApi.getNotice(id) } finally { formLoading.value = false }
  }
}
defineExpose({ open })
const emit = defineEmits(['success'])

const submitForm = async () => {
  const valid = await formRef.value.validate()
  if (!valid) return
  formLoading.value = true
  try {
    const data = formData.value as unknown as NoticeApi.NoticeVO
    if (formType.value === 'create') {
      await NoticeApi.createNotice(data)
      message.success(t('common.createSuccess'))
    } else {
      await NoticeApi.updateNotice(data)
      message.success(t('common.updateSuccess'))
    }
    dialogVisible.value = false
    emit('success')
  } finally { formLoading.value = false }
}
const resetForm = () => { formData.value = { ...默认值 } as NoticeApi.NoticeVO; formRef.value?.resetFields() }
</script>

<template>
  <Dialog v-model="dialogVisible" :title="dialogTitle" width="800">
    <el-form ref="formRef" v-loading="formLoading" :model="formData" :rules="formRules" label-width="80px">
      <!-- el-form-item 业务字段 -->
    </el-form>
    <template #footer>
      <el-button @click="submitForm" type="primary" :disabled="formLoading">确 定</el-button>
      <el-button @click="dialogVisible = false">取 消</el-button>
    </template>
  </Dialog>
</template>
```

## 请求层事实（src/config/axios）

- `baseURL = VITE_BASE_URL + VITE_API_URL`；token 头 `Authorization: Bearer <token>`；租户头 `tenant-id`（VITE_APP_TENANT_ENABLE=true 时）+ 已登录跨租户 `visit-tenant-id`
- 响应拦截解包 CommonResult：成功判定 `code === 0 || code === 200`，get/post/put/delete 返回 `res.data`（调用方拿到的就是 data）
- 401 无感刷新 token（请求队列 + 单飞）；Excel 下载用 `request.download`（blob）

## 路由 / 菜单 / 权限（生成新页面的配套要求）

- **业务页面全部后端菜单驱动**：本地路由仅 remaining.ts（Login/Home 等）。新页面必须在 `system_menu` 配菜单（component 填 `system/notice/index` 型路径），否则 `import.meta.glob('../views/**/*.{vue,tsx}')` 匹配不到、页面不可达 → **生成页面时必须同时产出菜单 SQL**（见 database.md）
- 路由 name 取菜单 componentName（如 `SystemNotice`），页面 `defineOptions({ name })` 与之一致以支持 keepAlive
- 按钮权限：`v-hasPermi="['system:notice:create']"`（数组值，无权限移除 DOM）；函数式 `hasPermission(['*:*:*'])` 支持超管

## 通用组件与工具（CRUD 相关）

| 组件/工具 | 用途 |
|---|---|
| ContentWrap | 白色卡片容器（页面分区块） |
| Dialog | el-dialog 封装（表单弹窗标准外壳） |
| Pagination | 分页封装（total + v-model:page/limit + @pagination） |
| DictTag / DICT_TYPE | 字典渲染与常量（getIntDictOptions/getStrDictOptions） |
| Icon | iconify 图标（`<Icon icon="ep:search">`） |
| UploadFile / UploadImg / UploadImgs | 文件与图片上传 |
| Editor | wangEditor 富文本 |
| dateFormatter（utils/formatTime） | 表格时间列 formatter |

组件经 unplugin-vue-components 自动按需注册，模板中直接使用。
