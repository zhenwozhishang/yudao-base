---
name: yudao-compare
description: 芋道工作区跨工程智能对比工具。对比工作区内两个工程（yudao-boot / yudao-boot-mini / yudao-cloud / yudao-cloud-mini / 各前端工程）之间的代码差异，自动识别并分离「系统级架构差异」与「业务逻辑差异」。当用户要求对比两个工程、比较 boot 和 cloud 的差别、看某功能在两个工程里的实现差异、检查两个工程是否同步时触发，或使用 /yudao-compare。支持目录全量对比和 Git commit 记录对比两种模式，输出同步率与同步建议。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# 芋道跨工程智能对比（yudao-compare）

对比工作区内两个工程之间的代码差异，自动分离「系统级架构差异」与「业务逻辑差异」，回答"这两个工程到底差在哪、差的是不是业务"。

## 铁律

- **只读**：对比不产生任何代码修改；报告写入 `{工程A}/docs/compares/`（默认取第一个工程）
- **先分类后结论**：每个差异文件必须先归类（系统级 / 业务逻辑 / 次要），禁止把架构差异误报为功能缺失
- **多仓感知**：两个路径必须各自是独立工程仓库；先识别工程类型再对比

## 使用方式

```
/yudao-compare {工程A} {工程B}                          # 目录全量对比（默认）
/yudao-compare {工程A} {工程B} --module system,infra    # 指定模块对比
/yudao-compare --commits {工程A} {工程B} HEAD~5..HEAD   # commit 记录对比
/yudao-compare {工程A} {工程B} --focus                  # 仅显示业务差异
```

工程路径支持工作区相对路径（如 `yudao-boot`、`yudao-cloud`、`yudao-ui-admin-vue3`）。

## 工程类型自动识别

按结构特征识别（详见 `references/path-mapping.md`）：

| 特征 | 判定 |
|---|---|
| 有 `yudao-gateway` + 模块含 `-api`/`-server` 子目录 | cloud / cloud-mini |
| 单体模块 + `yudao-server` | boot / boot-mini（按模块数量区分） |
| `apps/web-*` monorepo | vben |
| `pages.json` / uni-app 特征 | uniapp |

## 两种对比模式

### 目录全量对比（默认）

1. 识别两工程类型，建立**路径映射**（boot 的 `yudao-module-system` ↔ cloud 的 `yudao-module-system/yudao-module-system-server` 等）
2. 按业务模块组织对比：全限定类名匹配 → 类名搜索 → 模块推断（三步回退）
3. 差异分类与三级标记
4. 输出按业务模块组织的报告 + 同步率 + 建议

### Git commit 对比

识别两侧 commit 的对应关系：已同步（相同变更）/ 部分同步 / 独有 commit；支持语义匹配（提交说明相似但 hash 不同）。

## 智能差异分类

| 类别 | 定义 | 典型内容 |
|---|---|---|
| **系统级差异** | 由工程形态决定，注定不同 | 包路径层级、-api/-server 拆分、网关路由、RPC 与本地调用、依赖 pom 结构、启动配置 |
| **业务逻辑差异** | 功能实现真正不同 | 功能缺失、逻辑分支不一致、字段差异 |
| **次要差异** | 非功能性 | 注释、格式、导入顺序 |

## 三级影响标记

| 级别 | 定义 |
|---|---|
| 🔴 重要 | 功能缺失或逻辑不一致（业务差异） |
| 🟡 关注 | 实现不同但功能等价 |
| 🟢 次要 | 非功能性差异 |

## 报告输出

写入 `{工程A}/docs/compares/{日期}-{工程A}vs{工程B}.md`：

1. 工程类型识别结果与映射表
2. 同步率（业务模块维度：文件一致率）
3. 按模块的差异明细（分类 + 级别 + 位置）
4. 结论与建议（需关注的差异清单与处理建议）

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/diff-classification.md` | 差异分类规则 + 系统级差异清单 + 边界判例 |
| `references/path-mapping.md` | 工程间路径映射矩阵 |
