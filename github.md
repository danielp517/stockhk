# AlphaPulse AI 智能股票信號與市場情報終端 (GitHub Pages 版)

這是一個純前端、單檔案、零後端依賴的智能股票與加密貨幣分析終端，可直接部署於 **GitHub Pages**。

## ✨ 主要功能
- **多市場實時行情**：支援加密貨幣（Binance WebSocket / REST）、A股、港股（騰訊財經 GB18030 解碼繁體化）、美股、日股、韓股。
- **互動日K走勢與歷史類比推演**：支援滑鼠滾輪／按鈕放大縮小、左右拖曳平移、十字游標檢視當日開／高／低／收／升跌%／成交量，並附未來半年推演扇形。
- **繁體中文自動化**：內建簡繁字元映射與常見標的名稱轉換，所有新增與更新的自選股名稱統一顯示繁體中文。
- **本地持久化儲存**：透過 `localStorage` 自動保存自選股清單、持倉成本價、五維度權重、週期與實時通道偏好。
- **多角色權限與安全系統**：支援管理員／分析師／訪客登入、SHA-256 加鹽密碼哈希、自助更改密碼、用戶配額管理與登錄審計日誌。
- **四維共振量化戰法**：4 年 ROE > 20% + KDJ / MACD 雙金叉 + 橫盤突破檢測，以及自選股批量回測。

## 🚀 部署到 GitHub Pages（3 分鐘完成）

1. 登入 GitHub，點擊 **New repository** 建立新專案（例如 `alphapulse-ai`），設為 **Public**。
2. 將本終端主程式 `alphapulse-ai.html` 改名為 **`index.html`**。
3. 將以下 3 個檔案上載到 Repository 根目錄：
   - `index.html`（主程式）
   - `README.md`（本說明書）
   - `.nojekyll`（空檔案，停用 Jekyll）
4. 前往 Repository 的 **Settings** → 左側選單 **Pages**。
5. 在 **Build and deployment** → **Branch** 選擇 `main` / `/ (root)`，點擊 **Save**。
6. 等待約 1–2 分鐘，即可透過 `https://<你的GitHub用戶名>.github.io/alphapulse-ai/` 直接使用！

## 🔑 預設示範帳號
- **超級管理員**：`admin` / `AlphaAdmin#2026`
- **量化分析師**：`analyst` / `PulseAnalyst#2026`
- **唯讀訪客**：`guest01` / `GuestView#2026`

> 提示：登入後可點擊視窗內「更改密碼」自行修改管理員與用戶密碼。

## ⚠️ 注意事項
- 所有用戶資料、密碼哈希與自選股皆儲存於瀏覽器端記憶體 / `localStorage`，**不會上傳至任何伺服器**。
- 由於瀏覽器 CORS 限制，部分股票即時報價接口（騰訊／Yahoo）在特定網路環境下可能會受到跨域政策影響，Binance 加密貨幣 WebSocket 則通常可正常即時串流。