# 功能清單與 API 行為

「✅ 完成」表示有可追溯的執行路徑。測試是否覆蓋各分支另見 [測試指南](TESTING.md)。以下 HTTP 路徑均從網站根目錄計算，body 範例使用 JSON。除明列參數外，這些操作不需額外 query 或 body 欄位。

|功能區|狀態|使用者可見的邊界|
|---|---|---|
|註冊、登入、個人資料|✅ 完成|登出只清本機身分，沒有刷新或遠端撤銷 token|
|首頁、主打花禮、單品|✅ 完成|主打花禮連到當頁粉色玫瑰花束，沒有時連到花禮清單，無熱門排行、搜尋或分類 API|
|訪客及會員購物車|✅ 完成，分開保存|沒有登入合併、保留庫存或訪客結帳|
|會員結帳與查單|✅ 完成|建單即扣庫存，金額含運|
|綠界 AIO 信用卡付款|✅ 完成（staging）|信用卡測試，沒有重付、取消、退款或補庫存|
|主動查款及背景補查|✅ 完成|會員可手動查款，伺服器運行中會自動補查到期交易|
|後台商品|✅ 完成|可增改刪，刪除受訂單與購物車引用限制|
|後台訂單|✅ 完成（唯讀查詢）|沒有管理員改狀態、出貨或代付款功能|
|訂閱、評價、配送|僅商品或頁面文案|沒有週期排程、評論寫入或物流串接|

## 共用契約

成功預設 200，建立帳號、商品、訂單為 201。以下回傳值指 JSON 中的 data。失敗一般為 data:null、error 字串和中文 message。請依 error 分支，避免綁定提示文字。所有受保護操作在業務驗證之前先檢查身分。

|HTTP / error|觸發情境|
|---|---|
|400 VALIDATION_ERROR|缺欄位、格式錯誤、數量不合法|
|400 STOCK_INSUFFICIENT|新增或改量超過可售數量、下單時庫存已變|
|400 CART_EMPTY|會員沒有可結帳的品項|
|409 INVALID_STATUS|已有交易或訂單非 pending 時請求建立付款|
|409 NO_PAYMENT|尚無交易紀錄就請求查款|
|502 VERIFY_FAILED|查詢、驗簽或寫入結果失敗，保留先前狀態|
|401 UNAUTHORIZED|需要 JWT 卻缺少或失效、帳戶已移除、登入憑證錯誤、購物車沒有可用身分|
|403 FORBIDDEN|一般會員呼叫管理 API|
|404 NOT_FOUND|路徑、商品、車項或訂單不存在，亦涵蓋他人的車項與個人訂單|
|409 CONFLICT|重複註冊或刪除待付款訂單中的商品|
|依例外狀態 / INTERNAL_ERROR|例如 JSON 無法解析為 400，未捕捉 SQLite 約束錯誤通常為 500|

### 分頁規則

公開商品、管理商品與管理訂單列表都先 parseInt。page 缺省、解析失敗或為 0 時取 1，負值下限 1。limit 缺省、解析失敗或為 0 時取 10，其他值夾在 1 到 100。例 `?page=-2&limit=0` 得 1、10，`?page=2&limit=150` 得 2、100。字串有數字前綴可能被部分解析。

列表依 created_at DESC 排序，同秒沒有第二排序鍵。offset 等於 (page − 1) × limit。pagination 包含 total、page、limit、totalPages，總頁數為 total / limit 向上取整。空集合總頁數為 0，超頁保留請求頁碼並回空陣列。會員訂單不套用此規則。

## 1. 帳戶與導覽

|操作|必要輸入|成功資料|
|---|---|---|
|POST /api/auth/register|email、password、name|201，user 與 token|
|POST /api/auth/login|email、password|200，user 與 token|
|GET /api/auth/profile|Bearer JWT|200，id、email、name、role、created_at|

註冊依序檢查三欄是否有值、Email 是否符合 `^[^\s@]+@[^\s@]+\.[^\s@]+$`、密碼長度是否至少 6。失敗回 400 VALIDATION_ERROR。按原 Email 查重，已存在回 409 CONFLICT。未做統一小寫或 trim。以 bcrypt.hashSync 成本參數 10 寫入，角色固定 user，即使 body 額外提供 role 也不授權。登入缺欄位為 400，找不到帳戶與密碼比對失敗共用 401 UNAUTHORIZED。

兩個 POST 回傳的 user 只有 id、email、name、role。JWT 有效七天。profile 重新讀取資料表，找不到資料的 handler 有 404 分支，但通常已被驗證中介層以 401 擋下。管理員也可使用個人功能。

/login 兩個頁籤切換時清除表單錯誤。送出期間鎖按鈕。成功保存 token 和 user，使用 redirect 查詢值，缺少則回首頁。現行程式直接指定該值，沒有站內路徑檢查。requireAuth 只保留 pathname。apiFetch 對所有 401 都清除登入並導向 /login，包含密碼錯誤，原始錯誤內容不會循一般 throw 流程交給表單。登出不清訪客 ID。

## 2. 公開商品

GET /api/products 接受選填 page、limit，回 { products, pagination }。GET /api/products/:id 以商品 UUID 取一列，無資料回 404 NOT_FOUND。兩者回傳商品欄位 id、name、description、price、stock、image_url、created_at、updated_at。無庫存的商品仍出現在清單。description、image_url 可為 null。

首頁每次取 9 件，主視覺依當頁是否有粉色玫瑰花束切換連結。點卡片到詳情，點加購會阻止事件冒泡並送 1 件。詳情從 1 開始選量，加減受目前庫存和下限 1 控制。兩頁於售完或請求期間停用加購。伺服器還會加上車內已有數量檢查。首頁請求失敗可重新載入，詳情載入失敗顯示找不到商品，因此應從 Network 分辨資料缺失和連線失敗。

## 3. 購物車

### 所有人判定

|Authorization|X-Session-Id|實際結果|
|---|---|---|
|有效 Bearer 且會員存在|任意或缺少|只查 user_id|
|符合 Bearer 前綴但無效、過期或會員不存在|即使有值|401，不讀訪客車|
|未帶或前綴未匹配|非空|只查 session_id|
|未帶或前綴未匹配|缺少|401|

前端對每次 apiFetch 帶訪客 ID，有 token 時再帶 JWT。登入後原訪客車仍留在資料庫，登出後同一瀏覽器可再次看到。若訪客點結帳，先導向 /login?redirect=/checkout，登入後會員車為空就會被送回 /cart。服務端沒有用 Email 或瀏覽器識別碼搬移品項。

|操作|body|成功結果|
|---|---|---|
|GET /api/cart|無|{ items, total, shipping_fee }，空車仍 200，兩個金額均為 0|
|POST /api/cart|必填 productId，執行時 quantity 選填，預設 1|200，{ id, product_id, quantity }|
|PATCH /api/cart/:itemId|必填 quantity|200，同上，quantity 是改後總數|
|DELETE /api/cart/:itemId|無|200，data 為 null|

GET 的 items 每列含 id、product_id、quantity 及 product 物件，後者含 name、price、stock、image_url。total 為各列現價乘數量加總，不含 shipping_fee。非空小計低於 NT$500 時運費為 NT$150，其他情況為 0。itemId 是車項 id，不能傳商品 id。未指定列順序。

POST 先檢查 productId 和數量，再找商品，缺商品回 404。以所有人與商品查舊列。假設庫存 4，已有 2，POST 2 會保留同一 id 並更新為 4，再 POST 1 回 400 STOCK_INSUFFICIENT，原值仍為 4。PATCH 1 則直接改為 1。兩者均先 parseInt，像 "2.9" 會取 2，解析失敗或小於 1 回 400 VALIDATION_ERROR。省略 quantity 的預設只用於 POST，明傳 null 仍失敗。OpenAPI 把 POST quantity 列為 required，跨工具呼叫建議明傳。

PATCH 先驗數量再查所有人，DELETE 也先查所屬項目。找不到或跨所有人回 404。PATCH 超庫存回 400，不能用 0 刪除。購物車頁 DELETE 前需確認，成功後前端移除列。頁首初始徽章取 items.length，首頁與詳情每次加購成功只加 1，重複加同品或刪除後可能與實際品項數不同。

## 4. 結帳及會員訂單

POST /api/orders 需要 JWT，下列三個欄位全部必填，沒有選填金額、明細或使用者欄位。

```json
{"recipientName":"王小花","recipientEmail":"flower@example.com","recipientAddress":"台北市示範路 1 號"}
```

1. 前端對姓名、地址檢查 trim 後非空，後端檢查有值與 Email 格式，失敗為 400 VALIDATION_ERROR。結帳頁載入會員車失敗或為空會回 /cart。
2. 依 token 取得 user_id，查詢整車與現有商品。無品項回 400 CART_EMPTY。逐列比庫存，不足回 400 STOCK_INSUFFICIENT，訊息列出缺貨名稱，尚未寫入訂單。
3. 以現價計算 total_amount。假設單價 200、數量 2，購物車與結帳模板顯示 400 + 150 = 550，API 及訂單詳情為 550。小計達 500 時畫面免運。shipping_fee 保存運費。
4. 產生 UUID 與 `ORD-YYYYMMDD-XXXXX`，日期取 UTC，尾碼取另一 UUID 前五碼大寫。order_no 唯一，碰撞沒有自動重試。交易內新增 pending 主檔、逐筆寫入名稱與價格快照並扣庫存、清空會員車。任一寫入拋錯則一起回滾。先前的查車與試算在交易外。
5. 提交後回 201，含 id、order_no、total_amount、shipping_fee、status、created_at、items。此處每個 item 只含 product_name、product_price、quantity。頁面以 id 取得綠界表單並送出。

GET /api/orders 回 { orders }，全量按建立時間倒序，列僅含 id、order_no、total_amount、status、created_at。GET /api/orders/:id 需要訂單 UUID，回完整 orders 欄位、payment_started 及 items 全列，包含明細 id、order_id、product_id。不存在與非本人的訂單都回 404。列表前端若抓取失敗也顯示空狀態，詳情失敗則顯示通知。

## 5. 綠界 AIO 信用卡測試

以下 POST 均需本人 JWT，不接受前端指定金額或付款結果。未登入 401，非本人或不存在 404。兩個端點都以訂單 UUID 作為 :id，不需 query 或 body。原 PATCH /api/orders/:id/pay 已移除。

- POST /api/orders/:id/payment 僅無交易的 pending 訂單可用，否則回 409 INVALID_STATUS。回 action、method、params，瀏覽器用表單 POST 至測試站。GET 訂單詳情的 payment_started 表示已發表單，無法重新建第二筆。若中途關閉且未送達綠界，需人工核對，無自動重付。
- POST /api/orders/:id/payment/verify 回 status、total_amount、paid_at。無交易回 409 NO_PAYMENT，驗證或網路異常回 502 VERIFY_FAILED，保留原狀。返回頁 verify=1 只觸發查詢，不代表付款成功。限流期間回既有狀態。
- 已驗證 TradeStatus 1 更新 paid，10200095 更新 failed，其他保持 pending。失敗不回補庫存。後台詳情另含 payment 交易編號和付款方式。

### 從送單到返回商店

結帳頁建單成功後先將瀏覽器歷史位置換成訂單詳情，再要求付款表單。取得表單失敗時回到詳情，不重送整張訂單。尚無交易時按「前往綠界付款」可建立表單。payment_started 為 true 僅代表本機已有交易紀錄，無法據此判定綠界是否收到表單。

返回 /orders/:id 時，verify 預設缺省。只有值為 1、訂單仍待付款且已有交易時，頁面才移除該參數並自動查款。一般重整只讀取本機狀態。使用者也能按「查詢付款狀態」。已付款或失敗的訂單再次查款只讀取保存結果。

### 如何解讀查款回應

HTTP 200 表示取得目前狀態。後端拒絕重複欄位、簽章錯誤、特店、交易編號或金額不符的回應。已付款另需信用卡付款方式、綠界交易編號及可解析的付款時間。服務逾時上限為 10 秒。遇到 502 時先保留訂單，稍後查詢，避免重複下單。

第一次手動或返回查詢可以立即執行。若未返回，首次排程在建立交易 10 分鐘後到期。後續查詢至少相隔 10 分鐘，同筆查詢進行中或冷卻期間只回本機狀態。自動排程只選 check_count 小於 7 的待付款交易，手動與失敗查詢也會計次。達上限後仍可在冷卻結束後手動查詢。

## 6. 後台商品

所有操作均需管理員 JWT。GET /api/admin/products 使用共用分頁，回 { products, pagination }。管理介面每頁 10 筆，直接複製當列欄位到編輯表單，沒有另設後台 GET 單品操作。新增與編輯成功後重讀當頁。

|欄位|POST /api/admin/products|PUT /api/admin/products/:id|
|---|---|---|
|name|必填，檢查有值，未排除純空白|選填，提供字串時 trim 後不得為空，儲存原字串|
|price|必填，正整數|選填，同驗證|
|stock|必填，非負整數，允許 0|選填，同驗證|
|description|選填，缺少或空字串寫 null|選填，可傳 null 或空字串覆寫|
|image_url|選填，缺少或空字串寫 null|選填，可傳 null 或空字串覆寫|

價格和庫存以 Number.isInteger 檢查，JSON 字串 "500" 不通過，表單使用 v-model.number。一般驗證失敗回 400 VALIDATION_ERROR。PUT 先查存在性，無資料回 404，未提供欄位保留，即使空物件仍執行更新並設定 updated_at。name 直接呼叫 trim，傳 null 可能得到 500。POST 回 201，PUT 回 200，均回完整商品。

DELETE /api/admin/products/:id 無 body。不存在回 404。JOIN 明細和主檔發現 pending 引用時回 409 CONFLICT。只有 paid 或 failed 歷史明細不阻擋，因快照沒有商品外鍵。若仍在任何購物車內，外鍵可能使刪除回 500 INTERNAL_ERROR。成功回 200、data:null。介面只顯示通用刪除失敗，診斷時需檢查實際 HTTP 回應。

## 7. 後台訂單

GET /api/admin/orders 除 page、limit 外可選填 status。省略、空值或不在 pending、paid、failed 中均查全部。有效值同時作用於 COUNT 和資料查詢，total 是篩選後筆數。回 { orders, pagination }，列為完整訂單主檔。管理介面每頁 10 筆，更改篩選會回第一頁。

GET /api/admin/orders/:id 讀取任一會員的完整主檔、items 全列與 user:{ name, email }，payment 為 null 或含 merchant_trade_no、ecpay_trade_no、payment_type 的物件。paid_at 與 shipping_fee 位於主檔。找不到買家時 user 為 null，無訂單回 404。清單「買家」欄顯示 recipient_name，詳情彈窗才分開顯示買家帳戶和收件資訊。兩者可能不同，匯出或對帳時需選對來源。
