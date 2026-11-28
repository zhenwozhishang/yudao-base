# 5 步循环执行细则

## Step 1：规划

1. Read roadmap.md 的 §0.2，定位第一个 ⏳ 会话（无 ⏳ 取第一个 ⬜ 并置 ⏳）
2. Read 该会话任务清单，过滤所有 `- [x]`
3. 结合 §6 依赖排序，输出本轮计划：任务序列、预期验证点、预计轮内完成数
4. 若本轮任务涉及 §7.1 的 ⏳ 决策点 → 先触发决策询问，未决不开工

## Step 2：执行

- 每任务执行前重建上下文：任务描述 + §3-§5 关联变更 + 目标文件现状 + 同模块样板（yudao-dev references）
- 修改完成立即勾选 checkbox 并保存（先改文件再汇报）
- 遇规划外需求：登记 §9 待办，不开做
- 遇 §7.1 ⏳ 决策点：强制暂停，问题写清影响面后询问用户

## Step 3：审计

- 调 `yudao-audit --auto` 审计本轮 git diff（目标工程仓库）
- 问题清单原样登记到本轮记录：位置（文件:行）、级别（🔴/🟠/🟡/🟢）、维度
- 禁止编造、禁止弱化

## Step 4：修复 + 验证

- 按 🔴 → 🟠 → 🟡 顺序修复；🟢 登记 §9 可延后
- 构建验证命令（按目标工程选择，直至 0 errors）：

| 工程 | 命令 |
|---|---|
| yudao-boot / boot-mini（模块） | `mvn compile -pl yudao-module-xxx -am` |
| yudao-cloud / cloud-mini（模块） | `mvn compile -pl yudao-module-xxx/yudao-module-xxx-server -am` |
| yudao-ui-admin-vue3 | `pnpm ts:check` |
| yudao-ui-admin-vben | `pnpm check:type`（app 级 vue-tsc --noEmit --skipLibCheck） |
| uniapp admin | `pnpm type-check` |

- 无法自动修复：登记 §9 + 总结中明示，不得跳过验证推进
- 禁止以删除测试/弱化断言换取通过

## Step 5：收尾

1. 同步章节：§0.2（会话 ⏳→✅）、§0.3（断点下移或完工）、§0.4（统计）、§3-§5（变更汇总行）、§8（Changelog 行）
2. `yudao-commit` 简单模式提交（先确认目标仓库；多任务可合并为一个 commit，说明用功能语义而非"第 N 轮"）
3. commit hash 回填 §8 / §11；当轮拿不到（如 squash）留 `TODO_COMMIT` 占位
4. `--backfill` 语义：扫描全文档 `TODO_COMMIT`/`待补` 占位，`git log` 按会话时间与说明双向验证后批量回填；找不到对应提交则保留占位并登记 §9

## 失败分支

| 情形 | 处理 |
|---|---|
| 构建失败 2 轮修复无效 | 中断循环；报告：失败任务、错误摘要、已尝试修复；roadmap 状态保持 ⏳，§0.3 指向失败任务 |
| 审计发现设计级缺陷 | 登记 §7.1 新决策点（⏳），暂停相关任务询问用户 |
| 用户中途喊停 | 当前任务做完原子操作后停；勾选已完成项；§0.3 落盘真实断点 |
| 目标工程工作区不干净 | 拒绝执行循环，提示用户先处理（提交或暂存） |
