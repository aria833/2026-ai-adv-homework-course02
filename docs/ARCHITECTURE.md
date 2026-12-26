# 架構與資料流

系統有兩條入口。瀏覽器先 GET 頁面，Express 用 EJS 產生含 Vue 指令的 HTML。頁面腳本掛載後再向同源 API 取資料。API 客戶端可略過模板，直接走相同的 Express Router。一般 Router 直接執行同步 SQL。付款 Router 與背景排程共用查款服務，由本機主動向綠界發出 HTTPS 請求。

## 啟動與請求順序

1. npm start 先呼叫 Tailwind CLI。dev:server 略過建置。server.js 首先 require('./app')，因此後面的 PORT 讀取可看到 dotenv 設定。
2. app.js 第一行載入 dotenv。載入 src/database.js 時以該檔案的 __dirname 定位上一層 database.sqlite，打開連線，設 journal_mode=WAL 與 foreign_keys=ON，執行建表與種子程序後匯出 db。路由共用該 CommonJS 模組實例。不同程序仍可能開到同一個檔案。
3. 建表使用 IF NOT EXISTS。先按 Email 查管理員，缺少才建立名為 Admin 的 admin。商品筆數為零才在一筆 transaction 內批次寫入八個 UUID 商品。兩段 seed 沒有共同交易。刪空商品後下次初始化會重新補入，新 ID 與之前不同。
4. Express 設 EJS 和 views 絕對路徑。express.static 優先從 public 回應，命中即結束。其後是 cors、express.json()、express.urlencoded({ extended: false })、sessionMiddleware。表單值一般為字串，管理商品的整數驗證需注意這個差異。
5. 掛載下表 API，再掛根頁面 Router。無匹配時 req.path.startsWith('/api') 回 JSON 404，其餘產生 pages/404 和前台版型。最後掛四參數 errorHandler。已進入整組授權的 Router 時，未授權的未知子路徑也可能先得到 401 或 403。
6. app.js 匯出 app。server.js 僅在 require.main === module 時檢查 JWT_SECRET，缺少時輸出 Fatal 並以 1 結束，否則先檢查綠界測試設定、啟動補查，再監聽 PORT 或 3001。此檢查晚於建庫。測試直接 require app 會跳過檢查，仍需密鑰才能簽發 JWT。

## 檔案地圖

下列為應用、測試及文件檔案。node_modules 是安裝產物，.codex 是本機工具設定，均不參與業務路由。

|根目錄檔案|用途與變更影響|
|---|---|
|package.json|六個 scripts、相依範圍與原生安裝腳本設定|
|package-lock.json|npm ci 的確切版本、平台依賴及校驗資訊|
|.env.example / .env|前者為設定樣本，後者由 dotenv 讀取，勿提交本機值|
|.gitignore|略過資料庫、伴隨檔、環境檔、產出 CSS、依賴與測試覆蓋率等，保留範例|
|app.js / server.js|前者組裝並匯出 Express，後者管理直接啟動與監聽|
|swagger-config.js|規格標題、版本、固定 localhost:3001、bearerAuth 與 sessionId 定義、掃描路徑|
|generate-openapi.js / openapi.json|前者同步產出後者，路徑相對於執行目錄，JSON 可重新產生|
|vitest.config.js|全域測試 API、停用跨檔平行、順序設定與 hook 逾時|
|database.sqlite / database.sqlite-wal / database.sqlite-shm|主檔、尚待 checkpoint 的寫入記錄、共享索引。運作中只複製主檔可能漏資料|
|AGENTS.md / CLAUDE.md|前者維護共用協作規則與文件索引，後者供 Claude Code 引用前者。詳細規範集中於 docs/DEVELOPMENT.md|
|docs/README.md、ARCHITECTURE.md、DEVELOPMENT.md|依序提供啟動、系統設計及開發流程|
|docs/FEATURES.md、TESTING.md、CHANGELOG.md|依序記錄外部行為、驗證方法與變動依據|
|docs/plans/、docs/plans/archive/.gitkeep|進行中計畫置於前者，後者讓空歸檔目錄能保留在版本控制中|

### REST API 掛載表

下表檔案均在 src/routes/。路徑相對於前綴，根操作直接使用前綴。欄位和成功狀態見 [功能契約](FEATURES.md)。

|前綴|檔案|認證|操作與說明|
|---|---|---|---|
|/api/auth|authRoutes.js|公開，profile 需 JWT|POST /register、POST /login 簽發 token，GET /profile 重讀使用者|
|/api/admin/products|adminProductRoutes.js|全組 JWT → admin|GET / 分頁、POST / 建立、PUT /:id 部分更新、DELETE /:id 檢查待付訂單|
|/api/admin/orders|adminOrderRoutes.js|全組 JWT → admin|GET / 全站狀態篩選、GET /:id 補買家、明細及付款交易摘要|
|/api/products|productRoutes.js|公開|GET / 分頁、GET /:id 單品|
|/api/cart|cartRoutes.js|每個操作套用 dualAuth|GET / 即時價格及運費、POST / 加量、PATCH /:itemId 設量、DELETE /:itemId 移除|
|/api/orders|orderRoutes.js|全組 JWT，限定本人|POST / 結帳、GET / 列表、GET /:id 詳情|
|/api/orders|paymentRoutes.js|JWT 本人|POST /:id/payment 建立交易並回傳簽章表單、POST /:id/payment/verify 查款|


src/database.js 是唯一建表、種子與連線入口。src/middleware/ 下四個檔案分別為 sessionMiddleware.js（轉存標頭）、authMiddleware.js（驗 JWT 和帳戶）、adminMiddleware.js（核對角色）、errorHandler.js（未處理錯誤轉 JSON）。購物車的 dualAuth 與 getOwnerCondition 在 cartRoutes.js 內，變更驗證策略須檢查兩份 JWT 程式。

### 模板、資源及頁面對應

renderFront 或 renderAdmin 先渲染內容，再將 body 與 locals 傳給 layout。layout 用 <%- body %> 插入已渲染內容。頁面動態屬性使用 EJS 跳脫輸出，資料則由 Vue 綁定。管理頁 currentPath 用於標示作用中的側欄項目。

|檔案|職責及依賴|
|---|---|
|views/layouts/front.ejs|組合前台共用區、Vue、Auth、apiFetch、Notification、header-init 和選定的 pageScript|
|views/layouts/admin.ejs|組合管理導覽與側欄，載入共用腳本，在 DOMContentLoaded 檢查管理員及填入名稱|
|views/partials/head.ejs|頁面 title、viewport、Google Fonts、/css/output.css|
|views/partials/header.ejs|前台品牌、商品連結、cart-badge、orders-link、auth-nav|
|views/partials/admin-header.ejs|返回前台、admin-username、登出|
|views/partials/admin-sidebar.ejs|依 currentPath 切換兩個後台連結的樣式|
|views/partials/footer.ejs|兩套版型共用的品牌頁尾|
|views/partials/notification.ejs|提供 notification-toast DOM 節點|
|public/js/auth.js|localStorage 的 token、帳戶、訪客識別碼，登入登出、頁面守衛、請求標頭|
|public/js/api.js|合併 JSON、Auth、自訂標頭，呼叫 fetch，處理 401 與其他非成功回應|
|public/js/header-init.js|DOMContentLoaded 時填入登入區、切換訂單連結、非同步抓購物車品項數|
|public/js/notification.js|以 textContent 顯示 success、error、warning、info，約三秒後淡出|
|public/css/input.css|Tailwind 匯入、品牌色與 body 字型背景|
|public/css/output.css|CLI 產出，head 唯一載入的本機樣式表|
|public/stylesheets/style.css|舊版 body 與連結樣式，現有版型未引用|

### 頁面路由表

pageRoutes.js 掛載於 /，九個 GET 均可取得 HTML。會員與管理頁由瀏覽器檢查登入，資料授權在 API 執行。付款返回沿用訂單詳情頁，沒有新增通知頁面。

|GET 頁面|views/pages/ 內容模板|public/js/pages/ 腳本|傳遞資料及行為|
|---|---|---|---|
|/|index.ejs|index.js|主打花禮及當頁商品共用清單，分頁與加購|
|/products/:id|product-detail.ejs|product-detail.js|productId → data-product-id → 讀單品與選量|
|/cart|cart.ejs|cart.js|即時小計、數量、移除確認、結帳導向|
|/checkout|checkout.ejs|checkout.js|會員檢查、購物車摘要、送單後由 public/js/api.js 的 startPayment 動態建立表單並 POST 至綠界|
|/login|login.ejs|login.js|切換登入註冊，成功後讀 redirect|
|/orders|orders.ejs|orders.js|會員訂單時間、金額及狀態卡片|
|/orders/:id|order-detail.ejs|order-detail.js|orderId → dataset。待付款且已有交易時，?verify=1 觸發一次查款並移除查詢參數|
|/admin/products|admin/products.ejs|admin-products.js|分頁表格、建立及編輯共用彈窗、刪除確認|
|/admin/orders|admin/orders.ejs|admin-orders.js|監看篩選值、分頁清單及含運費、付款時間與交易編號的詳情彈窗|
|其餘非 API 路徑|404.ejs|無|app.js 傳空 pageScript，保留前台共用腳本|

tests/setup.js 提供 app、request 與身分建立函式。tests/auth.test.js 驗證帳戶，products.test.js 驗證公開查詢，cart.test.js 驗證兩種所有人，orders.test.js 驗證結帳和本人查單，adminProducts.test.js 驗證商品維護，adminOrders.test.js 驗證跨會員查單。詳見 [測試依賴](TESTING.md)。

## 身分、授權與回應

- JWT 由註冊、登入用 JWT_SECRET 簽署。payload 為 userId、email、role，jsonwebtoken 預設附 iat，expiresIn 為 7d 產生 exp，預設簽章 HS256，驗證限制 algorithms 為 ['HS256']。沒有 refresh、撤銷清單、issuer 或 audience 設定。
- authMiddleware 需大小寫相符的 Authorization 前綴 `Bearer `，以空格分割取第二段。驗證通過再 SELECT id 確認帳戶存在，將三個 claim 放入 req.user。帳戶刪除會使 token 失效，但角色變更沒有重新讀取，既有 token 的角色可能和 profile 不同。
- adminMiddleware 只接受 req.user.role 等於 admin，否則 403。前端 requireAdmin 只讀本機資料，不能取代後端授權。本人訂單用 id 和 user_id 一起查，無權取得的訂單與不存在都回 404。
- sessionMiddleware 只把非空 X-Session-Id 放到 req.sessionId，無伺服器 session 表、簽名或期限。dualAuth 優先走 Bearer，驗證錯誤或帳戶不存在即 401。未匹配此前綴才接受 session。getOwnerCondition 從固定 user_id、session_id 選一個欄名，值透過 SQL 參數綁定。
- 瀏覽器的 flower_token、flower_user、flower_session_id 分別存 JWT、序列化帳戶與首次生成的 UUID。登出清前兩者並回首頁。apiFetch 遇 401 同樣清前兩者並轉 /login，直接 return。其他錯誤解析 JSON 後丟出 { status, data }，其中 data 是整個回應。

成功讀取空車的 HTTP 200 範例

```json
{"data":{"items":[],"total":0,"shipping_fee":0},"error":null,"message":"成功"}
```

庫存不足的 HTTP 400 範例

```json
{"data":null,"error":"STOCK_INSUFFICIENT","message":"庫存不足"}
```

刪除成功也會有 data:null，應判斷 HTTP 狀態與 error。對未捕捉例外，errorHandler 記錄 err.message，狀態依 err.status、err.statusCode、500 取值，代碼固定 INTERNAL_ERROR。500 使用「伺服器內部錯誤」，其他狀態若 isOperational 才採原訊息，否則從 400、401、403、404、409、422、429 的安全訊息或通用訊息選取。JSON 語法錯誤可得到 400 INTERNAL_ERROR。頁面第一段渲染 callback 出錯會直接 send(err.message) 並回 500，與 API 格式不同。

## SQLite schema

以下依 src/database.js 的 DDL 列出宣告。PK 表示 PRIMARY KEY，未宣告 NOT NULL 的普通欄位可為 NULL。所有 id 由程式產生 UUID v4，時間預設為 SQLite UTC 文字，沒有時區後綴。外鍵沒有設定級聯刪除。

### users

|欄位|型別|約束與預設|意義|
|---|---|---|---|
|id|TEXT|PRIMARY KEY|帳戶識別|
|email|TEXT|UNIQUE NOT NULL|登入查找鍵，未正規化|
|password_hash|TEXT|NOT NULL|bcrypt 雜湊，不回傳|
|name|TEXT|NOT NULL|顯示名稱|
|role|TEXT|NOT NULL DEFAULT 'user' CHECK(role IN ('user', 'admin'))|簽入 JWT 的角色|
|created_at|TEXT|NOT NULL DEFAULT (datetime('now'))|註冊時間|

### products

|欄位|型別|約束與預設|意義|
|---|---|---|---|
|id|TEXT|PRIMARY KEY|商品識別|
|name|TEXT|NOT NULL|商品及快照名稱來源|
|description|TEXT|可空|可省略的商品介紹|
|price|INTEGER|NOT NULL CHECK(price > 0)|新台幣單價|
|stock|INTEGER|NOT NULL DEFAULT 0 CHECK(stock >= 0)|可售數量|
|image_url|TEXT|可空|可省略的圖片網址|
|created_at|TEXT|NOT NULL DEFAULT (datetime('now'))|列表排序鍵|
|updated_at|TEXT|NOT NULL DEFAULT (datetime('now'))|後台 PUT 時重設|

### cart_items

|欄位|型別|約束與預設|意義|
|---|---|---|---|
|id|TEXT|PRIMARY KEY|購物車項目識別|
|session_id|TEXT|可空|訪客所有人|
|user_id|TEXT|FOREIGN KEY (user_id) REFERENCES users(id)|會員所有人|
|product_id|TEXT|NOT NULL FOREIGN KEY (product_id) REFERENCES products(id)|即時價格與庫存來源|
|quantity|INTEGER|NOT NULL DEFAULT 1 CHECK(quantity > 0)|購買件數|

### orders

|欄位|型別|約束與預設|意義|
|---|---|---|---|
|id|TEXT|PRIMARY KEY|訂單路徑識別|
|order_no|TEXT|UNIQUE NOT NULL|顯示用單號|
|user_id|TEXT|NOT NULL FOREIGN KEY (user_id) REFERENCES users(id)|購買帳戶|
|recipient_name|TEXT|NOT NULL|收件人，可能不同於買家|
|recipient_email|TEXT|NOT NULL|收件信箱|
|recipient_address|TEXT|NOT NULL|配送地址|
|total_amount|INTEGER|NOT NULL|含運總額|
|shipping_fee|INTEGER|NOT NULL DEFAULT 0|運費|
|paid_at|TEXT|可空|已驗證的 UTC 付款時間|
|status|TEXT|NOT NULL DEFAULT 'pending' CHECK(status IN ('pending', 'paid', 'failed'))|付款狀態|
|created_at|TEXT|NOT NULL DEFAULT (datetime('now'))|列表排序鍵|

### order_items

|欄位|型別|約束與預設|意義|
|---|---|---|---|
|id|TEXT|PRIMARY KEY|明細識別|
|order_id|TEXT|NOT NULL FOREIGN KEY (order_id) REFERENCES orders(id)|所屬訂單|
|product_id|TEXT|NOT NULL|原始商品 ID，無商品外鍵|
|product_name|TEXT|NOT NULL|下單時名稱|
|product_price|INTEGER|NOT NULL|下單時單價|
|quantity|INTEGER|NOT NULL|成交件數|

### 關聯及交易邊界

users 一對多 orders，一張 orders 對多筆 order_items。cart_items 指向 products 並可指向 users。資料表沒有強制兩個所有人欄位恰好填一個，也沒有「所有人＋商品」唯一鍵。累加由 Router 先查再寫。直接匯入資料若產生重複列，結帳會逐列檢查及扣減。

1. GET 購物車 JOIN products，改價會改變車內小計。加入商品不保留庫存。結帳重新 JOIN 會員車，檢查空車和每列庫存，以現價計算商品小計並加上運費並產生訂單識別。這些讀取和檢查在交易外。
2. db.transaction 同步插入 orders，再逐列插入 order_items、執行 stock = stock - quantity，最後刪除該 user_id 的所有車項。例外會回滾這些寫入。庫存 CHECK 是最後一道約束，沒有跨程序鎖住先前的讀取，約束例外可能走 500。
3. 提交後重新查詢回應欄位。後續商品改名或刪除不會重寫快照。刪商品時 pending 由應用層阻擋，購物車引用由外鍵阻擋。扣庫存 SQL 不更新 updated_at。

## 綠界交易與背景查詢

src/utils/shipping.js 計算運費。src/services/ecpayService.js 建立測試表單及查詢，src/utils/ecpayCheckMacValue.js 執行 SHA256 驗簽。送出 AioCheckOut/V5 後，ClientBackURL 導回本機。ReturnURL 僅為必填占位，沒有通知端點。paymentVerificationService.js 在 server.js 啟動後每 15 秒掃描一筆到期交易。首次返回可即查，後續間隔 10 分鐘，最多自動查至總次數 7，仍可手動查詢。HTTP 403 暫停 30 分鐘。查詢在交易外，核對後在同一交易更新付款與訂單，無庫存寫入。

### 查款與資料一致性

訂單建立和付款表單建立是兩次請求。舊資料庫以 PRAGMA table_info 檢查 orders 後補欄，歷史運費預設 0，paid_at 可空，不回填綠界交易。訂單對交易為一對零或一。建立交易時即記錄含運金額與下次查詢時間，即使瀏覽器未送出表單也可能已有本機交易。

每次查款先用條件 UPDATE 取得查詢資格、遞增 check_count，再呼叫綠界。即使逾時也會計次。排程時間寫入 SQLite，重啟後可以續查。程序內的進行中集合及 403 暫停時間不跨程序保存。交易狀態更新失敗時回滾訂單及交易結果，先前記錄的查詢次數仍保留。

### payment_transactions

|欄位|型別與約束|意義|
|---|---|---|
|id|TEXT PRIMARY KEY|UUID|
|order_id|TEXT UNIQUE NOT NULL REFERENCES orders(id)|一單一筆|
|merchant_trade_no|TEXT UNIQUE NOT NULL|20 位英數交易識別|
|ecpay_trade_no|TEXT UNIQUE 可空|綠界交易編號|
|trade_date|TEXT NOT NULL|台灣時間|
|amount|INTEGER NOT NULL CHECK > 0|含運快照|
|status|TEXT NOT NULL DEFAULT pending|限定 pending、paid、failed|
|payment_type|TEXT 可空|綠界付款方式|
|trade_status|TEXT 可空|綠界交易狀態碼|
|last_checked_at|INTEGER 可空|上次取得查款資格的 Unix 毫秒時間|
|next_check_at|INTEGER NOT NULL|下次到期時間（毫秒），與 status 組成 due_payments 索引|
|check_count|INTEGER NOT NULL DEFAULT 0|含失敗的查詢次數|
|created_at|TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP|建立時間|
|updated_at|TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP|查詢及寫入結果時更新|
