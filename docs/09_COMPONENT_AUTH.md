# Component - Login và Register

## 1. Component Login - Đăng nhập

**File:** `Frontend/src/components/Login/index.jsx`

### Giao diện
```
┌─────────────────────────────────┐
│           ĐĂNG NHẬP             │
│                                 │
│  [___Tên đăng nhập___________]  │
│  [___Mật khẩu________________]  │
│                                 │
│         [  Đăng Nhập  ]         │
│                                 │
│  Chưa có tài khoản? Đăng Ký    │
└─────────────────────────────────┘
```

### Code đầy đủ với giải thích
```jsx
import React, { useState } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";
import {
  Button,
  TextField,
  Typography,
  Snackbar,   // Thông báo popup nhỏ
} from "@mui/material";
import { Alert } from "@material-ui/lab";  // Component Alert bên trong Snackbar
import sysVar from "../../../systemVariable";
import "./styles.css";

function Login({ loginUser, setLoginUser }) {
  const navigate = useNavigate();

  // State cho form đăng nhập
  const [loginName, setLoginName] = useState("");    // Tên đăng nhập
  const [password, setPassword] = useState("");       // Mật khẩu
  const [error, setError] = useState("");             // Thông báo lỗi
  const [openSnackbar, setOpenSnackbar] = useState(false); // Hiển thị Snackbar

  // Nếu đã đăng nhập → chuyển về trang chủ
  if (loginUser) {
    navigate("/product");
    return null;
  }

  // Xử lý submit form đăng nhập
  const handleLogin = async () => {
    try {
      const response = await axios.post(
        `${sysVar.API}/api/user/login`,
        {
          login_name: loginName,  // Tên đăng nhập từ input
          password: password,     // Mật khẩu từ input
        },
        {
          withCredentials: true,  // Quan trọng! Cho phép server set cookie
        }
      );

      // Đăng nhập thành công
      setLoginUser(response.data);  // Lưu thông tin user vào state App.jsx
      navigate("/product");         // Chuyển về trang chủ

    } catch (error) {
      // Đăng nhập thất bại
      setError(error.response?.data?.message || "Đăng nhập thất bại");
      setOpenSnackbar(true);  // Hiển thị thông báo lỗi
    }
  };

  return (
    <div className="login-container">
      <Typography variant="h4" className="login-title">
        Đăng Nhập
      </Typography>

      {/* Ô nhập tên đăng nhập */}
      <TextField
        label="Tên đăng nhập"
        variant="outlined"
        fullWidth
        value={loginName}
        onChange={(e) => setLoginName(e.target.value)}
        className="login-input"
      />

      {/* Ô nhập mật khẩu */}
      <TextField
        label="Mật khẩu"
        type="password"           // type="password" → ẩn ký tự
        variant="outlined"
        fullWidth
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        onKeyPress={(e) => {
          if (e.key === "Enter") handleLogin();  // Nhấn Enter để đăng nhập
        }}
        className="login-input"
      />

      {/* Nút đăng nhập */}
      <Button
        variant="contained"
        color="primary"
        fullWidth
        onClick={handleLogin}
        className="login-button"
      >
        Đăng Nhập
      </Button>

      {/* Link đến trang đăng ký */}
      <Typography>
        Chưa có tài khoản?{" "}
        <span
          onClick={() => navigate("/register")}
          style={{ cursor: "pointer", color: "#d11111" }}
        >
          Đăng Ký
        </span>
      </Typography>

      {/* Snackbar: Thông báo lỗi popup */}
      <Snackbar
        open={openSnackbar}
        autoHideDuration={3000}                         // Tự đóng sau 3 giây
        onClose={() => setOpenSnackbar(false)}
        anchorOrigin={{ vertical: "top", horizontal: "center" }}
      >
        <Alert severity="error" onClose={() => setOpenSnackbar(false)}>
          {error}
        </Alert>
      </Snackbar>
    </div>
  );
}

export default Login;
```

### Luồng đăng nhập

```
User nhập username + password → Click "Đăng Nhập"
        │
        ▼
handleLogin() gọi POST /api/user/login
        │
        ├── Thành công (200)
        │       ├── setLoginUser(userData) → state App.jsx cập nhật
        │       └── navigate("/product") → chuyển trang
        │
        └── Thất bại (400/500)
                ├── setError("User not found" hoặc "Wrong password")
                └── setOpenSnackbar(true) → Snackbar hiện lên
```

### Snackbar (Thông báo lỗi)

```jsx
// Snackbar là popup nhỏ xuất hiện tạm thời
<Snackbar
  open={openSnackbar}          // Hiển thị khi true
  autoHideDuration={3000}      // Tự ẩn sau 3000ms = 3 giây
  onClose={() => setOpenSnackbar(false)}  // Đóng khi click ra ngoài
>
  <Alert severity="error">    {/* severity: "error", "warning", "info", "success" */}
    Sai mật khẩu!
  </Alert>
</Snackbar>
```

---

## 2. Component Register - Đăng ký

**File:** `Frontend/src/components/Register/index.jsx`

### Giao diện
```
┌─────────────────────────────────┐
│             ĐĂNG KÍ             │
│                                 │
│  [___Tên___________________]    │
│  [___Tên đăng nhập_________]   │
│  [___Mật khẩu______________]   │
│  [___Xác nhận mật khẩu_____]   │
│                                 │
│           [ Đăng Kí ]          │
│                                 │
│  Đã có tài khoản? Đăng Nhập    │
└─────────────────────────────────┘
```

### Code đầy đủ với giải thích
```jsx
import React, { useState } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";
import {
  Button,
  TextField,
  Typography,
  Snackbar,
} from "@mui/material";
import { Alert } from "@material-ui/lab";
import sysVar from "../../../systemVariable";
import "./styles.css";

function Register({ setLoginUser }) {
  const navigate = useNavigate();

  // State quản lý form
  const [firstName, setFirstName] = useState("");       // Tên hiển thị
  const [loginName, setLoginName] = useState("");       // Tên đăng nhập (username)
  const [password, setPassword] = useState("");          // Mật khẩu
  const [confirmPassword, setConfirmPassword] = useState(""); // Xác nhận MK
  const [error, setError] = useState("");
  const [openSnackbar, setOpenSnackbar] = useState(false);

  // Xử lý đăng ký
  const handleRegister = async () => {
    // BƯỚC 1: Validation phía client - Kiểm tra mật khẩu khớp nhau
    if (password !== confirmPassword) {
      setError("Mật khẩu xác nhận không khớp!");
      setOpenSnackbar(true);
      return;  // Dừng, không gửi request
    }

    // BƯỚC 2: Kiểm tra không để trống
    if (!firstName || !loginName || !password) {
      setError("Vui lòng điền đầy đủ thông tin!");
      setOpenSnackbar(true);
      return;
    }

    try {
      // BƯỚC 3: Gửi request đăng ký lên server
      const response = await axios.post(
        `${sysVar.API}/api/user/register`,
        {
          login_name: loginName,
          password: password,      // Server sẽ tự hash với MD5
          first_name: firstName,
          last_name: "",           // Last name để trống (form không có field này)
        },
        { withCredentials: true }
      );

      // BƯỚC 4: Đăng ký thành công → chuyển đến trang đăng nhập
      navigate("/login");

    } catch (error) {
      // BƯỚC 5: Lỗi (vd: username đã tồn tại)
      setError(error.response?.data?.message || "Đăng ký thất bại");
      setOpenSnackbar(true);
    }
  };

  return (
    <div className="register-container">
      <Typography variant="h4">Đăng Kí</Typography>

      <TextField
        label="Tên"
        variant="outlined"
        fullWidth
        value={firstName}
        onChange={(e) => setFirstName(e.target.value)}
      />

      <TextField
        label="Tên đăng nhập"
        variant="outlined"
        fullWidth
        value={loginName}
        onChange={(e) => setLoginName(e.target.value)}
      />

      <TextField
        label="Mật khẩu"
        type="password"
        variant="outlined"
        fullWidth
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      <TextField
        label="Xác nhận mật khẩu"
        type="password"
        variant="outlined"
        fullWidth
        value={confirmPassword}
        onChange={(e) => setConfirmPassword(e.target.value)}
      />

      <Button
        variant="contained"
        color="primary"
        fullWidth
        onClick={handleRegister}
      >
        Đăng Kí
      </Button>

      <Typography>
        Đã có tài khoản?{" "}
        <span onClick={() => navigate("/login")} style={{ cursor: "pointer", color: "#d11111" }}>
          Đăng Nhập
        </span>
      </Typography>

      <Snackbar open={openSnackbar} autoHideDuration={3000} onClose={() => setOpenSnackbar(false)}>
        <Alert severity="error">{error}</Alert>
      </Snackbar>
    </div>
  );
}

export default Register;
```

### Luồng đăng ký

```
User điền form → Click "Đăng Kí"
        │
        ▼
Validation phía client:
  - password === confirmPassword? (nếu không → lỗi)
  - Các field không rỗng? (nếu rỗng → lỗi)
        │
        ▼ (validation pass)
POST /api/user/register
        │
        ├── Thành công (200)
        │       └── navigate("/login") → trang đăng nhập
        │
        └── Thất bại (400)
                └── Hiển thị Snackbar lỗi
                    (vd: "Username already exists")
```

---

## 3. State Management trong Form

### Controlled Components
Trong React, input được kiểm soát hoàn toàn bởi state. Đây gọi là **Controlled Component**.

```jsx
// Controlled Component pattern:
const [value, setValue] = useState("");

<TextField
  value={value}                          // 1. Hiển thị giá trị từ state
  onChange={(e) => setValue(e.target.value)}  // 2. Cập nhật state khi user nhập
/>

// Luồng:
// User nhập "a" → onChange trigger → setValue("a") → React re-render
// → TextField hiển thị "a" → User nhập "b" → onChange → setValue("ab") → ...
```

---

## 4. Error Handling với `error.response?.data?.message`

```javascript
try {
  const response = await axios.post(...);
} catch (error) {
  // error.response tồn tại khi server trả về lỗi (4xx, 5xx)
  // error.response?.data?.message: optional chaining, tránh lỗi nếu không có

  const message = error.response?.data?.message || "Lỗi không xác định";
  // Nếu server trả: { message: "User not found" } → message = "User not found"
  // Nếu không có response (network error) → message = "Lỗi không xác định"

  setError(message);
}
```

---

## 5. So sánh Login vs Register

| | Login | Register |
|--|-------|---------|
| Fields | username, password | name, username, password, confirm password |
| Validation | Trên server | Cả client (mật khẩu khớp) lẫn server |
| Sau thành công | Chuyển về `/product`, set loginUser | Chuyển về `/login` |
| API gọi | `POST /api/user/login` | `POST /api/user/register` |
| Cookie | Server tự set | Server tự set |
