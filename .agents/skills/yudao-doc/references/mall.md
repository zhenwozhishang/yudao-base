# 商城模块（mall）

> 基于 yudao-boot/yudao-module-mall（单体为多子模块 Maven 结构；cloud 侧拆 8 个 -api/-server）。member 会员是独立顶级模块，不在 mall 内。

## 子模块划分

| 子模块 | 子域（service） |
|---|---|
| yudao-module-product（商品） | brand / category / comment / favorite / history / property / sku / spu |
| yudao-module-promotion（营销） | bargain（砍价）/ combination（拼团）/ coupon（优惠券）/ discount / point（积分）/ reward（满减）/ seckill（秒杀）+ article / banner |
| yudao-module-trade（交易） | aftersale（售后）/ brokerage（分销）/ cart / config / delivery / message / order / price |
| yudao-module-trade-api | trade 对外 API + enums（独立 jar，供其他模块依赖） |
| yudao-module-statistics（统计） | member / pay / product / trade 维度（无 api 包） |

## 对外 api 清单

- product：ProductSpuApi（getSpuList / validateSpuList / getSpu）、ProductSkuApi（updateSkuStock 等）、ProductCategoryApi、ProductCommentApi
- promotion：CouponApi、RewardActivityApi、DiscountActivityApi、SeckillActivityApi、BargainActivityApi / BargainRecordApi、CombinationRecordApi、PointActivityApi
- trade：TradeOrderApi（`TradeOrderRespDTO getOrder(Long id)` 等）

## trade 与 pay 的关系（一句话 + 链路）

trade 下单后调 `payOrderApi.createOrder` 生成支付单（TradeOrderUpdateServiceImpl）；支付成功由 pay 模块 HTTP 回调 trade 的 `AppTradeOrderController.updateOrderPaid`（接收 PayOrderNotifyReqDTO）驱动订单转为已支付。

## 金额与库存

- 金额单位：分（Integer/Long），前端展示用 fen2yuan（sheep/hooks/useGoods 同源逻辑）
- 库存扣减：ProductSkuApi.updateSkuStock（下单扣、取消回滚）

## 前端

- 商城用户端：yudao-mall-uniapp（shopro，pages/goods、pages/order、pages/pay...，sheep/api/{product,trade,promotion}）
- 管理后台：vue3 工程 views/mall（product/promotion/trade/statistics）

## 建表 SQL 提示

mall 生产建表 SQL 不在 sql/ 目录，需官方渠道获取（见 quickstart.md）
