---
name: e2e-payment-test
description: 使用 Playwright MCP 執行花漾生活綠界 AIO 信用卡 staging 端對端測試，涵蓋商品選購、會員結帳、3D 驗證、返回查款、付款失敗及欄位驗證。
---

# 綠界付款 E2E 驗收

以同一筆訂單追蹤商品、含運總額、交易與付款結果。預設執行下列全部案例，使用者指定案例時只跑相關步驟。僅於要求實測時提交測試交易。

## 隔離環境

1. 先讀根目錄 docs/TESTING.md 與 docs/FEATURES.md 第 5 節。確認已安裝專案相依套件、可用 Playwright MCP 和獨立瀏覽器工作階段。
2. 在根目錄依測試規範「先隔離資料」執行整段 shell，保留暫存路徑。透過執行環境提供測試用 ECPAY_MERCHANT_ID、ECPAY_HASH_KEY、ECPAY_HASH_IV，不印出值。不得複製 .env、原資料庫或伴隨檔。把最後的 npm test 那行換為以下命令。

   ```sh
   export PORT=3101 BASE_URL=http://localhost:3101 ECPAY_ENV=staging
   npm start
   ```

3. 埠被占用時同步更換 PORT、BASE_URL 和下方網址。確認副本啟動後全程使用相同來源。無法確認隔離、缺設定或出現正式金流時停止並記 BLOCKED。
4. 對照 [綠界測試介接資訊](https://developers.ecpay.com.tw/2856.md) 和 [ecpay Skill](../ecpay/SKILL.md) 的測試信用卡段落。僅使用官方測試卡、未過期年月、測試安全碼及測試驗證碼。無法核實時停止付款。禁用真卡、個資及自動填入的付款資訊。

## Playwright MCP 工具與參數

以下是各步驟的呼叫範例。換頁、切換分頁或表單更新後重新取得 snapshot，以最新元素參照、選項值、分頁及請求編號替換示例。等候可觀察的狀態，逾時先查網路紀錄，不重送付款。

```text
browser_navigate {"url":"http://localhost:3101/"}
browser_snapshot {}
browser_click {"target":"<商品連結>"}
browser_type {"target":"<會員姓名>","text":"測試買家"}
browser_fill_form {"fields":[{"name":"收件人姓名","target":"#form-recipientName","type":"textbox","value":"測試收件人"},{"name":"Email","target":"#form-recipientEmail","type":"textbox","value":"buyer@example.com"},{"name":"收件地址","target":"#form-recipientAddress","type":"textbox","value":"臺北市測試路一號"}]}
browser_wait_for {"text":"確認訂單並前往付款"}
browser_network_requests {"all":true,"static":false,"filter":"/api/orders"}
browser_network_request {"index":1,"part":"response-body"}
browser_tabs {"action":"list"}
browser_tabs {"action":"select","index":1}
browser_select_option {"target":"<有效月份>","values":["<月份值>"]}
browser_type {"target":"<3D 驗證碼>","text":"<測試驗證碼>"}
browser_take_screenshot {"target":"<訂單狀態>","filename":"E01-status.png","type":"png","scale":"css"}
browser_console_messages {"level":"error"}
browser_close {}
```

只在開新分頁時切換。僅讀取必要的建單與查款回應，不擷取授權標頭、付款表單或卡片資料。截圖只選無敏感資料的元素。

## E01 正常付款

1. 開啟首頁，點有庫存商品，確認進入 /products/:id。記下網址、品名、單價及初始庫存，必要時從商品 API 讀取。
2. 開啟 /login，切換「註冊」，填測試姓名、唯一的 example.com 信箱與隨機密碼，按「註冊」。確認已登入並回到原商品網址。已有測試會員可直接登入，先確認會員車為空。訪客車不會合併。
3. 選數量 1，按「加入購物車」，確認成功提示。開啟 /cart，核對品名、數量及小計。正數小計未滿 NT$500 加 NT$150 運費，滿額免運。
4. 按「前往結帳」，核對 /checkout 明細、運費及總額。用上方 fill_form 填寫三欄，記下目前請求序號。
5. 按一次「確認訂單並前往付款」。核對 POST /api/orders 僅一次且回 201，記下 data.id、order_no、total_amount、shipping_fee。確認 POST /api/orders/:id/payment 成功，:id 使用 UUID。跨頁後用 all=true 回查紀錄。
6. 確認表單 POST 至 https://payment-stage.ecpay.com.tw/Cashier/AioCheckOut/V5，核對金額。若需選付款方式，選信用卡一次付清。依畫面分欄輸入測試卡號、選有效月年、填測試安全碼，按測試頁提示完成必填項目。確認金額後按付款一次。
7. 在測試驗證頁輸入官方 3D 測試碼並確認。等待結果，按「返回商店」或等待自動返回。遇到未知網域、真實簡訊要求或無法操作的驗證，停止並記錄阻礙。
8. 核對返回 /orders/:id。待付款且已有交易時，?verify=1 會被移除並觸發一次 POST /api/orders/:id/payment/verify。檢查 data.status、total_amount、paid_at。若排程已先入帳，從訂單詳情與隔離副本交易紀錄核實查款結果。
9. 只有後端 QueryTradeInfo 核對簽章、特店、交易及金額後保存 paid、付款時間非空且頁面顯示「已付款」才算成功。HTTP 200、綠界成功畫面或返回參數均不足以判定。pending 時依 E09 處理。
10. 重整詳情，再到 /orders 開啟同一單號，確認狀態與含運總額。檢查會員車清空、庫存只減購買量一次。另以隔離管理員登入 /admin/orders，依單號開啟詳情，核對交易編號、付款方式、時間及總額。

## 異常與邊界案例

每個會建單的案例使用獨立空車及新訂單，依 E01 走到指定步驟。記錄前後差異，勿修改資料庫來製造通過結果。

|案例|操作|預期結果|
|---|---|---|
|E02 未登入|訪客直接開啟 /checkout|導向登入，未建單|
|E03 欄位驗證|其餘欄位有效，依次清空姓名、Email、地址，再將 Email 改成 abc，每次按確認|依次顯示「請輸入收件人姓名」「請輸入 Email」「請輸入收件地址」「Email 格式不正確」，均無建單請求|
|E04 缺貨|載入結帳後由另一管理員工作階段調低測試商品庫存至 0，再送單|建單回 400 STOCK_INSUFFICIENT，無訂單、扣庫或付款請求|
|E05 重複送出|結帳按鈕用 browser_click 加 doubleClick=true|僅一張訂單、一筆交易、一次扣庫|
|E06 卡片欄位錯誤|在測試頁輸入不完整卡號後移開焦點並嘗試送出|欄位提示或禁止送出，訂單未入帳|
|E07 拒付|另開新單，僅使用官方明示的拒付測試方式，返回查款|已驗證 TradeStatus 10200095 才判 failed，顯示「付款失敗」，無付款時間、不回補庫存|
|E08 中斷|抵達綠界後未送出卡片即關閉該分頁，再開原訂單|維持待付款，已有交易僅可「查詢付款狀態」，不再建立交易|
|E09 查款未定或中斷|觀察 pending 或 502 VERIFY_FAILED，保留訂單，等冷卻 10 分鐘後按「查詢付款狀態」|pending 提示付款確認中，502 提示錯誤並保留原狀，不重下單|
|E10 重複查款|待付款首次查詢後於冷卻期間再次查詢，已付款後重整|冷卻期間回本機狀態，終態穩定，無重複扣庫或入帳|
|E11 運費|在隔離後台準備單價 499、500 的商品，各單件結帳至綠界頁|購物車、結帳、建單與綠界總額分別為 649、500|

若無官方拒付方式、無法重現上游異常或看不到必要證據，對應 E2E 記 BLOCKED。可在另一乾淨隔離副本依測試規範執行 `npm test -- tests/payment.test.js`，另列模擬查款回歸，不能替代瀏覽器結果。

## 結束與報告

停止本次啟動的伺服器並關閉測試瀏覽器。記錄時間、環境、瀏覽器及去識別化證據。不得輸出密碼、JWT、金鑰、完整卡號、安全碼或未遮蔽的請求內容。

|案例|操作步驟|預期|實際|結果|截圖或請求摘要|
|---|---|---|---|---|---|

逐案填 PASS（符合）、FAIL（與預期不符）、BLOCKED（受阻）或 SKIPPED（未安排）。列出各類數量、阻礙及待複驗項目。通過率 = PASS / (PASS + FAIL)，分母為零標示「無可計算結果」。有未驗證案例時明列覆蓋缺口。
