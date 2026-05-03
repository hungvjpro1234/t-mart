# Backend - Cài Đặt và Cấu Hình

## 1. Công nghệ và thư viện Backend

Backend được xây dựng bằng **Node.js + Express.js**, là một framework phổ biến để tạo REST API nhanh chóng.

---

## 2. File `package.json` - Khai báo thư viện

**Đường dẫn:** `Backend/package.json`

```json
{
  "dependencies": {
    "body-parser": "1.20.2",      // Đọc dữ liệu từ request body (JSON, form)
    "cloudinary": "2.2.0",        // Upload ảnh lên Cloudinary cloud
    "connect-mongo": "^5.1.0",    // Lưu session vào MongoDB
    "cookie-parser": "1.4.6",     // Đọc cookie từ request
    "cors": "2.8.5",              // Cho phép Frontend (domain khác) gọi API
    "dotenv": "16.4.5",           // Đọc biến môi trường từ file .env
    "express": "4.19.2",          // Framework server chính
    "express-session": "^1.18.0", // Quản lý phiên đăng nhập
    "md5": "^2.3.0",              // Mã hóa mật khẩu
    "mongoose": "8.3.4",          // ORM kết nối MongoDB
    "multer": "1.4.5-lts.1",     // Xử lý file upload
    "streamifier": "0.1.1"        // Chuyển buffer → stream (dùng với Cloudinary)
  }
}
```

---

## 3. File `index.js` - Entry Point Server

**Đường dẫn:** `Backend/index.js`

Đây là file khởi động server, nơi mọi thứ được kết nối lại với nhau.

### Toàn bộ code và giải thích

```javascript
// ===== IMPORT THƯ VIỆN =====
require("dotenv").config();           // Đọc file .env vào process.env
const express = require("express");   // Import Express framework
const mongoose = require("mongoose"); // Import Mongoose (ORM cho MongoDB)
const bodyParser = require("body-parser"); // Đọc request body
const session = require("express-session");// Quản lý session
const MongoStore = require("connect-mongo"); // Lưu session vào MongoDB
const cors = require("cors");         // Xử lý CORS (Cross-Origin Resource Sharing)
const cookieParser = require("cookie-parser"); // Đọc cookie

// ===== IMPORT ROUTE =====
const UserRouter = require("./routes/UserRouter");   // Route /api/user
const ProductRouter = require("./routes/ProductRouter"); // Route /api/product

// ===== IMPORT KẾT NỐI DB =====
const dbConnect = require("./db/dbConnect");

// ===== KHỞI TẠO EXPRESS APP =====
const app = express();

// ===== CẤU HÌNH MIDDLEWARE =====

// CORS: Cho phép Frontend gọi API từ domain khác
// credentials: true → cho phép gửi cookie trong request
app.use(cors({ origin: true, credentials: true }));

// Body Parser: Đọc dữ liệu JSON từ request body
app.use(bodyParser.json());

// Cookie Parser: Đọc cookie với secret key "hahaha"
// Secret key dùng để ký (sign) cookie tránh giả mạo
app.use(cookieParser("hahaha"));

// Session: Quản lý phiên đăng nhập
app.use(
  session({
    secret: "hahaha",           // Khóa bí mật để mã hóa session
    resave: false,              // Không lưu lại session nếu không thay đổi
    saveUninitialized: false,   // Không tạo session rỗng
    cookie: {
      maxAge: 30 * 60 * 1000,  // Session hết hạn sau 30 phút (ms)
    },
    store: MongoStore.create({  // Lưu session vào MongoDB (không mất khi restart)
      mongoUrl: process.env.DB_URL,
    }),
  })
);

// ===== ĐĂNG KÝ ROUTES =====
// Mọi request bắt đầu bằng /api/user → UserRouter xử lý
app.use("/api/user", UserRouter);

// Mọi request bắt đầu bằng /api/product → ProductRouter xử lý
app.use("/api/product", ProductRouter);

// ===== KHỞI ĐỘNG SERVER =====
const PORT = 8081;
app.listen(PORT, () => {
  dbConnect();  // Kết nối MongoDB khi server khởi động
  console.log(`Server running on port ${PORT}`);
});
```

### Sơ đồ luồng request qua index.js

```
HTTP Request đến server
        │
        ▼
    CORS check
    (có được phép không?)
        │
        ▼
   Body Parser
   (đọc JSON từ body)
        │
        ▼
  Cookie Parser
  (đọc cookie)
        │
        ▼
  Session Check
  (kiểm tra session)
        │
        ├── /api/user/*  → UserRouter
        │
        └── /api/product/* → ProductRouter
```

---

## 4. File `.env` - Biến Môi Trường

**Đường dẫn:** `Backend/.env`

File này chứa các thông tin nhạy cảm, KHÔNG được commit lên Git (đã có trong `.gitignore`).

```env
DB_URL=mongodb+srv://username:password@cluster.mongodb.net/tmart
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

| Biến | Mục đích |
|------|----------|
| `DB_URL` | URL kết nối tới MongoDB Atlas cloud |
| `CLOUD_NAME` | Tên cloud Cloudinary (để upload ảnh) |
| `API_KEY` | API key của Cloudinary |
| `API_SECRET` | API secret của Cloudinary |

### Cách đọc biến môi trường trong code
```javascript
require("dotenv").config();           // Phải gọi trước khi dùng
const dbUrl = process.env.DB_URL;     // Đọc biến DB_URL
const cloudName = process.env.CLOUD_NAME;
```

---

## 5. File `vercel.json` - Cấu hình Deploy

**Đường dẫn:** `Backend/vercel.json`

```json
{
  "version": 2,
  "builds": [
    {
      "src": "index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "index.js"
    }
  ]
}
```

Giải thích:
- **builds**: Dùng `@vercel/node` để build `index.js` như một Node.js serverless function
- **routes**: Mọi URL (`/.*`) đều được chuyển tới `index.js` để Express xử lý

---

## 6. Cách chạy Backend

### Cài đặt dependencies
```bash
cd Backend
npm install
```

### Chạy development
```bash
npm start
# hoặc
node index.js
```

Server sẽ chạy tại: `http://localhost:8081`

### Load dữ liệu mẫu
```bash
node db/dbLoad.js
```
Script này sẽ xóa dữ liệu cũ và nạp dữ liệu mẫu (users + products) vào MongoDB.

---

## 7. Tổng quan các module Backend

```
index.js (khởi động)
    │
    ├── db/dbConnect.js (kết nối MongoDB)
    │
    ├── routes/UserRouter.js → /api/user/*
    │       └── middleware/auth.middleware.js
    │
    ├── routes/ProductRouter.js → /api/product/*
    │
    ├── db/userModel.js (User schema)
    ├── db/productModel.js (Product schema)
    └── db/photoModel.js (Photo schema - legacy)
```
