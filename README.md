# ✈️ HKG Terminal - 香港本地航空綜合討論區

HKG Terminal 是一個專為香港航空愛好者、民航從業員、旅行達人及模擬飛行玩家而設的現代化高併發討論平台。名稱靈感源自香港國際機場（HKG）的客運大樓（Terminal），旨在打造一個集航拍情報、業界考牌、飛行優惠、里數攻略及即時航班交流於一身的本土航空社群樞紐。

## 🚀 技術棧 (Tech Stack)

* **前端/全棧框架：** Next.js (App Router, React 19)
* **套件管理工具：** pnpm
* **樣式與 UI：** Tailwind CSS + Shadcn UI
* **數據庫：** PostgreSQL (搭配 Prisma 或 Drizzle ORM)
* **即時通訊：** WebSockets / Socket.io (用於模擬客運大樓「航班顯示屏 FIDS」的即時數據同步)

## 🛠️ 快速開始 (Getting Started)

### 前置需求
請確保本地已安裝 [Node.js](https://nodejs.org/) 以及 [pnpm](https://pnpm.io/)。

### 1. 複製專案
```bash
git clone [https://github.com/your-username/hkg-terminal.git](https://github.com/your-username/hkg-terminal.git)
cd hkg-terminal

```

### 2. 安裝依賴

```bash
pnpm install

```

### 3. 環境設定

在專案根目錄建立 `.env.local` 文件，並配置你的環境變數：

```env
DATABASE_URL="postgresql://johndoe:randompassword@localhost:5432/hkg_terminal?schema=public"
NEXTAUTH_SECRET="your-secret-key"
# 航空數據 API (選填，用於實時航班閘口、起降狀態提示)
AVIATION_API_KEY="your-api-key"

```

### 4. 啟動開發伺服器

```bash
pnpm dev

```

打開 [http://localhost:3000](https://www.google.com/search?q=http://localhost:3000) 即可預覽網站。

## 📂 專案目錄結構

```text
├── apps/
├── components/          # 共享 UI 組件 (Shadcn UI)
├── src/
│   ├── app/            # Next.js App Router 路由
│   │   ├── api/        # 後端 API 端點 (閘口數據、用戶權限)
│   │   ├── gate/       # 討論區主要分類版塊 (以 Gate 區分)
│   │   ├── fids/       # Flight Information Display System (即時航班動態)
│   │   └── layout.tsx
│   ├── lib/            # 工具函數與數據庫配置
│   └── styles/         # 全局樣式
├── Agents.md           # AI 協作代理與系統架構指引
├── package.json
└── README.md

```

## 🗺️ 核心功能規劃

1. **Gate Discussion (登機閘口討論區)：** 將不同主題化身為「閘口」（e.g., Gate 1-10: 航拍情報；Gate 11-20: 業界考牌/Cadet Pilot；Gate 21-30: 飛行里數與 Lounge 開箱）。
2. **Virtual FIDS (虛擬航班顯示屏)：** 模擬機場藍色大屏幕，實時滾動顯示香港起降航班，會員可以直接在特定航班下「開帖討論」延誤、特裝塗裝或機型變更。
3. **Terminal Lounge (大堂吹水區)：** 提供高自由度的綜合性吹水版塊。

這兩個文件已經準備好。你可以直接把這兩段內容分別複製到你專案根目錄的 `README.md` 和 `Agents.md` 中，然後用 `pnpm init` 開始建立你的 **HKG Terminal** 了！
