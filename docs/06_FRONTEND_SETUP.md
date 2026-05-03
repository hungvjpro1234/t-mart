# Frontend - Cài Đặt và Cấu Hình

## 1. Tổng quan Frontend

Frontend được xây dựng bằng **React 18** với **Vite** làm build tool. React sử dụng mô hình **Component-Based Architecture** - giao diện được chia thành nhiều component nhỏ, mỗi component quản lý giao diện và logic riêng của mình.

---

## 2. React là gì?

React là thư viện JavaScript để xây dựng giao diện người dùng (UI). Các khái niệm cốt lõi:

### Component
```jsx
// Component là hàm trả về JSX (HTML-like syntax trong JavaScript)
function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>{price}</p>
    </div>
  );
}
```

### State
```jsx
// State là dữ liệu nội bộ của component, khi thay đổi → component re-render
const [count, setCount] = useState(0);  // count=0 ban đầu
setCount(count + 1);  // Cập nhật state → React re-render component
```

### Props
```jsx
// Props là dữ liệu truyền từ component cha xuống component con
<ProductCard name="MacBook" price="$999" />
// Bên trong ProductCard: props.name = "MacBook", props.price = "$999"
```

### useEffect
```jsx
// useEffect chạy code sau khi component render
// Dùng để gọi API, subscribe event, v.v.
useEffect(() => {
  fetchProducts();  // Gọi API khi component mount
}, []);  // [] → chỉ chạy 1 lần sau lần render đầu tiên
```

---

## 3. File `package.json` Frontend

**Đường dẫn:** `Frontend/package.json`

```json
{
  "dependencies": {
    "react": "18.2.0",              // Thư viện React chính
    "react-dom": "18.2.0",          // Render React vào DOM trình duyệt
    "react-router-dom": "6.22.3",   // Routing (điều hướng giữa các trang)
    "@mui/material": "5.15.14",     // Material-UI components
    "@mui/icons-material": "...",   // Icons của Material-UI
    "@material-ui/core": "...",     // Material-UI v4 (dùng song song với v5)
    "@material-ui/icons": "...",    // Icons v4
    "@material-ui/lab": "...",      // Components thử nghiệm (Snackbar, Alert)
    "@emotion/react": "...",        // CSS-in-JS (required bởi MUI)
    "@emotion/styled": "...",       // Styled components (required bởi MUI)
    "axios": "1.6.8"               // HTTP client để gọi API
  },
  "devDependencies": {
    "vite": "5.0.11",              // Build tool thay thế Webpack
    "@vitejs/plugin-react": "...", // Plugin Vite cho React
    "typescript": "..."            // TypeScript support
  }
}
```

---

## 4. Vite là gì?

**Vite** là build tool hiện đại (thay thế Create React App / Webpack). Nó nhanh hơn vì dùng ES Modules trong development thay vì bundle toàn bộ code.

### File `vite.config.ts`
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],  // Kích hoạt plugin React (hỗ trợ JSX, Fast Refresh)
})
```

### File `index.html` (Entry point)
```html
<!DOCTYPE html>
<html>
  <head>
    <title>TMart</title>
  </head>
  <body>
    <div id="root"></div>  <!-- React render vào đây -->
    <script type="module" src="/src/index.jsx"></script>  <!-- Load React app -->
  </body>
</html>
```

---

## 5. Entry Point - `index.jsx`

**Đường dẫn:** `Frontend/src/index.jsx`

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';         // CSS global
import App from './App';      // Component gốc

// React 18: createRoot thay thế ReactDOM.render (React 17)
const root = ReactDOM.createRoot(
  document.getElementById('root')  // Tìm <div id="root"> trong index.html
);

root.render(
  <React.StrictMode>   {/* Bật chế độ kiểm tra nghiêm ngặt khi development */}
    <App />            {/* Render App component */}
  </React.StrictMode>
);
```

---

## 6. Material-UI (MUI) là gì?

**Material-UI** là thư viện component UI cho React, dựa trên **Material Design** của Google. Cung cấp các component sẵn dùng như Button, TextField, Card, Grid...

### Ví dụ sử dụng MUI trong dự án

```jsx
import { Button, TextField, Card, CardContent, Grid } from "@mui/material";
import { Search, ExitToApp } from "@material-ui/icons";

// Button với màu và icon
<Button
  variant="contained"    // Kiểu nút: contained (có nền), outlined, text
  color="primary"        // Màu sắc theo theme
  startIcon={<Search />} // Icon bên trái
  onClick={handleSearch}
>
  Tìm kiếm
</Button>

// TextField (ô nhập liệu)
<TextField
  label="Tên đăng nhập"  // Label hiển thị
  variant="outlined"      // Kiểu viền
  value={username}        // Giá trị hiện tại
  onChange={(e) => setUsername(e.target.value)}  // Khi user nhập
/>

// Grid layout (hệ thống lưới 12 cột)
<Grid container spacing={2}>
  <Grid item xs={12} md={6}>  {/* Toàn chiều rộng trên mobile, nửa trên desktop */}
    <Card>...</Card>
  </Grid>
</Grid>
```

---

## 7. Axios là gì?

**Axios** là thư viện HTTP client dùng để gọi API từ Frontend.

```javascript
import axios from "axios";

// GET request
const response = await axios.get("https://api.example.com/products");
console.log(response.data);  // Dữ liệu trả về từ API

// POST request với body
const response = await axios.post("https://api.example.com/login", {
  username: "john",
  password: "secret"
});

// Với credentials (cookie) - QUAN TRỌNG cho việc gửi cookie
const response = await axios.get("https://api.example.com/user/list", {
  withCredentials: true  // Gửi cookie theo request (cross-origin)
});
```

---

## 8. Biến hệ thống - `systemVariable.js`

**Đường dẫn:** `Frontend/systemVariable.js`

```javascript
// Định nghĩa URL API Backend
const sysVar = {
  API: "https://t-mart-ebon.vercel.app"  // URL Backend đã deploy
};

export default sysVar;
```

### Cách sử dụng trong components
```javascript
import sysVar from "../../systemVariable";

// Gọi API
axios.get(`${sysVar.API}/api/product/list`)
// → https://t-mart-ebon.vercel.app/api/product/list
```

**Lợi ích:** Khi đổi URL Backend, chỉ cần sửa 1 chỗ trong `systemVariable.js` thay vì sửa trong tất cả các file.

---

## 9. Cấu trúc Component Tree

```
index.jsx
  └── App.jsx (BrowserRouter, State management)
        ├── TopBar (luôn hiển thị)
        │
        └── Routes (hiển thị tùy URL)
              ├── /login → Login
              ├── /register → Register
              ├── /product → UserList (trang chủ sản phẩm)
              ├── /product/:productId → UserDetail
              ├── /productSearch/:name → ProductSearch
              └── /* → UserList (default)
```

---

## 10. Cách chạy Frontend

### Cài đặt dependencies
```bash
cd Frontend
npm install
# hoặc
pnpm install  (dự án có pnpm-lock.yaml)
```

### Chạy development
```bash
npm run dev
# Vite khởi động dev server tại http://localhost:5173
```

### Build production
```bash
npm run build
# Output: thư mục dist/ chứa các file HTML/CSS/JS đã minify
```

---

## 11. React Router - Điều hướng trang

**React Router** cho phép tạo ứng dụng Single Page Application (SPA) - chuyển trang mà không reload.

```jsx
import { BrowserRouter, Routes, Route, Link, useNavigate } from "react-router-dom";

// Trong App.jsx:
<BrowserRouter>
  <Routes>
    <Route path="/login" element={<Login />} />
    <Route path="/product" element={<UserList />} />
    <Route path="/product/:id" element={<UserDetail />} />
  </Routes>
</BrowserRouter>

// Điều hướng bằng code (trong component):
const navigate = useNavigate();
navigate("/product");  // Chuyển đến trang /product

// Đọc params từ URL:
import { useParams } from "react-router-dom";
const { id } = useParams();  // Lấy :id từ /product/:id
```
