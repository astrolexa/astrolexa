# Hi, I'm 陳珈儀（astrolexa）👋

在職軟體開發者，關注 **Web 全端開發**、**AI 知識庫檢索（RAG）** 與 **流程自動化**。
習慣把實際遇到的問題做成可用的小系統，並用測試與評估數據檢查成果。

## 🔧 作品

| 專案 | 說明 | 技術 | 連結 |
|---|---|---|---|
| **[trip-puppy](https://github.com/astrolexa/trip-puppy)** | 多人協作旅遊行程網站：時間軸行程、訂位狀態追蹤、花費統計、地圖、匯出 PDF，附唯讀展示帳號 | Next.js · Prisma · PostgreSQL (Neon) · Vercel | [線上展示](https://trip-puppy.vercel.app)（demo / demo1234） |
| **[quehelp-rag-demo](https://github.com/astrolexa/quehelp-rag-demo)** | 企業客服 RAG 問答系統，附 22 題檢索與回答評估集，比較不同 embedding 模型與 chunk size | FastAPI · LlamaIndex · Ollama · MCP · Vue 3 · n8n | 本機執行，見 README |
| **[invoice-printer-demo](https://github.com/astrolexa/invoice-printer-demo)** | 純前端熱感印表機 SDK，以藍牙 / 序列埠列印電子發票證明聯 | Web Bluetooth · Web Serial · ESC/POS | [線上展示](https://astrolexa.github.io/invoice-printer-demo/) |
| **[taijun-web](https://github.com/astrolexa/taijun-web)** | 沐浴用品製造商形象與產品型錄網站，資料驅動產生產品頁 | HTML · CSS · JavaScript · GitHub Pages | [wangpin.com.tw](https://wangpin.com.tw) |

## 🧪 一些數據

- **quehelp-rag-demo**：embedding 由 nomic-embed-text 換成 bge-m3 後，Hit@3 由 77% 提升至 100%，回答正確率由 50% 提升至 68%；剩餘錯誤集中在生成階段（例外條款被忽略），而非檢索。
- **trip-puppy**：由 Zeabur 遷移至 Vercel + Neon，資料完整搬移並驗證；密鑰全面改為環境變數，展示帳號在 API 層唯讀。

## 🛠 技術

`TypeScript` `JavaScript` `Python` `Next.js` `Vue 3` `FastAPI` `PostgreSQL` `Prisma` `LlamaIndex` `Ollama` `n8n` `Docker` `Vercel` `GitHub Pages`
