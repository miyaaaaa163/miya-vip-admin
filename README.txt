MIYA VIP V2.0 — 管理後台 0.1（唯讀測試版）

部署：將 index.html、style.css、app.js 放在同一網站目錄。建議建立獨立的靜態網站，不要覆蓋原本販售網站。使用 HTTPS，並保持原本 n8n 工作流程 Published。

登入：使用在 miya-vip-v2 的 Supabase Authentication 建立的管理員信箱及密碼。admin_users 需有該 UID、role 為 owner/admin、is_active=true。頁面不提供註冊功能，重新整理需要登入。依賴網路與 Supabase JS CDN。

功能：唯讀總覽、會員及訂單搜尋、方案、操作與錯誤紀錄、非敏感系統設定。資料庫內尚未匯入舊會員時，會員、訂單及營收顯示零是正常的。三筆方案應為 599、1099、3399。統計以目前資料庫內容計算，不代表正式綠界對帳結果。

安全：僅使用公開 publishable key；沒有 service_role、Bot Token、綠界金鑰或資料庫密碼。資料安全由 Supabase RLS 與 GRANT 保護，不可停用 RLS。此版本沒有寫入、付款、Telegram 或資料遷移功能。不要在 GitHub 上傳原始 n8n JSON 或私密金鑰。

驗收：1. 正確管理員登入；2. 可讀取三個方案；3. 未授權帳號無法進入；4. 登出清空畫面；5. 確認正式網站及 n8n 未受影響。程式已經過 JavaScript 語法檢查，尚未以真實帳號測試。


V0.1.1：修正全域 URL 命名衝突，加入初始化與登入錯誤提示，登入按鈕在初始化成功後才啟用。維持唯讀、重新整理需重新登入，不修改資料庫或正式流程。
