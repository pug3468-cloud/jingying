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

已知限制：短於 3 分鐘的正常影片也會被藏起來（可在設定把秒數調低，但調低就可能放進 Shorts）。少數禁止嵌入的影片無法播放，會直接隱藏。訂閱清單存在 app 裡，不會同步你 YouTube 帳號的訂閱，要自己在「頻道」頁新增一次（可以用 @帳號、頻道網址或名稱）。

## 你需要準備：YouTube API 金鑰（免費，約 5 分鐘）

1. 用 Google 帳號開 <https://console.cloud.google.com/>，建立一個新專案（名字隨意）。
2. 到「API 和服務 → 程式庫」，搜尋 **YouTube Data API v3**，按「啟用」。
3. 到「API 和服務 → 憑證」，按「建立憑證 → API 金鑰」，複製那串 `AIza…` 開頭的金鑰。
4. （建議）在金鑰的設定裡選「網站」限制，填入你的網址，例如 `https://你的帳號.github.io/*`，這樣別人拿到也不能用。
5. 打開 app，到「設定」貼上金鑰並儲存。

免費額度每天 10,000 單位：重新整理訂閱一次大約 1 單位乘以頻道數，搜尋一次約 101 單位，一般使用每天搜尋幾十次都夠。

## 放上網路並安裝到手機（GitHub Pages，免費）

1. 在 GitHub 建立一個新的 repository（例如 `jingying`），把這個資料夾裡的所有檔案上傳到根目錄。
2. 到該 repository 的 Settings → Pages，Source 選 `Deploy from a branch`，分支選 `main`、資料夾選 `/ (root)`，儲存。
3. 一兩分鐘後網址會是 `https://你的帳號.github.io/jingying/`。
4. 在 Android 用 Chrome 打開那個網址 → 右上角「⋮」→「安裝應用程式」（或「加到主畫面」）。之後就會像一般 app 一樣從桌面開啟，全螢幕、沒有網址列。

## 檔案

- `index.html`：整個 app
- `manifest.json`、`sw.js`、`icon-*.png`：讓它能安裝成 app
