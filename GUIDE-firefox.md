# 用 Firefox + uBlock Origin 看「乾淨版」YouTube（Android）

保留 YouTube 所有功能（登入、訂閱、觀看紀錄、播放清單、搜尋），只隱藏留言（含預覽）、Shorts、首頁推薦、觀看頁推薦與熱門。

## 安裝（約 3 分鐘）

1. 在 Play 商店安裝 **Firefox**。
2. 打開 Firefox → 右上角「⋮」→「擴充套件」→ 找到 **uBlock Origin** → 按「＋」→「新增」。
3. 「⋮」→「擴充套件」→ uBlock Origin →「設定」→ 上方「過濾規則清單」分頁。
4. 捲到最下面，勾選「匯入…」，在框裡貼上：

   ```
   https://pug3468-cloud.github.io/jingying/youtube-clean.txt
   ```

5. 按上方「套用變更」。
6. 打開 <https://m.youtube.com>，登入你的帳號。
7. 「⋮」→「加到主畫面」，之後從桌面這個圖示打開就是乾淨版 YouTube。

## 小提醒

- 首頁會是空白的（推薦被藏起來），請點底部的「訂閱」。
- 如果點 YouTube 連結時跳去官方 YouTube app，可以在手機「設定 → 應用程式 → YouTube → 預設開啟」裡關掉「開啟支援的連結」。
- 不要在 Firefox 開「電腦版網站」。
- YouTube 改版時可能有東西漏出來，截圖回報後更新清單即可，手機會在一天內自動拿到新版（或在 uBlock 設定按「立即更新」）。
