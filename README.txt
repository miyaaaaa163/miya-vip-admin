MIYA VIP V2.0 — 管理後台 V0.2（獨立測試版）
先在 miya-vip-v2 SQL Editor 執行另外提供的 Miya_VIP_V2_0.2_Admin_RPC.sql，再更新 GitHub 的三個網頁檔案。不要將正式 n8n JSON 或任何私密金鑰上傳 GitHub。
V0.2 新增：owner 可修改測試方案價格與販售狀態、建立或延長測試會員（ManualTest 訂單、零元、未付款、pending_join）、操作紀錄。資料表維持 RLS，不開放直接寫入。兩個 RPC 均檢查 owner、test 環境及 automation_enabled=false。新增或延長測試資格不會呼叫 Telegram、不會改變正式網站、不會產生綠界付款。
測試：先將 plan_30 由 599 改 600，確認重整後仍是 600，再改回 599；新增使用測試帳號 ID 的 30 天資格，再延長 7 天，檢查訂單、效期及操作紀錄。尚未使用真實 Supabase 執行驗證，請勿切換為正式環境。既有正式會員系統保持原樣。
