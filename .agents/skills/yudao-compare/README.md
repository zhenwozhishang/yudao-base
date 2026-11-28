# yudao-compare — 对比 · 跨工程智能对比

对比工作区内两个工程的代码差异，自动分离「系统级架构差异」与「业务逻辑差异」，报告落 `docs/compares/`。

## 核心能力

- **工程类型自动识别**：cloud（gateway + -api/-server）/ boot / vben / uniapp，按结构特征判定
- **路径映射**：boot 单模块 ↔ cloud -api/-server；**controller/service/dal 分层相近，是否一致需实际比对**，不一致即业务差异
- **智能差异分类**：系统级（模块拆分/Feign/网关/yaml/groupId）vs 业务逻辑（🔴）vs 次要（🟢）；模块集不同（如定制模块单侧存在）单独列表不计入同步率
- **三级影响标记**：🔴 功能缺失或逻辑不一致 / 🟡 实现不同功能等价 / 🟢 次要
- **commit 对比**：已同步（含不同 hash 的语义匹配）/ 部分同步 / 独有
- **跨栈对比**：vue3 ↔ vben ↔ uniapp 输出"功能覆盖矩阵"而非文件 diff
- **副本判定**：顶层工程 vs yudao-boot/yudao-ui 内嵌副本先辨同源性
- 类定位三步回退：全限定名 → 类名搜索 → 模块推断

## 使用示例

```
/yudao-compare yudao-boot yudao-cloud
/yudao-compare yudao-boot yudao-cloud --module system,infra
/yudao-compare --commits yudao-boot yudao-cloud HEAD~5..HEAD
/yudao-compare A B --focus          # 仅业务差异
"对比一下 boot 和 cloud 的 system 模块"
```

## 文件结构

```
yudao-compare/
├── SKILL.md
├── README.md
└── references/
    ├── diff-classification.md   # 分类判定流程 + 系统级差异清单 + 边界判例
    └── path-mapping.md          # 后端/前端映射矩阵
```
