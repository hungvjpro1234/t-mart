# API - User Endpoints

## 1. Tổng quan

**File:** `Backend/routes/UserRouter.js`
**Base URL:** `/api/user`

Router này xử lý tất cả các thao tác liên quan đến người dùng: đăng ký, đăng nhập, đăng xuất, và lấy thông tin user.

---

## 2. Cấu trúc Router

```javascript
const express = require("express");
const router = express.Router();
const User = require("../db/userModel");
const md5 = require("md5");
const { hasSessionRecord } = require("../middleware/auth.middleware");

// Các route được định nghĩa ở đây...

module.exports = router;
```

**Cách hoạt động của Express Router:**
- `express.Router()` tạo ra một "mini-app" để nhóm các route liên quan
- Router được gắn vào app chính trong `index.js`: `app.use("/api/user", UserRouter)`
- Khi có request `POST /api/user/login`, Express → UserRouter → xử lý `/login`

---

## 3. POST `/api/user/login` - Đăng nhập

### Mục đích
Xác thực thông tin đăng nhập, tạo session và trả về thông tin user.

### Request
```
Method: POST
URL: /api/user/login
Headers: Content-Type: application/json

Body (JSON):
{
  "login_name": "john123",
  "password": "mypassword"
}
```

### Logic xử lý
```javascript
router.post("/login", async (req, res) => {
  try {
    const { login_name, password } = req.body;

    // BƯỚC 1: Tìm user trong database theo username
    const user = await User.findOne({ username: login_name });

    // BƯỚC 2: Kiểm tra user có tồn tại không
    if (!user) {
      return res.status(400).json({ message: "User not found" });
    }

    // BƯỚC 3: So sánh mật khẩu (hash với MD5 rồi so sánh)
    // md5("mypassword") → "34819d7beeabb9260a5c854bc85b3e44"
    if (md5(password) !== user.password) {
      return res.status(400).json({ message: "Wrong password" });
    }

    // BƯỚC 4: Đặt cookie user_id (hết hạn sau 30 phút)
    res.cookie("user_id", user._id, {
      maxAge: 30 * 60 * 1000,  // 30 phút
      httpOnly: false,          // JavaScript có thể đọc cookie
    });

    // BƯỚC 5: Lưu user vào session
    req.session.user = user;

    // BƯỚC 6: Trả về thông tin user (không trả về password)
    return res.status(200).json({
      _id: user._id,
      username: user.username,
      first_name: user.first_name,
      last_name: user.last_name,
    });

  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Response

**Thành công (200):**
```json
{
  "_id": "660a1b2c3d4e5f6g7h8i9j0k",
  "username": "john123",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Lỗi (400):**
```json
{ "message": "User not found" }
// hoặc
{ "message": "Wrong password" }
```

### Sơ đồ luồng đăng nhập
```
Client gửi { login_name, password }
        │
        ▼
User.findOne({ username: login_name })
        │
        ├── Không tìm thấy → 400 "User not found"
        │
        ├── Tìm thấy nhưng password sai → 400 "Wrong password"
        │
        └── Đúng cả hai
                │
                ▼
        Đặt cookie user_id
        Lưu session
        Trả về user info (200)
```

---

## 4. POST `/api/user/register` - Đăng ký

### Mục đích
Tạo tài khoản mới, mã hóa mật khẩu và tự động đăng nhập.

### Request
```
Method: POST
URL: /api/user/register

Body (JSON):
{
  "login_name": "newuser",
  "password": "mypassword",
  "first_name": "Nguyen",
  "last_name": "Van A"
}
```

### Logic xử lý
```javascript
router.post("/register", async (req, res) => {
  try {
    const { login_name, password, first_name, last_name } = req.body;

    // BƯỚC 1: Kiểm tra username đã tồn tại chưa
    const existingUser = await User.findOne({ username: login_name });
    if (existingUser) {
      return res.status(400).json({ message: "Username already exists" });
    }

    // BƯỚC 2: Tạo user mới với password được mã hóa MD5
    const newUser = await User.create({
      username: login_name,
      password: md5(password),   // "mypassword" → MD5 hash
      first_name: first_name,
      last_name: last_name,
    });

    // BƯỚC 3: Tự động đăng nhập (đặt cookie và session)
    res.cookie("user_id", newUser._id, {
      maxAge: 30 * 60 * 1000,
    });
    req.session.user = newUser;

    // BƯỚC 4: Trả về thông tin user mới
    return res.status(200).json({
      _id: newUser._id,
      username: newUser.username,
      first_name: newUser.first_name,
      last_name: newUser.last_name,
    });

  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### MD5 Hash là gì?
```
Input:  "mypassword"
Output: "34819d7beeabb9260a5c854bc85b3e44"
```
- MD5 là hàm hash một chiều: không thể đảo ngược từ hash → password gốc
- Khi đăng nhập, hash password nhập vào và so sánh với hash đã lưu
- **Lưu ý bảo mật:** MD5 hiện tại được coi là yếu, nên dùng bcrypt trong thực tế

---

## 5. POST `/api/user/logout` - Đăng xuất

### Mục đích
Xóa cookie và session, đăng xuất người dùng.

### Request
```
Method: POST
URL: /api/user/logout
(Không cần body)
```

### Logic xử lý
```javascript
router.post("/logout", (req, res) => {
  // BƯỚC 1: Xóa cookie user_id
  res.clearCookie("user_id");

  // BƯỚC 2: Hủy session
  req.session.destroy();

  // BƯỚC 3: Xác nhận đăng xuất thành công
  return res.status(200).json({ message: "Logged out successfully" });
});
```

### Response (200)
```json
{ "message": "Logged out successfully" }
```

---

## 6. GET `/api/user/list` - Lấy danh sách users

### Mục đích
Trả về danh sách tất cả người dùng (chỉ thông tin cơ bản).

> **Lưu ý:** Route này yêu cầu phải đăng nhập (middleware `hasSessionRecord`)

### Request
```
Method: GET
URL: /api/user/list
Cookie: user_id=<user_id>   ← Bắt buộc
```

### Logic xử lý
```javascript
router.get("/list", hasSessionRecord, async (req, res) => {
  try {
    // Lấy tất cả users, chỉ lấy 3 field: _id, first_name, last_name
    const users = await User.find({}, "_id first_name last_name");
    return res.status(200).json(users);
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Response (200)
```json
[
  { "_id": "660a1b2c...", "first_name": "John", "last_name": "Doe" },
  { "_id": "660b2c3d...", "first_name": "Jane", "last_name": "Smith" }
]
```

---

## 7. GET `/api/user/:id` - Lấy thông tin user theo ID

### Mục đích
Trả về thông tin chi tiết của một user cụ thể.

### Request
```
Method: GET
URL: /api/user/660a1b2c3d4e5f6g7h8i9j0k
Cookie: user_id=<user_id>   ← Bắt buộc
```

### Logic xử lý
```javascript
router.get("/:id", hasSessionRecord, async (req, res) => {
  try {
    const { id } = req.params;  // Lấy id từ URL

    // Tìm user theo _id
    const user = await User.findById(id);

    if (!user) {
      return res.status(400).json({ message: "User not found" });
    }

    return res.status(200).json(user);
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Giải thích `req.params`
- URL: `/api/user/660a1b2c...`
- `req.params.id` = `"660a1b2c..."`
- Express tự động parse phần `:id` trong route

### Response (200)
```json
{
  "_id": "660a1b2c3d4e5f6g7h8i9j0k",
  "username": "john123",
  "first_name": "John",
  "last_name": "Doe",
  "location": "Hanoi",
  "description": "Software developer",
  "occupation": "Engineer"
}
```

---

## 8. Bảng tóm tắt API User

| Method | Endpoint | Yêu cầu đăng nhập | Mô tả |
|--------|----------|-------------------|-------|
| POST | `/api/user/login` | Không | Đăng nhập |
| POST | `/api/user/register` | Không | Đăng ký |
| POST | `/api/user/logout` | Không | Đăng xuất |
| GET | `/api/user/list` | **Có** | Danh sách users |
| GET | `/api/user/:id` | **Có** | Chi tiết user |

---

## 9. Cách test API (sử dụng curl hoặc Postman)

### Test đăng nhập
```bash
curl -X POST http://localhost:8081/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"login_name": "ian", "password": "blueman"}'
```

### Test đăng ký
```bash
curl -X POST http://localhost:8081/api/user/register \
  -H "Content-Type: application/json" \
  -d '{"login_name": "newuser", "password": "pass123", "first_name": "Nguyen", "last_name": "Van A"}'
```
