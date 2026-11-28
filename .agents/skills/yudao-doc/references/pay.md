# 支付模块（pay）

> 基于 yudao-boot/yudao-module-pay。

## 模块结构

- service 子域：app（支付应用）、channel（支付渠道）、order（支付单）、refund（退款单）、transfer（转账单）、notify（业务回调通知）、wallet（钱包）、demo（示例）
- job 包：notify/order/refund/transfer 定时补偿任务
- framework/pay：渠道扩展点

## 对外 api

| 接口 | 代表方法 |
|---|---|
| `api/order/PayOrderApi` | `Long createOrder(@Valid PayOrderCreateReqDTO reqDTO)`；getOrder / closeOrder / updatePayOrderPrice |
| `api/refund/PayRefundApi` | createRefund / getRefund（幂等键 merchantRefundId；独立提交不参与调用方事务） |
| `api/transfer/PayTransferApi` | createTransfer / getTransfer |
| `api/wallet/PayWalletApi` | addWalletBalance / getOrCreateWallet |
| `api/notify/dto/*` | PayOrderNotifyReqDTO 等 3 个回调 DTO（业务模块接收通知用） |

## 业务模块接入支付流程

1. **创建支付单**：`PayOrderCreateReqDTO` 关键字段
   - `appKey`（支付应用标识，在 pay 后台配置）
   - `merchantOrderId`（商户订单号，业务关联键）
   - `subject` / `price`（单位：分）/ `userIp` / `expireTime`
2. **渠道异步回调** → pay 模块更新支付单状态
3. **通知业务**：`PayNotifyServiceImpl` 通过 HTTP POST 将 `PayOrderNotifyReqDTO{merchantOrderId, payOrderId}` 发到业务模块注册的 notifyUrl（HttpUtil.createPost(task.getNotifyUrl())），配 job 重试补偿
4. 业务模块在 notifyUrl 接口内按 merchantOrderId 更新自身订单状态（幂等处理）

## 状态与退款

- 支付单状态机：待支付 → 支付成功/失败/已关闭（过期 closeOrder）
- 退款单独立于调用方事务；回调同样走 notify 机制

## 前端/移动端

支付收银台页面在商城端（yudao-mall-uniapp pages/pay）；管理后台渠道配置在 views/pay
