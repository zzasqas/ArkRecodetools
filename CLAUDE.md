# CLAUDE.md — ArkRecodetools 專案指引

本檔案供 Claude Code 於協作開發時參考，描述專案架構、技術限制與開發注意事項。

---

## 代管服務暫時隱藏 — 恢復方式（2026-07-24 起）

`daikan.html` 頁面本身仍在 repo，只是所有對外入口都用 `DAIKAN_HIDDEN` 標記關掉了。

**恢復步驟**：全域搜尋 `DAIKAN_HIDDEN`，逐一還原下列位置：

| 檔案 | 標記形式 | 還原動作 |
|------|---------|---------|
| `assets/daikan-promo.js` | 第 3 行 `return; // DAIKAN_HIDDEN_RETURN` | 刪除這整行 |
| `assets/header.js` | nav-link 行被 `// DAIKAN_HIDDEN_START/END` 包住並改為 `//` 行內註解 | 反註解那一行，刪除上下兩行標記 |
| `index.html` | 代管選單卡片被 `<!-- DAIKAN_HIDDEN_START … DAIKAN_HIDDEN_END -->` 包住 | 刪除外層 HTML 註解，還原 `<div>…</div>` 本體 |
| `index.html` | `<script>` 標籤被改成 `<!-- DAIKAN_HIDDEN: … -->` | 還原成 `<script src="./assets/daikan-promo.js"></script>` |
| `battle-recorder.html` | JSX 連結被 `{/* DAIKAN_HIDDEN_START … DAIKAN_HIDDEN_END */}` 包住 | 刪除 JSX 註解包夾，還原 `<a>…</a>` 本體 |
| `battle-recorder.html` | `<script>` 標籤被改成 HTML 註解 | 同上，還原 script 標籤 |
| `equip-optimizer.html` | nav 陣列項目行首加了 `// DAIKAN_HIDDEN:` | 刪除行首前綴 `// DAIKAN_HIDDEN: ` |
| `equip-optimizer.html` | `<script>` 標籤被改成 HTML 註解 | 還原 script 標籤 |
| `tier-list/tier-list.html` | 整個 banner block 被 `<!-- DAIKAN_HIDDEN_START … DAIKAN_HIDDEN_END -->` 包住 | 刪除外層 HTML 註解，還原 style + div + script 三段 |
| `README.md` | 代管更新紀錄被 `<!-- DAIKAN_HIDDEN_START … DAIKAN_HIDDEN_END -->` 包住 | 刪除外層 HTML 註解，還原兩行更新紀錄 |

---

## Tier List 社群投票暫停收集 — 恢復方式（2026-08-19 起）

Railway 的投票收集服務已停用。`tier-list.html` 的分級編輯、分享連結、JSON 匯出、官方匯出全部照舊，只有「投票模式 / 提交排名」的入口被關掉。

**恢復步驟**：先確認 Railway 服務已重新啟動並設好 `ADMIN_TOKEN`，再全域搜尋 `TIERLIST_SUBMIT_HIDDEN`：

| 檔案 | 標記形式 | 還原動作 |
|------|---------|---------|
| `tier-list/tier-list.html` | `const SUBMIT_HIDDEN = true;` | 改成 `false`，其餘標記區塊會自動恢復顯示 |
| `tier-list/tier-list.html` | 工具列與使用說明各有一組 `{/* TIERLIST_SUBMIT_HIDDEN_START … END */}` | 只是可讀性標記，`SUBMIT_HIDDEN` 改 false 後不需再動 |
| `README.md` | 「社群 Tier List」段落與工具一覽 | 改回描述投票提交會送出哪些欄位 |
| `tier-list/CLAUDE.md` | `POST /submit` 段落的停用註記 | 刪除註記 |

> ⚠️ **投票資料只存在 Railway 磁碟的 `server/submissions.jsonl`，repo 內沒有副本。**
> 停用或刪除 Railway 服務前，務必先用 `GET /admin/download?token=` 撈一份下來存檔。
> `server/server.js` 的驗證與限流程式碼保持原樣，隨時可重新啟用。

---

## ⚠️ 近期變更（委託協作者更新，2026-05）

對戰紀錄器（`battle-recorder.html`）已英文化並調整角色資料架構，重點如下：

1. **battle-recorder 全面支援中／英切換**（i18n 透過 React Context；沿用右上角既有 EN 鈕／`arkrecode-lang` 事件）。
2. **角色英文名改由 `assets/char-name-data.js` 提供**：該檔每筆已新增 `nameEN` 欄位（由角色別稱試算表同步，共 102 角色）；battle-recorder 啟動時從這裡動態建立「中文正式名 → 英文名」對照。
   - ⚠️ **新增角色時，`char-name-data.js` 也必須填 `nameEN`**，否則該角色在 battle-recorder 英文模式會顯示中文（已同步修正下方「新增角色更新說明」步驟 1）。
   - 註：`character-db.html` CHARACTER_DATA 仍各自保有 `nameEN`（兩處尚未統一），請保持兩邊英文名一致。
3. **別稱儲存改為「疊加式」**：使用者自訂別稱／自訂角色改存新 key `arkrecode_userAliases`（結構 `{ extras: { 正式名: [別稱...] }, customs: [{ name, aliases }] }`），疊加於母檔之上、**不再整份取代**。舊 key `arkrecode_characterAliases` 會在載入時自動遷移一次；載入時並會自動濾除「名稱其實是母檔角色正式名／別稱」的雜訊自訂條目。
4. **英文輸入辨識**：`Utils.convertAlias` 也比對 `nameEN`，輸入英文名會收斂回中文正式名再儲存（儲存值一律維持中文 canonical，確保跨語言一致、不破壞既有紀錄）。角色輸入框自動完成清單已加入英文名。
5. CSV 匯出在英文模式輸出英文（角色名／勝負／排位）；`battle-recorder.html` 載入 `char-name-data.js` 已加 `?v=` 破除快取——**日後更新 `char-name-data.js` 請同步調高該版號**。
6. **角色別稱設定（Character Alias Settings）加入搜尋框**：可依中文名／英文名／暱稱即時過濾母檔角色（角色達 102 個，方便尋找要新增別稱的對象）。
7. 版本號未升（沿用 v2.9.1），待原作者依既有慣例統一升版（見下方「版本號同步」）。

> `character-db.html` 未改動（仍 64 角色、UI 半英文化）；如需一併英文化或擴充角色另議。

---

## 專案概覽

**ArkRecodetools** 是《星隕計劃》（Ark Re:Code）的玩家輔助工具集。主要工具為部署於 GitHub Pages 的靜態前端，使用者資料預設留在瀏覽器；`tier-list/` 的社群投票另有一個部署於 Railway 的小型收集服務。開發文件中的系統描述必須與使用者 README 的資料流說明一致，不能把社群投票誤寫成純本機資料。

---

## 專案架構

```
ArkRecodetools/
├── index.html                          # 主入口頁，工具導覽、使用說明、README 面板
├── battle-recorder.html                # 對戰紀錄器（v2.9.3）
├── character-db.html                   # 角色資料庫（v1.6.4）
├── equip-optimizer.html                # 配裝計算器（v1.6.4）
├── equip-audit.html                    # 裝備健檢（v1.1.0）：讀配裝計算器存在 localStorage 的裝備
├── mechanics.html                      # 機制查表（v1.0.0），資料在 data/mechanics.js
├── gvg-char-strength.html              # 團戰角色強度（產生檔，不要手改）
├── stat-twins.html                     # 角色數值模板對照表，說明見 STAT_TWINS.md
├── roster-viewer.html                  # 角色列表檢視器（v1.0.4）：元素色卡、篩選、分享連結、匯出圖片、本機快取
├── roster-catalog.js                   # 完整角色目錄（id→名/英名/元素/職業/星），由 gen_roster_catalog.py 產生
├── arkrecode-roster-capture.user.js    # Tampermonkey 腳本：攔截登入 API 擷取角色清單（v1.0.3）
├── rta-dashboard.html                  # RTA 對戰分析：本機匯入、累積、去重；P1/P2 僅指選角方，排除不完整／未進場／勝方零分紀錄
├── arkrecode-rta-capture.user.js       # Tampermonkey 腳本：匯出 RTA 對戰 JSON
├── chrome-extension/                   # Chrome 外掛版擷取工具（同功能，manifest v3）
│   ├── manifest.json
│   ├── capture.js
│   └── README.md
├── chars.csv                           # 角色基礎數值資料（含版本標頭 version:YYYYMMDD）
├── build_recom.csv                     # 推薦配裝資料
├── data/
│   └── community_gvg.json             # 社群 GvG 資料
├── scripts/
│   └── gen_roster_catalog.py          # 從 chars.csv 產生 roster-catalog.js
├── tier-list/                          # 社群 Tier List（v0.2.0）前端與維護說明
├── server/                             # Express 收集服務，部署於 Railway；僅接收主動提交的 Tier List 投票
├── README.md                           # 使用者說明文件（同時作為 index.html 的 README 面板內容）
└── CLAUDE.md                           # 本檔案
```

---

## 技術架構與限制

### 技術棧

| 技術 | 用途 | 載入方式 |
|------|------|----------|
| React 18 | UI 框架 | CDN（unpkg） |
| Babel Standalone | 瀏覽器端 JSX 轉譯 | CDN（unpkg） |
| Tailwind CSS | 樣式 | CDN |
| 原生 JS | index.html 腳本邏輯 | inline `<script>` |

### 核心限制：以靜態前端為主

- 除既有的 `server/` Tier List 收集服務外，**不可**為其他工具新增 Node.js、Express、Python Flask/FastAPI 或伺服器端邏輯，除非需求明確批准。
- **不可**使用需要 build 步驟的打包工具（Webpack、Vite 等），所有 JSX 在瀏覽器端由 Babel 即時轉譯
- **不可**使用需要 `npm install` 的套件（CDN 除外）
- 使用者資料預設以 `localStorage` 或本機匯入檔保存。例外要在 README 中明確說明：使用者自行設定的 Google Apps Script，以及使用者主動送出的社群 Tier List 投票。

### 匯入資料與隱私邊界

- JSON 檔、URL fragment、localStorage 舊快取和遊戲 API 回應都視為不可信資料；先做大小／結構／欄位驗證，再儲存或渲染。
- 匯入的帳號名、玩家名、角色 ID 等文字不得直接拼進 `innerHTML`；使用 DOM 節點與 `textContent`，或在無法避免的靜態模板中完整 HTML escape。
- README 面向前端使用者，描述「資料去哪裡、何時會離開瀏覽器、使用者如何控制」；本檔與 `tier-list/CLAUDE.md` 面向開發者，描述格式、維護責任與部署邊界。兩種文件不可互相矛盾，也不可記錄實際 Token、Cookie、Session、密碼或私有 URL。

### 內容安全政策（CSP）

`battle-recorder.html` 設有嚴格的 CSP，允許的外部來源：
- `https://unpkg.com`（React、Babel）
- `https://cdn.tailwindcss.com`
- `https://script.google.com` / `https://script.googleapis.com`（Google Sheet 同步）
- `https://raw.githubusercontent.com`（CSV 資料載入）

新增外部資源時必須同步更新 CSP meta 標籤。

`roster-viewer.html`、`rta-dashboard.html` 與 `rta-char.html` 的 inline script 以 CSP SHA-256 hash 白名單執行，未使用 JavaScript 的 `'unsafe-inline'`。修改這三頁 inline `<script>` 後，必須重新計算並更新對應 CSP hash，並確認頁面沒有 HTML inline event handler（例如 `onclick=`、`onerror=`）。

### Google Analytics（GA4）

GA 追蹤由 `assets/analytics.js` 統一處理（Measurement ID：`G-N546VFREGT`）。

**每個新頁面都必須加入下列兩項，否則 GA 不會記錄該頁流量：**

1. 在 `</head>` 前加入 script 標籤：
   - 根目錄頁面：`<script src="./assets/analytics.js"></script>`
   - 子目錄頁面（如 `tier-list/`）：`<script src="../assets/analytics.js"></script>`

2. CSP 若有設定，`script-src` 需含 `https://www.googletagmanager.com`，`connect-src` 需含 `https://www.google-analytics.com https://www.googletagmanager.com`。使用 `connect-src 'none'` 的嚴格 CSP 頁面尤其注意。

**目前已加入 GA 的頁面**（2026-08-13 確認）：
`index.html`、`battle-recorder.html`、`character-db.html`、`equip-optimizer.html`、`daikan.html`、`guild-battle.html`、`rta-dashboard.html`、`rta-char.html`、`roster-viewer.html`、`mechanics.html`、`stat-twins.html`、`tier-list/tier-list.html`、`banned-list.html`、`gvg-char-strength.html`

> ⚠️ **`banned-list.html` 不要手改**——它是由上游工具專案的匯出腳本整份產生的，
> 每次官方公告新名單就重產覆蓋，手改會被蓋掉。GA 由產生器自動寫進去。
> 產生指令見 `CLAUDE.local.md`。
> 這頁**刻意不從 `index.html` 連過去**（靠社群自行流傳），所以不用加工具卡片。

---

## 各工具功能簡介

### `index.html` — 主入口頁

- 工具導覽卡片（對戰紀錄器、角色資料庫、配裝計算器）
- 使用說明區塊
- 右下角 README 側邊面板（動態 fetch `README.md` 並解析 Markdown）
- 支援中英文切換（`data-lang="zh"` / `data-lang="en"`），語言偏好存於 `localStorage`

**版本標籤維護**：每次工具版本更新時，需同步修改對應工具卡片的 `<span class="tool-meta">` 內容。

### `battle-recorder.html` — 對戰紀錄器

- 記錄 PvP 對戰結果（對手陣容、我方陣容、勝負、備註）
- 角色暱稱系統：支援中英文別名搜尋，別名快取於 `localStorage`
- 策略推薦：根據歷史資料分析常見對手組合
- 速度計算器（預設開啟）
- 可選連接使用者自己的 Google Sheet（透過 Google Apps Script）

### `character-db.html` — 角色資料庫

- 從 GitHub raw 載入 `chars.csv` 與 `build_recom.csv`
- 依屬性（火／水／木／光／暗）與職業篩選角色
- 顯示角色基礎數值、固有爆率爆傷
- 推薦配裝 Popup：點擊角色卡片查看建議套裝與屬性門檻
- 點擊「套用並前往配裝」跳轉配裝計算器並帶入參數

### `equip-optimizer.html` — 配裝計算器

- 匯入裝備 JSON（由靈燕瀏覽器外掛從遊戲匯出）
- A/B 兩種優化模式，依屬性權重篩選裝備組合
- 計算符合條件的最佳 8 組裝備
- 手動配套（ManualPicker）、多角色裝備鎖定（SuperLock）
- 已配裝備可下載匯出，配置快取於 `localStorage`
- 「含已鎖定裝備」預設勾選，會搜尋其他角色鎖定的裝備；超級鎖定則一律排除

#### 候選池規則（`buildCandidates`，v1.6.3 起）

搜尋是六個部位的窮舉，所以每個部位先篩成一小池，上限 `poolCap`：快速 12、標準 24、深度 36。順序不可對調：

1. 先放保底名額：需求套裝、速度、有下限或有權重的屬性。
2. 再用綜合分數高的裝備補滿。
3. 最後依分數由高到低排序，超時停止時才會先試過較好的裝備。

> ⚠️ 若先放高分裝備，快速模式的 12 個名額會被占滿，套裝或速度條件會變成找不到結果（2026-12-26 用 709 件裝備實測，14 組有 5 組失敗）。
> ⚠️ `const` 在宣告前使用不會報錯：Babel 會轉成 `var`，值是 `undefined`。改候選池後要確認每個部位的候選數不是 0。

### `roster-viewer.html` — 角色列表檢視器（v1.0.4）

- 使用 **Tampermonkey 腳本**（`arkrecode-roster-capture.user.js`）或 **Chrome 外掛**（`chrome-extension/`）從遊戲登入 API 擷取角色清單 JSON，不碰帳密
- 匯入 JSON 後，以元素色卡（暗光火水木排序）顯示擁有角色，支援元素／職業／星級篩選
- 顯示每個角色的實際星級（含突破第 6 顆）與副本數
- **🔗 複製分享連結**：把篩選後的角色清單壓進網址，對方點開即看到，免安裝工具
- **🖼️ 匯出成圖片**：產生 PNG 一鍵下載，適合貼 Discord 或分享帳號角色
- 角色頭像優先顯示 `assets/char-art/` 本機 WebP，次選 wiki 來源，最後降級為元素色底＋名字
- 匯入後的角色清單存於 `localStorage`（key `arkrecode_roster`），重開頁面自動帶回；篩選條件不存，一律回預設。
  分享連結（`#data=`）優先於快取，且**不會覆蓋**使用者自己的快取；快取讀回時會重跑一次 `normalizeRoster` 驗證，壞掉就自動清除
- 角色目錄由 `roster-catalog.js` 提供（`scripts/gen_roster_catalog.py` 從 `chars.csv` 產生），不依賴 fetch，`file://` 本機也能跑

---

## 資料檔案格式

### `gvg-char-strength.html` — 團戰角色強度（產生檔，不要手改）

- 由上游工具專案的產生器整份產生，GA／回首頁連結由產生器加；產生指令見 `CLAUDE.local.md`
- 頭像讀本 repo `assets/char-icons/<中文名>.webp`（缺的退 `char-art/`），縮圖內嵌；新角色沒頭像會畫首字圓點

### `chars.csv`

第一行為版本標頭：`version:YYYYMMDD`
後續每行為一個角色的資料欄位，包含名稱、屬性、職業、基礎數值等。

### `build_recom.csv`

推薦配裝資料，對應角色的套裝建議與屬性權重。

---

## 開發注意事項

### 版本號規則

每個工具各自編版號，互不連動，相同號碼只是巧合。README 更新紀錄標題一律寫「版號 — 工具名：內容」。

- 末碼：修 bug、改說明；角色資料庫新增角色或改數值也算
- 中碼：新增使用者看得到的功能
- 只改 `chars.csv` 不升配裝計算器的版號，只改 CSV 第一行的 `version:`
- 還在 Beta、沒有版號的：RTA 對戰分析（含 `rta-char.html`）、團戰角色強度
- `tier-list.html` 匯出 JSON 的 `version:'0.1.0'` 是檔案格式版本，不跟著畫面版號改
- 角色列表檢視器、機制查表的頁面上沒有版號，只標在 README、首頁與本檔

### 版本號同步

每次更新工具版本時，需同步修改以下所有位置（以對戰紀錄器 battle-recorder.html 為例）：

| 檔案 | 位置 | 說明 |
|------|------|------|
| `battle-recorder.html` | `<title>` 標籤 | 工具頁面標題 |
| `battle-recorder.html` | `<div class="author-info">` | 右下角版本浮水印 |
| `battle-recorder.html` | `• 版本：v2.x.x` li 項目 | About/說明欄顯示版本 |
| `battle-recorder.html` | `version: '2.x.x'` | 匯出 JSON 版本欄位 |
| `battle-recorder.html` | `exported_by: 'ArkRecode_v2.x.x'` | 匯出安全標記 |
| `battle-recorder.html` | `歡迎使用 ArkRecode v2.x.x` alert | 首次使用歡迎訊息 |
| `battle-recorder.html` | `!['...'].includes(dataVersion)` 陣列 | 舊版升級清除邏輯白名單（加入新版號） |
| `battle-recorder.html` | `dataVersion !== '2.x.x'` | 版本升級偵測條件 |
| `battle-recorder.html` | `localStorage.setItem('arkrecode_dataVersion', '2.x.x')` | localStorage 版本寫入 |
| `battle-recorder.html` | `歡迎首次使用 ArkRecode v2.x.x` console.log | 首次使用 log |
| `battle-recorder.html` | `ArkRecode 對戰紀錄器 v2.x.x` h1 標題 | 頁面內標題 |
| `battle-recorder.html` | `ArkRecode 對戰紀錄器 v2.x.x` footer 文字 | 頁尾版本 |
| `battle-recorder.html` | 版本說明 h2 及 h4 標題 | 更新說明區塊標題 |
| `index.html` | 對應工具卡片的 `<span class="tool-meta">` | 首頁版本標籤 |
| `README.md` | 工具一覽表對應列 | 說明文件版本欄 |
| `README.md` | `## 更新紀錄` 區塊（最上方新增） | 版本更新條目 |

**公會戰紀錄器（guild-battle.html）版本同步位置相同，請比照處理。**

> **快速做法**：在編輯器全域搜尋舊版號（例如 `2.9.0`），逐一替換為新版號，再新增 changelog 條目即可。

---

## 資料架構與維護地圖

### 資料檔案全覽

本專案的角色資料分散在多個檔案，各有不同職責與使用工具。

| 檔案 | 資料內容 | 格式 | 使用工具 | 維護頻率 |
|------|----------|------|----------|----------|
| `assets/char-name-data.js` | 本名 + **nameEN** + id(H###) + 別名 | JS global | battle-recorder, guild-battle, tier-list, **character-db（搜尋）** | 新角色 / 補暱稱（新角色 nameEN 必填）|
| `chars.csv` | 完整數值（攻防生速、爆率爆傷、被動）| CSV 22 欄 | equip-optimizer（fetch）, tier-list/chars-data.js 生成來源 | 新角色 / 版本數值更新 |
| `character-db.html` CHARACTER_DATA | nameCN + nameEN + attribute + job + rarity（別名已移至 char-name-data.js） | JS inline 陣列 | character-db（僅此） | 新角色（必須手動更新） |
| `build_recom.csv` | 推薦套裝、屬性權重、速度門檻 | CSV | character-db（fetch） | 有推薦配裝資料時 |
| `tier-list/chars-data.js` | 角色精簡數值（速度、攻防生、爆率爆傷） | JS global | tier-list（CHARS_DATA） | 從根目錄 chars.csv 手動生成後覆蓋 |
| `assets/official-tierlist.json` | 開發者官方 Tier 分級（S/A/B/C/D × 模式） | JSON | character-db（fetch） | 排好 tier 後用「★ 官方匯出」更新 |
| `assets/char-wiki-data.json` | Wiki（解包 MASTER DB）爬回的上市日期 + 屬性/職業/星級 + E7 對應角色（236 筆，221 筆有 e7Name） | JSON | `scripts/gen_unreleased_list.py`（只拿英文名、E7、上市日）；RTA 研究 | 需重爬時跑 `python scripts/sync_wiki_e7.py`（**2026-11 起 wiki 回 403，跑不動**）；注意欄位是小寫 `e7Name`，不是 `E7`。未上市清單＋技能表改從遊戲 master.db 生：`python scripts/gen_unreleased_list.py <master.db>`（取得方式見 `CLAUDE.local.md`），輸出 `research/未上市角色清單.md`（進版控）與 `research/未上市角色技能.md`（本機） |

### 已知重複點（每次維護需注意）

**① ~~暱稱重複~~ → 已整合**

character-db.html 現在直接讀 `char-name-data.js`（透過 aliasLookup）。暱稱只需維護 `char-name-data.js` 一份，character-db 自動取用。

**② ~~`tier-list/chars.csv` 冗余~~ → 已刪除**

`tier-list/chars.csv` 已刪除。`tier-list/chars-data.js` 的唯一上游是根目錄 `../chars.csv`，跑 `python scripts/gen_chars_data.py` 自動重新生成即可（見 `tier-list/CLAUDE.md`）。

**③ `character-db.html` CHARACTER_DATA 必須手動更新**

character-db.html **不會**自動讀 chars.csv，所有角色資料（nameCN/EN/attribute/job/rarity）都內嵌在 HTML 的 `CHARACTER_DATA` 陣列中。新角色必須手動加入。

---

### 跨專案同步

`assets/char-name-data.js` 不只本 repo 在用，另一個**私有工具專案**也以它為角色識別母檔
（中文名 / nameEN / StaticID / 暱稱）。因此：

- 新增角色時 **`id`（StaticID）必填**，否則下游同步腳本認不出角色。
  ID 查詢：<https://arkrecodewiki.miraheze.org/wiki/Members/Infotable>
  （H1xx~H2xx = 主線；H6xx = vtuber/聯動；H8xx = 熊熊系列）
- 本 repo 這邊改完就算完成，下游同步是另一個 repo 的事。

> 同步腳本名稱、路徑與完整 checklist 一律寫在 `CLAUDE.local.md`（不進版控）。

### 各欄位的單一來源

| 資料欄位 | 唯一權威來源 | 注意事項 |
|----------|-------------|----------|
| 角色本名（中文） | `chars.csv` 第一欄 | 其他地方的 name 必須與此一致 |
| 角色英文名 | `character-db.html` CHARACTER_DATA.nameEN **＋ `assets/char-name-data.js` nameEN** | 兩處都有、需保持一致；battle-recorder/guild-battle 讀 char-name-data.js，character-db 用自己的 |
| 暱稱/別名 | `assets/char-name-data.js` | character-db 另有一份，需同步 |
| 遊戲 ID（H###） | `assets/char-name-data.js` id 欄 | 僅供參考，工具實際未使用 |
| 戰鬥數值 | `chars.csv`（根目錄） | equip-optimizer 直接讀；tier-list 透過 chars-data.js 讀 |
| 屬性/職業（中文） | `chars.csv`（火/水/木/光/暗、狙擊/術師/…） | |
| 屬性/職業（英文） | `character-db.html` CHARACTER_DATA | fire/water/nature/light/dark |
| 推薦配裝 | `build_recom.csv` | |
| 官方 Tier 評級 | `assets/official-tierlist.json` | 由「★ 官方匯出」按鈕生成 |

---

### 新增角色更新說明

新角色加入遊戲時，依序更新以下檔案：

| 步驟 | 檔案 | 必要 | 說明 |
|------|------|------|------|
| 1 | `assets/char-name-data.js` | ✅ 必須 | 加入 `{ name: '本名', nameEN: '英文名', id: 'H???', aliases: ['本名', '暱稱1', ...] }`。**`nameEN` 與 `id`（StaticID）皆必填**：nameEN 缺漏 battle-recorder 英文模式會顯示中文；id 缺漏下游同步腳本無法識別角色（ID 查 [wiki](https://arkrecodewiki.miraheze.org/wiki/Members/Infotable)）。更新後建議調高 battle-recorder 載入該檔的 `?v=` 版號 |
| 2 | `chars.csv`（根目錄） | ✅ 必須 | 在同屬性區塊末行加入數值，**⚠️ 同步更新第一行版本標頭 `version:YYYYMMDD`**（忘記改版本號 → equip-optimizer 瀏覽器快取不更新 → 新角色完全不出現）。**插入務必用 Edit 工具**（Grep 找到同屬性最後一行→Edit 追加），不要用 PowerShell 陣列操作（trailing newline 會產生重複行）。 |
| 3 | `tier-list/chars-data.js` | ✅ 必須 | 跑 `python scripts/gen_chars_data.py`，從 `chars.csv` 自動重新生成（**腳本存在，不要手動編輯**） |
| 4 | `character-db.html` CHARACTER_DATA | ✅ 必須 | 陣列末尾加入 `{ id, nameCN, nameEN, aliases, attribute, job, rarity }`。attribute 用英文（fire/water/nature/light/dark），job 用英文（warrior/defender/vanguard/caster/sniper/medic）。**注意：遊戲內「刺客」= vanguard** |
| 5 | `battle-recorder.html` 版本升版 | ✅ 必須 | 全域搜尋舊版號並替換（同時更新版本白名單陣列、dataVersion 比對字串、char-name-data.js `?v=` 版號），詳見上方「版本號同步」表格 |
| 6 | `index.html` / `README.md` | ✅ 必須 | 工具卡片版本標籤與更新紀錄同步升版 |
| 7 | `build_recom.csv` | 🔶 建議 | 有推薦配裝時加入 |
| 8 | `assets/official-tierlist.json` | 🔶 視情況 | 排好 tier 後用「★ 官方匯出」更新 |
| 9 | **下游同步** | ✅ 必須 | 步驟見 `CLAUDE.local.md`（不進版控） |

> battle-recorder、guild-battle 只讀 char-name-data.js，步驟 1 完成後自動生效，不需額外動作。

#### `chars.csv` 欄位填寫說明

> **數值來源**：社群 Google Sheet「角色基礎數值」分頁（公開，可直接 `export?format=csv&gid=1182714124` 抓）。R~U 欄（表頭空白）依序是爆率、爆傷、命中、抗性的加成；表上沒有星級、職業、突破類型。小圖用 wiki `Icon_Head_S_H???.png` 轉成 `assets/char-art/<中文名>.webp`。


欄位順序：`角色本名, 星級, 屬性, 職業, 基礎攻擊, 基礎防禦, 基礎生命, 基礎速度, 攻擊加成, 防禦加成, 生命加成, 速度加成, 總攻擊, 總防禦, 總生命, 總速度, 爆擊率(%), 爆擊傷害(%), 狀態命中(%), 狀態抗性(%), 被動加成類型, 被動額外效果`

- **加成欄**：裝備加成（攻/防/血）填實際數值；速度加成一般為 0 或小正整數。
- **總值欄**：= 基礎 + 加成。
- **爆擊率(%)**：填角色**完整解鎖後的固有總爆率**（含基礎 15% + 固有加成 + 潛能加成），例如 `15+12+15=42` 就填 `42.0`。
- **爆擊傷害(%)**：無特殊加成填 `150.0`。
- **被動加成類型**：填潛能解鎖的屬性類型，如 `暴擊率`、`攻擊力%`、`狀態命中` 等；無潛能加成填空。
- **被動額外效果**：填被動技能的附帶效果說明（非潛能），如 `暴擊率 +15%`；無則留空。
- **其他沒提的欄位**：與常態角色相同（加成為 0，抗性為 0）。

---

### 雙語內容維護

`index.html` 使用 `data-lang="zh"` / `data-lang="en"` 屬性控制顯示語言。新增或修改文字內容時，中英文版本都需更新，避免遺漏。

### localStorage 鍵名

各工具的資料存於 `localStorage`，修改鍵名或資料結構時需考慮向下相容，或在版本升級時提供清除舊快取的機制（參考 battle-recorder.html v2.7.0 的升級清除邏輯）。

### CSV 更新

`chars.csv` 更新後**必須**同時更新版本標頭（`version:YYYYMMDD`），以便客戶端判斷是否需要重新載入。

> ⚠️ **版本號是 equip-optimizer 瀏覽器快取的唯一 key**。`equip-optimizer.html` 用 localStorage 快取解析後的角色資料，只有版本號與快取不同時才重新讀取 CSV。改了資料但沒改版本號 → 使用者永遠看到舊資料、新角色不出現。強制清快取：DevTools → Application → Local Storage → 刪除 `arkrecode_chars_version`。

### README.md 同時作為面板內容

`README.md` 會被 `index.html` 動態 fetch 並解析顯示於 README 側邊面板。使用的是簡易自製 Markdown 解析器（支援 h1~h3、粗體、斜體、連結、code、hr、blockquote、清單、表格）。表格儲存格內不能放 `|`，也不支援合併儲存格；其他複雜 Markdown 語法請勿使用。

### 裝備部位判斷邏輯（equip-optimizer.html）

靈燕外掛匯出的裝備 JSON **不含部位欄位**，部位須由程式推斷。遊戲靜態資料表以 StaticID 直查部位，但該表未隨 JSON 匯出，故採以下三層策略：

#### 第一層：特殊前綴對映表（SPECIAL_PFX_SLOT）

E042～E045、E050 不符合「末位 1-6 = 部位」慣例，以主屬性→部位個別對映。新增時需由玩家回報後手動補入。

#### 第二層：StaticID 末位數字（普遍規則）

不在特殊表內、末位是 1-6 的，直接對應部位，不需要前綴白名單。

| 末位數字 | 部位 |
|----------|------|
| 1 | 武器 |
| 2 | 頭盔 |
| 3 | 鎧甲 |
| 4 | 項鍊 |
| 5 | 戒指 |
| 6 | 鞋子 |

#### 第三層：主屬性 Fallback

| 主屬性 | 判斷部位 | 是否唯一 |
|--------|----------|----------|
| AttackValue（攻擊值） | 武器 | ✓ 唯一 |
| HPValue（生命值） | 頭盔 | ✓ 唯一 |
| DefenceValue（防禦值） | 鎧甲 | ✓ 唯一 |
| SpeedValue（速度值） | 鞋子 | ✓ 唯一 |
| CriticalRate / CriticalDamageRate（暴率/暴傷） | 項鍊 | ✓ 項鍊獨有 |
| EffectHitRate / ResistanceRate（命中/抗性） | 戒指 | ✓ 戒指獨有 |
| AttackRate / HPRate / DefenceRate（攻擊%/生命%/防禦%） | 由使用者確認 | ✗ 三部位共用，**無法靠主屬性分辨** |

攻擊%/生命%/防禦% 三種主屬性同時可出現於項鍊、戒指、鞋子，無法靠主屬性判斷，會跳出部位確認視窗請使用者選。

#### localStorage 部位 Mapping 持久化

key：`arkrecode_slot_map`，格式 `{StaticID: "部位"}`（例：`{"E0501":"戒指"}`）。

此 key **與裝備資料獨立**，清除裝備（`arkrecode_equips`）時不得一併刪除。
匯入流程：解析時先查此 map → 有記錄直接用 → 無記錄才彈出部位確認 Modal → 確認後寫入此 map。

#### 新增特殊裝備前綴的處理流程

1. 符合末位 1-6 慣例 → 不用處理。
2. 不符合慣例 → 請玩家對照遊戲確認部位後，加入 `SPECIAL_PFX_SLOT`。

---

## research/ — 攻略研究與筆記（不進版控）

`research/` 整個資料夾在 `.gitignore`，內容是攻略分析、強度表、選角筆記，純文字、改動頻繁，Railway 不讀、網頁工具不讀，不需要每次 commit。

**要把某份分享出去時才單獨加：**
```bash
git add -f research/RTA_選角速查.md
```

### 目前放了什麼

| 檔案 | 內容 |
|---|---|
| `research/RTA_攻略_2026-07.md` | RTA 完整研究筆記：機制對照、E7 角色對應、十二職能分類、角色評級、選角模板、對策矩陣、缺口分析 |
| `research/RTA_選角速查.md` | 可分享版：選角順序模板 + 對策矩陣 + 通用指引，無個人角色池資訊 |
| `research/data/rta_2026-07-25.json` | 7 月版強度表（119 列，含 H-ID／繁中名／持有／E7 對應） |
| `research/data/rta_raw.json` | 5 月版強度表（欄位較完整：裝備／面板／常見反制手段／RTA順序） |

### 常見研究主題

- **RTA（真人 4v4 選角/Ban）**：強度表（`rta_*.json`）＋選角邏輯（`RTA_攻略`）＋可分享速查（`RTA_選角速查`）
- **角色 × E7 對照**：`assets/char-wiki-data.json`（版控內）；重爬用 `scripts/sync_wiki_e7.py`
- **GVG 防守配隊**：分析在另一個私有專案，有 Wilson 下界 + 佔比篩選邏輯

### RTA 選角十二職能分類（研究筆記用的統一術語）

這是 E7 RTA 社群的功能分類，**不是遊戲內建六職業**（遊戲職業決定數值模板；職能決定「這張卡在隊伍裡負責哪件事」）。攻略筆記和選角速查中的①②③…編號即指此：

①開場拉條 ②群體收割 ③單點斬首 ④破防 ⑤淨化 ⑥群免/護盾 ⑦退條/延遲 ⑧控制 ⑨肉隊核心 ⑩反擊陣地 ⑪閃避/隱身 ⑫技術牌
