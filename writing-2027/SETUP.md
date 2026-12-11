# 2027 Threads 寫作課｜免費試上報名與九封信

本頁是寫作課的免費試上入口，不收款，不開放 Portaly 付款。
公開預定網址：https://runing9to5.com/writing-2027/ 。

## 系統分工（2026-12-11 定案：n8n＋Resend，不用 Kit）
- 收單：n8n workflow「寫作課試上｜A 收單」，正式 endpoint `https://kenhai-n8n.hf.space/webhook/writing-2027-free-trial`。
- 名單：品牌私有 Google Sheet「2027 Threads 寫作課｜免費試上課報名與寄信名單」› 試上課名單。
- 寄送：n8n workflow「寫作課試上｜B 排程寄送」用 Resend API 寄 DAY0–DAY8；信件內容與核准狀態放同一張表的「信件內容」分頁。
- 退訂：n8n workflow「寫作課試上｜C 退訂」，信末一鍵退訂連結，或來信 hi@runing9to5.com 由人工標記。
- 不使用 Kit 標籤或 Kit 序列，也不使用 Apps Script 收單。舊 `free.html` 的 `/webhook/subscribe`、舊 7 天歡迎信與一對一諮詢序列保持不變，不可拿來收這頁的報名。

## 啟用條件
- 保留 `PRELAUNCH_WEBHOOK_URL=''` 及草稿 PR，直到收單、寄送、退訂三個 workflow 完成驗收。空值時表單停用，不顯示假的報名成功。
- 試上課 Google Sheet、n8n 的 Google 憑證與 Resend 寄件網域使用品牌帳號。Resend API key 只存在 n8n 憑證裡。
- 寄件人（From）：`【待老闆決定】`；回信（Reply-To）：`【待老闆決定】`。寄件網域需先在 Resend 完成 SPF／DKIM 驗證。
- 姓名或暱稱、Email、九封信寄送同意必填；寫作困難選填。本版只同意九封信（含 DAY8 正課介紹），不自動加入一般電子報或後續行銷。資料表與憑證不得公開。
- 開放前，`/privacy/` 需補上這份表單的用途、收集欄位、保存位置（Google Sheets）、寄送服務（n8n、Resend）、退訂與刪除資料的聯絡方式。

## 收件契約（A 收單）
- 公開 endpoint 專屬本課。POST JSON；`allowedOrigins` 只填 `https://runing9to5.com`，實測瀏覽器 CORS 預檢與失敗狀態。來源檢查不是驗證身分；另加伺服器端防濫用控制（蜜罐欄位有值即拒收、單次 payload 上限 4000 字元、同一 Email 只回 duplicate 不重寫），不能只依賴瀏覽器蜜罐。
- 校驗 `name`（必填、1–80 字）、`email`（必填、去空白轉小寫、最多 254 字）、`writing_blocker`（topic/structure/ai_voice/improve 或空）、`consent === true`、`consent_text_version === '2026-12-11-free-trial-v3'`、`lead_source === 'writing_2027_free_trial_page'`、`interested_in === '2027_copywriting_course'`。任一不符回 HTTP 400、不寫表。以 n8n 伺服器時間（台灣時間）寫入報名時間與同意紀錄。只存名單表需要的欄位，姓名視為純文字。
- 同信箱查重：新 Email 新增一列，寄送狀態「寄送中」、下次預計寄送時間＝報名時間；已存在就不新增、不改任何欄位（不重跑 DAY0、不覆蓋退訂）。頁面送出時會鎖住按鈕；但 n8n 先讀表再新增不是一次完成，同一人幾秒內從兩個裝置送出仍可能多一列，上線初期每天核對名單有無重複 Email。
- 回應：只有寫入成功或查到同信箱時，回 `{"success":true,"result":"created"}` 或 `{"success":true,"result":"duplicate"}`；其餘（含蜜罐、驗證失敗、寫表失敗）fail closed，不誤報成功。正式回應不得含 `testOnly` 或個資。
- 測試用隔離 workflow「寫作課試上｜A0 預覽測試收單」：path `<uuid>/writing-2027-preview-intake`，只在 n8n 測試模式（`/webhook-test/…`）監聽，`allowedOrigins` 為 `http://127.0.0.1:8787`，只收 `writing-e2e-*@example.com`，回 `{"success":true,"testOnly":true,"result":"created"}`，不寫正式名單、不寄信。
- 禁止把任何 API key、n8n 憑證、品牌名單網址或課程付費內容放進此公開 repo。

## 寄送與退訂（B、C）
- DAY0 在登記後 10 分鐘內寄出；DAY1–DAY8 每天一封，台灣 09:00。只寄「信件內容」分頁核准＝V 的那一封，未核准就停在那封、不跳過。
- Resend 回成功才回寫封次與時間；每封帶 Idempotency-Key，回覆不明時標記待人工核對而非自動重寄。
- 寄送狀態為 已退訂／退信／暫停／撤回同意／已完成／未確認 任一個就停寄。DAY8 寄完標「已完成」。
- DAY0–DAY8 合計九封；DAY1 E01、DAY3 E04、DAY4 E06 是基本三篇，可只存草稿；十篇選做。DAY8 此版只介紹課程、不收款，未開賣與開賣兩版只放一版。
- 每封信末附一鍵退訂連結（C 退訂）與 hi@runing9to5.com 聯絡方式。

## 上線前驗收
- [ ] A、B、C 匯入 n8n，換上品牌 Google 與 Resend 憑證，設 `W2027_UNSUB_SECRET`
- [ ] 名單表新增「信件內容」分頁並放入核准過的九封信
- [ ] Resend 寄件網域驗證通過，From／Reply-To 已填
- [ ] `/privacy/` 已補上本表單的說明
- [ ] A0 本機預覽測試：新信箱 created、同信箱 duplicate、非 example.com 信箱被擋
- [ ] B 先以 DRY_RUN 跑一輪，再用品牌測試信箱實收 DAY0、From／Reply-To 可回覆、次日 09:00、重送不重複
- [ ] 退訂連結點下後狀態變「已退訂」且不再寄；重複報名不會重寄 DAY0
- [ ] 手機頁送出 → 品牌 Sheet 實際寫入一筆；重複提交／無效 Email／未勾同意／後端錯誤都不顯示成功
- [ ] 通過上述條件後才填入正式端點並合併，以官網公開網址確認實際結果；`noindex` 是否改為 `index` 另外決定
