# yudao-audit — 审计 · 专业代码审计

从资深架构师视角做六维度审计，输出带严重级别、定位与修复建议的审计报告（落 `docs/audits/`）。

## 核心能力

- **三种模式**：Git commit 区间 / 模块目录全量 / 设计文档 vs 实现对比（附需求覆盖矩阵）
- **六维度权重**：安全 25% / 逻辑健壮性 20% / 架构合规 20% / 框架规范 15% / 性能 10% / 代码质量 10%
- **芋道化检查项**：@PreAuthorize 缺失、app 端越权、业务表误标 @TenantIgnore、CommonResult 包装、VO 三件套、错误码硬编码、cn.idev.excel 包名、N+1 等 30+ 逐项判定标准
- **四级严重度**：🔴 严重 → 🟠 重要 → 🟡 建议 → 🟢 提示；交叉分析规则（组合升级）
- **量化评分**：维度扣分公式 + 加权综合，A/B/C/D/F 五级评定
- **三档深度**：shallow / standard（默认）/ deep（含数据流分析）
- **--auto**：供 yudao-roadmap 循环调用
- 铁律：只读、可复核（文件:行）、不编造、不弱化

## 使用示例

```
/yudao-audit --commit HEAD~3..HEAD
/yudao-audit --module yudao-module-system
/yudao-audit --design ./docs/specs/xxx ./yudao-boot
/yudao-audit --depth deep
"审查一下我刚才的改动"
```

## 文件结构

```
yudao-audit/
├── SKILL.md
├── README.md
└── references/
    ├── audit-checklist.md   # 六维度 30+ 检查项（含方法/判定/修复 + 交叉规则）
    └── report-template.md   # 报告模板（总览/问题清单/优先级/复审方式）
```
