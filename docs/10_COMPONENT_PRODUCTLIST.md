# Component - UserList (Trang Chủ Sản Phẩm)

## 1. Tổng quan

**File:** `Frontend/src/components/UserList/index.jsx`
**CSS:** `Frontend/src/components/UserList/styless.css`

> **Lưu ý về tên:** Component này tên là `UserList` nhưng thực tế hiển thị **danh sách sản phẩm**. Đây là vết tích từ dự án gốc (photo-sharing app) khi được refactor thành TMart.

`UserList` là trang chủ của website, hiển thị sản phẩm được phân loại theo danh mục.

---

## 2. Giao diện Trang Chủ

```
┌────────────────────────────────────────────────────────┐
│  [Banner quảng cáo Shopee / Vmart]                     │
├────────────────────────────────────────────────────────┤
│  🖥️ LAPTOP                                             │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ──→ (scroll ngang)
│  │ Img  │ │ Img  │ │ Img  │ │ Img  │
│  │Name  │ │Name  │ │Name  │ │Name  │
│  │$699  │ │$899  │ │$599  │ │$749  │
│  └──────┘ └──────┘ └──────┘ └──────┘
├────────────────────────────────────────────────────────┤
│  📱 ĐIỆN THOẠI                                         │
│  ┌──────┐ ┌──────┐ ... (scroll ngang)                  │
├────────────────────────────────────────────────────────┤
│  ⌨️ BÀN PHÍM                                           │
│  ┌──────┐ ┌──────┐ ...                                 │
├────────────────────────────────────────────────────────┤
│  🖱️ CHUỘT                                              │
│  ┌──────┐ ┌──────┐ ...                                 │
└────────────────────────────────────────────────────────┘
```

---

## 3. Code đầy đủ với giải thích

```jsx
import React, { useState, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import axios from "axios";
import {
  Grid,         // Hệ thống lưới
  Card,         // Thẻ sản phẩm
  CardContent,  // Nội dung bên trong Card
  CardMedia,    // Ảnh trong Card
  Typography,   // Văn bản
  Divider,      // Đường phân cách
} from "@mui/material";
import sysVar from "../../../systemVariable";
import "./styless.css";

function UserList({ loginUser }) {
  const navigate = useNavigate();

  // ===== STATE =====
  // Lưu sản phẩm theo từng danh mục
  const [allProducts, setAllProducts] = useState([]);      // Tất cả SP
  const [laptops, setLaptops] = useState([]);              // Laptop
  const [smartphones, setSmartphones] = useState([]);      // Smartphone
  const [keyboards, setKeyboards] = useState([]);          // Keyboard
  const [mice, setMice] = useState([]);                    // Mouse

  // ===== GỌI API KHI COMPONENT MOUNT =====
  useEffect(() => {
    // Gọi đồng thời 5 API để tối ưu thời gian load
    // Promise.all chờ tất cả hoàn thành rồi mới xử lý
    Promise.all([
      axios.get(`${sysVar.API}/api/product/list`),
      axios.get(`${sysVar.API}/api/product/list1/laptop`),
      axios.get(`${sysVar.API}/api/product/list2/smartphone`),
      axios.get(`${sysVar.API}/api/product/list3/keyboard`),
      axios.get(`${sysVar.API}/api/product/list4/mouse`),
    ]).then(([allRes, laptopRes, smartphoneRes, keyboardRes, mouseRes]) => {
      setAllProducts(allRes.data);
      setLaptops(laptopRes.data);
      setSmartphones(smartphoneRes.data);
      setKeyboards(keyboardRes.data);
      setMice(mouseRes.data);
    });
  }, []);  // Chỉ gọi 1 lần khi component mount

  // ===== RENDER MỘT PRODUCT CARD =====
  const renderProductCard = (product) => (
    <Card
      key={product._id}
      className="product-card"
      onClick={() => navigate(`/product/${product._id}`)}  // Click → trang chi tiết
      style={{ cursor: "pointer", width: 200, margin: "0 8px" }}
    >
      <CardMedia
        component="img"
        height="150"
        image={product.file_name}   // URL ảnh từ API
        alt={product.name}
        style={{ objectFit: "contain", padding: "8px" }}
      />
      <CardContent>
        <Typography variant="body2" noWrap>
          {product.name}            {/* Tên sản phẩm (cắt ngắn nếu dài) */}
        </Typography>
        <Typography variant="body1" color="error" fontWeight="bold">
          {product.price}           {/* Giá sản phẩm */}
        </Typography>
      </CardContent>
    </Card>
  );

  // ===== RENDER MỘT DANH MỤC =====
  const renderCategory = (title, products) => (
    <div className="category-section">
      {/* Tiêu đề danh mục */}
      <Typography variant="h5" className="category-title">
        {title}
      </Typography>
      <Divider />

      {/* Danh sách sản phẩm cuộn ngang */}
      <div
        className="products-row"
        style={{
          display: "flex",
          overflowX: "auto",         // Cho phép cuộn ngang
          padding: "16px 0",
          gap: "8px",
        }}
      >
        {products.map(renderProductCard)}  {/* Render từng product card */}
      </div>
    </div>
  );

  return (
    <div className="userlist-container">

      {/* ===== BANNER QUẢNG CÁO ===== */}
      <div className="banners">
        <a href="https://shopee.vn" target="_blank" rel="noreferrer">
          <img src="banner_shopee.jpg" alt="Shopee" width="50%" />
        </a>
        <a href="https://vmart.vn" target="_blank" rel="noreferrer">
          <img src="banner_vmart.jpg" alt="Vmart" width="50%" />
        </a>
      </div>

      {/* ===== CÁC DANH MỤC SẢN PHẨM ===== */}
      {renderCategory("💻 Laptop", laptops)}
      {renderCategory("📱 Điện Thoại", smartphones)}
      {renderCategory("⌨️ Bàn Phím", keyboards)}
      {renderCategory("🖱️ Chuột", mice)}

    </div>
  );
}

export default UserList;
```

---

## 4. Promise.all - Gọi nhiều API song song

Đây là kỹ thuật quan trọng để tối ưu hiệu suất.

```javascript
// Cách 1: Gọi tuần tự (CHẬM - tổng thời gian = tổng các request)
const all = await axios.get(".../list");          // Đợi 200ms
const laptops = await axios.get(".../laptop");    // Đợi thêm 200ms
const phones = await axios.get(".../smartphone"); // Đợi thêm 200ms
// Tổng: ~600ms

// Cách 2: Gọi song song (NHANH - chỉ cần đợi request lâu nhất)
const [allRes, laptopRes, phoneRes] = await Promise.all([
  axios.get(".../list"),          // ← 3 request
  axios.get(".../laptop"),        //    chạy
  axios.get(".../smartphone"),    //    đồng thời
]);
// Tổng: ~200ms (chỉ bằng request lâu nhất)
```

---

## 5. Map - Render danh sách trong React

```jsx
// Array.map() để render danh sách component
const products = [
  { _id: "1", name: "MacBook", price: "$999" },
  { _id: "2", name: "iPhone", price: "$799" },
];

// Render:
{products.map((product) => (
  // key prop là BẮT BUỘC khi render list
  // React dùng key để tối ưu việc update DOM
  <Card key={product._id}>
    <Typography>{product.name}</Typography>
    <Typography>{product.price}</Typography>
  </Card>
))}
```

**Tại sao cần `key`?**
- React cần `key` để nhận biết element nào thay đổi khi danh sách update
- Phải là giá trị duy nhất, không thay đổi (dùng `_id` từ MongoDB)
- Không dùng index của mảng vì có thể thay đổi khi sắp xếp/xóa

---

## 6. Horizontal Scroll (Cuộn ngang)

```css
/* CSS để tạo layout cuộn ngang */
.products-row {
  display: flex;         /* Các item xếp hàng ngang */
  overflow-x: auto;      /* Cho phép scroll theo chiều ngang */
  overflow-y: hidden;    /* Ẩn scroll dọc */
  padding: 16px 0;
  gap: 8px;              /* Khoảng cách giữa các card */

  /* Ẩn thanh scroll trên Webkit (Chrome, Safari) */
  -webkit-scrollbar: none;
  scrollbar-width: none;  /* Firefox */
}
```

---

## 7. Luồng dữ liệu trong UserList

```
Component Mount
      │
      ▼
useEffect chạy
      │
      ▼
Promise.all([5 API calls])
      │
      ├── GET /api/product/list
      ├── GET /api/product/list1/laptop
      ├── GET /api/product/list2/smartphone
      ├── GET /api/product/list3/keyboard
      └── GET /api/product/list4/mouse
      │
      ▼ (tất cả hoàn thành)
.then(([allRes, laptopRes, ...]) => {
  setAllProducts(allRes.data)
  setLaptops(laptopRes.data)
  ...
})
      │
      ▼
State thay đổi → React re-render
      │
      ▼
Hiển thị sản phẩm theo danh mục
```

---

## 8. CardMedia - Hiển thị ảnh sản phẩm

```jsx
<CardMedia
  component="img"          // Render thành thẻ <img>
  height="150"             // Chiều cao cố định 150px
  image={product.file_name} // URL ảnh
  alt={product.name}       // Text thay thế khi ảnh lỗi
  style={{
    objectFit: "contain",  // Thu/phóng ảnh vừa khung mà không cắt
    // Khác với "cover" (cắt ảnh cho vừa) và "fill" (méo ảnh)
    padding: "8px",
  }}
/>
```

---

## 9. useEffect Dependencies

```javascript
useEffect(() => {
  fetchProducts();
}, []);  // Dependency array

// [] → Chạy 1 lần sau lần render đầu tiên (component mount)
// [searchName] → Chạy lại mỗi khi searchName thay đổi
// Không có [] → Chạy sau mỗi lần render (thường không muốn)
```

---

## 10. Xử lý khi data đang load

```jsx
// Trạng thái loading (tùy chọn, có thể thêm vào dự án)
const [loading, setLoading] = useState(true);

useEffect(() => {
  Promise.all([...]).then(([...]) => {
    setLaptops(laptopRes.data);
    setLoading(false);  // Tắt loading sau khi có data
  });
}, []);

// Render:
if (loading) return <CircularProgress />;  // Spinner loading
return <div>...</div>;                     // Nội dung thực
```

> **Lưu ý:** Dự án hiện tại chưa có loading state, data sẽ xuất hiện sau khi API trả về.
