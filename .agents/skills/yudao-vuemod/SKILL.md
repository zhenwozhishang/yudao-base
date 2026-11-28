---
name: yudao-vuemod
description: 芋道前端功能代码跨栈转换工具，在 yudao-ui-admin-vue3（Element Plus 版管理后台）与 yudao-ui-admin-vben（Vben monorepo，默认 web-antdv-next 模式）之间做功能代码的双向转换。当用户说"把这个页面转到 vben"、"vben 的这个功能搬到 vue3"、"vue3 页面翻译成 antd 版"、"这个功能两套前端都要"等时触发，或使用 /yudao-vuemod。转换覆盖 api 模块、页面、组件、路由与权限注册，保证功能等价。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# 芋道前端跨栈转换（yudao-vuemod）

在 vue3（Element Plus 版）与 vben（默认 `web-antdv-next` 模式）两套管理后台之间做**功能级**代码双向转换。既懂两栈的差异，也保证转换后功能等价。

## 铁律

- **功能等价优先**：转换前后接口调用、交互行为、权限控制必须一致；无法等价实现的差异点必须显式列出
- **不混栈**：产物必须符合目标工程的组件库与工程规范，禁止残留源栈组件/写法
- **整功能迁移**：以「功能模块」为单位（api + views + 路由/菜单/权限），不接受单个文件的无上下文转换
- **转换前必读双端样板**：先 Read 两端各一个同类功能模块作为基准，再动手
- **不猜 API**：对不确定的目标栈组件/封装用法，先读目标工程真实用法，不得臆造

## 使用方式

```
/yudao-vuemod vue3→vben {功能描述或文件路径}     # Element Plus 版 → Vben（默认 web-antdv-next）
/yudao-vuemod vben→vue3 {功能描述或文件路径}     # Vben → Element Plus 版
```

vben 内部 5 模式之间的互转请用 `yudao-vbenmod`，不属于本技能范围。

## 转换工作流

1. **源侧分析**：定位功能模块的全部文件（api 模块、页面、子组件、类型、路由/菜单/权限登记）
2. **目标样板**：Read 目标工程同类功能模块（1 个）作为风格与封装基准
3. **差异映射**：按 `references/stack-differences.md` 的对照表逐项映射（组件、请求层、表格/表单方案、权限、路由）
4. **重写生成**：在目标工程语境下重写（不是逐行翻译），落位到目标工程目录约定
5. **等价性自检**：按 `references/conversion-sop.md` 的清单核对（接口 URL 与参数、按钮权限串、字典、分页行为、校验规则）
6. **验证**：目标工程类型检查/构建命令通过
7. **输出差异报告**：列出无法等价的点与需要人工处理的点（如菜单 SQL、后端接口增改）

## 双栈速览（细节见 references）

| 维度 | vue3（Element Plus 版） | vben（web-antdv-next） |
|---|---|---|
| 工程 | `yudao-ui-admin-vue3`（平铺 src/） | `yudao-ui-admin-vben`（monorepo，业务在 apps/web-antdv-next/src） |
| 组件库 | Element Plus | Ant Design Vue |
| 请求层 | 工程自有 request 封装 | Vben requestClient 封装（以工程实际为准） |
| 状态 | Pinia | Pinia（Vben 体系） |
| 表格/表单 | Element Plus 组件直用 | Vben 封装方案（以工程实际为准） |

⚠️ 表格/表单的具体封装用法是两栈差异最大的部分，**必须以目标工程真实代码为基准**，对照表仅作导航。

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/stack-differences.md` | 双栈对照表：架构/请求层/表格表单/消息/权限/路由 |
| `references/conversion-sop.md` | 转换 SOP + 等价性自检清单 + 陷阱清单 |
