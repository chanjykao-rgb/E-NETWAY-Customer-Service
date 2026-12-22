# E-NETWAY 線上客服部署步驟

1. GitHub 建立 Public 儲存庫，上傳 index.html、knowledge.md、README.md。
2. Settings → Pages → Deploy from a branch → main、/ (root) → Save。
3. Cloudflare 建立 Worker，Edit code 貼上 worker.js，修改 ORIGIN 和「您的儲存庫名稱」後 Deploy。
4. Worker → Settings → Variables and Secrets → 新增 Secret `GEMINI_API_KEY`（請用新的金鑰）。
5. 把 index.html 裡的 API 改成 Worker 網址，Commit。
6. 開啟 https://您的帳號.github.io/您的儲存庫名稱/ 測試。

以後修改客服內容，只要編輯 knowledge.md（每題以「## 」開頭）。
