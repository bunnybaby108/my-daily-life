小日子・無精靈版
=================

本版本以使用者提供的《小日子3_修正版.zip》為基礎修改，保留原始五大分頁與主要操作流程，重新設計介面配色，並移除角色圖片、角色插畫及角色載入畫面。

內容
----
- index.html：主程式，內含原版核心 HTML、CSS 與 JavaScript。
- manifest.json：PWA 安裝資訊。
- sw.js：離線快取 Service Worker。
- icon-192.png / icon-512.png / icon-512-maskable.png：無角色版應用程式圖示。

資料隔離
--------
- 本版使用 localStorage key：little_days_no_spirit_v1。
- 原版使用的 food_spirit_todo_v1 不會被本版讀取或覆寫。
- Service Worker 使用獨立快取名稱，清理快取時只清理 little-days-no-spirit- 前綴，不會主動刪除原版快取。
- 兩版若要同時安裝成 PWA，建議部署在同一網域下不同資料夾，讓各自的 Service Worker scope 分開。

部署方式
--------
1. 將本資料夾內全部檔案一起上傳到支援 HTTPS 的靜態網站空間。
2. 確認 index.html、manifest.json、sw.js 與三個 PNG 圖示位於同一資料夾。
3. 使用網站提供的 HTTPS 網址開啟 index.html。
4. 在 iPhone/iPad Safari 使用「分享」→「加入主畫面」即可安裝；Android 可使用瀏覽器的安裝功能。

注意
----
本次完成原始碼層級的修改與靜態檢查（HTML 分頁結構、儲存 key、Manifest JSON、JavaScript 語法及 Service Worker 語法）。尚未在實際 iOS/Android 裝置與正式 HTTPS 主機上完成端到端測試；首次部署後請先建立測試任務並重新整理，確認資料持續保存。
