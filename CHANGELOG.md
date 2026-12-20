# 專案變更紀錄 (CHANGELOG)

本文件詳實記錄了此個人專業履歷與跨界作品集網站（Masa Portfolio）的所有開發歷程與修正細節，方便日後維護與查閱。

---

## [v1.1.32] - 2026-12-20

### 新增與優化功能
- **第 88 場馬拉松完賽紀錄登錄 (88th Marathon Milestone - 2026 南鯤鯓馬拉松)**：
  - 成功完成第 88 場賽事：**2026 南鯤鯓馬拉松**（2026/12/20，全馬組，完賽時間 `05:00:36`）。
  - 全站同步更新馬拉松完賽總數至 **88 場**，並於 `RACES_DATABASE` 與 `5. marathon.txt` 新增第 88 筆完賽紀錄。
- **全新 GPX 跑步軌跡資料集擴充 (GPX Running Track trk_101 Integration - 101 Tracks)**：
  - 自 `GARMIN_CONNET_TRACK/marathon_gpx/2026-12-20_北門區_跑步.gpx` 提取並解析高精度 GPS 軌跡（18,025 點）。
  - 經 RDP 幾何平滑抽樣優化（212 點，總里程 43.14 km，累計爬升 249 m），新增軌跡代號 `trk_101`（`2026-12-20 南鯤鯓馬拉松 北門區`）。
  - 同步更新 `running_tracks_data.json` 與 `running_tracks_data.js`，預載軌跡總數達 **101 筆真實足跡**。
- **全站雙語 (i18n) 辭典與最後更新時間同步 (Bilingual i18n & Cache Bump)**：
  - 更新 `I18N_DICT` 中英文版本之 Hero 簡介（含 `hero_desc_no_lit`）、Running 標題引言、賽事清單總表標題與頁尾時間戳。
  - 提升資產快取版本至 `v1.1.32`（`script.js?v=1.1.32`），更新全站導航欄與頁尾之最後更新時間為 `2026-12-20 19:02`。
- **三大發行版本雙向同步與 Base64 資產完整性防護 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大端：動態模組化 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與列印/典藏版 `resume_Masa_Hsin_Lung_Tu.html`。
  - `resume_Masa_standalone.html`（25 處 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（23 處 Base64 資產）完整性校驗 100% 通過，原有資產無損無溢漏。

## [v1.1.30] - 2026-12-10

### 新增與優化功能
- **台語文學頁面可逆式開關（GitHub Pages 專屬，`ENABLE_LITERATURE` Feature Flag）**：
  - 於 `script.js` 頂部新增 `const ENABLE_LITERATURE = false;` 功能開關，於 GitHub Pages 版（`index.html`、`style.css`、`script.js`）完整隱藏台語文學分頁（`#lit`）及全站文學相關提及（導覽列連結、Hero 徽章與自介段落、名片標籤與 9 本著作統計／金典獎成就徽章、聯絡區文學文案、台文博覽會連結與頁尾標語）。
  - 保留所有文學資料庫與 HTML 結構不刪除，並於 `I18N_DICT` 同步建立中英文 `*_no_lit` 變體；直接造訪 `#lit` 時自動導回 `#tech`。
  - 於 `style.css` 新增 `body.lit-disabled` 樣式規則，隱藏 `.lit-only` 區塊並自動調整主分頁為 2 欄（`1fr 1fr`）及名片背面數據為 3 欄（`repeat(3, 1fr)`）。
  - 提升資產快取版本至 `v1.1.30`（`style.css?v=1.1.30`、`script.js?v=1.1.30`）。
  - **版本範圍說明**：依需求僅套用於 GitHub Pages 線上版（`index.html` / `style.css` / `script.js`），單檔案版 `resume_Masa_standalone.html` 與典藏版 `resume_Masa_Hsin_Lung_Tu.html` 維持原貌未更動；未來僅需將 `ENABLE_LITERATURE` 改回 `true` 即可一鍵恢復完整台語文學內容。

## [v1.1.29] - 2026-11-29

### 新增與優化功能
- **Semiconductor Test Analytics 影片展示擴充 (Video 3 Integration - PCM Corner & Sweet Spot Analyzer)**：
  - 在 `#tech` 科技專案區的 **Semiconductor Test Analytics Video Hub** 精選展示橫幅中，同步更新為三大工具架構：「三大分析工具，同一個核心目標：找出變更了什麼、以及為什麼 (Three tools, one goal: find what changed, and why)」。
  - 新增 **PCM Corner & Sweet Spot Analyzer** 專案卡片，收錄高畫質實機展示圖（`project7.jpg`，1280x720），呈現二元二次反應曲面法（Quadratic RSM）、多約束重疊分析、1D/2D 製程最佳操作區間（Sweet Spot）與安全操作窗口求解。
  - 卡片標題與橫幅皆新增「🎬 Video Demo (3:22)」直達按鈕，無縫鏈結至專屬展示頁面 `#pcm-corner-analyzer`。
- **全站雙語 (i18n) 辭典與最後更新時間同步 (Bilingual i18n & Cache Bump)**：
  - 更新 `I18N_DICT` 中英文版本之 Video Hub 橫幅副標題、說明文案、PCM 影片直達按鈕與標題提示。
  - 提升資產快取版本至 `v1.1.29`（`style.css?v=1.1.29`、`script.js?v=1.1.29`）。
  - 更新全站導航欄與頁尾之最後更新時間為 `2026-11-29 08:45`。
- **三大發行版本雙向同步與 Base64 資產完整性防護 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大端：動態模組化 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與列印/典藏版 `resume_Masa_Hsin_Lung_Tu.html`。
  - `resume_Masa_standalone.html`（25 處 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（23 處 Base64 資產）完整性校驗 100% 通過，原有資產無損無溢漏。

## [v1.1.28] - 2026-11-27

### 新增與優化功能
- **Semiconductor Test Analytics 影片展示整合 (Video Hub & Interactive Demos Integration)**：
  - 在 `#tech` 科技專案區上方新增 **Semiconductor Test Analytics Video Hub** 精選展示橫幅，直通完整展示站台（`https://sinliongtoo.github.io/semiconductor-test-analytics-videos/`）。
  - **STDF Sanity Checker (Card 5)** 新增「🎬 Video Demo (6:31)」直達按鈕，快速預覽完整規格檢查、邊界值防禦與測試時長分析之影片展示。
  - **ECID Spatial Outlier Detection System (Card 6)** 新增「🎬 Video Demo (3:43)」直達按鈕，直達晶圓空間異常離群檢測與良率追溯之影片展示。
  - **MIT Professional Education 專業證書卡片** 新增「Verified Certificate & Videos」鏈結，一鍵檢視 MIT No Code AI & Machine Learning 專業認證與影片專區。
- **全站雙語 (i18n) 辭典與最後更新時間同步 (Bilingual i18n & Cache Bump)**：
  - 更新 `I18N_DICT` 中英文版本之 Video Hub 橫幅標題、副標題、按鈕文字與卡片直達標籤。
  - 提升資產快取版本至 `v1.1.28`（`style.css?v=1.1.28`、`script.js?v=1.1.28`）。
  - 更新全站導航欄與頁尾之最後更新時間為 `2026-11-27 14:45`。
- **三大發行版本雙向同步與 Base64 資產完整性防護 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大端：動態模組化 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與列印/典藏版 `resume_Masa_Hsin_Lung_Tu.html`。
  - 嚴格維持 Base64 圖檔資產完整性，`resume_Masa_standalone.html`（24 處 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（22 處 Base64 資產）無損無溢漏。

## [v1.1.27] - 2026-11-24

### 新增與優化功能
- **第 87 場馬拉松/超馬越野完賽紀錄登錄 (87th Marathon & 12th Ultra Milestone - 2026 第十屆 FORMOSA TRAIL 75K)**：
  - 成功完成第 87 場賽事、第 12 場超級馬拉松/越野挑戰：**2026 第十屆 FORMOSA TRAIL**（75K 越野組，實際跑步距離約 83.99 km，完賽時間 `15:33:19`，地點：南投縣埔里鎮）。
  - 全站同步更新馬拉松完賽總數至 **87 場**、超馬/越野挑戰更新至 **12 場**（包含 53 場全馬、12 場超馬/越野挑戰、19 場半馬、1 場其他賽事）。
  - 更新 `5. marathon.txt` 賽事紀錄資料庫與個人履歷名片完成賽事徽章。
- **全新 GPX 跑步軌跡資料集擴充 (GPX Running Track trk_100 Integration - 100 Tracks Milestone)**：
  - 自 `GARMIN_CONNET_TRACK/marathon_gpx/2026-11-21_埔里鎮_越野跑.gpx` 提取並解析高精度 GPS 軌跡（56,037 點）。
  - 經 RDP 幾何平滑與抽樣優化（500 點，總里程 83.99 km，爬升 881 m），新增軌跡代號 `trk_100`（2026-11-21 第十屆FORMOSA TRAIL (75K) 埔里鎮）。
  - 同步更新 `running_tracks_data.json` 與 `running_tracks_data.js`，預載軌跡總數正式跨越 **100 筆真實足跡大關**。
- **全站雙語 (i18n) 辭典與最後更新時間同步 (Bilingual i18n & Cache Bump)**：
  - 更新 `I18N_DICT` 中英文版本之 Hero 簡介、Running 標題引言、賽事清單總表標題與超馬場次統計。
  - 提升資產快取版本至 `v1.1.27`（`style.css?v=1.1.27`、`script.js?v=1.1.27`）。
  - 更新全站導航欄與頁尾之最後更新時間為 `2026-11-24 06:30`。
- **三大發行版本雙向同步與 Base64 資產完整性防護 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大端：動態模組化 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與列印/典藏版 `resume_Masa_Hsin_Lung_Tu.html`。
  - 嚴格維持 Base64 圖檔資產完整性，維持 `resume_Masa_standalone.html`（24 處 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（22 處 Base64 資產）無損無溢漏。

## [v1.1.26] - 2026-10-25

### 新增與優化功能
- **第 86 場馬拉松完賽紀錄登錄 (86th Marathon Milestone - 2026 第三屆赤兔馬全國馬拉松)**：
  - 成功完成第 86 場馬拉松賽事：**2026 第三屆赤兔馬全國馬拉松**（全馬 42.195K，完賽時間 `04:53:42`，地點：台南市龍崎區）。
  - 全站同步更新馬拉松完賽總數至 **86 場**（包含 53 場全馬、13 場超馬/越野挑戰、19 場半馬、1 場其他賽事）。
  - 更新 `5. marathon.txt` 賽事紀錄資料庫與個人履歷名片完成賽事徽章。
- **全新 GPX 跑步軌跡資料集擴充 (GPX Running Track trk_099 Integration - 99 Tracks Total)**：
  - 自 `GARMIN_CONNET_TRACK/marathon_gpx/2026-10-25_龍崎區_跑步.gpx` 提取並解析高精度 GPS 軌跡（17,626 點）。
  - 經 RDP 幾何平滑與抽樣優化（325 點，總里程 42.82 km，爬升 88 m），新增軌跡代號 `trk_099`（2026-10-25 第三屆赤兔馬全國馬拉松 龍崎區）。
  - 同步更新 `running_tracks_data.json` 與 `running_tracks_data.js`，預載軌跡總數擴增至 **99 筆真實足跡**。
- **全站雙語 (i18n) 辭典與最後更新時間同步 (Bilingual i18n & Cache Bump)**：
  - 更新 `I18N_DICT` 中英文版本之 Hero 簡介、Running 標題引言、賽事清單總表標題。
  - 提升資產快取版本至 `v1.1.26`（`style.css?v=1.1.26`、`script.js?v=1.1.26`）。
  - 更新全站導航欄與頁尾之最後更新時間為 `2026-10-25 17:00`。
- **三大發行版本雙向同步與 Base64 資產完整性防護 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大端：動態模組化 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與列印/典藏版 `resume_Masa_Hsin_Lung_Tu.html`。
  - 嚴格維持 Base64 圖檔資產完整性，維持 `resume_Masa_standalone.html`（24 處 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（22 處 Base64 資產）無損無溢漏。

## [v1.1.25] - 2026-10-19

### 新增與優化功能
- **社會責任與公益捐血里程碑推進 (Blood Donation Milestone Update - 102+ Times)**：
  - 更新首頁個人名片翻面數據膠囊「102+ 次熱血捐血 (102+ Blood Donations)」。
  - 同步更新「社會責任與多維認證」專屬卡片內容至「熱血捐血 102+ 次」與「累計完成超過 102 次的無償捐血」，以實際行動實踐對生命的長期守護與社會責任。
  - 雙語字典（`I18N_DICT`）之繁中與英文版本全數精準對齊。
- **全站最後更新時間戳記與資源快取版本同步推進 (Last Updated Timestamp & Cache Version Bump)**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-19 10:00`。
  - 外部資源快取版本號同步升級至 `v1.1.25`（`style.css?v=1.1.25`、`script.js?v=1.1.25`）。
- **三大發行版本完整雙向同步與 Base64 資產零損毀驗證 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步三大版本：動態模組版 `index.html`（含 `script.js`）、單檔案自包含版 `resume_Masa_standalone.html` 與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`。
  - 嚴格驗證 Base64 圖檔資產完整性，維持 `resume_Masa_standalone.html`（24 筆 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（22 筆 Base64 資產）無損替換。

## [v1.1.24] - 2026-10-13

### 新增與優化功能
- **升級 STDF Sanity Checker 專案卡片與實機介面展示 (STDF Sanity Checker Project Update)**：
  - 更新自研半導體資料工程工具「STDF Sanity Checker：測試程式改版的自動化驗證工具」專案卡片與最新架構實機截圖 (`assets/images/project3.png`)。
  - **核心分析能力與工程領域知識整合**：突顯直接讀取 STDF（支援 10 GB 級大檔），一次性執行八項核心分析：測項與 limit 比對、Bin switch 晶圓圖、Delta Sigma 分布比較、ECID 重複性與趨勢、規格重算與良率影響、Site / Zonal 空間分析、交叉表，以及 AEC-Q001 PAT 異常晶粒篩選。
  - **精確可靠驗證與審查匯出**：所有計算均與原始演算法逐位元比對驗證，支援一鍵匯出 CSV 與 PPT 供技術審查，在改版階段攔截問題並杜絕產線重工。
  - **提供完整中英文雙語內容**：對齊嚴謹工程用語與流暢繁中說明。
- **三大發行版本完整雙向同步與 Base64 資產零損毀驗證 (Multi-Representation Sync & Asset Integrity)**：
  - 同步更新 `index.html`、`resume_Masa_standalone.html` 與 `resume_Masa_Hsin_Lung_Tu.html`。
  - 嚴格驗證 Base64 圖檔資產完整性，維持 `resume_Masa_standalone.html`（24 筆 Base64 資產）與 `resume_Masa_Hsin_Lung_Tu.html`（22 筆 Base64 資產）無損替換。

## [v1.1.23] - 2026-10-13

### 新增與優化功能
- **半導體與科技 (Tech) 主區塊標題全面升級 (Tech Section Header Enhancement)**：
  - 將 `#tech` 主標題 `<h2>` 由原本的 `Semiconductor & RF Engineering & Data Science` 升級為 **`Semiconductor & RF Engineering & Data Science & Automation (AI/ML) & Lean Six sigma`**。
  - 精確涵蓋自動化 (Automation)、人工智慧/機器學習 (AI/ML) 與精實六標準差 (Lean Six Sigma) 等全方位工程專業領域。
- **全站資料最後更新時間戳記與國際化雙向同步推進 (Last Updated Timestamp & i18n Sync)**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-13 19:40`。
  - 同步雙語字典（`I18N_DICT`）之 `footer_sub` 與 `nav_updated_title`。
- **三大發行版本完整雙向同步與 Base64 資產零損毀驗證 (Multi-Representation Sync & Asset Integrity)**：
  - 嚴格同步 `index.html`、`script.js`、`resume_Masa_standalone.html`（完整保留 24 筆 Base64 圖檔）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 22 筆 Base64 圖檔）。

## [v1.1.22] - 2026-10-13

### 新增與優化功能
- **全站資料最後更新時間戳記與發行版本雙向同步推進 (Last Updated Timestamp Sync)**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-13 15:43`。
  - 資源快取版本號全面更新為 `v1.1.22`。
- **工程應用程式與技術專業標題名稱升級 (Professional Engineering Domain Title Update)**：
  - 將技術專案與自研 WebApps 區塊標題由原本的 `Engineering | Lean Expert | Black Belt | Data Science` 全面升級為 **`Semiconductor | Engineering | Lean Expert | Black Belt | Data Science | AI/ML`**，精準涵蓋半導體工程、精實專案與人工智慧機器學習等全維度專長。
- **新增 AI 財報與營運戰略對標分析儀表板專案展示 (AI Financial & OpEx Strategic Dashboard)**：
  - 於「半導體與科技 (Tech)」之「Semiconductor | Engineering | Lean Expert | Black Belt | Data Science | AI/ML」自研 WebApps 專案輪播首位新增專案卡片。
  - **展示核心優勢與領域知識結合**：說明結合財務 Domain Knowledge 與現代 LLM 工具鏈，將企業原生 10-K / 20-F PDF 財報自動轉為結構化 Markdown，並透過 LLM 提取財務核心指標進行 Gross Margin vs. Operating Margin 二維矩陣對標與營運生產力洞察。
  - **提供線上 Live Demo 直達按鈕**：串接官方 GitHub Pages 展示網站 `https://sinliongtoo.github.io/financialreport_comparsion/`。
- **三大發行版本完整雙向同步與資產完整性驗證**：
  - 主動態網站（`index.html`）引入 `assets/images/project6.png` 圖檔。
  - 單檔案離線自包含版 `resume_Masa_standalone.html` 同步新增該專案卡片，嚴格驗證並完整內嵌第 24 張 Base64 圖檔（現共 24 筆 Base64 資產）。
  - 典藏列印版 `resume_Masa_Hsin_Lung_Tu.html` 同步新增該專案卡片，嚴格驗證並完整內嵌第 22 張 Base64 圖檔（現共 22 筆 Base64 資產）。
- **職涯識別證彈窗（Career Badges Archive）MStar 晨星半導體英文語系精確補齊 (i18n Fix)**：
  - 修正點擊「職涯識別證 (Career Badges)」於英文語系模式下，晨星半導體（MStar Semiconductor）卡片說明未顯示英文的問題。
  - 補齊並同步 `descEn: "Led Bluetooth transceiver system-level verification, design validation, failure analysis, and cellular/Bluetooth radio co-existence debugging."` 至 `script.js`、`resume_Masa_standalone.html` 與 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.21] - 2026-10-09

### 新增與優化功能
- **職歷時間軸視覺精簡與冗餘連結清理 (Clean & Streamlined Timeline)**：
  - 依據視覺化檢視需求，移除 NXP（Nov 2018 - Present）與 Foxconn（Jan 2006 - Oct 2011）內文末端重複出現的次級外開連結（晶片 Datasheet 與展示影片）。
  - **保留標題列精緻膠囊徽章按鈕**：統一由職稱標題右側之精美徽章按鈕（`[識別證]`、`[SAF85xx 規格]`、`[MR3003 規格]`、`[產品展示影片]`）擔綱直達入口，大幅消除內文視覺干擾，維持排版乾淨俐落與層次分明。
- **全站資料最後更新時間戳記與快取版本同步升級**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-09 07:55`。
  - 快取版本標記推進至 `v1.1.21`。
- **三大發行版本完整雙向同步**：
  - 同步更新主動態網站（`index.html`、`script.js`）。
  - 同步更新單檔案離線自包含版 `resume_Masa_standalone.html`（嚴格驗證並完整保留 23 張 base64 嵌入圖檔）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 嵌入圖檔）。

## [v1.1.20] - 2026-10-09

### 新增與優化功能
- **NXP 恩智浦半導體現職職稱精準校正與 77GHz 車用雷達晶片規格 (Datasheet) 權威連結整合**：
  - **職稱精準校正**：將「Nov 2018 - Present」現任職務職稱由 Advanced Product Engineer 校正為 **Principle Product Engineer**，與實體工作識別證及產業職等完全一致。
  - **整合 NXP 官方 77GHz 車用雷達晶片規格與手冊連結**：
    1. **NXP SAF85xx**（77 GHz 車用單晶片雷達 SoC）：`https://www.nxp.com/products/SAF85XX`
    2. **NXP MR3003**（77 GHz 車用雷達收發器）：`https://www.nxp.com/products/MR3003`
  - **標題專屬互動規格標籤**：於職稱旁新增藍底質感 `.timeline-datasheet-link` 標籤（「<i class="fa-solid fa-microchip"></i> SAF85xx 規格」與「<i class="fa-solid fa-microchip"></i> MR3003 規格」），具備浮動投影懸停微動效與中英文雙語適配。
  - **中英內文佐證串接**：於中文與英文詳細工作內容末端分別加入晶片規格與產品手冊之直達超連結與外開圖示。
  - **實體識別證彈窗雙語同步**：同步於「歷年工作識別證畫廊 (Career Badges Archive)」中的 NXP 識別證詳細說明中整合兩款晶片產品手冊連結，並全面支援 `descEn` 雙語切換。
- **全站資料最後更新時間戳記同步升級**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-09 07:25`。
- **三大發行版本完整雙向同步**：
  - 同步更新主動態網站（`index.html`、`style.css`、`script.js`）。
  - 同步更新單檔案離線自包含版 `resume_Masa_standalone.html`（嚴格驗證並完整保留 23 張 base64 嵌入圖檔）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 嵌入圖檔）。

## [v1.1.19] - 2026-10-09

### 新增與優化功能
- **Foxconn 鴻海射頻工程經歷整合 Motorola WiMAX CPE 研發產品實物展示影片**：
  - 於半導體與科技時間軸（Career Timeline）之「RF System Engineer | Foxconn (富士康)」經歷項目整合 SCTE 展會發表之 Motorola WiMAX CPE 研發產品實物展示影片：`https://www.youtube.com/watch?v=hIFL5zytaDg`。
  - **經歷標題專屬互動按鈕**：於職稱旁新增紅底質感 `.timeline-video-link` 標籤（「<i class="fa-brands fa-youtube"></i> 產品展示影片」），具備浮動投影懸停微動效與中英文雙語適配（`foxconn_video_btn`）。
  - **中英內文佐證串接**：於中文與英文詳細工作內容末端分別加入點擊直達之產品展示影片超連結與外開圖示。
  - **實體識別證彈窗雙語同步**：同步於「歷年工作識別證畫廊 (Career Badges Archive)」中的 Foxconn 識別證詳細說明中整合該產品發表影片，並優化 `renderBadges()` 支援 `descEn` 雙語切換。
- **全站資料最後更新時間戳記同步升級**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-09 07:00`。
- **三大發行版本完整雙向同步**：
  - 同步更新主動態網站（`index.html`、`style.css`、`script.js`）。
  - 同步更新單檔案離線自包含版 `resume_Masa_standalone.html`（嚴格驗證並完整保留 23 張 base64 嵌入圖檔）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 嵌入圖檔）。

## [v1.1.18] - 2026-10-09

### 新增與優化功能
- **文學出版品《護國》新增讀墨 (Readmoo) 電子書購買連結**：
  - 於文學著作《護國》（社會思辨隨筆）之電子書購書清單中新增讀墨官方專屬購書連結：`https://readmoo.com/book/210504058000101`。
  - 修正前端書籍卡片渲染器 `renderBooks()` 於僅有電子書連結時之標籤閉合結構（`ebookLinksHtml`），確保 HTML DOM 巢狀結構之完整性與嚴謹度。
- **全站資料最後更新時間戳記同步升級**：
  - 頂部導航列與頁尾之全站最後更新時間全面同步推進至 `2026-10-09 06:00`。
- **三大發行版本完整雙向同步**：
  - 同步更新主動態網站（`index.html` 與 `script.js`）。
  - 同步更新單檔案離線自包含版 `resume_Masa_standalone.html`（嚴格驗證並完整保留 23 張 base64 嵌入圖檔）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 嵌入圖檔）。

## [v1.1.17] - 2026-10-04

### 新增與優化功能
- **代表性學術論文增加 IEEE 與 Wiley 原文驗證超連結**：
  - 於「代表性學術論文 (Representative Academic Papers)」章節之 5 篇核心學術論文標題嵌入權威期刊與會議原文直達連結：
    1. IEEE MWCL (2006): *"High Performance Spiral Inductor on Deep-Trench-Mesh Silicon Substrate"* (`IEEE Xplore: 4020327`)
    2. MOTL (2007): *"A 30 GHz 10 dB Low Noise Amplifier Using Standard 0.18-μm CMOS Technology"* (`Wiley Online Library: mop.22226`)
    3. IEEE ISCAS (2006): *"Low-voltage High-linear and Isolation Transformer Based Mixer for Direct Conversion Receiver"* (`IEEE Xplore: 1693444`)
    4. IEEE APMC (2005): *"Low phase noise VCO design with Symmetrical Inductor in CMOS 0.35-μm Technology"* (`IEEE Xplore: 1606472`)
    5. IEEE IMTC (2002): *"A windows-based dual-channel arbitrary signal generator"* (`IEEE Xplore: 1007167`)
  - 每篇論文標題均整合外開圖示 `<i class="fa-solid fa-arrow-up-right-from-square"></i>` 與 `target="_blank" rel="noopener noreferrer"` 安全屬性。
  - **精緻互動懸停特效 (Hover Micro-interactions)**：為 `.paper-title a` 與圖示新增平滑色彩過渡與右上 2px 浮動微動效，提升閱覽回饋與權威感。
- **全站最後更新時間戳記同步升級**：
  - 頂部導航列與頁尾之全站最後更新時間全面推進至 `2026-10-04 11:00`。
  - 支援中英文雙語字典（`I18N_DICT`）之同步切換。
- **三大發行版本完整雙向同步**：
  - 同步更新模組化主版本 `index.html`、樣式表 `style.css`、前端腳本 `script.js`。
  - 完整同步單檔案離線自包含版 `resume_Masa_standalone.html`（嚴格驗證並完整保留 23 張 base64 嵌入資產）與典藏列印版 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 嵌入資產）。

## [v1.1.16] - 2026-09-19

### 新增與優化功能
- **全站中英文雙語無縫切換系統 (Bilingual i18n System)**：
  - **頂部導航語言切換按鈕 (#langToggle)**：於頂部導航列新增質感圓角切換鈕，支援 `EN` / `中文` 即時切換，並於行動端抽屜式導航與 RWD 佈局中精緻適配。
  - **完整雙語字典資料庫 (I18N_DICT)**：涵蓋導航、Hero 主視覺、3D 翻轉卡片、三大領域頁籤、跑步統計指標、賽事分類篩選、表格標題、社會實踐、聯絡諮詢、版權宣告與工作識別證彈窗等全站所有介面文字。
  - **跑者哲學引言與指標性賽事紀錄雙語化**：將超馬與越野頁籤之核心哲學引言「跑步與寫作很像，都需要長期的自律與專注...」以及指標性越野超馬紀錄列表完整翻譯為道地英文並納入 `I18N_DICT`。
  - **全站資料最後更新時間戳記同步**：頂部導航列與頁尾之最後更新時間由 `2026-09-16 12:30` 全面更新為 `2026-09-19 06:45`。
  - **動態渲染函式語系同步**：全面重構 `renderBooks`、`toggleBookCard`、`updateToggleAllBooksBtn`、`renderLectures`、`renderRaceTable`、`renderRacePagination`、`renderBadges`，確保切換語言時所有動態產出之內容即時以對應語系重繪。
  - **母語原真性維護 (Taiwanese Mother-Tongue Preservation)**：遵循在地文化精神，台語文學作品（詩集、小說、歌詞與引文）之主體內容維持台文/漢羅原始質地展示，主要標題、副標題與互動控制項提供中英對照翻譯。
  - **狀態記憶與 DOM 屬性標記**：透過 `localStorage` 記憶使用者語系選擇，並動態同步 `<html lang="...">` 與各元素之 `data-i18n`、`data-i18n-html`、`data-i18n-placeholder`、`data-i18n-title` 屬性。
  - **三大發行版本完整同步**：同步更新 `index.html`、`style.css`、`script.js`、`resume_Masa_standalone.html`（完整保留 22 張 base64 圖檔）與 `resume_Masa_Hsin_Lung_Tu.html`（完整保留 21 張 base64 圖檔）。

## [v1.1.15] - 2026-09-18

### 新增與優化功能
- **優化首頁頂部導航與主視覺區塊垂直間距 (Hero Spacing Optimization)**：
  - **消除導航列下方多餘留白**：移除 `.hero-section` 原始宣告之 `min-height: 80vh` 與 `display: flex; align-items: center`，徹底解決大螢幕彈性垂直置中將 Hero 內容過度向下推擠之問題。
  - **緊湊精緻的上方留白規劃**：將頂部 padding 由 140px 調校為 95px（桌機版）與 85px（手機版，max-width: 768px），扣除 70px 固定導航列高度後，內容緊接在導航列下方 25px（手機 15px），排版緊湊大器且視覺平衡。
  - **首屏可視度大幅提升 (Above-the-Fold)**：在一般桌機、筆電或平板螢幕下，個人 3D 翻轉卡片、專業標籤、標題、自介與按鈕均能完整落於首屏內，大幅提升第一眼閱覽體驗。
  - **三版本完全同步**：同步更新 `style.css`、單檔案獨立版 `resume_Masa_standalone.html` 以及列印版 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.14] - 2026-09-17

### 新增與優化功能
- **整合 NXP 恩智浦半導體實體工作識別證 (NXP Employee Badge ID)**：
  - **高精細度圖像裁切與優化**：
    - 處理 `resume_picture/NXP.jpg`，精準裁切出 NXP 識別證主體，切除左側手指邊緣與背景雜物，完整保留經典 NXP 高雄廠 (Kaohsiung) 證件格式、橘藍白品牌識別與卡面細節，產出輕量化高畫質圖檔 `assets/images/badge_nxp.jpg`。
  - **識別證畫廊支援橫向/直向雙規格自適應排版 (Responsive Badge Frames)**：
    - 針對直向卡片（Foxconn、MStar）與橫向卡片（NXP 寬高比約 1.63）混合展示之挑戰，升級畫廊容器與卡片畫框設計。
    - 調整彈窗最大寬度至 960px，畫框規格升級為 270×250px 搭配深色沉浸底襯（`#0b1120`）與 `object-fit: contain`，確保橫向與直向識別證皆能 100% 完整呈現不被邊緣裁切或形變。
  - **全站元件無縫聯動**：
    - 卡片正面與背面之頭像堆疊同步擴充為 3 張微縮圖，數量標籤自動更新為「3 張 🔄」。
    - 於工作經歷時間軸中的「NXP Semiconductors 恩智浦半導體」職歷標題旁新增「🏷️ 識別證」佐證按鈕，一鍵直達高解析度燈箱。
  - **多版本同步與 Base64 離線化**：
    - 同步更新 `index.html`、`style.css`、`script.js`、`resume_Masa_standalone.html`（已將 NXP 識別證完整轉為 base64 內嵌以維持完全離線自包含）與 `resume_Masa_Hsin_Lung_Tu.html`。
    - 同步更新架構與維護說明文件 `README.md`。

## [v1.1.13] - 2026-09-16

### 新增與優化功能
- **一鍵反轉即時彈出放大工作識別證畫廊**：
  - **點擊正面按鈕自動展開大圖**：將卡片正面「歷年工作識別證」一鍵反轉按鈕升級為雙重互動效果——點擊後卡片執行 3D 翻轉動畫，並於翻轉完成時（~380ms）無縫自動開啟「歷年工作識別證畫廊 (Career Badges Modal)」，滿足直接檢視放大證件的需求。
  - **加大證件卡片圖幅規格**：
    - 將工作識別證在彈窗內的常規展示畫框由原先的 170×245px 大幅放大至 **225×320px**，彈窗整體最大寬度提升至 880px。
    - 卡片排版更為大器，工號、照片、姓名與防偽縫線清晰立體。
  - **全螢幕超高解析度燈箱放大 (Full-Screen Lightbox)**：
    - 在畫廊彈窗內點擊任一張工作證，依然可呼叫原生高解析燈箱進一步 100% 滿版放大，雙重放大層次分明。
  - **全方位行動端響應式支援 (RWD)**：
    - 針對 640px 以下手機螢幕加入專屬適配規則，畫框自適應微調為 190×270px，確保小螢幕上完整顯示無橫向滾動條。
  - **全版本程式碼與單檔案同步更新**：
    - 同步更新 `index.html`、`style.css`、`script.js`、`resume_Masa_standalone.html` 以及 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.12] - 2026-09-16

### 新增與修正功能
- **整合歷年實體工作識別證 (Employee Badge IDs) 與畫廊彈窗**：
  - **圖片精密剪裁與去雜物**：
    - 精密裁切 Foxconn 識別證（`assets/images/badge_foxconn.jpg`），去除左右黑底桌面雜物，完整保留白色皮革縫線卡夾、鴻海 Logo、姓名、照片與工號。
    - 精密裁切 MStar 晨星半導體識別證（`assets/images/badge_mstar.jpg`），去除桌面留白，保留標準紅標白底卡面、大頭照與完整文字。
  - **Hero 個人翻轉卡片正面與背面雙向整合**：
    - **正面反轉按鈕**：於卡片正面底部（標籤下方）新增「🏷️ 歷年工作識別證 (2 張 🔄)」反轉膠囊按鈕，點擊即觸發 3D 平滑翻轉，直達背面查看極限數據與完整識別證。
    - **背面畫廊入口**：於卡片背面保留工作識別證入口按鈕，點擊開啟專屬高畫質畫廊彈窗（阻止翻轉冒泡）。
  - **專屬工作識別證畫廊 (Career Badges Modal)**：
    - 展示各時期實體工作證，包含公司名稱、任職年份、工程職稱與職責簡介。
    - 支援滑鼠懸停微浮動反饋，點擊任一張識別證即可透過高解析燈箱（Lightbox Modal）進一步放大檢視細節。
  - **經歷時間軸關聯串接 (Timeline Badges)**：
    - 於「半導體與科技」經歷時間軸的 MStar 與 Foxconn 職歷標題旁加入「🏷️ 識別證」佐證按鈕，點擊直達燈箱大圖。
  - **模組化資料流與未來擴充能力 (Extensible Data Flow)**：
    - 建立 `BADGES_DATABASE` 資料結構與動態渲染器 `renderBadges()`。未來若新增 NXP 等新工牌，只需將圖片放入 `assets/images/` 並於陣列新增一筆物件，卡片正面/背面按鈕與彈窗將自動動態更新。
  - **版面優化與冗餘時間標籤清理**：
    - 移除聯絡資訊（與我鏈結）區塊中重複標示的 2 處「最後更新時間」，僅保留頁首導航列與頁尾之全站統一時間戳記。
  - **同步更新三份版本**：
    - 同步更新主頁面 `index.html`、樣式表 `style.css`、互動引擎 `script.js`、單檔案獨立版 `resume_Masa_standalone.html`（已將工牌轉為 base64 內嵌）與列印版 `resume_Masa_Hsin_Lung_Tu.html`。
    - 同步更新導航列與頁尾之最後資料更新時間為 `2026-09-16 12:30`。

## [v1.1.11] - 2026-09-15

### 新增與修正功能
- **新增碩士論文數位典藏連結**：
  - 於「學歷與專業認證 (Education & Certifications)」的碩士學位卡片（國立中央大學電機工程學研究所）新增碩士論文檢視按鈕（`View Thesis (檢視論文)`），直連國立中央大學圖書館博碩士論文系統（`https://etd.lib.ncu.edu.tw/thesis/detail/acc1cd69b596e6b3bccf52b0019d9a15/?seq=7`）。
  - 同步於「學術著作與專利 (Publications & Patents)」中的碩士論文項目標題加入外連論文系統連結與外開圖示。
  - 同步更新主頁面 `index.html`、列印版 `resume_Masa_Hsin_Lung_Tu.html` 與單檔案獨立版 `resume_Masa_standalone.html`。

## [v1.1.10] - 2026-09-14

### 新增與修正功能
- **新增第 85 場馬拉松完賽紀錄《2026 府城100公里超級馬拉松》**：
  - 於馬拉松賽事資料庫（`RACES_DATABASE`）新增第 85 場半馬賽事紀錄（日期：2026/9/13，完賽成績：30.5K；3:34:50，類別：半馬）。
  - 同步更新履歷網站首頁簡介、Hero 卡片數據、極限超馬越野分頁之累計完賽場次（由 84 場更新至 **85 場**），以及半程馬拉松完賽場次（由 20 場更新至 **21 場**）。
  - 同步更新紀錄清單 `5. marathon.txt`、主頁面 `index.html`、互動邏輯 `script.js`、單檔案獨立版 `resume_Masa_standalone.html` 與列印版 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.9] - 2026-09-08

### 新增與修正功能
- **新增文學獎得獎紀錄**：
  - 於「台語文學創作」分頁之「文學獎得獎歷程」新增最新得獎：
    - **2026 打狗文學獎 | 評審獎**，作品《生化長明 ——予陳何》。
  - 同步更新純文字紀錄 `3. 文學獎.txt`、動態網站邏輯 `script.js`、單檔案獨立版 `resume_Masa_standalone.html` 與列印版 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.8] - 2026-08-23

### 新增與修正功能
- **整合「台灣跑步足跡地圖 ( 2024-0227~now)」互動地圖模組**：
  - 位於「極限超馬越野與登山」分頁中「台灣百岳足跡地圖 (2010 - 2016)」正下方。
  - **預設載入 95 筆戶外跑步與越野賽事軌跡**：自動排除室內自行車、跑步機與無效空檔，累計紀錄達 **1,993.3 km 跑步里程** 與 **11,256 m 累計爬升**。
  - **高精度輕量化幾何簡化**：採用 RDP 演算法將 82 萬點壓縮簡化至 3.4 萬點，兼顧精確路徑與毫秒級瀏覽器順暢載入。
  - **未來動態擴充能力**：提供拖放與點擊「+ 匯入 GPX」功能，未來可隨時匯入新 GPX 檔案即時疊加至地圖並動態納入數據統計。
  - **多圖層與主題同步**：支援 CartoDB 深色/淺色底圖、臺灣通用電子地圖及航照影像圖，並與履歷主頁右上角主題切換鍵雙向連動。
  - **同步更新三份版本**：同步更新 `index.html`、`resume_Masa_standalone.html`、`resume_Masa_Hsin_Lung_Tu.html` 與 `script.js`。

## [v1.1.7] - 2026-08-22

### 新增與修正功能
- **新增 2 場講座經歷與影音講堂影片**：
  1. **《2026-0822_打狗講座_文學館台語生活畫本》**（日期：2026/8/22，YouTube 嵌入連結：`https://www.youtube.com/embed/6S7_s_Y7Ah8`）。
  2. **《2026_0809_台語生態講座》**（日期：2026/8/9，YouTube 嵌入連結：`https://www.youtube.com/embed/25rC_NPJMqk`）。
- **同步更新資料庫與各版本**：
  - 於 `script.js` 與單檔案獨立版 `resume_Masa_standalone.html` 中的 `LECTURES_DATABASE`（講座經歷資料庫）與 `VIDEOS_DATABASE`（影音講堂資料庫）同步加入最新紀錄並依日期降序排列。

## [v1.1.6] - 2026-08-19

### 新增與修正功能
- **新增第 84 場馬拉松完賽紀錄《2026 聖母廟月老姻緣紅線牽馬拉松》**：
  - 於馬拉松賽事資料庫（`RACES_DATABASE`）新增第 84 場全馬賽事紀錄（日期：2026/8/15，完賽成績：04:56:58，類別：全馬）。
  - 同步更新履歷網站首頁簡介、Hero 卡片數據、極限超馬越野分頁之累計完賽場次（由 83 場更新至 **84 場**）。
  - 同步更新紀錄清單 `5. marathon.txt`、主頁面 `index.html`、互動邏輯 `script.js`、單檔案獨立版 `resume_Masa_standalone.html` 與列印版 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.5] - 2026-08-14

### 新增與修正功能
- **出版著作（已出版 9 本書）區塊新增摺疊收合（Collapse / Expand）功能**：
  - **精簡預設檢視（卡片摺疊）**：在預設或收合狀態下，僅保留書封圖片、分類標籤（Badge）以及書名與副書名，大幅精簡版面高度，讓 9 本出版著作一覽無遺。
  - **個別展開/收合**：每張書籍卡片底部提供互動按鈕「簡介與購買連結 ▼ / 收合簡介與連結 ▲」，點擊即可平滑展開/收合詳細簡介、適合讀者族群與購書連結（紙本書與電子書）。
  - **區塊一鍵「全部展開 / 全部收合」**：在「出版著作 (已出版 9 本書)」標題右側新增「全部展開 / 全部收合」快速切換鍵，方便使用者一鍵切換所有書籍的詳細內容。
  - **同步更新**：同步更新 `index.html`、`style.css`、`script.js`、單檔案獨立版 `resume_Masa_standalone.html` 與列印版 `resume_Masa_Hsin_Lung_Tu.html`。

## [v1.1.4] - 2026-08-06

### 新增與修正功能
- **新增專案展示「Structured Quality Management WebApp」**：
  - 於「半導體與科技 (Tech)」標籤的「Engineering | Lean Expert | Black Belt | Data Science」區塊中新增專案卡片展示。
  - 將專案圖片 `PROJECT5.jpg` 轉檔為高品質 `project5.png` 並收錄至 assets/images 中。
  - 撰寫並優化了中英文雙語專案簡介，完美融入輪播卡片（Projects Slider）版面，介紹 8D 精靈、DRI 團隊登錄、3×5 Why 流程圖、動態 SVG 石川圖、AIAG-VDA FMEA 風險評估及 Kanban 看板功能。
- **新增出版著作書封放大功能（Lightbox Modal）**：
  - 點擊「台語文學創作」分頁下的出版著作書封時，即可使用與科技專案相同的燈箱（Lightbox Modal）效果將書封圖片放大展示。
  - 於 `style.css`、`script.js` 與獨立版 `resume_Masa_standalone.html` 中同步更新，為書封加入 `cursor: zoom-in` 游標與 click 點擊事件監聽器。

## [v1.1.3] - 2026-07-10

### 新增與修正功能
- **新增出版著作《雜雜唸》**：
  - 新增第 9 本出版著作《雜雜唸》台語七字仔詩集，並潤飾撰寫書籍介紹與適合讀者族群。
  - 更新所有履歷版本中的出版著作總數至 9 本。
  - 在 `script.js` 和獨立版 `resume_Masa_standalone.html` 的 `BOOKS_DATABASE` 中加入該書資料，並將新書封 `cover_zazanian.jpg` 轉換為 base64 嵌入獨立版中。
  - 同步更新說明文件 `6.出冊.txt` 中的書籍描述與購買狀態。

## [v1.1.2] - 2026-06-28

### 新增與修正功能
- **更新影音講堂影片資訊**：
  - 更新影片 `z2iLVNPSCrU` 的標題為「成大講座 2025-0504 我的寫作/過程/經驗」，修正年份為 2025 年並排至 2025 年段首，刪除原 2024 年底下的重複項目。
  - 更新影片 `4t_5KbLFCDk` 的標題為「2025-12月27日高雄-自由練習-繪本共同分享會」。
  - 將 `script.js` 與獨立版 `resume_Masa_standalone.html` 中的影音資料庫 `VIDEOS_DATABASE` 整理為完全按日期降序排列（最新影片在前）。
- **新增「講座經歷」區塊**：
  - 於「台語文學創作」分頁下新增「講座經歷」表格，收錄自 2016 年至今受邀演講之 18 筆講座明細。
  - 套用響應式表格樣式並依日期降序排列；對有影音記錄的講座行加上黃色背景高亮（`.lecture-highlight`），且對 2026 年首場繪本發表會的日期加上紅色文字標示（`.lecture-highlight-red`）。
  - 同步修改主網頁 `index.html` 的 HTML 結構、`style.css` 樣式、`script.js` 資料載入及獨立版 `resume_Masa_standalone.html` 的行內結構與樣式（`resume_Masa_Hsin_Lung_Tu.html` 依指示不作變動）。

## [v1.1.1] - 2026-06-27

### 新增與修正功能
- **更新 EMT-Basic 證照取得時間**：於「社會責任與多維認證」區塊中，更新 EMT-Basic 卡片描述，加入取得時間 **2010.1**。
- **整合「其它經歷與訓練」與「社會責任與多維認證」**：
  - 將 5 項其它經歷卡片直接合併至「社會責任與多維認證」卡片網格中，統一編排。
  - 將整個「社會責任與多維認證」大區塊加上摺疊收合（縮放）鍵，點擊區塊大標題即可切換收合狀態，保持履歷首頁乾淨清爽。
  - 合併新增的 5 項卡片經歷如下：
    1. 國防役新竹關西受訓 (2005.10 ~ 2006.01)
    2. 救難訓練與紅十字會 (2009.12 ~ 2012.12)
    3. 金六結教育召集 (2012.03.30 ~ 2012.04.03)
    4. 極光 IDPA 新進射手訓練 (2024.02.18)
    5. 極光 CP 戰鬥手槍訓練 (2024.10.26)
- **同步更新三份 HTML 與樣式表**：將上述變更與摺疊功能同步應用至主網頁 `index.html`、列印版履歷 `resume_Masa_Hsin_Lung_Tu.html`、單檔案獨立版 `resume_Masa_standalone.html` 及樣式表 `style.css`（含 standalone 的行內 CSS 同步更新），確保所有版本履歷資訊與樣式設計保持一致。

## [v1.1.0] - 2026-06-23


### 新增功能
- **整合 35 座台灣百岳足跡地圖**：
  - 在「極限超馬越野」分頁中，以 `<iframe>` 嵌入方式整合百岳足跡地圖網頁（`MOUNTAIN.html`），維持網頁模組化與載入效能。
  - 新增「**35座已登頂百岳**」統計數據卡片，完美融入原有的極限數據網格。
  - 將導覽列與分頁標題的「極限超馬越野」全面升級更名為「**極限超馬越野與登山**」，使履歷主題契合度更完整。
- **地圖雙圖層切換 (Layers Control)**：
  - 在百岳地圖網頁中整合了 Leaflet 圖層切換控制功能，使用者可自由在「🗺️ 國土測繪地形圖（官方精準等高線圖）」與「🛰️ 航照衛星影像圖」之間做切換，加強地圖的戶外實用度與美觀性。
- **跨視窗主題即時同步 (Theme Synchronization)**：
  - 透過 HTML5 `postMessage` 安全通訊機制，建立主網頁與地圖 iframe 之間的雙向通訊。
  - 當點擊主網頁右上角切換深色/淺色主題時，地圖的歷程側欄、滾動條、地圖控制器及彈出視窗（Popup）將即時變更為對應色系，實現完美的深淺色視覺融合。
- **新增基進讀冊會經歷**：
  - 於主網頁「社會責任與多維認證」區塊中新增「基進讀冊會召集與導讀」認證卡片，記錄於 2022.10 至 2025.06 期間開辦讀書會，召集夥伴共同學習並突破人生困境之社會責任經歷。

### 介面優化與美化
- **地圖側欄玻璃擬物化 (Glassmorphism)**：
  - 將地圖歷程面板樣式升級為半透明玻璃材質，搭配 `backdrop-filter: blur(10px)` 及微幅陰影，提升版面現代感。
- **縮放按鈕重定位**：
  - 將 Leaflet 預設左上角的縮放（Zoom + / -）按鈕，調整至地圖**右下角**，避免與左側的「百岳足跡歷程側欄」產生遮擋衝突。
- **滾動條客製化**：
  - 專門為地圖側欄設計了隱藏式的窄滾動條（Scrollbar），在深色與淺色模式下自動調適透明度，保持視覺清爽。

### 程式異動檔案
- **主網頁**：[index.html](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/index.html) (Navbar更名、統計網格新增、地圖 Iframe 載入)
- **樣式表**：[style.css](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/style.css) (新增 `.map-iframe-container` 自適應響應式樣式)
- **邏輯控制**：[script.js](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/script.js) (在 `initTheme()` 導入 `postMessage` 發送與接收器)
- **百岳地圖**：[MOUNTAIN.html](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/MOUNTAIN.html) (重寫地圖控制、引入深色模式 CSS、雙圖層載入與訊息同步機制)

---

## [v1.0.0] - 歷史初始版本

### 核心功能
- **單頁響應式履歷網站**：
  - 基於 HTML5、CSS3 與原生 JavaScript（Vanilla JS）打造的個人履歷，無框架依賴，極速載入。
  - 精緻的雙主題切換（深色 Dark Mode / 淺色 Light Mode），自動偵測本機 localStorage 狀態。
- **跨界三大板塊分頁系統**：
  - **半導體與科技 (Tech)**：展示 NPI（新產品導入）資歷、25+ 件專利與代表性學術論文；包含個人獨立開發之 PRD & 甘特圖產生器、STDF 良率分析工具等 WebApps 展示（具備圖片 Lightbox Modal 燈箱與專案輪播 Carousel 動畫）。
  - **台語文學創作 (Literature)**：展示金典獎台語創作歷程、8 本出版著作與金曲獎合作歌曲。
  - **極限超馬越野 (Running)**：包含極限超馬統計數據卡片、跑步哲學、高山賽事紀錄與具備搜尋與類型過濾的 83 場馬拉松賽事電子分類賬（支援 Client-side 分頁器）。
- **特殊成就與聯絡介面**：
  - 彙整社會責任（捐血100+次、EMT-1救護員、陸域搜救與急流防救災維冠大樓救災訓練）。
  - 串聯 YouTube/Podcast 影音講堂。

### 核心檔案架構說明
- [index.html](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/index.html) - 主架構 HTML 文件，包含網頁 SEO 關鍵字、Navbar、卡片翻轉動畫、三大標籤切換版面。
- [style.css](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/style.css) - 核心 CSS 樣式系統，定義動態色系變數、主頁面排版、各標籤的響應式網格與動畫。
- [script.js](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/script.js) - 原生 JS 引擎，包含 83 場賽事資料庫渲染、書籍與獎項載入、主題控制、輪播滑動控制等。
- [assets/](file:///c:/Users/tu-hs/OneDrive/文件/2022_0308_MASA/2022-0708/PERSONAL%20CV/assets/) - 存放書籍封面與專案 WebApps 之示意圖片。
