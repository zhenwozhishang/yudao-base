# FAQ 常见问题

## 后端

**Q：新写的 Controller 访问 404 或前缀不对？**
前缀由 WebProperties 按 controller 包名自动匹配：`**.controller.admin.**` → /admin-api，`**.controller.app.**` → /app-api。检查 Controller 的包位置是否放错层。

**Q：接口 401？**
token 头格式 `Authorization: Bearer <token>`；admin 与 app 双端 token 不通用（UserTypeEnum 校验，不匹配报"错误的用户类型"）。@PermitAll 或 yudao.security.permit-all-urls 可放行。

**Q：租户过滤没生效 / 不该过滤的表被过滤了？**
租户过滤**默认对所有 yudao 表生效**（BaseDO 同样过滤，与基类无关）。过滤未生效时检查：DO 是否标注了 `@TenantIgnore`、表是否列入 `yudao.tenant.ignore-tables`、是否处于全局忽略（TenantContextHolder.isIgnore）。反过来，跨租户的全局表（菜单、字典等）应在 DO 类上标注 `@TenantIgnore`。

**Q：creator/updater/create_time 没自动填充？**
DO 继承 BaseDO（字段注解 @TableField(fill=...)），由 DefaultDBFieldHandler 填充；creator 取 SecurityFrameworkUtils.getLoginUserId()，无登录上下文（异步线程/MQ）时为空——用 TenantUtils/上下文透传或手动赋值。

**Q：Excel 注解 import 报错？**
本工程用 FastExcel（`cn.idev.excel` 包），不是 `com.alibaba.excel`。导出 VO：@ExcelIgnoreUnannotated + @ExcelProperty（按字段顺序）；字典列 DictConvert + @DictFormat。

**Q：逻辑删除字段类型？**
deleted 为 `bit(1) DEFAULT b'0'`（DO 中 Boolean + @TableLogic），不是 tinyint。

**Q：bpm/pay/mall 的表在哪？**
sql/ 目录只有 infra+system（48 张表）+ quartz。业务模块生产 SQL 需从官方渠道获取（doc.iocoder.cn），模块源码内仅有 H2 单测版。

**Q：错误码编号怎么分配？**
`1_{模块段}_{子域段}_{序号}`；system 占 1_002，每子域一个千位段。新增前 Read 模块 ErrorCodeConstants 取未占用段。

## 前端

**Q：新页面菜单里不出现 / 访问不到？**
业务页面全部后端菜单驱动（vue3 与 vben 同机制）。需在 system_menu 配菜单：component 填 `system/notice/index` 型路径，component_name 与页面 defineOptions({name}) 一致（keepAlive 依赖）。

**Q：vue3 页面 import 的 ref/useMessage 报未定义？**
auto-import 已覆盖（vue/vue-router API、useI18n/useMessage/DICT_TYPE 等），无需手写 import；ts 报错可重启 dev 或检查 build/vite auto-import 配置。

**Q：vben 里改哪个模式？**
默认 web-antdv-next。五模式业务页面同构，别在共享层（packages/）改业务逻辑。

**Q：uniapp admin 请求 404？**
env 的 VITE_SERVER_BASEURL 需含 /admin-api 前缀；微信端按 envVersion 用 __WEIXIN_* 覆盖变量。

**Q：mall 端调接口拿到的是整个响应对象？**
shopro 请求层不解包 CommonResult，调用处自行取 `.data`（与 admin 端不同）。

**Q：定时任务本地不执行？**
application-local.yaml 默认禁用定时任务（环境隔离），本地调试需手动开启 Quartz 自动配置。详见 `middleware.md`。

**Q：想快速生成一套 CRUD 骨架，除了让 AI 写还有什么方式？**
用官方代码生成器：管理后台「基础设施 → 代码生成」导入表 → 配置字段 → 生成代码包解压到模块 → 执行菜单 SQL。适合批量起骨架后人工精修；精细规范生成仍推荐 yudao-dev。

## 工作区

**Q：yudao-boot/yudao-ui 下的前端工程和顶层的是什么关系？**
内嵌副本（mall 的命名还不同：yudao-ui-mall-uniapp）。任何前端操作前先确认目标是顶层副本还是内嵌副本，两者可能不同步。

**Q：定制模块（mes/wms/fms/hrm/pms/oa/im）的文档？**
非官方模块，无官方文档，本知识库不覆盖；直读模块源码。
