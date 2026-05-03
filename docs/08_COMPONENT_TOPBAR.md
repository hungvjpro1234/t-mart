# Component - TopBar (Thanh Điều Hướng)

## 1. Tổng quan

**File:** `Frontend/src/components/TopBar/index.jsx`
**CSS:** `Frontend/src/components/TopBar/styles.css`

TopBar là thanh điều hướng hiển thị **trên cùng mọi trang**. Nó thay đổi giao diện tùy theo trạng thái đăng nhập của người dùng.

---

## 2. Giao diện TopBar

### Khi chưa đăng nhập
```
┌──────────────────────────────────────────────────────────────┐
│  [TMART]  [__Tìm kiếm sản phẩm_________] [🔍]  [Đăng Nhập] [Đăng Ký] │
└──────────────────────────────────────────────────────────────┘
```

### Khi đã đăng nhập
```
┌──────────────────────────────────────────────────────────────┐
│  [TMART]  [__Tìm kiếm sản phẩm_________] [🔍]  John  [🚪Đăng Xuất] │
└──────────────────────────────────────────────────────────────┘
```

---

## 3. Code đầy đủ với giải thích

```jsx
import React, { useState } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";
import {
  AppBar,    // Thanh ứng dụng MUI (nền màu)
  Toolbar,   // Container bên trong AppBar
  Button,    // Nút bấm
  TextField, // Ô nhập liệu
  Typography,// Văn bản có style
} from "@mui/material";
import { Search, ExitToApp } from "@material-ui/icons";
import sysVar from "../../../systemVariable";
import "./styles.css";

function TopBar({ loginUser, setLoginUser, searchname, setSearchname }) {
  // navigate: hàm điều hướng trang (từ React Router)
  const navigate = useNavigate();

  // Xử lý tìm kiếm
  const handleSearch = () => {
    if (searchname.trim()) {
      // Điều hướng đến trang tìm kiếm với từ khóa
      navigate(`/productSearch/${searchname}`);
    }
  };

  // Xử lý đăng xuất
  const handleLogout = async () => {
    try {
      // Gọi API logout để xóa session và cookie phía server
      await axios.post(
        `${sysVar.API}/api/user/logout`,
        {},                          // body rỗng
        { withCredentials: true }    // Gửi cookie theo request
      );
      // Xóa thông tin user trong state → giao diện cập nhật lại
      setLoginUser(null);
    } catch (error) {
      console.log("Logout failed:", error);
    }
  };

  return (
    // AppBar: Thanh điều hướng cố định ở trên cùng
    <AppBar position="static" style={{ backgroundColor: "#d11111" }}>
      <Toolbar>

        {/* Logo TMART - nhấn vào để về trang chủ */}
        <Button
          color="inherit"
          onClick={() => navigate("/product")}
          style={{ fontWeight: "bold", fontSize: "20px" }}
        >
          TMART
        </Button>

        {/* Thanh tìm kiếm */}
        <TextField
          placeholder="Tìm kiếm sản phẩm..."
          variant="outlined"
          size="small"
          value={searchname}
          onChange={(e) => setSearchname(e.target.value)}  // Cập nhật state khi nhập
          onKeyPress={(e) => {
            if (e.key === "Enter") handleSearch();  // Nhấn Enter để tìm kiếm
          }}
          style={{ backgroundColor: "white", borderRadius: "4px", margin: "0 10px" }}
        />

        {/* Nút tìm kiếm */}
        <Button color="inherit" onClick={handleSearch}>
          <Search />
        </Button>

        {/* ===== CONDITIONAL RENDERING ===== */}
        {/* Hiển thị khác nhau tùy theo đăng nhập hay chưa */}

        {loginUser ? (
          // ĐÃ ĐĂNG NHẬP: Hiển thị tên + nút Đăng Xuất
          <>
            <Typography variant="body1" style={{ marginLeft: "auto" }}>
              {loginUser.first_name}  {/* Tên người dùng */}
            </Typography>

            <Button
              color="inherit"
              startIcon={<ExitToApp />}
              onClick={handleLogout}
              style={{ marginLeft: "10px" }}
            >
              Đăng Xuất
            </Button>
          </>
        ) : (
          // CHƯA ĐĂNG NHẬP: Hiển thị nút Đăng Nhập + Đăng Ký
          <>
            <Button
              color="inherit"
              onClick={() => navigate("/login")}
              style={{ marginLeft: "auto" }}
            >
              Đăng Nhập
            </Button>

            <Button
              color="inherit"
              onClick={() => navigate("/register")}
            >
              Đăng Ký
            </Button>
          </>
        )}

      </Toolbar>
    </AppBar>
  );
}

export default TopBar;
```

---

## 4. Conditional Rendering (Render có điều kiện)

Đây là kỹ thuật quan trọng trong React: hiển thị nội dung khác nhau dựa trên điều kiện.

```jsx
// Cách 1: Dùng toán tử ternary (? :)
{loginUser ? <Component_A /> : <Component_B />}
// loginUser = truthy → Component_A
// loginUser = null/undefined → Component_B

// Cách 2: Dùng && (short-circuit)
{loginUser && <UserProfile />}
// Chỉ render UserProfile khi loginUser có giá trị

// Trong TopBar:
{loginUser ? (
  <> {/* Fragment: nhóm nhiều element không cần thêm div */}
    <Typography>{loginUser.first_name}</Typography>
    <Button onClick={handleLogout}>Đăng Xuất</Button>
  </>
) : (
  <>
    <Button onClick={() => navigate("/login")}>Đăng Nhập</Button>
    <Button onClick={() => navigate("/register")}>Đăng Ký</Button>
  </>
)}
```

---

## 5. Luồng tìm kiếm

```
User nhập "macbook" vào TextField
        │
        ▼
onChange → setSearchname("macbook")
        │
        ▼
User nhấn Enter hoặc nút 🔍
        │
        ▼
handleSearch() được gọi
        │
        ▼
navigate("/productSearch/macbook")
        │
        ▼
React Router render component ProductSearch
        │
        ▼
ProductSearch gọi API: GET /api/product/search/macbook
```

---

## 6. Luồng đăng xuất

```
User nhấn nút "Đăng Xuất"
        │
        ▼
handleLogout() được gọi
        │
        ▼
POST /api/user/logout
(Server xóa session, xóa cookie phía server)
        │
        ▼
setLoginUser(null)
(Xóa state loginUser trong React)
        │
        ▼
React re-render TopBar
(Hiển thị nút Đăng Nhập/Đăng Ký thay vì tên user)
```

---

## 7. Props của TopBar

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `loginUser` | Object/null | Thông tin user đã đăng nhập, null nếu chưa |
| `setLoginUser` | Function | Hàm cập nhật state loginUser ở App.jsx |
| `searchname` | String | Từ khóa tìm kiếm hiện tại |
| `setSearchname` | Function | Hàm cập nhật từ khóa tìm kiếm |

---

## 8. Styling TopBar

```css
/* TopBar/styles.css */
.topbar-container {
  background-color: #d11111;  /* Màu đỏ chủ đạo của TMart */
}

.logo-button {
  font-weight: bold;
  font-size: 20px;
  letter-spacing: 2px;
}

.search-field {
  background-color: white;
  border-radius: 4px;
  flex-grow: 1;            /* Chiếm toàn bộ không gian còn lại */
  margin: 0 10px;
}
```

### Màu sắc chủ đạo
```
#d11111  → Đỏ đậm (nền TopBar, logo)
#C25241  → Nâu đỏ (một số accent)
white    → Trắng (text, search field)
```

---

## 9. Material-UI AppBar

```jsx
// AppBar là component MUI cho thanh điều hướng
<AppBar position="static">
  {/* position="static" → thanh không fixed (cuộn cùng trang)
      position="fixed"  → thanh cố định ở trên khi scroll */}

  <Toolbar>
    {/* Toolbar thêm padding, min-height để đúng chuẩn Material Design */}
    {/* Các element con xếp theo hàng ngang (flexbox) */}
  </Toolbar>
</AppBar>
```
