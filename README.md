# 作文批改小幫手

網址：https://moso8787.github.io/essay-helper/

拍下或匯入作文稿紙照片，由 AI 老師（Gemini／Groq／DeepSeek／Claude）圈出錯字、標點、畫出佳句，寫好分級評語，再印成直書剪貼單。

- 金鑰只存在使用者自己裝置的瀏覽器（localStorage），不會上傳到這個儲存庫。
- 學生照片與批改結果存在該裝置的瀏覽器（IndexedDB）。
- 登入 Google 後，照片與批改結果會同步到使用者自己的 Google 雲端硬碟（`drive.file` 權限，只看得到本網頁建立的檔案）。需要在 `index.html` 的 `CLOUD_CLIENT_ID` 填入 Google OAuth 用戶端 ID；留空時雲端功能會隱藏。
