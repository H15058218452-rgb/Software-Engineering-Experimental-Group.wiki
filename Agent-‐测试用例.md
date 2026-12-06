# 迭代 5（Agent+）测试用例

## 一、 通用协议与鉴权 (TC-A01 ~ TC-A04)
| 编号 | 测试项 | 测试步骤 | 预期结果 |
|---|---|---|---|
| TC-A01 | 鉴权拦截 | 不带 Authorization 请求头请求 Feed 接口 | 返回 401，错误对象 `{type: "invalid_request", code: "UNAUTHORIZED"}` |
| TC-A02 | 幂等性校验 | 携带同一个 `Idempotency-Key` 连续发起两次 `POST /checkout_sessions` | 第二次返回缓存的响应，且 Header 包含 `Idempotent-Replayed: true`，数据库不产生两条重复记录。 |
| TC-A03 | 金额格式校验 | 检查 Feed 接口和结算接口的金额字段 | 金额必须是整数（分），不能出现浮点数或小数。 |
| TC-A04 | 错误对象规范 | 传入不存在的商品ID创建结算 | 返回 404，对象包含 type, code, message, param 四个字段。 |

## 二、 商品 Feed 接口 (TC-A05 ~ TC-A07)
| 编号 | 测试项 | 测试步骤 | 预期结果 |
|---|---|---|---|
| TC-A05 | SKU 变体拆分 | 检查包含多规格（如黑/白）的商品 Feed 数据 | 黑、白两个变体拥有完全独立的 `id`，不在 attributes 内部混淆。 |
| TC-A06 | 分页校验 | 请求 `GET /api/agent/feed?page=1&size=50` | 正确返回 50 条数据，包含 total 总数。 |
| TC-A07 | 信息完整性 | 检查返回的字段 | 必须包含 id, name, price, stock, description, attributes 等完整信息。 |

## 三、 Cart 与 Checkout 闭环 (TC-A08 ~ TC-A12)
| 编号 | 测试项 | 测试步骤 | 预期结果 |
|---|---|---|---|
| TC-A08 | 购物车生命周期 | 创建 Cart -> 更新商品数量 -> 检索 -> 取消 | 状态流转正确，取消后再次检索返回 404。 |
| TC-A09 | Checkout 更新与检索 | 创建 Session -> 修改数量 -> 调用 GET 获取权威状态 | GET 返回的数据与修改后的完全一致。 |
| TC-A10 | 结算扣减库存 | 库存为 2，创建 Session 并调用 `complete` 完成下单 | 下单成功，数据库库存变为 1。 |
| TC-A11 | 库存不足拦截 | 库存为 0 时调用 `complete` | 返回 409，错误码 `STOCK_NOT_ENOUGH`。 |
| TC-A12 | 订单落库与映射 | 调用 `complete` 生成订单 | 数据库新增订单记录，且返回的 `permalink_url` 在 Web 商城可正常打开。 |

## 四、 商家智能体 Chat (TC-A13 ~ TC-A14)
| 编号 | 测试项 | 测试步骤 | 预期结果 |
|---|---|---|---|
| TC-A13 | 正常答疑 | 发送 POST 请求，提问“这个杯子能刻字吗？”并附带商品 context | 返回符合语境的回答（如“可以，加3天工期”），包含相关商品 ID。 |
| TC-A14 | 响应时间 | 监控 API 请求耗时 | 接口响应超时时间应 ≤ 10 秒。 |

## 五、 平台级联调 (TC-A15 ~ TC-A16)
| 编号 | 测试项 | 测试步骤 | 预期结果 |
|---|---|---|---|
| TC-A15 | 发现文档可用性 | 平台通过公网访问 `GET /.well-known/acp.json` | 能正确获取配置，接口地址正确。 |
| TC-A16 | 全链路闭环 | 在平台测试工具中跑通：Feed查商品 -> 建Cart -> 创Checkout -> Complete | 均通过平台模拟环境的测试。 |