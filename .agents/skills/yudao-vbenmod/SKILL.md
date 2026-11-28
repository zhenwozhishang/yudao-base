---
name: yudao-vbenmod
description: Vben 工程内部 5 种前端模式（apps/web-antd、web-antdv-next、web-ele、web-naive、web-tdesign）之间的功能代码风格转换工具，默认目标模式为 web-antdv-next。当用户说"转成 antd-next"、"这个页面从 ele 模式转到 antd"、"web-naive 的功能迁移到 web-tdesign"、"vben 各模式同步这个功能"等时触发，或使用 /yudao-vbenmod。识别页面当前所属模式，转换为指定模式（未指定时默认 web-antdv-next），保证功能等价。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# Vben 模式互转（yudao-vbenmod）

在 `yudao-ui-admin-vben` 工程的 5 个 UI 模式之间做功能代码转换。**未指定目标模式时，默认转换为 `web-antdv-next`。**

## 铁律

- **默认 antd-next**：用户未指定目标模式时一律转 `web-antdv-next`
- **共享层不动**：`packages/`（@vben 核心包）与 `internal/` 是共享层，转换只发生在 `apps/web-*` 之间，禁止修改共享层
- **功能等价优先**：接口调用、交互、权限控制转换前后一致；差异点显式列出
- **先识别后转换**：先判定源文件所属模式（目录为第一依据），再按目标模式的真实代码为基准转换
- **不猜 API**：目标模式的组件/封装用法以其真实代码为准，映射表只做导航

## 使用方式

```
/yudao-vbenmod {文件或功能}                       # → 默认 web-antdv-next
/yudao-vbenmod {文件或功能} --to web-ele           # → 指定目标模式
/yudao-vbenmod {文件或功能} --from web-naive --to web-tdesign
```

## 5 模式清单

| 目录 | UI 库 | 组件前缀特征 |
|---|---|---|
| `apps/web-antd` | Ant Design Vue | `a-xxx` |
| `apps/web-antdv-next` | Ant Design Vue（next） | `a-xxx`（**默认目标**） |
| `apps/web-ele` | Element Plus | `el-xxx` |
| `apps/web-naive` | Naive UI | `n-xxx` |
| `apps/web-tdesign` | TDesign | `t-xxx` |

模式识别以 `apps/` 归属目录为第一依据；目录不明时用组件前缀 + import 特征判断（详见 `references/modes-overview.md`）。

## 转换工作流

1. **识别源模式**：定位文件所属 `apps/web-*`；同时圈定功能全集（api / views / 组件 / 路由登记）
2. **目标取样**：Read 目标模式下同类功能（1 个）作为基准——**目标模式的既有代码是一切转换的依据**
3. **组件映射**：按 `references/conversion-rules.md` 的模式间映射表转换组件与 API
4. **等价性自检**：接口 URL 与参数、按钮权限串、字典、分页行为、校验规则一致
5. **验证**：`pnpm check:type`（根目录，turbo 全量类型检查；完整命令清单见 `references/modes-overview.md`）
6. **输出报告**：产物清单 + 无法等价点 + 需人工处理项

## 典型场景

- 功能已在某一模式实现，需铺到其他模式（如 `web-ele` → 默认 `web-antdv-next`）
- 官方只在部分模式提供了某功能页面，补齐自己常用模式
- `web-antd` 与 `web-antdv-next` 之间的升级迁移（同为 antd 系但版本/写法有差异）

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/modes-overview.md` | 5 模式清单/识别/共享层边界/命令 |
| `references/conversion-rules.md` | 消息映射 + 转换规则 + SOP + antd 专项 |
