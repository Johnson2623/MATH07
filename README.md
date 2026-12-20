# 數學圖解動畫問答 Prompt 產生器 v7（Canvas 預覽＋自動降級純對話）

這是一套**零外部依賴**、可直接部署到 **GitHub Pages** 或嵌入 **Google Sites** 的靜態網頁工具包，全程於瀏覽器本機處理，協助學生裁切單題圖片、挑選小一～高三 80 題數學卡點，並產生適合 **Gemini Canvas 互動預覽**（或自動降級純對話圖解）的教學 Prompt。

## v7 核心修正（解決對話框直接吐出黑底 HTML 程式碼的問題）

1. **移除預設強制 ```` ```html ... ``` ```` 程式碼區塊限制**：v6 會要求 Gemini 在一般文字對話框直接吐出整段原始碼。v7 在步驟 4 新增 **「呈現方式」切換列**：
   - **`🖥️ Canvas 預覽（推薦・預設）`**：明確指示 Gemini 透過 Canvas 互動預覽呈現，禁止在一般對話框傾倒原始 HTML 原始碼。
   - **`💾 輸出 HTML 原始碼`**：僅供老師／家長想下載 `.html` 存檔、雙擊用瀏覽器開啟或貼到 Google Sites／GitHub Pages 時手動切換。
2. **內建「無 Canvas 自動降級純對話」規則**：若學生當前環境未開啟或沒有 Canvas，Prompt 會命令 Gemini **絕對不要輸出任何原始碼**，立刻自動改用「純對話圖解分鏡模式」（等寬 ASCII／Unicode 比例圖＋`🎬 畫面變化`＋選項）從第 1 步直接引導。
3. **新增第 1 順位救援指令**：「🖥️ 又吐出整段程式碼 → 改預覽或純對話」，同時改寫其餘救援按鈕文案，避免救援時又誘導 Gemini 貼回原始碼。
4. **裁切區補上左側防切字提醒**：提醒框選題目時特別確認**左側題號與每行首字**未被貼邊切斷。
5. **安全偏好升級 (`math_prompt_v7_prefs`)**：從舊版升級時自動沿用年級、提示難度與高中選項，但重設 `deliveryMode = "canvas"`、`mode = "theater"`、`theaterTurns = 1`，確保開啟即用最新版體驗。

## 檔案清單（共 6 個檔案）

- `index.html`：主程式 — 數學圖解動畫問答 Prompt 產生器 v7
- `theater_coin_demo.html`：高中四幕劇場範例 — 投擲 72 次正面介於 20～28 次的機率
- `pineapple_cake_math.html`：國小互動闖關範例 — 五年級鳳梨酥分數應用題（雙視角同步）
- `MASTER_PROMPTS.md`：獨立萬用母提示詞（Canvas 預覽＋自動降級版＋9 句救援指令）
- `.nojekyll`：讓 GitHub Pages 略過 Jekyll 處理，直接載入靜態網頁
- `README.md`：本說明文件

## 上傳／更新 GitHub Pages 步驟

1. 先**解壓縮 `math-gemini-github-v7.zip`**。
2. 進到你的 GitHub Repository 點 **Add file → Upload files**，將解壓縮後的 6 個檔案本身直接拖入覆蓋上傳（勿連外層資料夾），滑到最下方按 **Commit changes**。
3. 新建專案請至 **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**，等約 1～2 分鐘即可開啟專屬網址。
