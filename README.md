# 📄 n8n 課程完課證書合併工具

[![n8n](https://img.shields.io/badge/n8n-%3E%3D1.30-orange?logo=n8n)](https://n8n.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Zeabur%20%7C%20Docker%20%7C%20Cloud-brightgreen)](#-平台相容性)
[![No API Key](https://img.shields.io/badge/API%20Key-Not%20Required-success)](#)

> 使用者提供課程網址與完課證書 PDF，系統自動擷取課程頁面轉為 PDF，並與完課證書合併為單一檔案供下載。

---

## ✨ 功能特色

- 🔗 **網頁轉 PDF** — 輸入任意課程網址，自動擷取完整頁面轉為 A4 PDF
- 📎 **PDF 合併** — 完課證書 + 課程內容自動合併為單一 PDF
- 🆓 **完全免費** — 使用 [PDFSpark](https://pdfspark.dev/) 免費 API，無需 API Key
- 🚫 **零外部模組** — n8n 端不需安裝任何 npm 模組（如 `pdf-lib`）
- 🌐 **瀏覽器端合併** — PDF 合併在使用者瀏覽器完成，降低伺服器負擔
- ☁️ **雲端友善** — 完美相容 Zeabur、n8n Cloud、Docker 等任何託管環境
- 🧪 **雙 Workflow 設計** — 測試用 (Form Trigger) + 正式用 (Webhook)

---

## 📐 架構設計

### 整體流程

```mermaid
sequenceDiagram
    participant U as 使用者 (瀏覽器)
    participant N as n8n Workflow
    participant P as PDFSpark API

    U->>N: POST 課程網址 + 完課證書 PDF
    N->>P: 課程網址 → PDF 轉換
    P-->>N: 回傳課程 PDF
    N-->>U: 回傳兩份 PDF (base64 JSON)
    Note over U: 瀏覽器端用 pdf-lib (CDN)<br/>合併兩份 PDF
    U->>U: 自動下載合併後 PDF
```

### Workflow 架構

```
【測試用 Workflow】 — Form Trigger，在 n8n 編輯器內測試
┌────────────┐     ┌──────────┐     ┌──────────┐     ┌──────────────┐
│  測試表單    │──┬─→│ 網頁轉PDF │──→──│ 合併資料  │──→──│ 準備回傳資料  │
│ (Form Trigger)│  │  │(PDFSpark)│     │ (Merge)  │     │ (base64 輸出) │
└────────────┘  │  └──────────┘     └──────────┘     └──────────────┘
                └──────────────────────→↑

【正式用 Workflow】 — Webhook Trigger，搭配 HTML 表單使用
┌────────────┐     ┌──────────┐     ┌──────────┐     ┌──────────────┐     ┌──────────┐
│ Webhook觸發 │──┬─→│ 網頁轉PDF │──→──│ 合併資料  │──→──│ 準備回傳資料  │──→──│ 回傳JSON  │
│   (POST)    │  │  │(PDFSpark)│     │ (Merge)  │     │ (base64 輸出) │     │(Respond) │
└────────────┘  │  └──────────┘     └──────────┘     └──────────────┘     └──────────┘
                └──────────────────────→↑
```

### 為什麼合併在瀏覽器端？

| 限制 | 說明 |
|------|------|
| n8n Cloud / Zeabur | 無法安裝額外 npm 模組（如 `pdf-lib`） |
| n8n v2.0+ | `Execute Command` 節點預設停用 |
| Form Trigger | 與 `Respond to Webhook` 節點不相容，無法共存 |

**解法**：n8n 只負責「取得兩份 PDF」，以 base64 JSON 回傳；瀏覽器透過 CDN 載入 `pdf-lib` 完成合併。這樣 **n8n 端零依賴、零模組、零 shell 指令**。

---

## 📋 前置需求

| 項目 | 需求 |
|------|------|
| n8n | ≥ 1.30（支援 Form Trigger v2.2 的 File 欄位） |
| 平台 | Zeabur / Docker / n8n Cloud / 任何自架環境 |
| API Key | ❌ **不需要**（PDFSpark 免費且無需註冊） |
| 額外模組 | ❌ **不需要**（n8n 端零依賴） |
| 額外容器 | ❌ **不需要**（不需 Gotenberg 等服務） |

---

## 🚀 快速開始

### Step 1：匯入 Workflow

1. 下載本專案的兩個 Workflow JSON 檔案：
   - `workflows/test-workflow.json` — 測試用（Form Trigger）
   - `workflows/production-workflow.json` — 正式用（Webhook）

2. 在 n8n 中，點選左側選單 **「Workflows」** → **「Import from File」** → 選擇 JSON 檔案

### Step 2：測試 Workflow

1. 開啟 **「課程合併工具 — 測試用」** Workflow
2. 點選 **「測試表單」** 節點 → **Execute step**
3. 點開 **Test URL**，在新分頁填寫表單：
   - 輸入課程網址（如 `https://example.com`）
   - 上傳一份 PDF 做為完課證書
4. 回到 n8n 編輯器，確認所有節點亮綠燈 ✅
5. 點選 **「準備回傳資料」** 節點 → Output → JSON 分頁
6. 確認 `certSizeKB` 和 `courseSizeKB` 都有值 → **測試成功！**

### Step 3：啟用正式 Workflow

1. 開啟 **「課程合併工具 — 正式用」** Workflow
2. 點擊右上角 **Activate** 啟用
3. 複製 **Webhook 觸發器** 節點的 **Production URL**

### Step 4：設定 HTML 表單

1. 開啟 `frontend/index.html`
2. 找到 `WEBHOOK_URL` 設定，替換為你的 Production URL：
   ```javascript
   const WEBHOOK_URL = 'https://你的n8n網域/webhook/course-merge';
   ```
3. 用瀏覽器開啟 `index.html`（或部署至任何靜態網站託管服務）

### Step 5：使用！ 🎉

1. 開啟 HTML 表單頁面
2. 輸入課程網址
3. 上傳完課證書 PDF
4. 點擊 **「開始合併並下載」**
5. 等待 10~30 秒 → 自動下載合併後的 PDF

---

## 📂 專案結構

```
n8n-course-certificate-merger/
├── README.md                                # 本文件
├── LICENSE                                  # MIT License
├── workflows/
│   ├── test-workflow.json                   # 測試用 Workflow (Form Trigger)
│   └── production-workflow.json             # 正式用 Workflow (Webhook)
├── frontend/
│   └── index.html                           # 使用者表單頁面 (含瀏覽器端 PDF 合併)
└── screenshots/                             # 截圖 (供 README 參考)
    ├── form-trigger-test.png
    ├── workflow-overview.png
    └── merge-result.png
```

---

## 🔧 Workflow 詳細說明

### 測試用 Workflow (`test-workflow.json`)

| 節點 | 類型 | 說明 |
|------|------|------|
| **測試表單** | Form Trigger v2.2 | 提供 UI 讓你在 n8n 編輯器內輸入網址 + 上傳 PDF |
| **網頁轉PDF** | HTTP Request | 呼叫 PDFSpark API 將課程網址轉為 A4 PDF |
| **合併資料** | Merge (Combine by Position) | 合併兩條分支的 binary 資料 |
| **準備回傳資料** | Code | 將兩份 PDF 轉為 base64，輸出至 JSON |

> ⚠️ 此 Workflow **沒有** `Respond to Webhook` 節點，避免與 Form Trigger 衝突。
>
> 測試結果請在「準備回傳資料」節點的 Output → JSON 分頁查看。

### 正式用 Workflow (`production-workflow.json`)

| 節點 | 類型 | 說明 |
|------|------|------|
| **Webhook觸發器** | Webhook (POST) | 接收 HTML 表單的 multipart/form-data |
| **網頁轉PDF** | HTTP Request | 呼叫 PDFSpark API 將課程網址轉為 A4 PDF |
| **合併資料** | Merge (Combine by Position) | 合併兩條分支的 binary 資料 |
| **準備回傳資料** | Code | 將兩份 PDF 轉為 base64，輸出至 JSON |
| **回傳JSON** | Respond to Webhook | 回傳 base64 JSON 給前端瀏覽器 |

> Webhook Path 預設為 `/webhook/course-merge`，可自行修改。

---

## 🌐 HTML 表單說明 (`frontend/index.html`)

### 前端處理流程

```
使用者填表 → POST to n8n Webhook
                    ↓
            n8n 回傳 JSON {
              certBase64: "...",
              courseBase64: "..."
            }
                    ↓
      瀏覽器載入 pdf-lib (CDN)
                    ↓
      解碼 base64 → 合併 PDF → 下載
```

### 使用的技術

| 技術 | 說明 |
|------|------|
| [pdf-lib](https://pdf-lib.js.org/) | 瀏覽器端 PDF 操作庫（從 CDN 載入） |
| Fetch API | 與 n8n Webhook 通訊 |
| Blob / URL.createObjectURL | 產生下載連結 |

### 自訂樣式

HTML 表單使用純 CSS 設計，無任何框架依賴。你可以自由修改顏色、排版、Logo 等。

---

## ⚙️ 進階設定

### PDFSpark 轉換選項

在 Workflow 的「網頁轉PDF」節點中，可以調整以下參數：

```json
{
  "url": "課程網址",
  "options": {
    "format": "A4",
    "printBackground": true,
    "margin": {
      "top": "10mm",
      "bottom": "10mm",
      "left": "10mm",
      "right": "10mm"
    },
    "waitForTimeout": 3000
  }
}
```

| 參數 | 說明 | 預設 |
|------|------|------|
| `format` | 紙張大小 (`A4`, `A3`, `Letter`) | `A4` |
| `printBackground` | 保留背景色/圖片 | `true` |
| `margin` | 頁面邊距 | 上下左右各 `10mm` |
| `waitForTimeout` | 等待 JS 載入時間（毫秒） | `3000` |

> 💡 若課程頁面 JavaScript 較多，可將 `waitForTimeout` 調高至 `5000` 或 `10000`。

### PDF 合併順序

目前預設順序為：
1. **完課證書**（在前）
2. **課程內容**（在後）

如需調換，請修改 `frontend/index.html` 中合併 PDF 的順序：

```javascript
// 先放課程內容
const coursePages = await mergedPdf.copyPages(courseDoc, courseDoc.getPageIndices());
coursePages.forEach(page => mergedPdf.addPage(page));

// 再放完課證書
const certPages = await mergedPdf.copyPages(certDoc, certDoc.getPageIndices());
certPages.forEach(page => mergedPdf.addPage(page));
```

---

## 🌍 平台相容性

| 平台 | 狀態 | 備註 |
|------|------|------|
| **Zeabur** | ✅ 完整測試通過 | 無需額外設定 |
| **n8n Cloud** | ✅ 理論相容 | 無 Execute Command 限制問題 |
| **Docker (self-hosted)** | ✅ 相容 | 無需額外容器 |
| **npm (self-hosted)** | ✅ 相容 | 無需安裝額外套件 |

---

## ❓ 疑難排解

<details>
<summary><strong>PDFSpark 回應 429 (Too Many Requests)</strong></summary>

PDFSpark 免費 API 有速率限制（20 次/分鐘/IP）。請稍等 1 分鐘後重試。

若需更高頻率，可考慮：
- 自架 [Gotenberg](https://gotenberg.dev/)（需額外 Docker 容器）
- 使用 [Browserless](https://browserless.io/)（需 API Key）

</details>

<details>
<summary><strong>課程網頁轉出空白 PDF</strong></summary>

可能是課程頁面使用大量 JavaScript 渲染（SPA 架構）。請在「網頁轉PDF」節點中增加 `waitForTimeout`：

```json
"waitForTimeout": 10000
```

</details>

<details>
<summary><strong>Module 'pdf-lib' is disallowed / Cannot find module 'pdf-lib'</strong></summary>

這正是本專案的設計初衷！我們**不在 n8n 端使用 pdf-lib**，合併全部在瀏覽器端完成。

如果你看到這個錯誤，代表你可能使用了舊版的 Workflow。請重新匯入本專案的最新版 Workflow JSON。

</details>

<details>
<summary><strong>"Respond to Webhook" node is not supported in workflows initiated by the "n8n Form Trigger"</strong></summary>

這是 n8n 的限制：Form Trigger 與 Respond to Webhook 無法共存於同一個 Workflow。

本專案已將兩者拆分為獨立 Workflow：
- **測試用**：Form Trigger（無 Respond to Webhook）
- **正式用**：Webhook Trigger（有 Respond to Webhook）

</details>

<details>
<summary><strong>Unrecognized node type: n8n-nodes-base.executeCommand</strong></summary>

n8n v2.0 起，Execute Command 節點預設被停用。本專案**完全不使用 Execute Command**，不會遇到此問題。

</details>

<details>
<summary><strong>CORS 錯誤 (跨域問題)</strong></summary>

確認正式用 Workflow 的「回傳JSON」節點已設定：

```
Access-Control-Allow-Origin: *
```

若仍有問題，可將 HTML 表單部署到與 n8n 相同網域。

</details>

<details>
<summary><strong>需要登入才能看的課程頁面</strong></summary>

PDFSpark 的 URL 模式無法處理需要認證的頁面。替代方案：

1. 先手動將課程頁面存為 PDF
2. 修改 Workflow，直接接受兩份 PDF 上傳合併

</details>

---

## 🛠️ 技術棧

| 元件 | 技術 | 角色 |
|------|------|------|
| 自動化引擎 | [n8n](https://n8n.io/) | 工作流程編排 |
| 網頁轉 PDF | [PDFSpark](https://pdfspark.dev/) | 免費 Chromium PDF API |
| PDF 合併 | [pdf-lib](https://pdf-lib.js.org/) (CDN) | 瀏覽器端 PDF 操作 |
| 前端 UI | HTML + CSS + Vanilla JS | 使用者介面 |
| 部署平台 | [Zeabur](https://zeabur.com/) | n8n 託管 |

---

## 🤝 貢獻

歡迎提交 Issue 與 Pull Request！

1. Fork 本專案
2. 建立你的 Feature Branch (`git checkout -b feature/amazing-feature`)
3. Commit 變更 (`git commit -m 'Add some amazing feature'`)
4. Push 到 Branch (`git push origin feature/amazing-feature`)
5. 開啟 Pull Request

---

## 📄 License

本專案採用 [MIT License](LICENSE) 授權。

---

## 🙏 致謝

- [n8n](https://n8n.io/) — 強大的開源工作流程自動化平台
- [PDFSpark](https://pdfspark.dev/) — 免費、無需 API Key 的 HTML to PDF API
- [pdf-lib](https://pdf-lib.js.org/) — 優秀的 JavaScript PDF 操作庫

---

<div align="center">

**⭐ 如果這個專案對你有幫助，歡迎給個 Star！⭐**

</div>
