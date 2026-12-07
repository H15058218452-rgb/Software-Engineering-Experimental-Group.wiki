# 用户故事与验收标准 · 迭代5（ACP 接入）

> 写法沿用迭代4：每条故事一个编号、一句验收标准（可执行、可对用例）。
> 编号规则：`A1-x` 发现与 Feed、`A2-x` Cart、`A3-x` Checkout、`A4-x` 商家智能体、`AX-x` 横向约束。
> 负责人一栏只标主要实现者，联调与验收由全组参与。

---

## 阶段 1 · 可发现与商品 Feed

| 编号 | 用户故事 | 验收标准 | 负责 |
| --- | --- | --- | --- |
| A1-1 | 作为平台，我要能发现商城的接入信息，以便知道服务地址与协议版本 | `GET /.well-known/acp.json` 返回 200 且含 `protocol.name=acp`、`supported_versions` 内有 `2026-11-19`、三类服务地址均为 HTTPS 绝对 URL | 杜美芳 |
| A1-2 | 作为平台，我要拿到完整的商品数据，以便判断该推给用户什么 | `GET /api/agent/feed` 每条含 `id/sku/name/price/stock/category/description/images/attributes` 九个字段，缺一即不通过；`description` 无 HTML 标签且含规格信息 | 杜美芳 |
| A1-3 | 作为平台，我要能翻页浏览商品，以便处理大数据量 | `page/size` 生效，`size` 上限 100，越界返回 400；`total` 与实际在售 SKU 数一致 | 杜美芳 |
| A1-4 | 作为买家，我要能指定颜色/容量等规格下单，以便不会买错型号 | 同一商品的黑/白两色在 feed 中为两条独立 `sku`（如 `P-1002-BK`/`P-1002-WH`），各自独立 `stock`、`price`；下单链路可用 `sku` 编码定位 | 杜美芳、陈泽英 |
| A1-5 | 作为未授权调用方，我应被拒绝访问 | 无 token → 401 `UNAUTHORIZED`；`API-Version` 缺失 → 400 `INVALID_PARAMS` | 杜美芳 |

## 阶段 2 · 购物车（ACP）

| 编号 | 用户故事 | 验收标准 | 负责 |
| --- | --- | --- | --- |
| A2-1 | 作为智能体，我要能创建购物车，以便替用户暂存商品 | `POST /carts` 返回 201，含 `id/status=active/currency/line_items/totals/expires_at/links`；同 `Idempotency-Key` 重放返回同一 `id` | 李炫苇 |
| A2-2 | 作为智能体，我要能读回购物车，以便确认用户改了什么 | `GET /carts/{id}` 每行含 `id/name/quantity/unit_amount/amount`，`amount = unit_amount × quantity` 且为整数分 | 李炫苇 |
| A2-3 | 作为智能体，我要能修改购物车，以便加量或删行 | `PUT /carts/{id}` 全量替换 `line_items`，`totals` 同步重算；引用不存在 SKU → 404 `PRODUCT_NOT_FOUND` | 李炫苇 |
| A2-4 | 作为智能体，我要能取消购物车，以便流程收尾 | `POST /carts/{id}/cancel` 后 `status=canceled`；对已取消的车再取消 → 405 无 body | 李炫苇 |
| A2-5 | 作为 Web 买家，我要在网页里加购后由智能体结算，以便人机混合使用 | Web 加购写入 `cart` 表，智能体 `GET /carts/{id}` 能读到同一批 `line_items`；前端只持久化 `cart_id` | 李炫苇、童昕祺 |

## 阶段 3 · 结算与下单（核心）

| 编号 | 用户故事 | 验收标准 | 负责 |
| --- | --- | --- | --- |
| A3-1 | 作为智能体，我要创建结算会话，以便让用户确认金额 | `POST /checkout_sessions` 返回 201，`status=in_progress`，`line_items` 含 `unit_price/line_total`，`totals[].label+amount` 结构正确 | 杜美芳 |
| A3-2 | 作为智能体，我要修改结算内容，以便用户改数量 | `POST /checkout_sessions/{id}` 全量替换后 `totals` 重算且与 `Σ line_total` 一致 | 杜美芳 |
| A3-3 | 作为智能体，我要能查询会话状态，以便不靠猜推动流程 | `GET /checkout_sessions/{id}` 返回权威 `status`，`totals/messages/links` 三个字段恒存在（空也给 `[]`） | 杜美芳 |
| A3-4 | 作为智能体，我要能一次完成下单且不会重复下单 | `POST .../complete` 首次 200 返回 `order{id,checkout_session_id,permalink_url}`；同 key 重复调用回放同 `order.id` 且带 `Idempotent-Replayed: true` | 杜美芳 |
| A3-5 | 作为商家，我要保证不会超卖 | 库存不足时 409 `STOCK_NOT_ENOUGH`，无订单产生、库存不变；并发两单争最后 1 件只有一单成功 | 杜美芳 |
| A3-6 | 作为智能体，我要能取消结算，以便用户放弃 | `in_progress` → 200 `status=canceled`；已 `completed` 再取消 → 405 | 杜美芳 |
| A3-7 | 作为 Web 买家，我要看到智能体生成的订单并完成支付 | 订单落 `10 PENDING`，出现在 Web 订单列表，`permalink_url` 可打开详情并跳到支付 | 杜美芳、童昕祺 |

## 阶段 4 · 商家智能体

| 编号 | 用户故事 | 验收标准 | 负责 |
| --- | --- | --- | --- |
| A4-1 | 作为买家，我要能就商品细节提问，以便决策 | `POST /api/agent/chat` 返回连贯中文回答，3 秒内首字，单轮不超过 500 字；无商品上下文时回答不编造价格库存 | 李炫苇 |
| A4-2 | 作为买家，我要智能体基于真实商品回答，以便不被误导 | 回答中的价格/库存/规格与 feed 数据一致；引用商品时返回对应 `sku` 标识 | 李炫苇 |

## 横向约束（贯穿四阶段）

| 编号 | 约束 | 验收标准 |
| --- | --- | --- |
| AX-1 | 金额统一整数分 | 任一响应中金额字段均为 `integer`，无 `89.0`、无 `"89.00"`、无 `*_cents` 字段名 |
| AX-2 | 错误对象统一 | 所有 4xx/5xx 返回 `{type, code, message, param}`，`code` ∈ 协议 8 个值 |
| AX-3 | 幂等可验证 | 所有 POST 在缺 `Idempotency-Key` 时返回 400；重复 key 无副作用 |
| AX-4 | 协议版本 | 请求头 `API-Version` 与发现文档 `supported_versions` 一致，不一致被拒 |

---

## 验收总数与分工对账

- 故事 19 条（A1 5、A2 5、A3 7、A4 2，其中 A2-5、A3-7 为跨人协作项）、横向 4 条，合计 23 个验收点。
- 我的部分（A1-1~A1-3、A3-1~A3-6、AX 全部）由我自测后交胡芷源做契约测试。
- 边界用例清单见 `接口约定-Feed与Checkout.md` §4（C-01~C-09），可直接转成测试用例。
