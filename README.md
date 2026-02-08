# 豬大仙命理俱樂部 - 預約系統後端 API

這是「豬大仙命理俱樂部」的後端 API 服務，使用 JSON Server 與 JSON Server Auth 提供完整的 RESTful API 和身份驗證功能，支援部署至 Zeabur 雲端平台。

## 📋 專案特色

- ✅ 完整的 RESTful API（GET、POST、PUT、PATCH、DELETE）
- ✅ 內建身份驗證與授權機制（註冊、登入、JWT Token）
- ✅ 支援雲端部署（Zeabur）
- ✅ 自動資料持久化（生產環境使用 `/data` 目錄）
- ✅ 環境自動判斷與初始化
- ✅ CORS 跨域支援

## 🛠 技術棧

- **json-server@0.17.4** - RESTful API 模擬伺服器
- **json-server-auth@2.1.0** - JWT 身份驗證中間件
- **Node.js** - 運行環境

## 📁 資料結構

### Users（使用者）

```json
{
  "id": "1",
  "name": "管理員",
  "email": "zdx@zdx.com",
  "password": "zdx123",
  "role": "admin",
  "remark": "預設管理員帳號"
}
```

### Bookings（預約記錄）

```json
{
  "id": "1",
  "userId": "1",
  "name": "姓名",
  "phone": "0912123456",
  "service": "紫微命盤",
  "date": "2026-02-02",
  "time": "2",
  "comment": "訊息",
  "agreement": true,
  "status": "pending",
  "remark": "預設預約紀錄"
}
```

### Services（服務項目）

```json
{
  "id": "card1",
  "value": "紫微命盤",
  "title": "紫微命盤",
  "price": "$6,666",
  "image": "../assets/images/reserve/service.png",
  "alt": "紫微命盤"
}
```

### Posts（文章）

```json
{
  "id": "1",
  "title": "Hello World",
  "content": "這是一篇測試文章"
}
```

## 🚀 快速開始

### 1. 安裝依賴

```bash
npm install
```

### 2. 啟動開發伺服器

```bash
# 方式一：使用 Node.js 啟動（推薦，與雲端環境一致）
npm start

# 方式二：使用 json-server watch 模式
npm run dev
```

### 3. 測試 API

伺服器啟動後，預設在 `http://localhost:3000`

## 📡 API 使用說明

### 基礎端點

| 資源   | 端點        | 說明         |
| ------ | ----------- | ------------ |
| 使用者 | `/users`    | 使用者管理   |
| 預約   | `/bookings` | 預約記錄管理 |
| 服務   | `/services` | 服務項目管理 |
| 文章   | `/posts`    | 文章管理     |

### 身份驗證端點

```bash
# 註冊新使用者
POST /register
Content-Type: application/json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "使用者名稱"
}

# 登入
POST /login
Content-Type: application/json
{
  "email": "user@example.com",
  "password": "password123"
}

# 回應會包含 accessToken
{
  "accessToken": "eyJhbGc...",
  "user": { ... }
}
```

### 使用 Token 存取受保護資源

```bash
GET /bookings
Authorization: Bearer <your_access_token>
```

### 標準 CRUD 操作

```bash
# 取得所有資料
GET /bookings

# 取得單筆資料
GET /bookings/1

# 新增資料
POST /bookings
Content-Type: application/json
{ "name": "...", ... }

# 更新資料（完整替換）
PUT /bookings/1
{ "name": "...", ... }

# 更新資料（部分更新）
PATCH /bookings/1
{ "status": "confirmed" }

# 刪除資料
DELETE /bookings/1
```

### 進階查詢

```bash
# 篩選
GET /bookings?status=pending
GET /bookings?service=紫微命盤

# 分頁
GET /bookings?_page=1&_limit=10

# 排序
GET /bookings?_sort=date&_order=desc

# 全文搜尋
GET /bookings?q=張三
```

## ☁️ 部署到 Zeabur

### 1. 準備 GitHub 倉庫

```bash
# 初始化 Git（如果尚未初始化）
git init

# 加入所有檔案
git add .

# 提交變更
git commit -m "Initial commit: JSON Server setup"

# 連結遠端倉庫
git remote add origin https://github.com/你的使用者名稱/ZDX-Club-Booking-server-zeabur.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 2. Zeabur 部署步驟

1. 前往 [Zeabur](https://zeabur.com)
2. 建立新專案（New Project）
3. 選擇 GitHub 倉庫連結
4. 選擇此專案的倉庫
5. Zeabur 會自動偵測為 Node.js 專案並開始部署

### 3. 環境變數設定（選填）

| 變數名稱   | 說明       | 預設值          |
| ---------- | ---------- | --------------- |
| `NODE_ENV` | 環境模式   | `production`    |
| `PORT`     | 伺服器埠號 | Zeabur 自動分配 |

### 4. 資料持久化

專案已自動設定在 Zeabur 環境使用 `/data` 目錄儲存 `db.json`，確保資料不會因容器重啟而遺失。

**重要：** 需在 Zeabur 後台掛載持久卷（Persistent Volume）到 `/data` 路徑。

## 📝 本地開發與測試

### 測試預設管理員帳號

```bash
curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"zdx@zdx.com","password":"zdx123"}'
```

### 測試新增預約

```bash
curl -X POST http://localhost:3000/bookings \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_token>" \
  -d '{
    "name": "王小明",
    "phone": "0912345678",
    "service": "紫微命盤",
    "date": "2026-03-01",
    "time": "14:00",
    "status": "pending"
  }'
```

## 🔧 專案結構

```
ZDX-Club-Booking-server-zeabur/
├── db.json           # 資料庫檔案（包含預設資料）
├── server.js         # 伺服器主程式
├── package.json      # 專案設定與依賴
└── README.md         # 說明文件
```

## 🛡 權限規則

`json-server-auth` 提供以下預設規則：

- `/register` 和 `/login` - 公開端點
- `GET` 請求 - 通常可公開存取
- `POST`, `PUT`, `PATCH`, `DELETE` - 需要身份驗證

若需自訂權限，可在 `server.js` 中調整設定。

## 📚 相關資源

- [json-server 文檔](https://github.com/typicode/json-server)
- [json-server-auth 文檔](https://github.com/jeremyben/json-server-auth)
- [Zeabur 文檔](https://zeabur.com/docs)

## 📄 授權

ISC

---

**開發者：** GavinWang57  
**更新日期：** 2026-02-08

### 2. 在 Zeabur 部署

1. **登入 Zeabur**
   - 前往 [Zeabur](https://zeabur.com)
   - 使用 GitHub 帳號登入

2. **建立新專案**
   - 點擊「Create Project」
   - 選擇一個合適的專案名稱

3. **新增服務**
   - 點擊「Add Service」
   - 選擇「Git」
   - 選擇您的 GitHub 倉庫：`ZDX-Club-Booking-server-zeabur`

4. **設定部署**
   - Zeabur 會自動偵測 Node.js 專案
   - 確認使用 `npm start` 作為啟動指令

5. **設定環境變數（選填）**
   - 點擊服務設定
   - 在「Environment Variables」中設定 `PORT`（通常 Zeabur 會自動設定）

6. **部署**
   - Zeabur 會自動開始建置和部署
   - 等待部署完成

7. **取得網址**
   - 部署成功後，點擊「Generate Domain」
   - 複製自動產生的網址，例如：`https://your-app.zeabur.app`

### 3. 測試 API

部署完成後，可以使用以下方式測試：

```bash
# 取得所有預約
curl https://your-app.zeabur.app/bookings

# 新增預約
curl -X POST https://your-app.zeabur.app/bookings \
  -H "Content-Type: application/json" \
  -d '{"name": "測試預約", "date": "2024-01-01"}'
```

## 本地開發

```bash
# 安裝依賴
npm install

# 啟動開發伺服器
npm run dev

# 或使用 start
npm start
```

API 將在 `http://localhost:3000` 運行。

## API 端點

- `GET /bookings` - 取得所有預約
- `GET /bookings/:id` - 取得單一預約
- `POST /bookings` - 新增預約
- `PUT /bookings/:id` - 更新預約
- `PATCH /bookings/:id` - 部分更新預約
- `DELETE /bookings/:id` - 刪除預約

其他資源（users、services）同理。

## 專案結構

```
ZDX-Club-Booking-server-zeabur/
├── db.json              # 資料庫檔案
├── server.js            # 伺服器啟動檔案
├── package.json         # 專案設定檔
├── .gitignore          # Git 忽略檔案
└── README.md           # 說明文件
```

## 注意事項

- Zeabur 的免費方案有使用限制，請參考官方文件
- `db.json` 中的資料在重新部署時會重置，若需持久化請考慮使用真實資料庫
- 建議在 production 環境設定 CORS 政策

## 相關連結

- [JSON Server 文件](https://github.com/typicode/json-server)
- [Zeabur 文件](https://zeabur.com/docs)
- [GitHub Repository](https://github.com/GavinWang57/ZDX-Club-Booking-server-zeabur)

## 📋 Bookings 欄位值設定

### Time（時段代碼）

`bookings` 資源中的 `time` 欄位使用以下代碼：

| Value | Label     |
| ----- | --------- |
| "1"   | 上午9:00  |
| "2"   | 上午10:00 |
| "3"   | 上午11:00 |
| "4"   | 下午15:00 |
| "5"   | 下午16:00 |
| "6"   | 下午17:00 |
| "7"   | 晚上19:00 |
| "8"   | 晚上20:00 |
| "9"   | 晚上21:00 |

### Status（狀態代碼）

`bookings` 資源中的 `status` 欄位使用以下值：

| Status    | 說明          |
| --------- | ------------- |
| pending   | 待處理/待審核 |
| confirmed | 已確認        |
| cancelled | 已取消        |
| completed | 已完成        |
| expired   | 已逾期        |
