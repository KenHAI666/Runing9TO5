# 2027 文案課｜7 天免費試上課報名頁與寄送設定

## 網址與狀態
- 本檔位於 `writing-2027/index.html`，GitHub Pages 合併部署後預定為 `https://runing9to5.com/writing-2027/`。
- **目前只有前端草稿已更新；名單接收與九封信的實際寄送尚未設定，不能把這個網址當成已啟用的免費課程報名頁公開。**
- 接收端未設定時，首屏標示「審稿預覽｜報名尚未開放」，報名欄位和送出按鈕皆停用，不收集 Email、不送出表單，也不載入報名頁的 GA4。設定正式端點且 JavaScript 成功初始化後，才開啟表單和 GA4。
- 此頁提供「7 天 Threads 免費試上課」的 Email 報名，不收費。DAY0 準備、DAY1～7 寫作與復盤、DAY8 正課邀請，合計九封信。基本完成 E01／E04／E06 三篇，E01～E10 十篇為完整挑戰。基本路線 DAY5 優化知識文結構、DAY6 檢查服務入口、DAY7 驗收與診斷；DAY3 體驗 AI 改稿與人工取捨。正課規劃為 12 堂影片＋講義、30 天實操手冊、50 題精選文案主題，仍待交付確認。正式 12 課商品仍未開賣；付款入口要在 Portaly 正式設定及測通後才提供。

## 必做：為課程另建名單接收端
現有官網 `free.html` 的 `/webhook/subscribe` 是舊免費資源收件流程，**不可直接用在這個寫作課免費體驗頁**，更不能混用一對一諮詢序列信。

建議建立 n8n 新 workflow，另建寫作課試上課的 Kit 標籤與專屬九封信寄送：
1. Webhook Trigger：POST，專用 path 例如 `writing-2027-free-trial`。
2. 校驗 `name`（去除前後空白後不可為空，最多 80 字，可填暱稱）、`email`、`consent===true`、`interested_in==='2027_copywriting_course'`、`lead_source==='writing_2027_free_trial_page'`，限制輸入長度／頻率，去重；公開來源只允許 `https://runing9to5.com`（含 CORS 預檢）。
3. 用 n8n 伺服器端的 Kit 憑證建立或更新訂閱者，套專用標籤 `writing2027-free-trial`，讓首次符合資格的訂閱者進入 DAY0～DAY8 九封寫作課體驗信。既有電子報讀者也只新增寫作課標籤，不進舊免費資源或一對一諮詢序列。已進入或完成體驗的人需去重，避免重新寄 DAY0。
4. 只有在 Kit 接受新訂閱／標籤寫入成功後，Respond to Webhook 才回 HTTP 200 JSON `{"success":true}`；否則回錯誤或 `{"success":false}`。如果需要雙重訂閱確認，要另外確認 Kit 實際訂閱狀態。
5. 將公開 Webhook URL 填入本頁底部 `const PRELAUNCH_WEBHOOK_URL='';`。不可把 Kit API 密鑰或 n8n API 密鑰放進網頁。
6. 確認個資使用目的已寫進 `/privacy/`，並安排退訂與刪除資料的處理方式。

## 資料格式
表單會 POST JSON：
```json
{
  "email": "reader@example.com",
  "name": "暱稱",
  "writing_blocker": "topic",
  "lead_source": "writing_2027_free_trial_page",
  "interested_in": "2027_copywriting_course",
  "consent": true,
  "consent_text_version": "2026-12-02-free-trial-v2",
  "submitted_at": "2026-11-21T09:00:00Z",
  "landing_page": "https://runing9to5.com/writing-2027/",
  "utm": {
    "utm_source": "newsletter",
    "utm_medium": "email",
    "utm_campaign": "2027_writing_presale"
  }
}
```
`writing_blocker` 選項：`topic`、`structure`、`ai_voice`、`improve` 或空字串。

## 隔離測試與 Google Sheets
- 現有前端支援本機 webhook-test 與指定 writing-e2e-*@example.com 假信箱，測試 payload 帶 test_mode=writing2027-sheet-v1；測試流程必須與正式寄送隔離，回應 testOnly=true 且 result=created 或 duplicate，不能觸發 Kit 寄送。
- 正式流程須確認 Google Sheets 名單寫入、Email 正規化去重及寄送狀態紀錄；未核實工作表與 webhook 前不得填入正式端點。
- 驗證 DAY0 即時／其餘每日一封、九封各自只寄一次、退訂後停止、DAY8 依開賣狀態選唯一版本。

## 上線前驗收
- [ ] 完成專屬 n8n workflow、Kit 寫作課免費體驗標籤、DAY0～DAY8 寄信與確認信
- [ ] 在前端設定正式 Webhook URL，CORS 正常
- [ ] 測試新 Email 寄入後可在 Kit 找到帶有預售標籤的聯絡人
- [ ] 測試既有訂閱者加入標籤後不會被重複送舊序列信
- [ ] 測試重複提交／姓名或暱稱留空或僅有空白／無效 Email／取消勾選／後端回應錯誤
- [ ] 測試 DAY0～DAY8 的正確順序與七天實作節奏；DAY8 未開賣不顯示付款連結，開賣後才使用 Portaly 正式付款頁
- [ ] 由完成 Kit 確認的人數計算有效名單；GA4 的 `writing_trial_signup` 只在後端明確確認成功後觸發
- [ ] 確認隱私政策與 Email 退訂流程
- [ ] 確認 GitHub Pages 實際網址可開啟、手機畫面正常
- [ ] 核對後再將 `robots` 從 `noindex,nofollow` 改成 `index,follow`（如需搜尋收錄）

## 電子報正式連結（僅部署且測試通過後使用）
`https://runing9to5.com/writing-2027/?utm_source=newsletter&utm_medium=email&utm_campaign=2027_writing_presale`

這個專案是「免費試上課報名頁」前端，並非完整寄信／付款／交付系統。正式付費流程另由 Portaly 付款、Google Sheets 記錄、購買通知提供 Notion 學員入口及 YouTube 不公開影片；本頁不實作金流或會員權限。正課已改為 12 課，一個商品搭配 12 課自主學習與 30 天實作路線。
