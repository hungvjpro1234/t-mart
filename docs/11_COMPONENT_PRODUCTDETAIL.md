# Component - UserDetail (Chi Tiết Sản Phẩm)

## 1. Tổng quan

**File:** `Frontend/src/components/UserDetail/index.jsx`
**CSS:** `Frontend/src/components/UserDetail/styles.css`

> **Lưu ý về tên:** Component này tên là `UserDetail` nhưng thực tế hiển thị **chi tiết sản phẩm** (product detail). Đây là tên từ dự án gốc.

Component này hiển thị thông tin đầy đủ của một sản phẩm khi người dùng click vào sản phẩm từ trang chủ hoặc trang tìm kiếm.

---

## 2. Giao diện

```
URL: /product/660a1b2c3d4e5f6g7h8i9j0k

┌──────────────────────────────────────────────────────┐
│                                                      │
│              [Ảnh sản phẩm 500x400]                  │
│                                                      │
│  Tên: Apple MacBook Air M2                           │
│  Giá: $1,099                                         │
│  Mô tả: Laptop siêu mỏng với chip Apple M2,         │
│         pin 18 tiếng, màn hình Retina 13.6"          │
│                                                      │
│              [    Mua Hàng    ]                      │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 3. Code đầy đủ với giải thích

```jsx
import React, { useState, useEffect } from "react";
import { useParams, useNavigate } from "react-router-dom";
import axios from "axios";
import {
  Button,
  Typography,
  Divider,
} from "@mui/material";
import sysVar from "../../../systemVariable";
import "./styles.css";

function UserDetail({ loginUser }) {
  const navigate = useNavigate();

  // useParams: Đọc tham số động từ URL
  // URL: /product/660a1b2c → productId = "660a1b2c"
  const { productId } = useParams();

  // State lưu thông tin sản phẩm
  const [product, setProduct] = useState(null);

  // Gọi API khi productId thay đổi
  useEffect(() => {
    if (!productId) return;  // Guard: nếu không có id thì không gọi

    axios
      .get(`${sysVar.API}/api/product/${productId}`)
      .then((response) => {
        setProduct(response.data);  // Lưu product vào state
      })
      .catch((error) => {
        console.error("Lỗi lấy sản phẩm:", error);
      });

  }, [productId]);  // Dependency: chạy lại khi productId thay đổi

  // Xử lý nút "Mua Hàng"
  const handleBuy = () => {
    if (!loginUser) {
      // Chưa đăng nhập → chuyển đến trang login
      navigate("/login");
    } else {
      // Đã đăng nhập → (chưa implement: giỏ hàng / checkout)
      alert("Chức năng đang phát triển!");
    }
  };

  // Loading state: khi chưa có data
  if (!product) {
    return <Typography>Đang tải...</Typography>;
  }

  return (
    <div className="product-detail-container">

      {/* Ảnh sản phẩm */}
      <div className="product-image-wrapper">
        <img
          src={product.file_name}  // URL ảnh từ API
          alt={product.name}
          style={{ width: "500px", maxWidth: "100%", objectFit: "contain" }}
        />
      </div>

      <Divider style={{ margin: "20px 0" }} />

      {/* Thông tin sản phẩm */}
      <div className="product-info">

        {/* Tên sản phẩm */}
        <Typography variant="h5">
          <strong>Tên:</strong> {product.name}
        </Typography>

        {/* Giá sản phẩm */}
        <Typography variant="h6" color="error">
          <strong>Giá:</strong> {product.price}
        </Typography>

        {/* Mô tả sản phẩm */}
        <Typography variant="body1">
          <strong>Mô tả:</strong> {product.description || "Chưa có mô tả"}
        </Typography>

        <Divider style={{ margin: "20px 0" }} />

        {/* Nút Mua Hàng */}
        <Button
          variant="contained"
          color="error"         // Màu đỏ
          size="large"
          onClick={handleBuy}
          style={{ backgroundColor: "#d11111" }}
        >
          Mua Hàng
        </Button>

        {/* Ghi chú nếu chưa đăng nhập */}
        {!loginUser && (
          <Typography variant="caption" color="textSecondary">
            * Vui lòng đăng nhập để mua hàng
          </Typography>
        )}
      </div>

    </div>
  );
}

export default UserDetail;
```

---

## 4. useParams - Đọc tham số từ URL

```jsx
import { useParams } from "react-router-dom";

// Route được định nghĩa: /product/:productId
// URL thực tế: /product/660a1b2c3d4e5f6g

const { productId } = useParams();
// productId = "660a1b2c3d4e5f6g"

// Dùng productId để gọi API
axios.get(`${sysVar.API}/api/product/${productId}`)
```

---

## 5. useEffect với Dependency

```javascript
useEffect(() => {
  // Hàm này chạy khi:
  // 1. Component mount lần đầu
  // 2. productId thay đổi (user navigate đến sản phẩm khác)

  fetchProduct(productId);

}, [productId]);  // ← Dependency: chạy lại khi productId thay đổi
```

**Tình huống thực tế:**
```
User xem MacBook (/product/id1)
    → useEffect chạy với productId = "id1"
    → fetch product id1, hiển thị MacBook

User click iPhone từ menu (/product/id2)
    → URL thay đổi → productId thay đổi
    → useEffect chạy lại với productId = "id2"
    → fetch product id2, hiển thị iPhone
```

---

## 6. Luồng dữ liệu

```
User click sản phẩm trong UserList
        │
        ▼
navigate("/product/660a1b2c...")
        │
        ▼
React Router render UserDetail
        │
        ▼
useParams() trả về { productId: "660a1b2c..." }
        │
        ▼
useEffect trigger
        │
        ▼
GET /api/product/660a1b2c...
        │
        ├── Thành công → setProduct(data) → re-render với data
        │
        └── Lỗi → console.error (hiện tại không hiển thị lỗi cho user)

        ▼
Hiển thị: ảnh, tên, giá, mô tả, nút Mua Hàng
```

---

## 7. Logic nút "Mua Hàng"

```javascript
const handleBuy = () => {
  if (!loginUser) {
    // Chưa đăng nhập → redirect về login
    navigate("/login");
  } else {
    // Đã đăng nhập nhưng chưa có checkout
    // TODO: Implement shopping cart / checkout
    alert("Chức năng đang phát triển!");
  }
};
```

### Trạng thái tính năng

| Trạng thái | Hành động |
|------------|-----------|
| Chưa đăng nhập | Chuyển đến `/login` |
| Đã đăng nhập | Hiển thị thông báo "đang phát triển" |

---

## 8. Conditional Rendering khi loading

```jsx
// Trước khi product được load:
if (!product) {
  return <Typography>Đang tải...</Typography>;
}

// Sau khi có product:
return (
  <div>
    <img src={product.file_name} />
    ...
  </div>
);
```

**Tại sao cần kiểm tra `!product`?**
- Khi component vừa mount, `product = null` (initial state)
- API chưa trả về → nếu render ngay sẽ bị lỗi `Cannot read properties of null`
- Sau khi API trả về → `product` có giá trị → render bình thường

---

## 9. Props của UserDetail

| Prop | Kiểu | Mô tả |
|------|------|-------|
| `loginUser` | Object/null | Thông tin user đăng nhập, dùng để kiểm tra trước khi mua |

---

## 10. Dữ liệu Product từ API

```json
{
  "_id": "660a1b2c3d4e5f6g7h8i9j0k",
  "name": "Apple MacBook Air M2",
  "price": "$1,099",
  "file_name": "https://cloudinary.com/.../macbook.jpg",
  "description": "Laptop siêu mỏng với chip Apple M2, pin lên đến 18 giờ, màn hình Liquid Retina 13.6 inch",
  "type_product": "laptop"
}
```

Các field được dùng trong component:
- `product.file_name` → src của `<img>`
- `product.name` → hiển thị tên
- `product.price` → hiển thị giá
- `product.description` → hiển thị mô tả
