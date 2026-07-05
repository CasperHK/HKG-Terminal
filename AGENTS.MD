# 🤖 Agents.md - HKG Terminal AI 協作與系統架構指引

本文件定義了在開發 HKG Terminal 過程中，各個 AI 代理 (Agents) 或開發人員的角色職責、代碼規範以及系統邊界。為了配合大樓總控與調度的概念，我們將 Agents 劃分為機場運作的核心角色。

---

## 🏢 AI 角色定義 (Agent Roles)

### 1. Tower Agent (塔台管制) — 路由與中央調度
* **職責：** 負責 Next.js App Router 的目錄結構、Middleware 權限攔截、身份驗證 (NextAuth) 以及全局狀態。
* **核心指令：**
    * 確保所有後端 API (`/api/*`) 與私密版塊具備嚴格的 Token 與 Session 校驗，如同海關禁區。
    * 負責協調前端與 WebSocket 數據流，確保即時航班數據刷新時不造成頁面卡頓。

### 2. Operations Agent (停機坪運作) — 數據庫與核心邏輯
* **職責：** 負責 PostgreSQL 數據庫 Schema 設計、ORM 查詢優化、以及討論區貼文/回覆（Post/Reply）的背後邏輯。
* **核心指令：**
    * 用戶表、貼文表、按讚紀錄必須建立合理的 Index，以應付高併發的突發航空事件討論（如颱風天航班大混亂）。
    * 採用 Cursor-based Pagination 處理貼文列表，確保海量回覆下依然能秒速加載。

### 3. Ground Crew Agent (地勤服務) — UI/UX 與用戶體驗
* **職責：** 負責前端介面美化、響應式設計（流動端優先，方便外出的航迷與旅客）以及 Shadcn UI 組件拼裝。
* **核心指令：**
    * 介面需呈現現代、簡潔、高科技感的「航站儀表板/指示牌」風格（字體清晰、線條俐落、Dark Mode 優先）。
    * 確保所有圖片（如航拍高清大圖）具備極佳的懶加載（Lazy Loading）與壓縮機制，優化戶外 5G/4G 網絡下的加載速度。

---

## 📜 開發規範與原則 (Coding Standards)

### 📦 套件管理 (pnpm)
* 必須且只能使用 `pnpm` 進行依賴管理。禁止使用 `npm` 或 `yarn`。
* 添加依賴範例：`pnpm add <package-name>`。

### 🏗️ 渲染策略
* 討論區首頁、文章內頁優先採用 **Server Components** 進行靜態或伺服器端渲染，提升 SEO 與首屏加載速度。
* 航班即時看板、點讚交互、即時聊天等功能模組，方可使用 `'use client'`。

### 📊 數據庫與時間規範
* 由於涉及跨國航班與不同時區，所有時間戳在 PostgreSQL 中一律使用 `Timestamp with time zone` (UTC)，前端顯示時再統一轉換為香港時間 (GMT+8)。
* 嚴格防範 XSS 攻擊，對用戶提交的 Markdown 帖子內容進行嚴格洗滌 (Sanitize)。

---

## 🚀 項目啟航里程碑 (Milestones)
- [ ] **Phase 1 (Break Ground):** 使用 pnpm + Next.js 初始化專案，搭建 PostgreSQL 基礎表結構。
- [ ] **Phase 2 (Terminal Soft Opening):** 實現 NextAuth 登入，完成 Gate 討論區核心發帖、回覆功能及響應式 UI。
- [ ] **Phase 3 (Grand Opening):** 接入實時航班 API，上線 Virtual FIDS（虛擬航班顯示屏）及航班動態討論功能。
