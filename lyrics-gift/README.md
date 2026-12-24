# 聖誕趴交換禮物小工具

寫信給聖誕老人，把禮物線索藏在歌詞裡，再互相抽信的交換禮物網頁。可以直接用信件代碼玩，也可以接上 Firebase，讓信直接寄到。

## 使用方式（沒接 Firebase）

1. 主辦人在網址後面加上 `?host` 開啟，全程使用同一個瀏覽器。
2. 大家開啟一般網址寫信，把產生的信件代碼傳給主辦人。
3. 主辦人在「收信」分頁的主辦人工具貼上所有代碼。
4. 到齊後按「大家都寄信了，開放抽信」，再把開信連結貼到群組。
5. 大家點開連結，輸入寄信時的名字簽收。YouTube 歌曲會直接在信上播放。

## 接上 Firebase（信直接寄到，不用代碼）

1. 在 Firebase 主控台建立專案。
2. Security > Authentication > Sign-in method，啟用 Anonymous。
3. Databases & Storage > Realtime Database，建立資料庫，選 Locked mode。
4. 在 Rules 分頁貼上 `firebase-rules.json` 的全部內容並發布。
5. 新增網頁應用程式，把拿到的 `firebaseConfig` 填進 `firebase-config.js`（要包含 `databaseURL`）。
6. 主辦人先打開 `?host`。第一台打開的裝置就是主辦人，要換人時在主控台刪掉資料庫裡的 `host`。

## 注意（沒接 Firebase）

- 信件只存在主辦人的瀏覽器裡，清除瀏覽資料就會消失。
- 開信連結包含所有信件和配對結果，只是編碼過，沒有加密。
- 關閉嵌入功能的 YouTube 影片只能跳到 YouTube 播放。

## 放上 GitHub Pages

在專案的 Settings > Pages 選 `main` / `(root)`，網址結尾是 `/lyrics-gift/`。
