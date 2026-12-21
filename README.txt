Coffee POS V1.0 - 離線版部署檔

上傳方式：
1. 解壓縮此 ZIP。
2. 將裡面的所有檔案（不要再包一層資料夾）上傳到 GitHub Repository 根目錄。
3. 確認 GitHub Pages 設定為 main / (root)。
4. 等待部署完成後，用 iPhone Safari 開啟網站。
5. 保持網路連線，等待頁面載入完成，再重新整理一次，讓 Service Worker 安裝快取。
6. Safari 分享 -> 加入主畫面。
7. 從主畫面開啟一次，確認正常後再開飛航模式測試。

注意：
- 訂單仍儲存在此裝置 Safari/PWA 的 localStorage，不會跨裝置同步。
- 清除 Safari 網站資料、移除網頁 App 或更換裝置可能造成資料遺失；請定期匯出 JSON 備份。
- 此版本的 Excel 匯出為 Excel 可讀取的 Spreadsheet XML .xls 格式，並非原生 .xlsx。
- 正式營業前請先以測試訂單驗證資料、備份及離線狀態。
