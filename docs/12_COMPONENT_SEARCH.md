# Component - ProductSearch (Tìm Kiếm Sản Phẩm)

## 1. Tổng quan

**File:** `Frontend/src/components/productSearch/index.jsx`
**CSS:** `Frontend/src/components/productSearch/styless.css`

Component này hiển thị kết quả tìm kiếm sản phẩm theo từ khóa. Được kích hoạt khi user nhập từ khóa vào TopBar và nhấn tìm kiếm.

---

## 2. Giao diện

```
URL: /productSearch/macbook

┌────────────────────────────────────────────────────┐
│ Kết quả tìm kiếm: "macbook"                       │
├────────────────────────────────────────────────────┤
│ [Ảnh 100px] Apple MacBook Air M2                  │
│             Giá: $1,099                            │
│             Laptop siêu mỏng chip M2...            │
├────────────────────────────────────────────────────┤
│ [Ảnh 100px] Apple MacBook Pro 14                  │
│             Giá: $1,299                            │
│             Hiệu năng mạnh với chip M3...          │
├────────────────────────────────────────────────────┤
│ (Không tìm thấy nếu keyword không khớp)            │
└────────────────────────────────────────────────────┘
```

---

## 3. Code đầy đủ với giải thích

```jsx
import React, { useState, useEffect } from "react";
import { useParams, useNavigate } from "react-router-dom";
import axios from "axios";
import {
  List,         // Danh sách MUI
  ListItem,     // Phần tử trong danh sách
  ListItemText, // Text trong ListItem
  Divider,      // Đường phân cách
  Typography,
  Avatar,       // Ảnh tròn (dùng cho ảnh sản phẩm)
  ListItemAvatar,
} from "@mui/material";
import sysVar from "../../../systemVariable";
import "./styless.css";

function ProductSearch() {
  const navigate = useNavigate();

  // Đọc từ khóa từ URL: /productSearch/:name
  const { name: nameproduct } = useParams();
  // nameproduct = "macbook" nếu URL là /productSearch/macbook

  // State lưu kết quả tìm kiếm
  const [searchResults, setSearchResults] = useState([]);

  // Gọi API tìm kiếm khi nameproduct thay đổi
  useEffect(() => {
    if (!nameproduct) return;

    axios
      .get(`${sysVar.API}/api/product/search/${nameproduct}`)
      .then((response) => {
        setSearchResults(response.data);  // Mảng sản phẩm tìm được
      })
      .catch((error) => {
        console.error("Lỗi tìm kiếm:", error);
        setSearchResults([]);
      });

  }, [nameproduct]);  // Chạy lại khi từ khóa thay đổi

  return (
    <div className="search-container" style={{ padding: "20px" }}>

      {/* Tiêu đề kết quả */}
      <Typography variant="h5" gutterBottom>
        Kết quả tìm kiếm: "<strong>{nameproduct}</strong>"
      </Typography>

      {/* Hiển thị số lượng kết quả */}
      <Typography variant="body2" color="textSecondary" gutterBottom>
        Tìm thấy {searchResults.length} sản phẩm
      </Typography>

      {/* ===== DANH SÁCH KẾT QUẢ ===== */}
      {searchResults.length === 0 ? (
        // Không tìm thấy kết quả
        <Typography variant="body1" style={{ textAlign: "center", marginTop: "50px" }}>
          Không tìm thấy sản phẩm nào với từ khóa "{nameproduct}"
        </Typography>
      ) : (
        // Có kết quả → hiển thị danh sách
        <List>
          {searchResults.map((product, index) => (
            <React.Fragment key={product._id}>
              <ListItem
                button                              // Có hover effect
                alignItems="flex-start"
                onClick={() => navigate(`/product/${product._id}`)}  // Click → chi tiết
                style={{ cursor: "pointer" }}
              >
                {/* Ảnh sản phẩm (dạng Avatar - vuông) */}
                <ListItemAvatar>
                  <Avatar
                    variant="square"          // Vuông thay vì tròn
                    src={product.file_name}   // URL ảnh
                    alt={product.name}
                    style={{ width: 100, height: 100, marginRight: "16px" }}
                  />
                </ListItemAvatar>

                {/* Thông tin sản phẩm */}
                <ListItemText
                  primary={
                    // Tên và giá
                    <React.Fragment>
                      <Typography variant="h6">{product.name}</Typography>
                      <Typography variant="body1" color="error">
                        {product.price}
                      </Typography>
                    </React.Fragment>
                  }
                  secondary={
                    // Mô tả (rút gọn)
                    <Typography
                      variant="body2"
                      color="textSecondary"
                      style={{
                        // Giới hạn 2 dòng, dùng ...
                        display: "-webkit-box",
                        WebkitLineClamp: 2,
                        WebkitBoxOrient: "vertical",
                        overflow: "hidden",
                      }}
                    >
                      {product.description || "Không có mô tả"}
                    </Typography>
                  }
                />
              </ListItem>

              {/* Đường phân cách giữa các item (không cần sau item cuối) */}
              {index < searchResults.length - 1 && <Divider />}
            </React.Fragment>
          ))}
        </List>
      )}
    </div>
  );
}

export default ProductSearch;
```

---

## 4. useParams với Destructuring và Rename

```javascript
// Route: /productSearch/:name
const { name } = useParams();     // name = "macbook"

// Rename để tránh nhầm với biến name khác
const { name: nameproduct } = useParams();  // nameproduct = "macbook"

// Tương đương:
const params = useParams();
const nameproduct = params.name;
```

---

## 5. Luồng từ tìm kiếm đến hiển thị kết quả

```
[TopBar] User nhập "macbook" + Enter
        │
        ▼
setSearchname("macbook")
navigate("/productSearch/macbook")
        │
        ▼
React Router render <ProductSearch />
        │
        ▼
useParams() → { name: "macbook" }
const nameproduct = "macbook"
        │
        ▼
useEffect trigger (nameproduct thay đổi)
        │
        ▼
GET /api/product/search/macbook
        │
        ▼
Backend: Product.find({ name: /macbook/i })
        │
        ▼
Response: [{ name: "Apple MacBook Air M2", ... }, ...]
        │
        ▼
setSearchResults(response.data)
        │
        ▼
Re-render: hiển thị danh sách kết quả
```

---

## 6. Tìm kiếm mới khi từ khóa thay đổi

```javascript
// useEffect với dependency [nameproduct]
useEffect(() => {
  fetchSearchResults(nameproduct);
}, [nameproduct]);

// Ví dụ:
// 1. User tìm "macbook" → URL: /productSearch/macbook
//    → nameproduct = "macbook" → fetch
//
// 2. User tìm "iphone" → URL: /productSearch/iphone
//    → nameproduct thay đổi → useEffect chạy lại
//    → fetch kết quả mới cho "iphone"
```

---

## 7. Material-UI List Components

```jsx
// List: Container cho danh sách
<List>

  {/* ListItem: Một phần tử trong danh sách */}
  <ListItem button alignItems="flex-start" onClick={handleClick}>

    {/* ListItemAvatar: Vùng ảnh (bên trái) */}
    <ListItemAvatar>
      <Avatar variant="square" src={imageUrl} />
    </ListItemAvatar>

    {/* ListItemText: Vùng text (bên phải) */}
    <ListItemText
      primary={<Typography>Tiêu đề</Typography>}    // Text chính
      secondary={<Typography>Mô tả</Typography>}    // Text phụ
    />

  </ListItem>

  <Divider />  {/* Đường kẻ phân cách */}

</List>
```

---

## 8. React.Fragment

```jsx
// Fragment: Nhóm nhiều element mà không tạo thêm DOM element

// Cách 1: <React.Fragment>
{searchResults.map((product, index) => (
  <React.Fragment key={product._id}>
    <ListItem>...</ListItem>
    <Divider />
  </React.Fragment>
))}

// Cách 2: Shorthand <>...</>
{searchResults.map((product, index) => (
  <>
    <ListItem>...</ListItem>
    <Divider />
  </>
))}
// Lưu ý: <> </> không nhận được key prop, phải dùng React.Fragment khi trong map
```

---

## 9. Text Overflow - Hiển thị 2 dòng + dấu ...

```css
/* CSS để giới hạn text trong 2 dòng */
.description-text {
  display: -webkit-box;
  -webkit-line-clamp: 2;           /* Giới hạn 2 dòng */
  -webkit-box-orient: vertical;
  overflow: hidden;                 /* Ẩn phần text thừa */
  text-overflow: ellipsis;          /* Thêm ... ở cuối */
}
```

---

## 10. Empty State (Trạng thái rỗng)

```jsx
// Pattern phổ biến: hiển thị nội dung khác khi không có data
{searchResults.length === 0 ? (
  // Không có kết quả
  <Typography>Không tìm thấy sản phẩm nào</Typography>
) : (
  // Có kết quả
  <List>
    {searchResults.map(...)}
  </List>
)}
```

---

## 11. Props của ProductSearch

Component này **không nhận props** từ App.jsx. Nó lấy từ khóa tìm kiếm trực tiếp từ URL thông qua `useParams()`.

| Nguồn dữ liệu | Cách lấy |
|---------------|----------|
| Từ khóa tìm kiếm | `useParams()` → `{ name }` |
| Kết quả tìm kiếm | API: `GET /api/product/search/:name` |
