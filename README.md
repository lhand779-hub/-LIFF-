# 消失的名字：部署說明
1. 解壓縮 ZIP，將資料夾內所有檔案上傳至 GitHub 儲存庫根目錄（不要只上傳 ZIP）。
2. Settings → Pages → Deploy from a branch → main → /(root) → Save。
3. 開啟 Pages 顯示的 HTTPS 網址，先測試排列、重設、錯誤及正確答案。
4. LINE Developers 的 LINE Login Channel 建立 LIFF，Endpoint URL 填上述網址，Size 選 Full，Scopes 選 chat_message.write（如需其他登入功能再選相應權限）。將 Channel 發布以供一般玩家使用。
5. 在 GitHub 編輯 game.js，把 const LIFF_ID = ''; 的空字串換成實際 LIFF ID，Commit changes，等待重新部署。
6. 官方帳號任務一訊息加入 LIFF URL。從官方帳號一對一聊天室開啟並測試。
7. 自動回應 02-03 增加關鍵字「地基修復完成」，回覆原地名驗證成功劇情，再引導「家的記憶」。如自動發送失敗，玩家可手動輸入。

本版是公開靜態網頁：答案在前端，無防跳關、伺服器驗證或跨裝置進度保存。LIFF 自動傳訊須符合 LINE 的權限與開啟情境。請勿上傳 Channel secret、Access token 或玩家資料。原圖使用前請確認公開發布權利。
