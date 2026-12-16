# 接口约定 · 发现文档 / Feed / Checkout（迭代5 · Agent+）

> 对应需求：`#14332` 智能体能力发现文档、`#14333` 外部接口 Key 鉴权与版本校验、`#14334` 商品变体拆 SKU 与存量迁移、`#14335` 智能体商品 Feed 接口、`#14336` 结算会话创建与更新、`#14337` 结算会话检索与取消、`#14338` 金额汇总与提示信息组装、`#14339` 写接口幂等与响应回放、`#14340` 下单库存 CAS 扣减与建单
> 公共约定（鉴权/幂等/金额/错误）见《接入协议约定-ACP.md》，本文不重复。

---

## 1. 发现文档 `GET /.well-known/acp.json`

不需要鉴权、不需要版本头（平台用来发现能力）。

```json
{
  "name": "第6组·购物系统",
  "protocol": { "name": "acp", "supported_versions": ["2026-11-19"] },
  "transports": ["rest"],
  "capabilities": { "services": ["product_feed", "carts", "checkout"] },
  "endpoints": {
    "product_feed": "https://<host>/api/agent/feed",
    "carts": "https://<host>/carts",
    "checkout_sessions": "https://<host>/checkout_sessions"
  }
}
```

| 字段 | 取值 | 校验点 |
| --- | --- | --- |
| `protocol.name` | 固定 `acp` | 拼错平台直接不识别 |
| `supported_versions` | 必须含 `2026-11-19` | 与 `API-Version` 头一致 |
| `capabilities.services` | 阶段 4 完成后仍只列这三项 | chat 属商家智能体，不进 `services` |
| `endpoints.*` | 公网 HTTPS，末尾不带 `/` | 平台会直接拼 `/{id}` |

---

## 2. Feed `GET /api/agent/feed?page=1&size=50`

### 2.1 响应

```json
{
  "page": 1,
  "size": 50,
  "total": 37,
  "items": [
    {
      "id": "P-1002-BK",
      "sku": "P-1002-BK",
      "name": "不锈钢保温杯 500ml 黑色",
      "price": 8900,
      "stock": 12,
      "category": "家居/杯具",
      "description": "316不锈钢内胆，保温12小时…",
      "images": ["https://<host>/img/p1002-1.jpg"],
      "attributes": { "颜色": "黑", "容量": "500ml", "类别": "家居/杯具" }
    }
  ]
}
```

| 字段 | 规则 |
| --- | --- |
| `id` / `sku` | 取值相同 = `sku_no`；**一个 SKU 一条记录**，不是一件商品一条 |
| `price` | 整数分，取 `sku.price * 100` |
| `stock` | `sku.stock`；为 0 不参与推荐但**仍返回**（下面 §2.3） |
| `category` | `一级/二级` 拼接，无二级时只写一级 |
| `description` | 富文本转纯文本，去标签，长度上限 800 字，保留规格/材质/保修等结构化信息 |
| `images` | 绝对 URL，最多 9 张，第一张为主图 |
| `attributes` | 规格键值 + 类别；值是字符串，不用嵌套对象 |

### 2.2 分页与过滤

- `page` 从 1 开始，`size` 默认 50、上限 100；越界返回空 `items` 而非报错。
- 只返回 `status=0 在售` 且有有效 SKU 的商品；已下架/冻结不进 feed。
- 排序：`更新时间的倒序`（新上架先被看到）。

### 2.3 三条自查（被问必答）

1. 变体是否真拆了：同一个 `product_id` 有黑/白两色时，feed 必须出现 `P-1002-BK`、`P-1002-WH` 两条。
2. 信息是否够智能体决策：`description` 里出现「SKU 编码之外的规格信息」即视为残缺，因为智能体读不到卖家后台的备注。
3. 价格是否真实：与 Web 商品详情页一致，改价后 feed 立即生效（不缓存超过 60 秒）。

### 2.4 错误分支

| 场景 | 返回 |
| --- | --- |
| 无 / 错 token | 401 `UNAUTHORIZED` |
| 缺 `API-Version` | 400 `INVALID_PARAMS`，`param=$.header.API-Version` |
| `size>100` | 400 `INVALID_PARAMS`，`param=$.size` |
| 服务端异常 | 500 `INTERNAL_ERROR` |

---

## 3. Checkout 5 个端点

状态机只有三态：`in_progress → completed`、`in_progress → canceled`；终态不可再推进。

### 3.1 创建 `POST /checkout_sessions`

```json
// 请求
{ "buyer": { "id": "buyer-01", "name": "顾客" },
  "line_items": [ { "id": "P-1002", "quantity": 1 } ],
  "currency": "CNY" }
```

```json
// 201
{ "id": "cs_20261207_0001", "status": "in_progress", "currency": "CNY",
  "line_items": [ { "id": "P-1002", "name": "不锈钢保温杯 500ml", "quantity": 1,
                    "unit_price": 8900, "line_total": 8900 } ],
  "totals": [ { "label": "subtotal", "amount": 8900 } ],
  "messages": [],
  "links": [ { "rel": "self", "href": "https://<host>/checkout_sessions/cs_20261207_0001" },
             { "rel": "complete", "href": ".../complete" } ] }
```

- `line_items[].id` 是 **SKU 编码**，必须能在 `sku` 表命中，否则 404 `PRODUCT_NOT_FOUND`。
- 创建时**不扣库存**，只校验存在与上架状态；库存是否够在 `complete` 判。
- `buyer.id` 由智能体给（匿名标识即可），我方据此生成订单的买家归属（映射到 `buyer` 或游客单）。

### 3.2 更新 `POST /checkout_sessions/{id}`

```json
{ "line_items": [ { "id": "P-1002", "quantity": 2 } ] }
```

全量替换 `line_items`；响应 200，结构同 3.1，`totals` 重算。已 `completed/canceled` → 405。

### 3.3 检索 `GET /checkout_sessions/{id}`

200 返回最新权威状态（结构同 3.1）；不存在 404 `SESSION_NOT_FOUND`。这是智能体「不猜状态」的唯一依据，`totals`/`messages`/`links` 三个字段**每次都要有**，无内容给 `[]`。

### 3.4 完成下单 `POST /checkout_sessions/{id}/complete`

```json
// 请求（课程不碰真钱，省略 payment_data）
{ "buyer": { "id": "buyer-01", "name": "顾客" } }
```

```json
// 200
{ "id": "cs_20261207_0001", "status": "completed",
  "line_items": [ { "id": "P-1002", "name": "不锈钢保温杯 500ml", "quantity": 1,
                    "unit_price": 8900, "line_total": 8900 } ],
  "totals": [ { "label": "subtotal", "amount": 8900 } ],
  "order": { "id": "ORD-20261207-0001",
             "checkout_session_id": "cs_20261207_0001",
             "permalink_url": "https://<host>/orders/ORD-20261207-0001" } }
```

处理顺序（同一事务）：

1. 幂等 key 抢占/回放（见总纲 §3）。
2. 逐行 `CAS 扣库存`：`UPDATE sku SET stock=stock-? WHERE sku_no=? AND stock>=?`，任一行影响 0 行 → 整体回滚，409 `STOCK_NOT_ENOUGH`，`param=$.line_items[i].quantity`（`i` 从 0 计）。
3. 生成订单：状态 `15 WAIT_PAY`（与站内下单一致，`PaymentService` 只认 15），`pay_deadline = now + 24h`，`order_item` 写 `sku_no`、`unit_price`（分转元落库）、`line_total`。
4. 会话置 `completed`，写 `order_id` 关联。
5. 下单出车（口径 R-12）：按本次订单的 SKU 删除该买家 Web `cart` 行与 `acp_cart_item` 行，未下单的行保留。
6. 写幂等快照并提交。

失败补偿：库存扣成功但建单失败 → 事务回滚，不需要额外补偿；不允许「先建单后扣库存」。

### 3.5 取消 `POST /checkout_sessions/{id}/cancel`

- `in_progress` → 200，返回取消后的会话（`status: "canceled"`），不释放任何库存（未扣过）。
- 已 `completed` / `canceled` → 405，无响应体。
- 不存在 → 404 `SESSION_NOT_FOUND`。

### 3.6 `totals` 与 Cart 的差异（易错点）

| 场景 | 元素字段 | 示例 |
| --- | --- | --- |
| Cart（李炫苇） | `type` + `amount` | `{"type":"subtotal","amount":8900}` |
| Checkout（本文件） | `label` + `amount` | `{"label":"subtotal","amount":8900}` |

两套不能复用同一个响应对象，DTO 层分开写。

---

## 4. 本阶段验收自测清单

| 编号 | 操作 | 期望 |
| --- | --- | --- |
| C-01 | 无 token 调 feed | 401 + `UNAUTHORIZED` |
| C-02 | `size=101` | 400 + `param=$.size` |
| C-03 | feed 中查黑白两色商品 | 两条独立 `sku`，价格可不同 |
| C-04 | 建会话后 `GET` | `status=in_progress`，三个数组字段都存在 |
| C-05 | 同一 `Idempotency-Key` 连发两次 complete | 第二次 `Idempotent-Replayed: true`，订单号相同 |
| C-06 | 把某 SKU 库存改 0 后 complete | 409 `STOCK_NOT_ENOUGH`，无订单生成，库存无变化 |
| C-07 | 对已完成会话再 cancel | 405 |
| C-08 | `line_items[].id` 传不存在的 SKU | 404 `PRODUCT_NOT_FOUND` |
| C-09 | complete 后查数据库 | `order.status=15` 且 `pay_deadline` 非空，`order_item.sku_no` 非空，库存减少数量正确 |
| C-10 | 多规格商品传 `P-{productId}` 调 create/complete | 404 `PRODUCT_NOT_FOUND`（兜底合成仅允许无变体 SKU 行的单规格商品） |
| C-11 | 买家先 Web 加购再走 ACP complete | 下单的 SKU 从 `cart` 与 `acp_cart_item` 移除，未下单行保留 |
