# yudao-commit — 提交 · Git 规范提交

基于 Gitmoji 规范生成风格统一的提交信息。适用于工作区内任意工程仓库。

## 核心能力

- **三种用法**：默认简单模式（gitmoji + 一句话）；`--d/--detail` 详细模式（gitmoji + conventional + 变更列表）；`-m` 自定义消息自动补格式
- **模式判定铁律**：未显式传 `--d/--detail` 一律简单模式，不因变更规模自动升级
- **25 条 gitmoji 映射**：feat/fix/hotfix/perf/refactor/docs/chore/test/release/remove/style/ui/wip/security/deps 等
- **自动适配**：读 git log 匹配该仓库的提交语言与风格（无法判断默认中文）
- **多仓感知**：先确认目标仓库（工作区各工程独立 git），只操作该仓库
- 安全：只 commit，禁 push/pull/rebase 等一切远程与改史操作；零署名

## 使用示例

```
/yudao-commit                    # 简单模式，自动分析变更
/yudao-commit --d                # 详细模式，含变更列表
/yudao-commit -m "新增用户导出"   # 自定义消息自动加 gitmoji
"提交一下代码"
```

## 文件结构

```
yudao-commit/
├── SKILL.md    # 自包含（含 gitmoji 映射表与判定优先级）
└── README.md
```
