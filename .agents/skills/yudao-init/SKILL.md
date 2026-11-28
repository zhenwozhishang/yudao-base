---
name: yudao-init
description: 芋道二开项目初始化工具。为基于 yudao 官方代码的新二开项目生成 Agent 工程基座：根 AGENTS.md（Agent 规则）、README.md（项目事实与上游 SHA 登记）、docs 编号文档体系（11 个目录 + 00-文档说明 + 进行中看板）及子项目 AGENTS.md。当用户说"初始化二开项目"、"生成 AGENTS.md"、"搭建项目文档体系"、"新建 yudao 二开工程基座"、"yudao-init"等时触发。不覆盖任何已有文件；模板占位符全部替换；文档体系统一映射 12 个 yudao 技能的产物落点。
---

> 项目适配：先读 [PROJECT.md](../PROJECT.md)，按当前单仓、cloud 结构与 Java 8 基线执行。


# 芋道二开项目初始化（yudao-init）

为基于 yudao 官方代码的**新二开项目**生成 Agent 工程基座，让项目从第一天起就具备：Agent 规则（AGENTS.md）、项目事实登记（README.md）、编号文档体系（docs/）——三者与 12 个 yudao 技能（brain/plan/spec/roadmap/dev/vuemod/vbenmod/doc/audit/compare/sync/commit）的产物落点完全打通。

生成范围（核心三件）：

| 产物 | 内容 |
|---|---|
| `AGENTS.md` | 根 Agent 顶层规则：工作流程、**开发技能体系索引**（13 技能清单与触发场景，供后续会话自动调用）、文档规则、架构原则、文件编码、Git 与变更（中文类型式提交）、上游增量同步摘要、安全规则、根目录边界 |
| `README.md` | 项目定位、结构与边界（含 `.agents/skills/` 条目）、入口、环境、验证门禁、各上游仓库已验证 SHA 登记表 |
| `docs/` | 00-文档说明.md（状态口径/目录职责/编号与归档规程/技能产物映射表，关键入口含技能集链接）+ 11 个编号目录骨架 + 进行中看板初始文件 |

按需追加：各子项目 AGENTS.md（最近原则分层）。

**不生成但留引用**：技能集本体（`.agents/skills/` 下的 13 个技能）由用户从技能母版拷贝并按项目适配后放入，init 在 AGENTS.md / docs / README 中生成全部引用说明；lefthook / scripts / app-matrix 等工程化配套同样不在生成范围。

## 铁律

- **不覆盖**：目标位置已存在同名文件时，逐项询问用户（保留 / 合并 / 跳过），禁止直接覆盖
- **占位符清零**：模板中的 `{占位符}` 必须全部替换为项目实际信息，不得留模板痕迹
- **编码与命名**：文档中文文件名、UTF-8 无 BOM、LF 换行、文件末尾换行
- **最小生成**：只生成基座骨架，不夹带业务内容、不预设模块清单（用"以 pom.xml / 实际目录为准"的可扩展表述）
- **规则同源**：状态口径、编号与归档规程在 `docs/00-文档说明.md` 单一定义，AGENTS.md 只引用不复述

## 工作流

### Step 1：信息收集（缺一询问）

| 信息 | 示例 | 用途 |
|---|---|---|
| 项目名与一句话定位 | `XX-Nexus，基于芋道二开的企业管理平台` | README / 各文档标题 |
| 子项目构成 | 后端（对应 yudao-cloud）+ Web（yudao-ui-admin-vben）+ 移动端（yudao-ui-admin-uniapp） | 结构表、上游 SHA 登记、子 AGENTS |
| 各子项目对应官方上游仓库 | 本机官方仓库路径 | README 登记、yudao-sync 起点 |
| 远程仓库地址（可选） | gitee/github | README |
| 根包名/启动入口（可选） | yudao-server 聚合等 | README 入口节 |

### Step 2：前置检查

检查目标目录现有文件（AGENTS.md / README.md / docs/）：已有的按铁律逐项询问；docs 已有内容时只补缺失目录，不动现有文档与编号。

### Step 3：生成

按模板逐个生成（Read 对应 reference 后替换占位符）：

1. `docs/00-文档说明.md`（references/docs-guide.md）——**先生成此文件**，它是体系唯一定义
2. 11 个编号目录 + `docs/00-进行中/01-当前工作任务与进度.md` 初始看板（空任务表 + 使用说明）
3. 根 `AGENTS.md`（references/agents-template.md）
4. `README.md`（references/readme-template.md）
5. 按需：各子项目 `AGENTS.md`（取根模板裁剪：构建工具 + 分层边界 + 配置与敏感信息三节为主）

### Step 4：验证与交付

- 校验：所有文件 UTF-8 无 BOM；00-文档说明 中目录表与实际目录一致；文档间相对链接存在
- 交付说明：提示用户①README 的上游 SHA 登记表首次需填入基线（配合 yudao-sync）；②看板即进度的唯一入口；③提交规范为中文类型式（yudao-commit 在本项目会自动遵循）；④**将 13 个技能从母版拷贝到项目 `.agents/skills/` 并按项目适配**（路径、工程结构、命名、说明），同步核对 AGENTS.md「开发技能体系」表与实际目录一致——此后 Agent 会话即可按表自动调用技能

## 技能产物落点映射（写入 00-文档说明，全表见 references/docs-guide.md）

| 技能 | 默认落点（无编号体系时） | 本体系（编号目录）落点 |
|---|---|---|
| yudao-brain 设计文档 | docs/plans/ | 03-待评审与待续方案（确认后移 02） |
| yudao-spec 方案与状态文件 | docs/specs/{name}/ | 方案文档 03 → 02；spec.json/tasks.json 随方案同目录，不参与编号 |
| yudao-plan | 无文件产物 | 任务登记 00-进行中看板（可选） |
| yudao-roadmap | docs/roadmap.md | **看板模式**：进度与断点写 00-进行中/01-当前工作任务与进度.md，不生成 roadmap.md |
| yudao-audit 报告 | docs/audits/ | 04-执行记录与验证（闭环后归 90）；常驻审计参考落 05-审计与清单 |
| yudao-compare 报告 | docs/compares/ | 一次性对比落 04；长期差异基线落 05-审计与清单 |
| yudao-sync 执行记录 | 项目执行记录目录 | 04-执行记录与验证（`NN-芋道上游增量同步执行记录-日期.md`） |
| yudao-commit / dev / vuemod / vbenmod / doc | 无强制文档产物 | — |

## 参考文件索引

| 文件 | 说明 |
|---|---|
| `references/docs-guide.md` | 00-文档说明.md 模板（状态口径 / 目录职责 / 编号与归档规程 / 技能产物映射表 / 看板初始文件） |
| `references/agents-template.md` | 根 AGENTS.md 模板（含子项目 AGENTS 裁剪指引） |
| `references/readme-template.md` | README.md 模板（含上游 SHA 登记表） |
