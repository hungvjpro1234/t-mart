# Routing và App Component

## 1. File `App.jsx` - Trái tim của Frontend

**Đường dẫn:** `Frontend/src/App.jsx`

`App.jsx` là component gốc (root component) của toàn bộ ứng dụng. Nó chịu trách nhiệm:
1. Cấu hình routing (điều hướng trang)
2. Quản lý state toàn cục (thông tin user đăng nhập, từ khóa tìm kiếm)
3. Kiểm tra trạng thái đăng nhập khi app khởi động

---

## 2. Code `App.jsx` với giải thích chi tiết

```jsx
import React, { useState, useEffect } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import axios from "axios";
import sysVar from "../systemVariable";

// Import tất cả các component trang
import TopBar from "./components/TopBar";
import Login from "./components/Login";
import Register from "./components/Register";
import UserList from "./components/UserList";
import UserDetail from "./components/UserDetail";
import ProductSearch from "./components/productSearch";

function App() {
  // ===== STATE MANAGEMENT =====

  // loginUser: Thông tin user đang đăng nhập
  // null → chưa đăng nhập, { _id, username, first_name, ... } → đã đăng nhập
  const [loginUser, setLoginUser] = useState(null);

  // searchname: Từ khóa tìm kiếm hiện tại
  const [searchname, setSearchname] = useState("");

  // uploadedPhoto: Trạng thái upload ảnh (hiện không dùng đến)
  const [uploadedPhoto, setUploadedPhoto] = useState(false);

  // ===== KIỂM TRA ĐĂNG NHẬP KHI APP KHỞI ĐỘNG =====
  useEffect(() => {
    // Hàm đọc cookie từ document.cookie
    function getCookie(name) {
      // document.cookie = "user_id=abc123; other_cookie=xyz"
      const value = `; ${document.cookie}`;
      const parts = value.split(`; ${name}=`);
      if (parts.length === 2) return parts.pop().split(";").shift();
    }

    const userIdCookie = getCookie("user_id");  // Đọc cookie "user_id"

    if (userIdCookie) {
      // Nếu có cookie → gọi API lấy thông tin user
      axios
        .get(`${sysVar.API}/api/user/${userIdCookie}`, {
          withCredentials: true,  // Gửi cookie theo request
        })
        .then((response) => {
          setLoginUser(response.data);  // Lưu thông tin user vào state
        })
        .catch(() => {
          setLoginUser(null);  // Cookie hết hạn hoặc lỗi → chưa đăng nhập
        });
    }
  }, []);  // [] → chỉ chạy 1 lần khi App mount lần đầu

  // ===== RENDER =====
  return (
    <BrowserRouter>
      {/* TopBar luôn hiển thị ở mọi trang */}
      <TopBar
        loginUser={loginUser}         // Truyền thông tin user
        setLoginUser={setLoginUser}   // Hàm cập nhật user (dùng khi logout)
        searchname={searchname}       // Từ khóa tìm kiếm
        setSearchname={setSearchname} // Hàm cập nhật từ khóa
      />

      {/* Routes: Hiển thị component tương ứng với URL */}
      <Routes>
        {/* Trang đăng nhập */}
        <Route
          path="/login"
          element={
            <Login
              loginUser={loginUser}
              setLoginUser={setLoginUser}
            />
          }
        />

        {/* Trang đăng ký */}
        <Route
          path="/register"
          element={<Register setLoginUser={setLoginUser} />}
        />

        {/* Trang chi tiết sản phẩm - :productId là tham số động */}
        <Route
          path="/product/:productId"
          element={<UserDetail loginUser={loginUser} />}
        />

        {/* Trang kết quả tìm kiếm - :name là tham số động */}
        <Route
          path="/productSearch/:name"
          element={<ProductSearch />}
        />

        {/* Trang danh sách sản phẩm (trang chủ) */}
        <Route
          path="/product"
          element={<UserList loginUser={loginUser} />}
        />

        {/* Route mặc định: mọi URL không khớp → về trang chủ */}
        <Route
          path="/*"
          element={<UserList loginUser={loginUser} />}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

---

## 3. Luồng kiểm tra đăng nhập khi khởi động

```
App mount (lần đầu load trang)
        │
        ▼
useEffect chạy 1 lần
        │
        ▼
Đọc cookie "user_id" từ trình duyệt
        │
        ├── Không có cookie → loginUser = null
        │   (hiển thị nút Đăng Nhập / Đăng Ký)
        │
        └── Có cookie user_id = "660a1b2c..."
                │
                ▼
        GET /api/user/660a1b2c...
                │
                ├── Thành công → setLoginUser(userData)
                │   (hiển thị tên user, nút Logout)
                │
                └── Lỗi (cookie hết hạn) → loginUser = null
```

---

## 4. State Management trong App

### Tại sao State được đặt ở App.jsx?

State `loginUser` và `searchname` được đặt ở `App.jsx` (component cha) thay vì trong từng component con vì:
- **Nhiều component cần dùng chung:** `TopBar` cần `loginUser` để hiển thị tên user; `UserDetail` cần biết user đã đăng nhập chưa
- **Truyền xuống qua Props:** App.jsx truyền state và setter xuống cho các component con

```
App.jsx
│   loginUser = { first_name: "John", ... }
│   setLoginUser = function
│
├── TopBar (props: loginUser, setLoginUser)
│   └── Dùng loginUser để hiển thị tên
│   └── Gọi setLoginUser(null) khi logout
│
├── Login (props: loginUser, setLoginUser)
│   └── Gọi setLoginUser(userData) khi đăng nhập thành công
│
└── UserDetail (props: loginUser)
    └── Kiểm tra loginUser khi user nhấn "Mua Hàng"
```

---

## 5. React Router - Hệ thống Routing

### Các khái niệm cơ bản

**BrowserRouter:** Bao bọc toàn bộ app, kích hoạt React Router
```jsx
<BrowserRouter>
  {/* Mọi thứ bên trong có thể dùng routing */}
</BrowserRouter>
```

**Routes:** Container chứa tất cả route
```jsx
<Routes>
  {/* Chỉ render 1 Route khớp với URL hiện tại */}
</Routes>
```

**Route:** Ánh xạ URL → Component
```jsx
<Route path="/login" element={<Login />} />
// URL = /login → render <Login />
```

**Dynamic Routes (tham số động):**
```jsx
<Route path="/product/:productId" element={<UserDetail />} />
// URL = /product/660a1b2c → :productId = "660a1b2c"
```

**Wildcard Route:**
```jsx
<Route path="/*" element={<UserList />} />
// Khớp với mọi URL không khớp route nào khác
```

---

## 6. Bảng Route của dự án

| URL | Component | Mô tả |
|-----|-----------|-------|
| `/login` | `Login` | Trang đăng nhập |
| `/register` | `Register` | Trang đăng ký |
| `/product` | `UserList` | Trang chủ - danh sách sản phẩm |
| `/product/:productId` | `UserDetail` | Chi tiết sản phẩm |
| `/productSearch/:name` | `ProductSearch` | Kết quả tìm kiếm |
| `/*` | `UserList` | Mặc định → trang chủ |

---

## 7. Props truyền giữa các component

### TopBar nhận props từ App
```jsx
// App.jsx truyền:
<TopBar
  loginUser={loginUser}          // { _id, first_name, ... } hoặc null
  setLoginUser={setLoginUser}    // Hàm: (user) => setState
  searchname={searchname}        // String: từ khóa tìm kiếm
  setSearchname={setSearchname}  // Hàm: (name) => setState
/>

// TopBar nhận và dùng:
function TopBar({ loginUser, setLoginUser, searchname, setSearchname }) {
  // loginUser ? "Đã đăng nhập" : "Chưa đăng nhập"
  // setLoginUser(null) khi logout
  // setSearchname(e.target.value) khi user nhập tìm kiếm
}
```

### Login nhận props từ App
```jsx
<Login
  loginUser={loginUser}        // Kiểm tra đã đăng nhập chưa
  setLoginUser={setLoginUser}  // Cập nhật user sau khi login
/>
```

### UserDetail nhận props từ App
```jsx
<UserDetail loginUser={loginUser} />  // Kiểm tra đăng nhập trước khi "Mua hàng"
```

---

## 8. Sơ đồ điều hướng trang

```
Trang chủ (/product hoặc /)
    │
    ├── Click sản phẩm → /product/:id (UserDetail)
    │       └── Click "Mua Hàng" (chưa đăng nhập) → /login
    │
    ├── Tìm kiếm → /productSearch/:name (ProductSearch)
    │       └── Click kết quả → /product/:id (UserDetail)
    │
    ├── Click "Đăng Nhập" → /login (Login)
    │       └── Đăng nhập thành công → /product (trang chủ)
    │
    └── Click "Đăng Ký" → /register (Register)
            └── Đăng ký thành công → /login
```
