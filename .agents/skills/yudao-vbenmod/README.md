# yudao-vbenmod — 转换 · vben 内 5 模式互转（默认 antd-next）

在 `yudao-ui-admin-vben` 的 5 个 UI 模式之间转换功能代码。**未指定目标模式时，默认转 `web-antdv-next`。**

## 5 模式

`web-antd`（ant-design-vue 4.2.6）、`web-antdv-next`（antdv-next 1.4.5，**默认**）、`web-ele`（element-plus）、`web-naive`（naive-ui）、`web-tdesign`（tdesign-vue-next）

## 核心能力

- **关键事实**：五模式同功能页面主体代码逐字一致，差异集中在消息提示 import 源与 src/adapter 适配层 → 转换 = 目标模式取样 + 差异点替换，不是重写
- **共享层禁区**：packages/（@core、effects、constants 等）只引用不修改，转换只发生在 apps/web-* 之间
- **消息映射表**：antdv-next / ant-design-vue / element-plus(ElMessage) / #/adapter/naive / #/adapter/tdesign
- **antd 两模式专项**：web-antd ↔ web-antdv-next 的依赖与 form-create 生态差异、升级迁移建议
- **等价性自检**：api 函数、权限串、字典、分页、zod rules、页面 name

## 使用示例

```
/yudao-vbenmod 通知公告                      # → 默认 web-antdv-next
/yudao-vbenmod 通知公告 --to web-ele
/yudao-vbenmod --from web-naive --to web-tdesign 订单页面
"把这个页面从 ele 模式转成 antd-next"
```

## 文件结构

```
yudao-vbenmod/
├── SKILL.md
├── README.md
└── references/
    ├── modes-overview.md    # 5 模式清单/识别/共享层边界/命令
    └── conversion-rules.md  # 转换规则 + 消息映射 + SOP + antd 专项
```
