# TMart Website - Tổng Quan Dự Án

## 1. Giới thiệu

**TMart** là một website thương mại điện tử bán đồ điện tử. Dự án sử dụng kiến trúc **Client-Server** (tách biệt Frontend và Backend), giao tiếp với nhau thông qua REST API.

---

## 2. Công nghệ sử dụng

### Frontend
| Công nghệ | Phiên bản | Mục đích |
|-----------|-----------|----------|
| React JS | 18.2.0 | Xây dựng giao diện người dùng |
| React Router | 6.22.3 | Điều hướng trang (routing) |
| Material-UI (MUI) | 5.15.14 | Thư viện component UI có sẵn |
| Axios | 1.6.8 | Gửi HTTP request tới Backend |
| Vite | 5.0.11 | Công cụ build và dev server |

### Backend
| Công nghệ | Phiên bản | Mục đích |
|-----------|-----------|----------|
| Node.js | - | Môi trường chạy JavaScript phía server |
| Express.js | 4.19.2 | Framework xây dựng REST API |
| MongoDB | - | Cơ sở dữ liệu NoSQL (lưu trên Atlas cloud) |
| Mongoose | 8.3.4 | ORM - kết nối và thao tác MongoDB |
| express-session | - | Quản lý phiên đăng nhập |
| MD5 | - | Mã hóa mật khẩu |
| Cloudinary | 2.2.0 | Lưu trữ ảnh trên cloud |
| Multer | 1.4.5 | Xử lý upload file |

---

## 3. Kiến trúc tổng quan

```
┌─────────────────────────────────────────────────────────────┐
│                        NGƯỜI DÙNG                           │
│                    (Trình duyệt web)                        │
└───────────────────────┬─────────────────────────────────────┘
                        │ HTTP Request/Response
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                         │
│         Deployed on Vercel (https://tmart.vercel.app)       │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │  TopBar  │  │  Login   │  │ Register │  │ UserList  │  │
│  └──────────┘  └──────────┘  └──────────┘  └───────────┘  │
│  ┌────────────┐  ┌───────────────┐                         │
│  │ UserDetail │  │ ProductSearch │                         │
│  └────────────┘  └───────────────┘                         │
└───────────────────────┬─────────────────────────────────────┘
                        │ REST API (Axios HTTP)
                        │ https://t-mart-ebon.vercel.app
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   BACKEND (Express.js)                      │
│         Deployed on Vercel                                  │
│                                                             │
│  ┌───────────────────┐  ┌────────────────────┐             │
│  │   /api/user       │  │   /api/product     │             │
│  │   UserRouter.js   │  │   ProductRouter.js │             │
│  └───────────────────┘  └────────────────────┘             │
│                                                             │
│  ┌───────────────────────────────────────────┐             │
│  │              Middleware                   │             │
│  │  auth.middleware | uploadCloud.middleware │             │
│  └───────────────────────────────────────────┘             │
└───────────────────────┬─────────────────────────────────────┘
                        │ Mongoose ODM
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   MongoDB Atlas (Cloud)                     │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │
│  │  Users   │  │ Products │  │  Photos  │                 │
│  └──────────┘  └──────────┘  └──────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Cấu trúc thư mục

```
TMart-Website-main/
├── Backend/                    ← Mã nguồn phía server
│   ├── db/                     ← Kết nối và model database
│   │   ├── dbConnect.js        ← Kết nối MongoDB
│   │   ├── dbLoad.js           ← Seed dữ liệu mẫu
│   │   ├── userModel.js        ← Schema User
│   │   ├── productModel.js     ← Schema Product
│   │   ├── photoModel.js       ← Schema Photo (legacy)
│   │   └── schemaInfo.js       ← Schema phiên bản DB
│   ├── middleware/             ← Middleware xử lý request
│   │   ├── auth.middleware.js  ← Kiểm tra đăng nhập
│   │   └── ulpoadCloud.middleware.js ← Upload ảnh Cloudinary
│   ├── modelData/
│   │   └── models.js           ← Dữ liệu mẫu (seed data)
│   ├── routes/                 ← Định nghĩa API endpoints
│   │   ├── UserRouter.js       ← Route cho user
│   │   └── ProductRouter.js    ← Route cho product
│   ├── index.js                ← Entry point server
│   ├── .env                    ← Biến môi trường (credentials)
│   └── vercel.json             ← Cấu hình deploy Vercel
│
└── Frontend/                   ← Mã nguồn phía client
    ├── public/                 ← File tĩnh (ảnh, favicon...)
    │   └── images/             ← 18 ảnh sản phẩm
    ├── src/                    ← Mã nguồn React
    │   ├── components/         ← Các component giao diện
    │   │   ├── TopBar/         ← Thanh điều hướng trên cùng
    │   │   ├── Login/          ← Trang đăng nhập
    │   │   ├── Register/       ← Trang đăng ký
    │   │   ├── UserList/       ← Trang danh sách sản phẩm
    │   │   ├── UserDetail/     ← Trang chi tiết sản phẩm
    │   │   └── productSearch/  ← Trang tìm kiếm sản phẩm
    │   ├── lib/
    │   │   └── fetchModelData.js ← Hàm gọi API
    │   ├── App.jsx             ← Root component, cấu hình routing
    │   └── index.jsx           ← Entry point React
    ├── systemVariable.js       ← Biến hệ thống (URL API)
    └── vite.config.ts          ← Cấu hình build Vite
```

---

## 5. Luồng dữ liệu tổng quan

### 5.1 Đăng nhập
```
User nhập username/password
    → Frontend gửi POST /api/user/login
    → Backend kiểm tra DB, đặt cookie user_id
    → Frontend lưu thông tin user vào state
    → Giao diện hiển thị tên user, nút Logout
```

### 5.2 Xem sản phẩm
```
User vào trang chủ (/)
    → Frontend gọi GET /api/product/list + 4 category endpoints
    → Backend truy vấn MongoDB, trả về danh sách products
    → Frontend render danh sách theo từng danh mục
    → User click sản phẩm → điều hướng /product/:id
    → Frontend gọi GET /api/product/:id
    → Hiển thị chi tiết sản phẩm
```

### 5.3 Tìm kiếm
```
User nhập từ khóa vào thanh tìm kiếm (TopBar)
    → Nhấn Enter/nút tìm kiếm
    → Frontend điều hướng /productSearch/:name
    → Gọi GET /api/product/search/:name
    → Backend tìm kiếm regex (không phân biệt hoa/thường)
    → Hiển thị kết quả tìm kiếm
```

---

## 6. Danh sách tài liệu

| File | Nội dung |
|------|----------|
| [01_BACKEND_SETUP.md](./01_BACKEND_SETUP.md) | Cài đặt và cấu hình Backend |
| [02_DATABASE.md](./02_DATABASE.md) | Database schema và MongoDB |
| [03_API_USER.md](./03_API_USER.md) | API endpoints cho User |
| [04_API_PRODUCT.md](./04_API_PRODUCT.md) | API endpoints cho Product |
| [05_MIDDLEWARE.md](./05_MIDDLEWARE.md) | Middleware xác thực và upload |
| [06_FRONTEND_SETUP.md](./06_FRONTEND_SETUP.md) | Cài đặt và cấu hình Frontend |
| [07_ROUTING_VA_APP.md](./07_ROUTING_VA_APP.md) | Routing và App component |
| [08_COMPONENT_TOPBAR.md](./08_COMPONENT_TOPBAR.md) | Component TopBar |
| [09_COMPONENT_AUTH.md](./09_COMPONENT_AUTH.md) | Component Login & Register |
| [10_COMPONENT_PRODUCTLIST.md](./10_COMPONENT_PRODUCTLIST.md) | Component danh sách sản phẩm |
| [11_COMPONENT_PRODUCTDETAIL.md](./11_COMPONENT_PRODUCTDETAIL.md) | Component chi tiết sản phẩm |
| [12_COMPONENT_SEARCH.md](./12_COMPONENT_SEARCH.md) | Component tìm kiếm |
| [13_LUONG_XAC_THUC.md](./13_LUONG_XAC_THUC.md) | Luồng xác thực người dùng |

---

## 7. Sản phẩm có trong hệ thống

### Danh mục (4 loại)
- **Laptop**: 7 sản phẩm, giá từ $600 đến $950
- **Smartphone**: 7 sản phẩm, giá từ $450 đến $1,500
- **Keyboard**: 6 sản phẩm, giá từ $20 đến $65
- **Mouse**: 8 sản phẩm, giá từ $8 đến $35

---

## 8. Tính năng hiện có

| Tính năng | Trạng thái |
|-----------|-----------|
| Đăng ký tài khoản | Hoàn thành |
| Đăng nhập | Hoàn thành |
| Đăng xuất | Hoàn thành |
| Xem danh sách sản phẩm theo danh mục | Hoàn thành |
| Xem chi tiết sản phẩm | Hoàn thành |
| Tìm kiếm sản phẩm | Hoàn thành |
| Mua hàng / Giỏ hàng | Chưa hoàn thành |
| Upload ảnh sản phẩm | Cơ sở hạ tầng sẵn sàng nhưng chưa dùng trong UI |
