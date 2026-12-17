> 负责人：童昕祺（第 6 组）
> 负责范围：买家前端 A2-5（Web 加购后由智能体结算）、A3-7（智能体订单回到 Web 展示并支付）
> 协作：李炫苇（后端 ACP / Cart / 联调面板）、杜美芳（结算会话与订单后端）
> 分支：`topic/tong-xinqi`，PR #45（2026-12-16 并入 `develop`）

---

## 1. 这次做了什么

迭代 5 要解决的是**同一份购物车和订单数据，网页和智能体两边都能用**。买家端没有新页面，主要改的是购物车、结算、订单这几处的数据来源和字段适配，外加后端把规格拆成 SKU 之后购物车参数的联动。

| 模块 | 做的事 | 主要文件 |
| --- | --- | --- |
| A2-5 共享购物车 | 勾选状态落库到服务端；跨页只存一个 `acpCartId`；结算页按服务端 `selected` 取商品 | `Cart.vue`、`Checkout.vue`、`utils/cartSession.js`、`api/buyer.js` |
| 协议字段适配 | 整数分转元；Cart 与 Checkout 的 `totals` 分开渲染；`isAgentOrder` 判断订单来源 | `utils/acp.js`、`utils/format.js` |
| A3-7 订单回 Web | 待支付判断兼容状态 10 和 15；倒计时按 `expireAt`；`permalink` 转站内路由；列表标「Agent 生成」 | `constants/orderStatus.js`、`OrderDetail.vue`、`MyOrders.vue`、`router/buyer.js` |
| 多规格 SKU 适配 | 加购、改数量、勾选、删除都带 `skuNo`；详情页选规格；未登录临时加购记 `skuNo` | `GoodsDetail.vue`、`Cart.vue`、`api/buyer.js`、`utils/pendingCart.js` |

相关提交（`topic/tong-xinqi`）：

| 提交 | 日期 | 说明 |
| --- | --- | --- |
| `8f97ac5` | 12-10 | 迭代 5 ACP 前端接线（cart_id 持久化 / Agent 标记 / permalink） |
| `1b21cbf` | 12-12 | 修复 cart_id 丢失与勾选未落库 |
| `1cde167` | 12-16 | 购物车与商品详情支持多规格 SKU |
| `2542435`（李炫苇） | 12-16 | 后端 Web 加购按 skuNo 区分规格并同步 ACP 车（前端联动的起因） |

---

## 2. 购物车：改之前 vs 改之后

这是这次改动最核心的一处，拿迭代 4 末版（`c6dbf89`）和迭代 5（`1cde167`）直接对比。

### 2.1 一眼对比

| 关注点 | 改之前（迭代 4） | 改之后（迭代 5） |
| --- | --- | --- |
| 勾选状态存在哪 | 只存在页面里：`loadCart` 时按 `available` 初始化 `checked`（在售默认全选），勾选不调接口 | 存在服务端 `cart.selected`：勾选调 `PUT /buyer/cart/{productId}` 写 `selected`，失败回滚界面 |
| 加载时怎么恢复勾选 | 每次进来按“在售即勾选”重算，用户上次选了什么留不住 | 读服务端返回的 `item.selected`（兼容 0/1 和布尔）；老数据缺失才退化按在售 |
| 结算页怎么知道结哪些商品 | 购物车把已勾选的 `productIds` 写进 `sessionStorage.PENDING_CHECKOUT`，结算页再拿它去过滤购物车 | 结算页直接读服务端 `selected` 过滤；`sessionStorage` 不再传商品列表 |
| 跨页持久化字段 | `{ productIds: [...] }` | 只有 `{ cartId: 'cart_xxx' }` |
| ACP `cart_id` | 没有这个字段；`adaptCartList` 只映射 `total / totalAmount / list`，后端给的 `acpCartId` 被丢掉 | `adaptCartItem` 透传行级 `acpCartId`，`adaptCartList` 顶层再兜底；结算页展示购物车编号 |
| 购物车行定位 | 只按 `productId` | 按 `productId + skuNo`（多规格同一商品可以有多行） |
| 改数量 | `PUT /buyer/cart/{productId} { quantity }` | 多了 `skuNo` |
| 勾选接口 | 没有 | `PUT /buyer/cart/{productId} { selected: 0/1, skuNo? }` |
| 删除 | `DELETE /buyer/cart/{productId}` | `DELETE /buyer/cart/{productId}?skuNo=xxx`，只删当前规格 |
| 多规格结算 | 不存在多规格 | 勾选里有规格行时拦截并提示改用智能体结算（后端 Web 下单暂只收 `productId`） |
| 合计 | 前端 `checkedAmount = Σ price × quantity` | 口径不变，多规格行分别计算 |

### 2.2 改之前的数据流

```mermaid
flowchart LR
    A["购物车页 Cart.vue<br/>勾选只改本地 item.checked"] --> B["sessionStorage<br/>PENDING_CHECKOUT = { productIds: [12, 13] }"]
    B --> C["结算页 Checkout.vue<br/>getCartList() 后按 productIds 过滤"]
    C --> D["checkoutCart(productIds, addressId)"]
    E["后端 cart.selected"] -. "字段存在但前端没用" .-> A
```

问题有三个：

1. **勾选不是共享状态**。同一账号换一台设备打开购物车，勾选全按默认重来；后端 `cart` 表里的 `selected` 列一直有，`PUT` 也支持，但前端没调。
2. **结算范围靠本地 `productIds` 传递**。刷新页面能靠 `sessionStorage` 恢复，但新开浏览器、换设备就没了；智能体读 `/carts/{id}` 也看不到网页上勾了哪几件。
3. **`acpCartId` 被适配层丢掉了**。后端响应里已经带 `acpCartId`，`adaptCartList` 只取了 `items / itemCount / selectedAmount`，页面拿不到 `cart_xxx` 这个编号。

### 2.3 改之后的数据流

```mermaid
flowchart LR
    A["购物车页 Cart.vue<br/>勾选 / 改量 / 删除"] -->|"PUT /buyer/cart/{productId}<br/>{ selected, skuNo }"| S["服务端 cart 表<br/>selected 落库"]
    S -->|"同步"| AC["acp_cart_item<br/>智能体 GET /carts/{cartId} 读同一批 line_items"]
    A -->|"sessionStorage 只写 { cartId }"| B["PENDING_CHECKOUT"]
    B --> C["结算页 Checkout.vue<br/>读 cartId，按服务端 selected 过滤"]
    S -->|"GET /buyer/cart"| C
    C --> D["POST /order<br/>checkoutCart(items, addressId)"]
```

改动点：

- **勾选落库**：`Cart.vue` 的 `handleCheckChange` 调 `updateCartSelected(productId, target, skuNo)`，接口在 `api/buyer.js` 里发 `PUT /buyer/cart/{productId}`，body 是 `{ selected: 0/1, skuNo? }`。请求失败把 `item.checked` 改回去并提示，避免页面显示“已选”而服务端没记住。
- **加载以服务端为准**：`loadCart` 用 `item.selected === undefined || null ? !!item.available : !!item.selected` 初始化；`adaptCartItem` 把后端的 0/1 统一转成布尔。
- **只存一个 `cartId`**：`saveCheckoutSelection({ cartId })` 只往 `sessionStorage` 写 `{ cartId }`；结算页 `readCheckoutSelection().cartId` 优先，取不到再用 `cartRes.acpCartId`。
- **结算范围由服务端决定**：`Checkout.vue` 里 `items = cartItems.filter(i => !!i.selected && i.available !== false)`，没有可结算商品就提示并退回购物车页；下单改为传 `items`（含 `productId` / `skuNo`）。
- **`cart_id` 全链路透传**：`adaptCartItem` 带 `skuNo / specJson / selected / acpCartId`；`adaptCartList` 顶层 `acpCartId: res?.acpCartId || items.find(i => i.acpCartId)?.acpCartId || ''`（后端顶层和行级两种都给，都兜住）。之前 `cartId` 是 Web 购物车行 id，和 `acpCartId` 不是一回事，代码里分开命名。

### 2.4 为什么这么改

A2-5 的验收标准是：Web 加购写入 `cart` 表，智能体 `GET /carts/{id}` 能读到同一批 `line_items`，**前端只持久化 `cart_id`**。

只把 `productIds` 放 `sessionStorage`，只能解决“刷新不丢”，服务端并不知道网页勾了哪些，智能体读到的还是整车。把勾选写进 `cart.selected` 后，智能体读到的是同一份勾选结果；跨页也不需要再带商品列表。

### 2.5 改的时候踩的坑

1. **`cart_id` 一直是空、勾选没落库**（`1b21cbf`）。适配层最初没把 `acpCartId` 和 `selected` 透传出来，页面上“只存 cart_id”实际没生效。修复后验收方式改成直接看接口返回和数据库里的数据，不再只看页面表现。
2. **多规格不传 `skuNo` 返回 40001**（`1cde167`）。李炫苇 `2542435` 把后端 Web 购物车改成按 SKU 区分，多规格商品不传 `skuNo` 会 40001；所以 `addToCart` 第三个参数、改数量、勾选、删除全部要带。
3. **删除会误删同商品其它规格**。删除改成 `DELETE /buyer/cart/{productId}?skuNo=xxx`；不传 `skuNo` 时仍删整个商品，兼容旧调用。
4. **多规格行不能网页结算**。后端 `POST /order` 目前只收 `productId`，没做按 SKU 扣库存。勾选里只要存在规格行（`specOf(item)` 非空）就拦住提示，避免按商品级价格/库存下错单。
5. **转收藏要去重**。同一商品不同规格在购物车里是多行，`ids = [...new Set(checkedList.map(item => item.productId))]`，按商品维度转收藏。

### 2.6 关键代码位置

| 位置 | 作用 |
| --- | --- |
| `frontend/src/views/buyer/Cart.vue` | `handleCheckChange`、`loadCart`、`handleCheckout`、`specOf` |
| `frontend/src/views/buyer/Checkout.vue` | `readCheckoutSelection`、按 `selected` 过滤、展示 `acpCartId` |
| `frontend/src/utils/cartSession.js` | `read / save / clearCheckoutSelection`，只读写 `cartId` |
| `frontend/src/api/buyer.js` | `adaptCartItem`、`adaptCartList`、`addToCart / updateCartQuantity / updateCartSelected / removeCartItem`、`checkoutCart` |

---

## 3. 协议字段适配

### 3.1 两套 totals 分开写

购物车和结算页的合计结构不同，没有合并成一个通用渲染器：

| 来源 | 结构 | 前端函数 | 输出 |
| --- | --- | --- | --- |
| ACP Cart | `{ type, amount }`，如 `{ type: 'subtotal', amount: 8900 }` | `normalizeCartTotals`（`utils/acp.js`） | `{ type, label, amount, amountText }` |
| ACP Checkout | `{ label, amount }`，如 `{ label: 'subtotal', amount: 8900 }` | `normalizeCheckoutTotals`（`utils/acp.js`） | `{ label, labelText, amount, amountText }` |

分开写的原因：哪边以后改字段，另一边不会一起变空。

### 3.2 金额单位

协议里金额一律整数分。`formatCents(129900)` → `1299.00`（不带符号），`formatCentsMoney(129900)` → `¥1299.00`。订单列表、详情里展示的金额都走这两个函数，不自己 `/100`。

### 3.3 判断是不是智能体订单

`isAgentOrder(order)` 在 `utils/acp.js`：

- 先看 `checkoutSessionId / checkout_session_id`，有值就是 Agent 单（最可靠）；
- 没有再兜底看 `source / orderSource` 是否等于 `AGENT` 或 `ACP`（忽略大小写）。

展示上：订单列表在订单号旁标「Agent 生成」（`orderSourceText`），详情页显示订单来源和结算会话。

---

## 4. 智能体订单回到 Web

智能体通过 ACP `complete` 下的单，和网页订单在同一张表，但字段和状态跟网页自己下的单不完全一样，买家端做了三处兼容：

| 兼容点 | 原来 | 现在 |
| --- | --- | --- |
| 待支付判断 | 网页只认状态 15 才出「去支付」 | `isAwaitingPayment` 在 `constants/orderStatus.js` 里把 10 和 15 都算待支付，订单列表和详情统一用它 |
| 倒计时 | 写死从 15 分钟开始倒 | 只按后端返回的 `expireAt` 渲染，没有这个字段就不显示，不会停在 `00:00:00` |
| 详情链接 | 智能体返回的 `permalink_url` 是 `https://<host>/orders/<orderNo>`，前端没有这个路由 | 新增 `/orders/:orderNo` 重定向到 `/buyer/orders/:orderNo`，保留 query；未登录先跳登录，登录后回原地址 |

---

## 5. SKU 拆分后的买家端适配

背景：SKU 表、`P-{productId}-{规格码}` 编码规则和卖家端的规格录入是后端杜美芳和卖家端陈泽英做的；买家端是后端接口变了之后的联动（`2542435` → `1cde167`）。改完之后的规则：

- 购物车一行由 `productId + skuNo` 确定，多规格不传 `skuNo` 后端返回 40001，单规格不传由后端自动选唯一 SKU。
- `addToCart(productId, quantity, skuNo)` 第三参就是 `skuNo`；改数量、勾选同样带 `skuNo`；删除用 `?skuNo=`。
- `GoodsDetail.vue`：后端返回 `skus` 时展示规格选项，价格和库存跟着选中规格变；没选规格时加购按钮置灰，不发无效请求。
- `utils/pendingCart.js`：未登录时加购的临时记录也存 `productId + skuNo`，登录后按规格回填。
- 购物车行展示规格文案 `formatSpec(item.specJson)`（单规格为空）。
- 多规格行在网页勾选结算时会被拦住，提示取消勾选或改用智能体结算。

---

## 6. 验收对照

| 编号 | 验收标准 | 实现落点 |
| --- | --- | --- |
| A2-5 | Web 加购写入 `cart` 表，智能体 `GET /carts/{id}` 能读到同一批 `line_items`；前端只持久化 `cart_id` | 勾选落库 `PUT /buyer/cart/{productId}`；`adaptCartList` 透传 `acpCartId`；`sessionStorage` 只写 `{ cartId }`；结算页展示 `cart_xxx` 编号 |
| A3-7 | 智能体订单落库（文档写 `10 PENDING`，后端实际落 15 待支付时同样要走通），出现在 Web 订单列表，`permalink_url` 可打开详情并跳到支付 | `isAwaitingPayment` 兼容 10 / 15；`isAgentOrder` 标「Agent 生成」；`/orders/:orderNo` 重定向到买家详情；倒计时看 `expireAt` |

---

## 7. 怎么演示 / 自测

本地没有对话式的自动下单入口，演示“智能体下单”是模拟 ACP 协议调三个接口（Mock 副本里可直接演示）：

1. `GET /carts/{cart_id}`：读网页加购后的购物车，核对和网页是同一批 `line_items`；
2. `POST /checkout_sessions`：`Idempotency-Key` 幂等键，`buyer.id` 填真实登录账号，`line_items[].id` 填 SKU 编码（如 `P-1`、`P-13-BK`）；
3. `POST /checkout_sessions/cs_xxx/complete`：返回 `order`，带 `permalink_url`（指向 5173 前端域名）。

之后打开网页订单列表就能看到这笔「Agent 生成」的单，点进去能付款。

---

## 8. 遗留与上线前注意

- **多规格网页结算未开放**：后端 `POST /order` 只收 `productId`，按 SKU 扣库存要后端后续补；现在前端是拦截提示，不影响单规格、也不影响智能体结算。
- **上线前图片地址**：`GoodsList.vue`、`GoodsDetail.vue`、`Cart.vue`、`Favorites.vue` 里还有 `http://localhost:8080` 拼图片地址，HTTPS 下会被浏览器当成混合内容拦掉，部署前要改相对路径。
- **问答卡片价格库存口径**：`AgentChatService` 召回读 `product` 表（SPU 层），多规格拆 SKU 后 A4-2 的“与 feed 一致”需后端确认，不在买家端范围。
- **部署与接入平台**：服务器、域名备案、HTTPS、`/.well-known/acp.json` 公网可达由 A / B 角色负责，不在这轮前端改动内。

---

## 9. 文件清单（买家前端）

| 文件 | 改动 |
| --- | --- |
| `frontend/src/api/buyer.js` | 适配 `skuNo / specJson / selected / acpCartId`；新增 `updateCartSelected`；购物车接口带 `skuNo` |
| `frontend/src/utils/acp.js`（新增） | totals 归一化、`isAgentOrder`、`permalinkPath`、金额分转元导出 |
| `frontend/src/utils/cartSession.js`（新增） | 结算上下文只读写 `cartId` |
| `frontend/src/utils/format.js` | `formatCents` / `formatCentsMoney` / `formatSpec` |
| `frontend/src/utils/pendingCart.js` | 未登录临时加购记 `skuNo` |
| `frontend/src/constants/orderStatus.js` | `isAwaitingPayment` 兼容 10 和 15 |
| `frontend/src/router/buyer.js` | `/orders/:orderNo` 重定向到 `/buyer/orders/:orderNo` |
| `frontend/src/views/buyer/Cart.vue` | 勾选落库、按服务端 `selected` 初始化、只存 `acpCartId`、多规格参数与结算拦截 |
| `frontend/src/views/buyer/Checkout.vue` | 读 `acpCartId`、按 `selected` 过滤、展示购物车编号 |
| `frontend/src/views/buyer/OrderDetail.vue` | Agent 标记、来源/结算会话、倒计时 `expireAt`、10/15 待支付 |
| `frontend/src/views/buyer/MyOrders.vue` | 列表「Agent 生成」标记 |
| `frontend/src/views/buyer/GoodsDetail.vue` | 规格选择、价格库存联动、加购带 `skuNo` |
| `frontend/src/views/buyer/Login.vue` | 登录后按规格回填未登录加购 |
