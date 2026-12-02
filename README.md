# Hung-Yu Chien — 個人專業履歷與作品集網站

> 從數學思維出發，用數據與 AI 把複雜問題變簡單。

這是一個單頁式響應式個人履歷與作品集網頁（`index.html`），整合了個人背景、跨領域專案經歷、代表性成果、專業技能、常見問答（FAQ）與聯絡表單，並針對搜尋引擎（SEO）與生成式／答案引擎（GEO / AEO）加入結構化資料標記。

---

## ✨ 網站特色與功能

* **響應式設計（Mobile-First）**：支援手機、平板與桌面版瀏覽，並具備行動版漢堡選單與滾動進場動畫。
* **深淺色主題切換**：支援自動偵測系統偏好、手動切換淺色／深色模式，並透過 `localStorage` 記憶使用者選擇。
* **背景音樂播放器**：內建循環播放音訊控制與動態聲波視覺回饋，預設不自動播放，由使用者點擊開關後啟動。
* **SEO / GEO / AEO 最佳化**：內建完整的 Meta 標籤、Open Graph / Twitter Card 社群預覽設定，以及 Schema.org JSON-LD（`ProfilePage`、`Person`、`CreativeWork`、`FAQPage`）結構化資料。
* **互動式聯絡表單與摘要複製**：支援表單欄位驗證、串接 Google Apps Script（GAS）將訊息寫入紀錄，並提供一鍵複製自我介紹摘要功能[cite: 1]。

---

## 🧭 頁面區塊架構

1. **主視覺區（Hero）**：呈現核心定位（數學邏輯 × 演算法開發 × 商業數據分析）、個人形象照與快速導覽按鈕[cite: 1]。
2. **身份背景（`#background`）**：以時間軸呈現從電腦視覺演算法工程師、監視器 SDK 韌體開發，到生技與傳統中藥消費品牌數據分析的職涯演進[cite: 1]。
3. **職責與貢獻（`#projects`）**：
   * 涵蓋智慧製造（PCB 瑕疵檢測、鋁門窗辨識）、智慧醫療（臉部影片非接觸式生理參數判讀）與企業出題競賽／研究計畫經費爭取[cite: 1]。
   * 重點介紹**智慧交通科技執法專案**（歷時約半年至一年、近十萬張公車行車影像抽樣標註、五大違規偵測與「機器初篩＋人工複核」流程，獲合作廠商採用並榮獲智慧交通競賽第二名）[cite: 1]。
4. **專業技能（`#skills`）**：分為「數據分析」（Excel、SQL、BI 視覺化、統計分析）、「程式與 AI」（Python、C++、電腦視覺、模型訓練與驗證、AI 輔助工具應用）與「軟實力」（化繁為簡、注重細節、善於在細微處找出問題癥結）[cite: 1]。
5. **核心亮點與常見問答（`#faq`）**：可展開／收合的 FAQ 手風琴元件，整理背景優勢、代表專案、技術工具與求職方向[cite: 1]。
6. **持續精進與我在尋找什麼（`#growth` / `#looking-for`）**：說明目前進修「商務 AI 應用開發」職訓課程的動態，以及期望朝**數據分析師（Data Analyst）**與**資料科學家（Data Scientist）**方向發展的職涯目標[cite: 1]。
7. **與我聯絡（`#contact`）**：提供姓名、Email、交流主題與訊息內容表單，以及 LinkedIn 連結[cite: 1]。

---

## 🛠️ 技術堆疊

* **前端**：原生 HTML5、CSS3（CSS Variables、Flexbox / Grid、Media Queries）、Vanilla JavaScript（無外部前端框架依賴）[cite: 1]
* **字型**：Google Fonts（`Noto Sans TC`）[cite: 1]
* **結構化資料**：JSON-LD（Schema.org）[cite: 1]
* **後端表單接收**：Google Apps Script（Web App Endpoint）[cite: 1]

---

## 📁 檔案結構

```text
.
├── index.html    # 完整單頁式履歷與作品集原始碼（含 HTML、CSS、JSON-LD 與 JS）
└── README.md     # 專案說明文件
