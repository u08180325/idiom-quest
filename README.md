# 成語闖關

唯一的遊戲檔案是 `www/index.html`（題庫也在裡面）。
改好後推到 `main`，GitHub Actions 會同時：

- 打包安卓 APK：Actions → 最新一次執行 → 最下方 Artifacts → `idiom-quest-apk`
- 更新網頁版（iPhone / 安卓都能用）：網址是 `https://<帳號>.github.io/<repo名稱>/`

第一次使用要到 Settings → Pages，把 Source 設成「GitHub Actions」。

## iPhone
用 Safari 開網頁版網址 → 分享鈕 → 加入主畫面。

## 改版提醒
修改 `www/index.html` 後，請把 `www/sw.js` 裡的 `VERSION = 'v1'` 數字加 1（v2、v3…），
已安裝的手機重新開啟後才會更新到新版。
