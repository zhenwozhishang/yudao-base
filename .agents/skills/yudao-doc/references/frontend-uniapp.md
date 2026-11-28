# 前端 uniapp 双工程

> 生成模板详见 yudao-dev/references/frontend-uniapp.md。本文是知识速查。

## admin 移动端（yudao-ui-admin-uniapp，unibest 4.1）

- 技术栈：Vue 3.4 + TS + Pinia(persist) + Wot-UI（wd-）+ z-paging + UnoCSS + Vite 5 + uni-pages 自动路由（definePage 宏，pages.config.ts 生成 pages.json，不手写）
- 结构：src/api（按域分包 pages-{域} 共 20 个分包）、src/http（uni.request Promise 封装 + uni.addInterceptor）、store（token/user/dict）
- 请求：env VITE_SERVER_BASEURL 含 /admin-api（微信端按 envVersion 切换 __WEIXIN_* 变量）；token Bearer + tenant-id；解包 CommonResult（0/200 成功 resolve data，泛型即 data）；401 双 token 无感刷新（队列重放）
- 列表范式：z-paging @query + completeByTotal(list,total)；wd-navbar 自定义导航；dict-tag 字典；hasAccessByCodes 按钮权限；wd-fab 悬浮新增；跨页刷新 uni.$on('xxx:reload')
- 命令：pnpm dev:h5 / dev:mp-weixin / dev:app（多端 + :test/:prod 后缀）；pnpm type-check

## 商城用户端（yudao-mall-uniapp，shopro）

- 技术栈：Vue 3.5 + **纯 JS** + Pinia + 自研组件（s- 业务 / su- 基础，easycom）+ luch-request；sheep 核心目录（api/components/ui/request/router/store/config/helper/hooks/platform）
- 请求：baseURL = SHOPRO_DEV_BASE_URL + SHOPRO_API_PATH（dev/trial/release 三环境）；**返回完整 CommonResult 不解包**（调用处取 .data）；code!==0 判错；未登录 custom.auth 弹窗登录（showAuthModal）；Authorization 存完整 token（普通请求无 Bearer 前缀，刷新重放才带——以后端实际兼容为准）；tenant-id 头
- 页面范式：s-layout → su-tabs 状态页签 → 卡片列表（s-goods-item）→ uni-load-more（onReachBottom，非 z-paging）；路由 sheep.$router.go('/pages/order/detail', { id })；金额 fen2yuan
- pages.json 手写维护（meta.auth 页面级权限；subPackages 手工登记）

## 双端选型速查

| 需求 | 选 |
|---|---|
| 管理后台的移动审批/查询 | uniapp-admin（对接 /admin-api） |
| C 端商城（商品/订单/支付） | uniapp-mall（shopro，对接商城端接口） |
| 语言/UI | admin 全 TS + Wot-UI；mall 纯 JS + 自研 s-/su- |

两工程请求层/登录态差异大，代码不可直接互搬。
