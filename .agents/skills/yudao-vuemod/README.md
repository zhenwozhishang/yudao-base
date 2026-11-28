# yudao-vuemod — 转换 · vue3 ↔ vben 功能代码互转

在 `yudao-ui-admin-vue3`（Element Plus 版）与 `yudao-ui-admin-vben`（默认 web-antdv-next）之间做**功能级**代码双向转换，保证功能等价。

## 核心能力

- **整功能迁移**：以功能模块为单位（api + 页面 + 路由/权限），拒绝无上下文的单文件翻译
- **双端样板对齐**：转换前必读两栈同功能样板（默认 system/notice），以现有代码为基准
- **对照表导航**：请求层（request ↔ requestClient）、表格（el-table ↔ useVbenVxeGrid）、表单（Dialog+rules ↔ useVbenForm schema）、消息（useMessage ↔ antdv-next message）、权限（v-hasPermi ↔ TableAction auth）
- **等价性自检**：接口 URL/参数、权限串逐字一致、字典、分页行为、校验规则、时间格式化
- **陷阱清单**：消息 import 差异、批量删除参数、编辑数据来源（open(type,id) ↔ setData/getData）等高频陷阱
- 菜单 SQL 两栈通用（后端菜单驱动），转换功能通常无需新菜单

## 使用示例

```
/yudao-vuemod vue3→vben 通知公告
/yudao-vuemod vben→vue3 src/views/system/notice
"把这个页面转到 vben"
```

vben 内 5 模式互转请用 `yudao-vbenmod`。

## 文件结构

```
yudao-vuemod/
├── SKILL.md
├── README.md
└── references/
    ├── stack-differences.md   # 双栈对照表
    └── conversion-sop.md      # SOP + 等价性自检 + 陷阱清单 + 报告模板
```
