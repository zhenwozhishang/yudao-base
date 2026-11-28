# 模式间转换规则

> 核心事实：五模式同功能页面主体代码逐字一致，差异集中在**消息提示 import 源**与 **adapter 适配层**。转换 = 目标模式取样对齐 + 差异点替换，不是页面重写。

## 转换原则

1. **以目标模式既有代码为基准**：先 Read 目标模式同功能页面（如 apps/web-ele/src/views/system/notice/），确认其消息写法与 adapter 细节
2. **共享能力直接复用**：packages 层的 requestClient、useVbenForm/useVbenModal、TableAction、getDictOptions、DICT_TYPE 在所有模式中等价可用，**import 原样保留**
3. **改动集中三处**：
   - 消息提示 import：按下表换成目标模式写法
   - adapter 引用：`#/adapter/vxe-table`、`#/adapter/form`、`#/adapter/component` 的内部实现各模式不同，但** import 路径一致**（# 别名指向各模式自己的 src），页面代码通常无需改
   - 个别 UI 库特有 API（如确认框、loading）按目标模式样板调整

## 消息提示映射

| 目标模式 | 写法 |
|---|---|
| web-antdv-next | `import { message } from 'antdv-next'` |
| web-antd | `import { message } from 'ant-design-vue'` |
| web-ele | `import { ElMessage, ElLoading } from 'element-plus'` |
| web-naive | `import { message } from '#/adapter/naive'` |
| web-tdesign | `import { message } from '#/adapter/tdesign'` |

调用形态对齐：ElMessage 是对象方法（ElMessage.success），其余为 message.success——语义一致，前缀不同。

## 转换 SOP

1. 确认源/目标模式（未指定目标 → `web-antdv-next`）
2. Read 目标模式同功能页面全套（index.vue + data.ts + modules/form.vue）
3. 复制源页面文件到目标模式同路径，替换差异点（消息 import、特有 API）
4. api 文件：`#/api/...` 别名指向本模式 src，通常原样可用；若有模式特有类型差异以目标样板为准
5. 等价性自检：api 函数、权限串（TableAction auth）、字典（CellDict/getDictOptions）、分页（proxyConfig）、zod rules
6. 验证：`pnpm check:type`（或针对 app 的 vue-tsc）
7. 输出报告（产物清单 + 差异点 + 人工项）

## web-antd ↔ web-antdv-next 专项（同库升级）

- 依赖：`ant-design-vue ^4.2.6` → `antdv-next ^1.4.5`（新 fork 包）
- 页面代码两模式几乎一致（消息 import 源不同）；重点排查 antdv-next 的 API 变化：以 web-antdv-next 现有页面为准逐个对照组件属性
- form-create 生态差异：`@form-create/ant-design-vue` ↔ `@form-create/antdv-next`（+ `@form-create/antd-designer`），涉及表单设计器页面时单独处理
- 方向建议：老页面升级到 antdv-next 时，直接以 antdv-next 的同功能页为模板迁移内容，而非逐行替换

## 等价性自检清单

- [ ] 消息 import 已换为目标模式写法，调用处前缀一致
- [ ] api 函数与 URL/参数未变（五模式消费同一后端）
- [ ] 权限串逐字一致
- [ ] 字典 type/value 类型一致
- [ ] data.ts 的 schema/cellRender 未残留源模式特有组件名
- [ ] 页面 defineOptions name 与菜单 componentName 一致
- [ ] 未触碰 packages/ 与 internal/

## 输出报告模板

```markdown
# 模式转换报告：{功能}（web-{源} → web-{目标}）
## 产物清单
## 差异点清单（消息 import / adapter / 其他）
## 等价性核对结果
## 需人工处理项
## 验证结果（check:type）
```
