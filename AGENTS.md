# Repository Agent Guidelines (`blog-novelist`)

## 新增作品或角色時必須產生角色圖片

每當在本專案建立新小說、或在 `reader/library.json`（及 `novels/<slug>/`）新增角色時，Agent 必須同步完成以下步驟：

1. **產生角色頭像圖片**：
   - 使用 `image-generator` subagent 為每位新角色產生 `1:1` 正方形頭像。
   - **風格要求**：動畫／微 Q 版（grounded anime / slightly chibi）賽璐璐風格，貼合故事時代與氛圍，**不要過度美化或偶像化**，保留自然平凡的人物特徵。
2. **存放位置與命名**：
   - 將圖片儲存於 `reader/images/characters/<novel-slug>-<character-id>.jpg`（或 `.png`）。
3. **更新 `reader/library.json`**：
   - 在每個角色物件中填寫 `"avatar": "images/characters/<novel-slug>-<character-id>.jpg"`。
4. **避免快取舊資料**：
   - 更新 `reader/library.json` 後，視需要一併更新 `reader/index.html` 中 `fetch('library.json?v=...')` 的版本參數，確保嵌入部落格 iframe 時能立即載入最新角色圖片。
