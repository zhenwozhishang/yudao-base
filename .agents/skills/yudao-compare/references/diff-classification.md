# 差异分类规则

## 分类判定流程

```
差异文件
  ├─ 路径经映射后无法对齐？ ──→ 先查系统级映射表（-api/-server 拆分、groupId、yaml 等）
  ├─ 映射后 diff 仅为：包结构层级 / api 层注解（@FeignClient/@RestController vs @Service）
  │   / CommonResult 包装 / pom 坐标（cn.iocoder.boot↔cloud）/ application.yaml？ ──→ 系统级差异 🟢
  ├─ 方法级 diff：逻辑分支 / 字段 / 接口签名变化？ ──→ 业务逻辑差异 🔴/🟡
  └─ 仅注释 / 格式 / import 顺序？ ──→ 次要差异 🟢
```

## 芋道语境的系统级差异清单

| 差异点 | 出现位置 | 判定依据 |
|---|---|---|
| 模块拆分 | boot 单模块 `yudao-module-xxx` ↔ cloud `xxx-api` + `xxx-server` | 目录结构 |
| groupId | `cn.iocoder.boot` ↔ `cn.iocoder.cloud`（Java 包名相同） | pom |
| api 层形态 | boot：纯接口 + @Service Impl，返回裸 DTO ↔ cloud：@FeignClient + MVC 注解 + CommonResult，Impl 为 @RestController(@Primary) | api 包文件 |
| controller/service/dal | **两侧逐字节一致**（notice 三文件 diff 为空）——不一致即业务差异 | 文件 diff |
| 配置文件 | boot 集中 yudao-server/application.yaml ↔ cloud 每模块 -server 自带 yaml（nacos/端口/应用名） | resources |
| 网关 | cloud 独有 yudao-gateway 路由与 TokenAuthenticationFilter | yudao-gateway |
| mall 拆分 | cloud 下 mall 拆 8 子模块（product/promotion/trade/statistics × api/server） | 目录 |
| 前端栈间 | vue3 ↔ vben ↔ uniapp 无文件级对应，仅功能模块级（views/{module}/{biz}）映射；同功能两栈实现语言/组件不同 | 目录约定 |
| 内嵌副本 | `yudao-boot/yudao-ui/*` 与顶层工程的差异按"两独立工程"处理（先比对版本与 git log 判断是否同源） | README 版本号 |

## 边界判例

| 案例 | 分类 | 说明 |
|---|---|---|
| 同一 ServiceImpl 两工程 diff 非空 | 业务差异 🔴/🟡 | 逐方法比对，标注不一致的行为 |
| boot 有而 cloud 无的模块（如定制模块 mes/wms/...） | 系统级 🟢 + 汇总提示 | 非差异冲突，是工程模块集不同；单独列表不计入同步率扣分 |
| -api 子模块新增了 boot 侧不存在的接口 | 需人工判定 | boot 中该能力可能走本地 Bean 调用未契约化——比对 api 接口与 boot 的 api 包 |
| 前端两栈同功能页面 | 不做文件级对比 | 输出"功能覆盖矩阵"（功能 × 各栈有无），缺失方标 🔴 |
| commit 语义匹配 | 部分同步 | 标题相似 + 变更文件重合度 ≥60% 视为同源提交；hash 不同记"已同步（不同 hash）" |

## 报告呈现规则

- 系统级差异只列清单不逐文件展开（否则报告爆炸）
- 同步率只按"可映射的业务文件"计算：一致 / 不一致 / 单侧缺失
- 单侧缺失再分：模块集不同（系统级）vs 功能缺失（业务级 🔴）
