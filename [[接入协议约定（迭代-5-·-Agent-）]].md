# 智能体接入协议约定（ACP 兼容）· 迭代5

> 适用：阶段 1 Feed、阶段 2 Cart、阶段 3 Checkout、阶段 4 商家智能体
> 版本：`API-Version: 2026-11-19`　编写：杜美芳（产品/后端）　面向：全组
> 依据：课程 Wiki《Agent+智能体架构升级需求》《接入协议》

---

## 0. 一句话口径

对外一切字段名、状态码、错误结构**照抄 ACP 协议原文**；我们内部的表名、错误码、金额单位只活在系统内部，出网关前统一转换。协议没说的地方（分页包装、TTL、SKU 编码）由本文档裁定，并登记在 §7。

---

## 1. 公共约定（所有接口一致）

| 项 | 约定 | 备注 |
| --- | --- | --- |
| Base URL | 由组长登记的域名（公网可达） | 内网穿透见胡芷源任务 |
| 鉴权 | `Authorization: Bearer <api_key>` | key 由我方生成，登记到平台商家注册表 |
| 协议版本 | `API-Version: 2026-11-19` | 缺失或版本不符 → 400 `INVALID_PARAMS` |
| 幂等 | 所有 **POST** 必带 `Idempotency-Key`（UUID v4，≤255） | GET/PUT 不要求 |
| 幂等命中 | 回放首次响应体与状态码，追加响应头 `Idempotent-Replayed: true` | 不得重复建会话/订单 |
| 请求体 | `Content-Type: application/json` | 有 body 时 |
| 金额 | 整数「分」，禁止浮点、禁止字符串 | 89 元 = `8900` |
| 货币 | `CNY` | ISO 4217 |
| 时间 | ISO 8601 UTC，如 `2026-11-19T10:00:00Z` | 所有 `*_at`、`expires_at` |
| 错误 | 统一对象 `{type, code, message, param}` | 禁止返回 `{"msg":"失败"}` |

### 1.1 错误类型与错误码（对外只有这 8+1 个）

| HTTP | type | code | 触发场景 |
| --- | --- | --- | --- |
| 401 | `invalid_request` | `UNAUTHORIZED` | 无 token / token 不匹配 / 版本头缺失按 400 处理 |
| 400 | `invalid_request` | `INVALID_PARAMS` | 字段缺失、类型错、`quantity<=0`、`Idempotency-Key` 非法 |
| 404 | `invalid_request` | `PRODUCT_NOT_FOUND` | feed/cart 引用的 SKU 不存在或已下架 |
| 409 | `invalid_request` | `STOCK_NOT_ENOUGH` | complete 时库存不足（`param` 指到具体行） |
| 404 | `invalid_request` | `SESSION_NOT_FOUND` | 结算会话不存在 |
| 404 | `invalid_request` | `CART_NOT_FOUND` | 购物车不存在 / 已过期 / 已取消 |
| 409 | `request_not_idempotent` | `ORDER_ALREADY_EXISTS` | 同 key 已完成过下单，返回原订单 |
| 405 | — | — | 取消已 completed/canceled 的会话（无 body） |
| 500 | `processing_error` | `INTERNAL_ERROR` | 未捕获异常；内部堆栈不进响应 |

### 1.2 内部业务错误码 → 对外码（映射表）

| 内部码（迭代4 起） | 含义 | 对外 code |
| --- | --- | --- |
| 40921 / 40923 | 跳级 / 终态再操作 | `INVALID_PARAMS`（message 带内部码） |
| 40941 | 状态不可支付 | `INVALID_PARAMS` |
| 40943 | 重复支付 | `ORDER_ALREADY_EXISTS` |
| 40944 | 金额不一致 | `INVALID_PARAMS` |
| 40945 | 支付单不存在 | `SESSION_NOT_FOUND` |
| 40961 | 售后单不存在 | 不暴露（售后不在 ACP 链路） |
| 40971 | 物流不存在 | 不暴露 |
| 其他未列 | — | `INTERNAL_ERROR`（服务端日志留内部码） |

> 规则：`message` 里带内部码（如 `40943 重复支付`），`code` 只用协议值。这样组内排错凭 message，对外验收凭 code。

---

## 2. 端点总清单（9 个 + 1 个发现文档 + 1 个 chat）

| 阶段 | 方法 | 路径 | 负责人 |
| --- | --- | --- | --- |
| — | GET | `/.well-known/acp.json` | 杜美芳 |
| 1 | GET | `/api/agent/feed?page=1&size=50` | 杜美芳 |
| 2 | POST | `/carts` | 李炫苇 |
| 2 | GET | `/carts/{id}` | 李炫苇 |
| 2 | PUT | `/carts/{id}` | 李炫苇 |
| 2 | POST | `/carts/{id}/cancel` | 李炫苇 |
| 3 | POST | `/checkout_sessions` | 杜美芳 |
| 3 | POST | `/checkout_sessions/{id}` | 杜美芳 |
| 3 | GET | `/checkout_sessions/{id}` | 杜美芳 |
| 3 | POST | `/checkout_sessions/{id}/complete` | 杜美芳 |
| 3 | POST | `/checkout_sessions/{id}/cancel` | 杜美芳 |
| 4 | POST | `/api/agent/chat` | 李炫苇 |

> 注意：Cart 取消是 `POST /carts/{id}/cancel`，**不是** `DELETE /carts/{id}`。协议里没有 DELETE。

---

## 3. 幂等实现口径（`complete` 为重点）

表：`idempotency_keys`

| 列 | 说明 |
| --- | --- |
| `key` | 请求头原值，UNIQUE |
| `scope` | 端点标识，如 `POST /checkout_sessions/{id}/complete` |
| `request_hash` | body 的 SHA-256；同 key 不同 body → 409 `INVALID_PARAMS` |
| `status_code` / `response_body` | 首次响应快照（JSON） |
| `created_at` / `expires_at` | TTL 24h，过期后允许重用 |

流程（同一事务内）：

1. `INSERT ... ON DUPLICATE KEY UPDATE` 抢占 key；抢不到 → 走回放分支。
2. 校验库存：`UPDATE sku SET stock = stock - ? WHERE sku_no = ? AND stock >= ?`，受影响行 0 → 409 `STOCK_NOT_ENOUGH`。
3. 生成订单（迭代4 的 8 态状态机，落 `PENDING(10)`）。
4. 写回响应快照，提交事务。
5. 回放时补 `Idempotent-Replayed: true`，状态码与 body 与首次一致。

---

## 4. 金额与 SKU 口径

### 4.1 金额

- 库内：`product.price` / `sku.price` 仍为 `DECIMAL(10,2)`（Web 端沿用元）。
- 出 ACP：`(int) Math.round(value * 100)` 转分；**禁止**在响应里出现 `89.0`、`"89.00"`。
- 入参：协议只允许传 `quantity`，不传价格；金额一律服务端按 SKU 现价重算，忽略调用方传入的任何金额字段。
- 字段名：Cart 用 `unit_amount` / `amount`；Checkout 用 `unit_price` / `line_total` / `totals[].amount`。
- **不存在 `*_cents` 这类字段名**。`_cents` 只允许作为 Java 内部变量名/方法名，出口全部改名。

### 4.2 SKU

现状：`product` 表没有变体概念（`price`、`stock`、`images_json` 都在 SPU 上），直接喂 feed 会出现「黑色保温杯和白色保温杯同一个 id」，下单时无法指定规格 —— 这是需求文档点名的坑。

裁定：

| 项 | 约定 |
| --- | --- |
| 表 | 新增 `sku`：`id, product_id, sku_no UNIQUE, spec_json, price, stock, status, created_at` |
| 编码 | 无变体：`P-{productId}`；有变体：`P-{productId}-{规格码}`（如 `P-1002-BK`、`P-1002-WH`） |
| `spec_json` | `{"颜色":"黑","容量":"500ml"}`，键名中文，值必填 |
| `attributes` | feed 输出 `spec_json` + `{"类别":"家居/杯具"}`；**不放**会改变商品实质的键（颜色/尺寸已进 SKU） |
| 默认 SKU | 存量商品迁移时各生成 1 条 `P-{id}`，库存/价格从 `product` 复制 |
| 库存真源 | 阶段 3 起以 `sku.stock` 为准；`product.stock` 作为默认 SKU 的镜像同步，Web 端旧流程不变 |
| 订单 | `order_item` 增 `sku_no`，旧数据为 NULL 时回退 `product_id` |

### 4.3 时间与过期

| 对象 | TTL | 说明 |
| --- | --- | --- |
| Cart | 7 天 | 过期后 `GET /carts/{id}` → 404 `CART_NOT_FOUND` |
| Checkout session | 24 小时 | `expires_at` 落库；过期 → 404 `SESSION_NOT_FOUND` |

### 4.4 Web 购物车与 Cart 的映射（混合流程的关键）

现状：Web 端勾选商品存在浏览器 `sessionStorage`，服务端没有购物车表，因此 `GET /carts/{id}` 无车可查、人和智能体接不上。

裁定：新建 `cart` / `cart_item` 表作为**唯一真源**，Web 端购物车改为走后端 Cart 接口（李炫苇的 4 个端点），前端只保存 `cart_id`。

| 谁在逛 | 链路 |
| --- | --- |
| 全在 Web | 加购/改数量 → Cart 接口；结算 → 现有下单流程 |
| 人在 Web、智能体结算 | Web 加购落库 → 智能体 `GET /carts/{id}` → 建 checkout session |
| 全在智能体 | `POST /carts` → 改 → checkout → complete |

---

## 5. 与现有系统的边界

| 项 | 约定 |
| --- | --- |
| 支付 | ACP 不碰支付。`complete` 只生成 `PENDING(10)` 订单，买家回 Web 商城付款 |
| 订单 | 复用迭代4 状态机（10/15/18/20/30/40/50/90），不新增状态 |
| 售后 | 不在 ACP 链路 |
| 收藏 | 协议无此概念，保留 Web 端原功能，不进 feed/cart |
| 意图单 `intent` | 保留，存量 Web 流程不受影响 |
| 重构 | 只增接口，不动原有 Web 功能 |

---

## 6. 待登记到平台的信息（组长提交用）

| 字段 | 值（部署后填实际域名） |
| --- | --- |
| 小组编号 | 第 6 组 |
| 商城名称 | 购物系统开发（第6组） |
| 商品 feed 地址 | `https://<host>/api/agent/feed` |
| 购物车地址 | `https://<host>/carts` |
| 结算地址 | `https://<host>/checkout_sessions` |
| 商家智能体地址 | `https://<host>/api/agent/chat` |
| API Key | 由本组生成并保存，仅登记时不外传 |

---

## 7. 本文档裁定的协议空白（4 处，评审要能答）

| 编号 | 协议未规定 | 我方裁定 |
| --- | --- | --- |
| G-01 | feed 的分页包装结构 | `{page, size, total, items[]}`，`items` 元素字段照 §Feed |
| G-02 | Cart/Checkout 的 TTL | 7 天 / 24 小时 |
| G-03 | 变体到 SKU 的编码规则 | `P-{productId}`、`P-{productId}-{规格码}` |
| G-04 | 同 `Idempotency-Key` 但 body 不同 | 409 `INVALID_PARAMS`，`message` 说明 key 冲突 |

> 编号说明：`G-xx` 是协议空白（gap），`R-xx` 是我方口径裁定，见《口径裁定与交接清单-ACP.md》§2，两套编号互不重叠。
