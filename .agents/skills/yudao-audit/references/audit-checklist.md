# 六维度审计检查清单（芋道化）

> 每项含"检查方法 + 判定 + 修复建议"。正反例参照 yudao-boot/yudao-module-system 现有代码。

## 1. 安全（25%）

| # | 检查项 | 方法 | 判定与修复 |
|---|---|---|---|
| 1.1 | 接口鉴权 | 扫描 controller/admin 下所有 @GetMapping/@PostMapping/... 方法 | 缺 `@PreAuthorize("@ss.hasPermission(...)")` → 🟠；权限串与功能不符（如 delete 接口配了 query 权限）→ 🔴 |
| 1.2 | app 端越权 | 检查 controller/app 下接口 | 暴露管理能力（批量导出、全量查询、无归属过滤的 update/delete）→ 🔴 |
| 1.3 | 租户注解 | 检查 DO 类上的 @TenantIgnore | 租户过滤默认对所有表生效：**业务表误标 @TenantIgnore → 🔴（绕过租户隔离）**；跨租户全局表（菜单/字典/模板类）漏标 → 🟠（SQL 报错或缺 tenant_id 列）；方法级 @TenantIgnore / TenantUtils.executeIgnore 需有注释说明理由 |
| 1.4 | SQL 注入 | 搜 `${`（XML 与 @Select）；动态排序字段 | 拼接用户输入 → 🔴；排序字段未白名单 → 🟠 |
| 1.5 | 敏感信息 | 搜日志语句与 Excel 注解 | 密码/token/密钥入日志或导出 → 🔴 |
| 1.6 | 文件操作 | 检查文件读写路径来源 | 用户可控路径未校验穿越 → 🔴 |

## 2. 逻辑健壮性（20%）

| # | 检查项 | 方法 | 判定与修复 |
|---|---|---|---|
| 2.1 | 空指针 | 链式 getter、Map.get、selectById 结果直接用 | 未判空 → 🟠；selectById 后必须 null 校验（样板 validateXxxExists） |
| 2.2 | 事务 | 多表/多模块写操作 | 缺 @Transactional → 🟠；事务内发 HTTP/RPC/消息 → 🟡（失效风险） |
| 2.3 | 异常分支 | 业务校验 | 吞异常（catch 空块）→ 🟠；应抛 exception(ErrorCode) 而非返回 null/false → 🟡 |
| 2.4 | 并发/幂等 | 重复提交、库存/余额类扣减 | 无幂等或无乐观锁 → 🟠 |
| 2.5 | 状态机 | 状态流转方法 | 未校验前置状态 → 🟠 |

## 3. 架构合规（20%）

| # | 检查项 | 方法 | 判定与修复 |
|---|---|---|---|
| 3.1 | 分层越界 | Controller 是否只做校验与 VO 转换 | Controller 直查 Mapper/DAL → 🟠；Service 返回 DO 给 Controller → 🟡（应 RespVO，BeanUtils.toBean 在 Controller 层做——样板 NoticeController 如此） |
| 3.2 | 模块边界 | 跨模块 import | 绕过 api 包直接依赖他模块 Service/Mapper → 🟠（应注入对方 api 包的 XxxApi） |
| 3.3 | 循环依赖 | 模块间依赖图 | 循环 → 🟠 |
| 3.4 | God Service | 类行数/职责 | >800 行或跨 3+ 子域 → 🟡 拆分建议 |

## 4. 框架规范（15%）

| # | 检查项 | 方法 | 判定与修复 |
|---|---|---|---|
| 4.1 | VO 三件套 | controller vo 目录 | 缺 SaveReqVO/PageReqVO/RespVO 或命名不符 → 🟡；DO 直接做出入参 → 🟠 |
| 4.2 | 响应包装 | 返回类型 | 未包 CommonResult → 🟠（框架自动前缀 /admin-api 按包名匹配，controller 包位置错也会导致前缀缺失 → 🟠） |
| 4.3 | 分页规范 | PageReqVO/Mapper | 未继承 PageParam、手写 limit → 🟡；应 LambdaQueryWrapperX *IfPresent + orderByDesc(id) |
| 4.4 | 错误码 | 搜硬编码 | 中文消息直接 throw RuntimeException / new Exception → 🟡；应登记 ErrorCodeConstants（编号段不与既有冲突） |
| 4.5 | 校验注解 | SaveReqVO | @NotNull/@NotBlank/@Size/@InEnum 缺失 → 🟡；Controller @Validated 缺失 → 🟡 |
| 4.6 | 文档注解 | Controller/VO | @Tag/@Operation/@Schema 缺失 → 🟢 |
| 4.7 | 转换方式 | DO↔VO | 手写 set/get 逐字段 → 🟢（用 BeanUtils.toBean）；Excel 注解应用 cn.idev.excel（非 com.alibaba.excel）→ 用错包 🟡 |
| 4.8 | 注入方式 | 字段注入 | @Autowired → 🟢（工程惯例 @Resource） |

## 5. 性能（10%）

| # | 检查项 | 方法 | 判定与修复 |
|---|---|---|---|
| 5.1 | N+1 | 循环内 Mapper/RPC/api 调用（含 Stream.map 内查询） | → 🟠；批量化（selectList(field, ids) / insertBatch） |
| 5.2 | 列表接口 | 一次查全表 | 未走分页且数据量不可控 → 🟠；导出应 PAGE_SIZE_NONE 显式声明 |
| 5.3 | 索引 | 查询条件 vs DDL 索引 | 高频查询字段无索引 → 🟡 |
| 5.4 | 大事务/大对象 | @Transactional 范围、List 全量加载 | → 🟡 |
| 5.5 | 缓存 | 重复查字典/配置 | 该缓存未缓存 → 🟢；缓存未失效 → 🟠 |

## 6. 代码质量（10%）

| # | 检查项 | 判定 |
|---|---|---|
| 6.1 | 命名 | DO/VO/Service 语义偏差、拼音、错误缩写 → 🟢 |
| 6.2 | 重复代码 | 复制粘贴 >20 行 → 🟡 抽方法 |
| 6.3 | 魔法值 | 状态/类型数字裸写 → 🟡（入枚举或 CommonStatusEnum/DICT） |
| 6.4 | 无用代码 | 注释掉的代码块、未使用 import/字段 → 🟢 |
| 6.5 | 日志 | 缺关键操作日志 / 级别误用 → 🟢 |

## 交叉分析规则

- 1.1（缺鉴权）+ 1.2（app 端）同时命中 → 合并升级 🔴
- 1.3（租户）+ 列表接口 → 升级 🔴（数据越权）
- 5.1（N+1）位于循环次数用户可控的接口 → 🟠→🔴（可打挂服务时）
- 加权评分：维度分 = 100 − Σ(🔴×10 + 🟠×4 + 🟡×1.5 + 🟢×0.5)，下限 0；综合 = Σ(维度分×权重)
