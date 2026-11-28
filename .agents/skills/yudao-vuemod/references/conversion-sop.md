# 转换 SOP 与等价性自检

## 标准操作流程（SOP）

1. **圈定范围**：列出源功能全部文件
   - vue3 侧：`src/api/{module}/{biz}/index.ts` + `src/views/{module}/{biz}/`（index.vue + {Name}Form.vue + 子组件）
   - vben 侧：`src/api/{module}/{biz}/index.ts` + `src/views/{module}/{biz}/`（index.vue + data.ts + modules/form.vue）
2. **目标样板**：Read 目标工程同域 1 个现有功能全套（默认 vben 侧取 system/notice），确认 adapter 组件注册名与本地写法
3. **接口对齐**：两栈消费同一后端，逐一核对 api 函数（URL/method/参数/批量删除的 ids 传法）
4. **逐文件重写**（顺序）：api 模块 → data.ts（vben 方向）或 rules（vue3 方向）→ 列表页 → 表单弹窗 → 子组件
5. **等价性自检**（下表逐项过）
6. **构建验证**：vben 目标 `pnpm check:type`（或 app 级 vue-tsc）；vue3 目标 `pnpm ts:check`
7. **输出差异报告**

## 等价性自检清单

- [ ] api 函数全集一致：每个接口的 URL、method、参数名、返回类型
- [ ] delete 传参一致（两栈均为 query 参数 `?id=`；批量 delete-list 的 `ids.join(',')`）
- [ ] 列表页：查询条件全集、默认排序（orderByDesc id 由后端保证）、分页行为（pageNo/pageSize 字段名一致）
- [ ] 搜索表单字段与触发方式（回车/按钮查询）
- [ ] 表单：字段全集、校验规则等价（required/长度/枚举）、字典选项同一 DICT_TYPE
- [ ] **按钮权限串逐字一致**（`{module}:{biz}:{action}`，v-hasPermi ↔ TableAction auth）
- [ ] 字典渲染一致（dict-tag ↔ CellDict，type 与 value 类型 number/string 对齐）
- [ ] 时间列格式化一致（dateFormatter ↔ formatDateTime）
- [ ] 日期范围查询的 value-format（YYYY-MM-DD HH:mm:ss）与字段名一致
- [ ] 交互细节：删除二次确认（delConfirm ↔ confirm/popConfirm）、提交 loading、成功提示后刷新列表
- [ ] 页面 defineOptions name 与菜单 componentName 一致（keepAlive）
- [ ] 无源栈残留：import 路径、组件前缀（el- ↔ a-/封装组件）、样式类

## 陷阱清单

| 陷阱 | 说明 |
|---|---|
| 消息 API 形态 | vue3 用 auto-import 的 useMessage()；vben 必须显式 `import { message } from 'antdv-next'`（或目标模式对应源，见 yudao-vbenmod） |
| 批量删除参数 | vue3/vben 都是 `ids.join(',')` 走 query，勿改成 body |
| 表格多选 | vben 用 gridEvents checkboxAll/checkboxChange，语义与 selection-change 对应，事件签名不同 |
| 表单默认值 | vue3 在 resetForm 手写默认值对象；vben 用 zod default 或 schema defaultValue，位置不同 |
| 编辑数据来源 | vue3 的 open(type,id) 内部 getNotice；vben 的 onOpenChange 里 getNotice(data.id)——setData 传的是 row（仅含列表字段） |
| 搜索区位置 | vue3 写死在 index.vue 模板；vben 在 data.ts 的 useGridFormSchema——字段迁移别漏 |
| auto-import 差异 | vue3 的 ref/reactive/DICT_TYPE 免 import；vben 侧 ref 也免，但 DICT_TYPE/getDictOptions 来源是 packages 层，import 路径不同 |
| 类型定义形态 | NoticeVO（直接导出）↔ namespace SystemNoticeApi.Notice，调用方引用方式不同 |
| 上传组件 | vue3 的 UploadImg/UploadImgs 组件式；vben 是 schema 'Upload' + adapter 的 fileList 映射，回显结构有差 |
| 富文本 | Editor（wangEditor v-model）↔ 'RichTextarea'，内容字段（html）对齐 |

## 差异报告模板

```markdown
# 转换报告：{功能}（{源栈} → {目标栈}）
## 产物清单（源文件 → 目标文件）
## 等价性核对结果（逐项 ✅/⚠️/❌）
## 无法等价点与原因（如目标栈缺少对应封装组件）
## 需人工处理项（子组件手工迁移、样式微调、菜单/权限核对）
## 验证结果（类型检查命令与输出摘要）
```
