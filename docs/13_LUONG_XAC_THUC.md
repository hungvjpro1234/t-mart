# Luồng Xác Thực Người Dùng (Authentication Flow)

## 1. Tổng quan

Hệ thống xác thực của TMart sử dụng kết hợp **Cookie + Session** để quản lý trạng thái đăng nhập.

---

## 2. Sơ đồ tổng quan xác thực

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                     │
│                                                         │
│  Trình duyệt lưu Cookie:                               │
│  user_id = "660a1b2c3d4e5f..."                         │
│                                                         │
│  App State (RAM):                                       │
│  loginUser = { _id, username, first_name, ... }        │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTP + Cookie
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    BACKEND (Express)                    │
│                                                         │
│  Session Store (MongoDB):                               │
│  session_id → { user: { _id, username, ... } }         │
│                                                         │
│  Middleware kiểm tra:                                   │
│  Cookie user_id → User.findById → cho phép/từ chối     │
└─────────────────────────┬───────────────────────────────┘
                          │ Mongoose
                          ▼
┌─────────────────────────────────────────────────────────┐
│                      MongoDB Atlas                      │
│                                                         │
│  users collection: { username, password(MD5), ... }    │
│  sessions collection: { session data... }              │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Luồng Đăng Ký

```
┌──────────┐    POST /api/user/register    ┌──────────┐
│ Frontend │  ─────────────────────────→   │ Backend  │
│          │  { login_name, password,      │          │
│          │    first_name, last_name }     │          │
│          │                               │          │
│          │  ← Kiểm tra username tồn tại  │          │
│          │  ← Nếu tồn tại: 400 error     │          │
│          │                               │          │
│          │  ← Tạo user mới:              │          │
│          │    password = MD5(password)   │          │
│          │    User.create({...})         │          │
│          │                               │          │
│          │  ← Set-Cookie: user_id=...    │          │
│          │  ← { _id, username, ... }     │          │
│ navigate │                               │          │
│ /login   │                               │          │
└──────────┘                               └──────────┘

Bước chi tiết:
1. User điền form → client validation (password = confirmPassword?)
2. Frontend POST với { login_name, password, first_name, last_name }
3. Backend kiểm tra username chưa dùng
4. Backend hash password: md5("mypass") → "34819d..."
5. Backend tạo User document trong MongoDB
6. Backend đặt cookie user_id vào response
7. Frontend redirect đến /login
```

---

## 4. Luồng Đăng Nhập

```
┌──────────┐    POST /api/user/login      ┌──────────┐
│ Frontend │  ─────────────────────────→  │ Backend  │
│          │  { login_name, password }    │          │
│          │                              │          │
│          │  Backend xử lý:              │          │
│          │  1. User.findOne({           │          │
│          │     username: login_name })  │          │
│          │  2. Không tìm thấy → 400     │          │
│          │  3. md5(password) ≠          │          │
│          │     user.password → 400      │          │
│          │  4. Đúng → đặt cookie        │          │
│          │                              │          │
│          │  ← Set-Cookie: user_id=...   │          │
│          │  ← { _id, first_name, ... }  │          │
│          │                              │          │
│setLogin  │                              │          │
│User(data)│                              │          │
│navigate  │                              │          │
│/product  │                              │          │
└──────────┘                              └──────────┘
```

### Xác minh mật khẩu với MD5

```javascript
// Trong UserRouter.js:
const md5 = require("md5");

// Khi đăng ký: lưu hash
user.password = md5("mypassword")
// → "34819d7beeabb9260a5c854bc85b3e44"

// Khi đăng nhập: so sánh hash
if (md5(inputPassword) !== user.password) {
  return res.status(400).json({ message: "Wrong password" });
}
// md5("mypassword") = "34819d7be..." = user.password ✓ → đăng nhập thành công
// md5("wrongpass") = "d8578edf8..." ≠ user.password ✗ → từ chối
```

---

## 5. Luồng Kiểm Tra Đăng Nhập Khi Load App

```
Browser load trang web
        │
        ▼
React App khởi động (index.jsx → App.jsx)
        │
        ▼
useEffect trong App.jsx chạy:
  1. Đọc document.cookie
  2. Tìm cookie "user_id"
        │
        ├── Không có cookie → loginUser = null
        │   → TopBar hiển thị [Đăng Nhập] [Đăng Ký]
        │
        └── Có cookie user_id = "660a1b2c..."
                │
                ▼
        GET /api/user/660a1b2c...
        (withCredentials: true → gửi cookie)
                │
                ├── 200 OK: setLoginUser(userData)
                │   → TopBar hiển thị tên user + [Đăng Xuất]
                │
                └── Lỗi (cookie hết hạn/sai)
                    → loginUser = null
                    → TopBar hiển thị [Đăng Nhập] [Đăng Ký]
```

---

## 6. Luồng Đăng Xuất

```
User click nút "Đăng Xuất"
        │
        ▼
handleLogout() trong TopBar
        │
        ▼
POST /api/user/logout
        │
        ▼
Backend:
  res.clearCookie("user_id")  ← Xóa cookie trên trình duyệt
  req.session.destroy()       ← Xóa session trong MongoDB
        │
        ▼
Frontend:
  setLoginUser(null)  ← Xóa state loginUser
        │
        ▼
React re-render:
  TopBar hiển thị [Đăng Nhập] [Đăng Ký]
  (Tất cả trang vẫn accessible, nhưng "Mua Hàng" sẽ redirect về login)
```

---

## 7. Cookie vs Session - Khi nào dùng gì?

### Cookie
```javascript
// Backend đặt cookie:
res.cookie("user_id", user._id, {
  maxAge: 30 * 60 * 1000,  // 30 phút
  httpOnly: false,          // false = JavaScript FE có thể đọc
  // secure: true,          // Chỉ gửi qua HTTPS (nên bật trong production)
  // sameSite: "none",      // Cho cross-site requests
});

// Browser tự động lưu và gửi cookie trong mọi request đến domain đó
// Frontend đọc cookie:
const userId = document.cookie.split("user_id=")[1];
```

### Session
```javascript
// Session được lưu trong MongoDB (qua connect-mongo)
// Khi đăng nhập:
req.session.user = user;

// Khi truy cập:
const user = req.session.user;  // Lấy từ session

// Session ID được lưu trong cookie "connect.sid" của browser
// (Tự động, không cần code thủ công)
```

---

## 8. withCredentials - Gửi Cookie trong Cross-Origin Request

Khi Frontend (domain A) gọi API tới Backend (domain B), trình duyệt **mặc định không gửi cookie** (security policy).

```javascript
// Frontend phải thêm withCredentials: true
axios.get(`${sysVar.API}/api/product/list`, {
  withCredentials: true,  // Cho phép gửi cookie qua cross-origin
});

// Backend phải cho phép:
app.use(cors({
  origin: true,       // Cho phép tất cả origin (hoặc chỉ định cụ thể)
  credentials: true,  // Cho phép gửi credentials (cookie, auth header)
}));
```

---

## 9. Middleware Bảo Vệ Route

```javascript
// auth.middleware.js
async function hasSessionRecord(req, res, next) {
  const userId = req.cookies.user_id;

  if (!userId) return res.status(400).json({ message: "Not logged in" });

  const user = await User.findById(userId);
  if (!user) {
    res.clearCookie("user_id");
    return res.status(400).json({ message: "User not found" });
  }

  req.user = user;  // Đính kèm user vào request
  next();           // Cho phép tiếp tục
}

// Áp dụng middleware:
router.get("/list", hasSessionRecord, async (req, res) => {
  // Chỉ vào đây nếu đã đăng nhập
  const user = req.user;  // User đã được middleware gắn vào
});
```

---

## 10. Session Timeout - Hết hạn phiên

```javascript
// Cấu hình trong index.js:
session({
  cookie: {
    maxAge: 30 * 60 * 1000,  // 30 phút (tính bằng millisecond)
  },
})

// Sau 30 phút không hoạt động:
// - Cookie hết hạn → trình duyệt tự xóa
// - Session trong MongoDB hết hạn
// - Lần truy cập tiếp theo → bị redirect về login
```

---

## 11. Tóm tắt toàn bộ Authentication

| Hành động | Frontend | Backend | MongoDB |
|-----------|----------|---------|---------|
| Đăng ký | Gửi form | Hash pw, tạo User | Lưu User document |
| Đăng nhập | Gửi credentials | So sánh MD5, set cookie | Query User |
| Duy trì login | Gửi cookie tự động | Kiểm tra cookie qua middleware | Query User |
| Đăng xuất | Gọi /logout, clear state | Xóa cookie, destroy session | Xóa Session document |
| Load app | Đọc cookie từ browser | Verify user_id | Query User |

---

## 12. Bảo mật - Những điểm cần cải thiện

> Phần này giúp bạn hiểu các điểm yếu bảo mật trong dự án hiện tại

| Vấn đề | Hiện tại | Nên làm |
|--------|----------|---------|
| Hash mật khẩu | MD5 (yếu) | bcrypt với salt rounds ≥ 10 |
| Truyền mật khẩu | HTTP plain text | HTTPS bắt buộc |
| Cookie | `httpOnly: false` | `httpOnly: true` (JS không đọc được) |
| CORS | `origin: true` (tất cả) | Chỉ cho phép domain Frontend cụ thể |
| Credentials trong .env | Có file .env trong repo | .env phải trong .gitignore |
| Token xác thực | Cookie-based | Có thể dùng JWT cho stateless API |
