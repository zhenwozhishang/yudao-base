# yudao-roadmap — 路线图 · 跨会话长期项目管理

把数月、200+ 任务、10+ 会话的大型工程压缩到单文件 `docs/roadmap.md`，每次新会话自动从断点接续，循环推进到完成。

## 核心能力

- **断点续传**：自动识别 §0.2 第一个 ⏳ 会话为起点；跳过全部 `[x]` 任务
- **5 步循环**：规划 → 执行 → 审计（调 yudao-audit --auto）→ 修复+验证（构建 0 errors）→ 收尾（章节同步 + yudao-commit + hash 回填）
- **11 章节单文件状态机**：速览区/会话切片/数据模型/API/前端变更汇总/依赖/决策点/Changelog/风险/验收/提交记录
- **决策点门控**：§7.1 ⏳ 未决策项强制暂停询问
- **占位回填**：TODO_COMMIT 占位符经 git log 双向验证后回填
- **七不变量 + 六防呆**：保证跨章节数据一致、进度不被误删

## 使用示例

```
/yudao-roadmap init docs/roadmap.md      # 生成 11 章节骨架
/yudao-roadmap docs/roadmap.md           # 自动跑 3 轮循环
/yudao-roadmap docs/roadmap.md --rounds 5 --dry-run
/yudao-roadmap docs/roadmap.md --status  # 只看进度
"上次开发到哪了，继续"                     # 自然语言触发
```

## 文件结构

```
yudao-roadmap/
├── SKILL.md
├── README.md
└── references/
    ├── roadmap-template.md   # 11 章节模板 + init 交互流程
    ├── loop-protocol.md      # 5 步循环细则（含各工程验证命令）
    ├── state-machine.md      # 状态机 / 断点算法 / 七不变量 / 六防呆
    └── audit-checklist.md    # 审计速查（与 yudao-audit 联动）
```
