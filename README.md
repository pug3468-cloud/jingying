# 淨影：沒有留言、沒有 Shorts 的 YouTube app

一個可以安裝到 Android 主畫面的網頁 app（PWA）。只有四個分頁：訂閱、搜尋、頻道、設定。

## 為什麼這裡絕對不會出現留言和 Shorts

- **留言**：app 裡根本沒有留言功能，也從不向 YouTube 要留言資料。播放用的是 YouTube 官方「嵌入播放器」，它本身就沒有留言區。
- **Shorts**：
  1. 頻道影片使用 YouTube 內部的「只含一般影片」上傳清單（不含 Shorts 和直播）。
  2. 每支影片再檢查實際長度，預設 180 秒（Shorts 的上限）以下全部隱藏。可在設定中調整。
  3. 標題、說明或標籤有 `#shorts` 的也隱藏。
- 沒有首頁推薦、沒有熱門頁，打開就是你自己訂閱的頻道的新影片。
- 播放器播完時只會顯示同一頻道的影片，而且沒有跳回 YouTube app 的連結。

已知限制：短於 3 分鐘的正常影片也會被藏起來（可在設定把秒數調低，但調低就可能放進 Shorts）。少數禁止嵌入的影片無法播放，會直接隱藏。訂閱清單存在 app 裡。可以在「頻道」頁一鍵從 YouTube 帳號匯入（見下方設定），或匯入 Google Takeout 的 subscriptions.csv，也可以用 @帳號、頻道網址或名稱一個個新增。

## 你需要準備：YouTube API 金鑰（免費，約 5 分鐘）

1. 用 Google 帳號開 <https://console.cloud.google.com/>，建立一個新專案（名字隨意）。
2. 到「API 和服務 → 程式庫」，搜尋 **YouTube Data API v3**，按「啟用」。
3. 到「API 和服務 → 憑證」，按「建立憑證 → API 金鑰」，複製那串 `AIza…` 開頭的金鑰。
4. （建議）在金鑰的設定裡選「網站」限制，填入你的網址，例如 `https://你的帳號.github.io/*`，這樣別人拿到也不能用。
5. 打開 app，到「設定」貼上金鑰並儲存。

免費額度每天 10,000 單位：重新整理訂閱一次大約 1 單位乘以頻道數，搜尋一次約 101 單位，一般使用每天搜尋幾十次都夠。

## （選用）從 YouTube 帳號一鍵匯入訂閱

只需設定一次。app 只會要求「唯讀」權限，讀完訂閱清單就立刻登出，不會保存登入狀態。

1. 打開 <https://console.cloud.google.com/auth/overview>（確認是同一個專案），按「開始」。
   - 應用程式名稱填「淨影」，使用者支援電子郵件選你自己。
   - 目標對象選「外部」。
   - 聯絡資訊填你的 Email，勾選同意，按「建立」。
2. 左側「目標對象」→「測試使用者」→「新增使用者」，填你要登入的 Google 帳號 Email，儲存。
3. 左側「用戶端」→「建立用戶端」：
   - 應用程式類型選「網頁應用程式」。
   - 「已授權的 JavaScript 來源」按新增，填 `https://pug3468-cloud.github.io`（結尾不要加斜線）。
   - 按「建立」，複製「用戶端 ID」（`….apps.googleusercontent.com`）。
4. 在淨影「設定」貼到「OAuth 用戶端 ID」並儲存，再到「頻道」按「從 YouTube 帳號匯入訂閱」。
5. 登入時 Google 會顯示「Google 尚未驗證這個應用程式」，因為這是你自己的 app。點「繼續」即可。

不想設定的話，也可以到 <https://takeout.google.com> 只勾選 YouTube（裡面只選「訂閱內容」）匯出，把壓縮檔裡的 `subscriptions.csv` 用「匯入 Google Takeout 的 subscriptions.csv」按鈕匯入。

## 放上網路並安裝到手機（GitHub Pages，免費）

1. 在 GitHub 建立一個新的 repository（例如 `jingying`），把這個資料夾裡的所有檔案上傳到根目錄。
2. 到該 repository 的 Settings → Pages，Source 選 `Deploy from a branch`，分支選 `main`、資料夾選 `/ (root)`，儲存。
3. 一兩分鐘後網址會是 `https://你的帳號.github.io/jingying/`。
4. 在 Android 用 Chrome 打開那個網址 → 右上角「⋮」→「安裝應用程式」（或「加到主畫面」）。之後就會像一般 app 一樣從桌面開啟，全螢幕、沒有網址列。

## 檔案

- `index.html`：整個 app
- `manifest.json`、`sw.js`、`icon-*.png`：讓它能安裝成 app
