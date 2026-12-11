# 2027 Threads 寫作課｜免費試上報名與九封信

本頁是寫作課的免費試上入口，不收款，不開放 Portaly 付款。
公開預定網址：https://runing9to5.com/writing-2027/ 。

## 啟用條件
- 保留 `PRELAUNCH_WEBHOOK_URL=''` 及草稿 PR，直到品牌名單與寄送流程完成驗收。空值時表單停用，不顯示假的報名成功。
- 所有試上課 Google Sheets、Apps Script 和寄件授權使用品牌帳號。舊電子報／諮詢 workflow 及既有表單保持不變。
- 姓名或暱稱、Email、九封信寄送同意必填；寫作困難選填。本版只同意九封信（含 DAY8 正課介紹），不自動加入一般電子報或後續行銷。資料表與憑證不得公開。
- 開放前確認網站隱私政策涵蓋這份表單的用途與收集欄位，確定退訂與刪除資料的聯絡方式。

## 收件契約
- 公開 endpoint 專屬本課。POST JSON；固定來源 `https://runing9to5.com`，實測瀏覽器 CORS 預檢與失敗狀態。來源檢查不是驗證身分；另加伺服器端防濫用控制，不能只依賴瀏覽器蜜罐。
- 校驗 `name`（必填、1–80 字）、`email`（必填、正規化與長度）、`writing_blocker`（topic/structure/ai_voice/improve 或空）、`consent === true`、`consent_text_version === '2026-12-11-free-trial-v3'`、`lead_source === 'writing_2027_free_trial_page'`、`interested_in === '2027_copywriting_course'`。以伺服器時間寫入同意與報名紀錄。只持久化有用途的欄位，姓名等視為純文字。
- 寫入品牌私有 Google Sheet 時，用可序列化的同信箱查重／新增；請勿覆寫已存在的同意狀態、退訂或寄送紀錄。正式網址只回傳不含個資的結果。僅已落表或已查得同信箱時回 `{"success":true,"result":"created"}` 或 `{"success":true,"result":"duplicate"}`；其餘 fail closed，不誤報成功。
- 測試用途請用隔離流程及假資料；本機預覽參數只接受指定 test webhook 和假信箱，不能拿來上線。
- 禁止把任何 API key、連接憑證、品牌名單網址或課程付費內容放進此公開 repo。

## 寄送與驗收
- DAY0 在確認登記後開始；DAY1–DAY8 每天一封，台灣 09:00。保留每封信的唯一寄送紀錄；如果寄件服務回覆不明，標記待人工核對而非自動重寄。從寄送佇列停用退訂與退信信箱。
- DAY0–DAY8 合計九封；DAY1 E01、DAY3 E04、DAY4 E06 是基本三篇，可只存草稿；十篇選做。DAY8 此版只介紹課程、不收款。
- 先核稿和同步品牌序列信 Sheet；再用受控品牌測試信箱驗證 DAY0 實收、From／Reply-To 可回覆、次日 09:00、重送不重複、退訂後停寄、異常安全停止。測通手機頁送出 → 確認品牌 Sheet 真寫入一筆，並驗證重複提交／無效／未同意。
- 通過上述條件後才填入專用正式端點並合併，以官網公開網址確認實際結果。
