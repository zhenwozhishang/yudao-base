# 前端代码生成规范 — uniapp 移动端（双工程）

> 样板：admin 端 `yudao-ui-admin-uniapp`（unibest，样板 `src/pages-system/notice`）；mall 端 `yudao-mall-uniapp`（shopro，样板 `pages/order/list.vue`）。两工程技术栈差异大，必须分开处理。

## 目标 A：uniapp-admin（yudao-ui-admin-uniapp，unibest 4.1）

技术栈：Vue 3.4 + TS + Pinia(persist) + **Wot-UI（wd-）** + **z-paging** + UnoCSS + Vite 5 + uni-pages 自动路由。

### 结构

```
src/
├── api/{域}/{实体}/index.ts        # api 模块（system/bpm/crm/erp/mall/iot/ai...）
├── http/                           # http.ts（Promise 封装）+ interceptor.ts（uni.addInterceptor）
├── store/                          # token/user/dict/theme（pinia setup-store + persist）
├── pages/                          # 主包（index/user/message/contact/bpm）
├── pages-system/ pages-core/ ...   # 20 个分包目录（pages-{域} 命名）
├── layouts/ hooks/ router/ tabbar/ utils/ components/
└── pages.config.ts                 # 页面注册源（生成 pages.json，不手写）
```

- API 前缀在 env：`env/.env` 的 `VITE_SERVER_BASEURL = 'http://localhost:48080/admin-api'`（微信端按 envVersion 用 `VITE_SERVER_BASEURL__WEIXIN_*` 覆盖）
- 页面注册：`definePage({ style: { navigationStyle: 'custom' } })` 宏（不手改 pages.json）；分包由 vite.config 的 UniPages `subPackages` 数组扫描
- easycom：`wd-*` → @wot-ui、`z-paging` → z-paging、`yd-*` → @/components/yudao-ui

### api 模块模板（样板：src/api/system/notice/index.ts）

```ts
import { http } from '@/http'
import type { PageParam, PageResult } from '@/http/types'   // 全局类型在 @/http/types

const baseUrl = '/system/notice'

export interface Notice {
  id: number
  title: string
  type: number
  status: number
  content?: string
  createTime?: string
}

export function getNoticePage(params: PageParam) {
  return http.get<PageResult<Notice>>(`${baseUrl}/page`, params)
}
export function getNotice(id: number) {
  return http.get<Notice>(`${baseUrl}/get`, { id })
}
export function createNotice(data: Notice) {
  return http.post(`${baseUrl}/create`, data)
}
export function updateNotice(data: Notice) {
  return http.put(`${baseUrl}/update`, data)
}
export function deleteNotice(id: number) {
  return http.delete(`${baseUrl}/delete`, { id })
}
```

http 层已解包 CommonResult（`code 0/200` 成功 resolve data），泛型即 data 类型。

### 列表页模板（样板：src/pages-system/notice/index.vue）

```vue
<script lang="ts" setup>
import { getNoticePage } from '@/api/system/notice'
import { useAccess } from ...   // hasAccessByCodes 按钮级权限（以样板 import 为准）

definePage({ style: { navigationStyle: 'custom' } })   // 自定义导航栏模式

const pagingRef = ref()
const list = ref<Notice[]>([])

const queryList = async (pageNo: number, pageSize: number) => {
  try {
    const data = await getNoticePage({ pageNo, pageSize, ...queryParams })
    pagingRef.value?.completeByTotal(data.list, data.total)     // z-paging 分页完成
  } catch {
    pagingRef.value?.complete(false)
  }
}

// 跨页刷新：uni.$on('system:notice:reload', () => pagingRef.value?.reload())，onUnload 里 $off
const openForm = (id?: number) => { uni.navigateTo({ url: `/pages-system/notice/form?id=${id ?? ''}` }) }
</script>

<template>
  <view class="yd-page-container">
    <wd-navbar title="通知公告" />
    <SearchForm />                                            <!-- 搜索子组件（同目录） -->
    <z-paging ref="pagingRef" v-model="list" :fixed="false" :default-page-size="10"
              refresher-enabled inside-more @query="queryList">
      <view v-for="item in list" :key="item.id" class="yd-card" @click="openForm(item.id)">
        <dict-tag :value="item.type" />                        <!-- 全局字典组件 -->
        <text>{{ item.title }}</text>
      </view>
    </z-paging>
    <wd-fab v-if="hasAccessByCodes(['system:notice:create'])" @click="openForm()" />  <!-- 悬浮新增 -->
  </view>
</template>
```

### 命令（package.json，pnpm only）

`dev` / `dev:h5`、`dev:mp-weixin`（=`dev:mp`）、`dev:app`、`dev:app-android/ios`、`dev:mp-alipay` 等多端；`build`/`build:h5`/`build:mp`/`build:app` 同构；`type-check`（vue-tsc）；`lint/lint:fix`。各命令带 `:test/:prod` 后缀切换 mode。

## 目标 B：uniapp-mall（yudao-mall-uniapp，shopro）

技术栈：Vue 3.5 + **纯 JS（无 TS）** + Pinia + 自研组件（`s-*` 业务组件 / `su-*` 基础组件，easycom）+ luch-request。

### 结构

```
pages/            # 业务页面（activity/app/chat/commission/coupon/goods/order/pay/public/user/index/components）
sheep/            # 核心目录：
├── api/          # 按域组织（infra/member/pay/product/promotion/system/trade），对象命名空间风格
├── components/   # s-xxx 业务组件（s-goods-item、s-empty...）
├── ui/           # su-xxx 基础组件（约 30 个：su-popup/su-navbar/su-tabs...）
├── request/      # luch-request 封装
├── router/ store/ config/ helper/ hooks/ platform/ url/ libs/ scss/ validate/
└── index.js      # 导出 sheep.$api/$store/$url/$router/$platform/$helper + ShoproInit()
```

### 范式要点（样板：pages/order/list.vue）

- 页面 `<script setup>`（JS 非 TS）：`const state = reactive({ pagination: { list, total, pageNo, pageSize } })`
- api 为对象命名空间：`sheep/api/trade/order.js` 中 `const OrderApi = { settlementOrder: (data) => request({...}) }`
- 页面骨架：`s-layout`（title）→ `su-sticky` + `su-tabs`（状态页签，tabMaps 数组带状态码）→ `s-empty` 空态 → 卡片列表（`s-goods-item`）→ `uni-load-more` 上拉加载（`onReachBottom` + `loadMore`，**非 z-paging**）
- 路由：`sheep.$router.go('/pages/order/detail', { id })`
- 金额/状态格式化：`sheep/hooks/useGoods`（fen2yuan 等）
- pages.json **手写维护**（主包 + subPackages，页面带 `meta: { auth, sync, title, group }`）

### 请求层差异（重要）

- `baseURL = baseUrl + apiPath`（env：`SHOPRO_DEV_BASE_URL/SHOPRO_BASE_URL/SHOPRO_API_PATH`，dev/trial/release 三环境）；timeout 8s
- 成功**返回完整 CommonResult（code+data+msg）不解包**，调用处自行取 `.data`
- `custom.auth` 未登录触发 `showAuthModal()` 弹窗登录（商城范式）；`custom` 选项控制 showLoading/showError/showSuccess
- `Authorization` 头存完整 token（普通请求不带 Bearer 前缀，仅刷新重放时带——以后端实际兼容为准）
- 401 走无感刷新队列；`/member/auth/` 响应自动 setToken

## 双端差异速查

| 维度 | uniapp-admin（unibest） | uniapp-mall（shopro） |
|---|---|---|
| 语言 | TS 全量 | 纯 JS |
| API 前缀 | env `VITE_SERVER_BASEURL` 含 `/admin-api` | `SHOPRO_API_PATH`（商城端接口） |
| 响应解包 | http 层解包 data，泛型即 data | 返回完整 CommonResult 不解包 |
| 列表分页 | z-paging `@query` + `completeByTotal` | 手写 pagination + onReachBottom + uni-load-more |
| UI | Wot-UI（wd-）+ yd- 自定义 | 自研 s-/su- |
| 页面注册 | definePage 宏自动生成 pages.json | 手写 pages.json（meta.auth） |
| 401 | 无感刷新 + 跳登录页 | 无感刷新 + 弹窗登录 |
| 权限 | hasAccessByCodes 按钮级 | meta.auth 页面级 + custom.auth 接口级 |

## 生成注意

- admin 端新页面放对应 `pages-{域}` 分包目录（无则新建并在 vite.config 的 subPackages 登记）
- mall 端新页面手动登记 pages.json（含 meta），组件优先复用 sheep/components 现有 s-xxx
- 两端登录态/请求层差异大，转换或复用代码时禁止直接照搬
