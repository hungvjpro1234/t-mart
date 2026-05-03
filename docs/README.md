# TMart Website - Mục Lục Tài Liệu

> Bộ tài liệu đầy đủ cho dự án **TMart** — website thương mại điện tử bán đồ điện tử,
> xây dựng bằng React JS, Express.js, Material-UI, MongoDB, Mongoose.

---

## Mục Lục Nhanh

| Nhóm | Tài liệu | Bạn sẽ hiểu được |
|------|----------|-----------------|
| **Tổng quan** | [00 · Tổng Quan Dự Án](./00_TONG_QUAN_DU_AN.md) | Toàn bộ hệ thống trông như thế nào, các công nghệ kết nối ra sao |
| **Backend** | [01 · Backend Setup](./01_BACKEND_SETUP.md) | Server Express khởi động thế nào, middleware, biến môi trường |
| | [02 · Database](./02_DATABASE.md) | MongoDB là gì, Mongoose schema, cách lưu User & Product |
| | [03 · API User](./03_API_USER.md) | Các endpoint đăng ký / đăng nhập / đăng xuất hoạt động ra sao |
| | [04 · API Product](./04_API_PRODUCT.md) | Lấy danh sách, tìm kiếm, lọc sản phẩm theo danh mục |
| | [05 · Middleware](./05_MIDDLEWARE.md) | Auth middleware bảo vệ route, upload ảnh lên Cloudinary |
| **Frontend** | [06 · Frontend Setup](./06_FRONTEND_SETUP.md) | React, Vite, MUI, Axios — khái niệm căn bản |
| | [07 · Routing & App](./07_ROUTING_VA_APP.md) | App.jsx, React Router, state toàn cục loginUser |
| | [08 · TopBar](./08_COMPONENT_TOPBAR.md) | Thanh điều hướng, ô tìm kiếm, nút logout |
| | [09 · Login & Register](./09_COMPONENT_AUTH.md) | Form controlled, gọi API, hiển thị lỗi Snackbar |
| | [10 · Product List](./10_COMPONENT_PRODUCTLIST.md) | Trang chủ, gọi 5 API song song, render danh mục |
| | [11 · Product Detail](./11_COMPONENT_PRODUCTDETAIL.md) | Trang chi tiết, useParams, nút Mua Hàng |
| | [12 · Product Search](./12_COMPONENT_SEARCH.md) | Tìm kiếm regex, hiển thị kết quả dạng list |
| **Luồng hệ thống** | [13 · Luồng Xác Thực](./13_LUONG_XAC_THUC.md) | Toàn bộ vòng đời đăng ký → đăng nhập → session → logout |

---

## Lộ Trình Học 2 Tuần

> Mỗi ngày dành khoảng **1–2 tiếng** đọc tài liệu và thử mở code song song.
> Không cần học thuộc — mục tiêu là **hiểu luồng**, không phải ghi nhớ cú pháp.

---

### Tuần 1 — Nền tảng & Backend

```
Ngày 1  │ Big picture
         │  Đọc: 00 · Tổng Quan Dự Án
         │  Mục tiêu: Hiểu sơ đồ hệ thống, biết Frontend/Backend giao tiếp
         │            qua REST API, dữ liệu lưu ở MongoDB.
         │  Thực hành: Mở dự án, nhìn cấu trúc thư mục thực tế.

Ngày 2  │ Server Express
         │  Đọc: 01 · Backend Setup
         │  Mục tiêu: Hiểu index.js khởi động ra sao, middleware nằm ở đâu,
         │            file .env chứa gì và tại sao không commit lên Git.
         │  Thực hành: Mở Backend/index.js, đọc từng dòng theo tài liệu.

Ngày 3  │ Database
         │  Đọc: 02 · Database
         │  Mục tiêu: Phân biệt MongoDB vs SQL, hiểu Schema / Model /
         │            Document, biết seed data hoạt động thế nào.
         │  Thực hành: Mở db/userModel.js và db/productModel.js, đối chiếu.

Ngày 4  │ API User
         │  Đọc: 03 · API User
         │  Mục tiêu: Hiểu từng bước POST /login, POST /register,
         │            POST /logout — request vào, xử lý, response ra.
         │  Thực hành: Mở routes/UserRouter.js, đọc từng handler.

Ngày 5  │ API Product
         │  Đọc: 04 · API Product
         │  Mục tiêu: Hiểu tại sao phải khai báo /search/:name trước /:id,
         │            regex search hoạt động ra sao, Mongoose .find() dùng thế nào.
         │  Thực hành: Mở routes/ProductRouter.js.

Ngày 6  │ Middleware
         │  Đọc: 05 · Middleware
         │  Mục tiêu: Hiểu middleware bảo vệ route (auth), hiểu cookie vs
         │            session, hiểu pipeline upload ảnh Cloudinary.
         │  Thực hành: Mở middleware/auth.middleware.js.

Ngày 7  │ Ôn tập Tuần 1
         │  Vẽ lại (tay hoặc máy) sơ đồ:
         │    Request → index.js → Router → Middleware → Handler → MongoDB
         │  Không nhìn tài liệu — tự mô tả luồng đăng nhập từ đầu đến cuối.
```

---

### Tuần 2 — Frontend & Luồng xác thực

```
Ngày 8  │ Nền tảng React
         │  Đọc: 06 · Frontend Setup
         │  Mục tiêu: Hiểu Component, State, Props, useEffect, Axios.
         │            Biết Material-UI cung cấp gì sẵn.
         │  Thực hành: Mở Frontend/src/index.jsx và App.jsx, nhìn big picture.

Ngày 9  │ Routing & State toàn cục
         │  Đọc: 07 · Routing & App
         │  Mục tiêu: Hiểu BrowserRouter, Routes, Route, useNavigate.
         │            Hiểu tại sao loginUser được đặt ở App.jsx thay vì
         │            từng component con.
         │  Thực hành: Mở App.jsx, đọc từng Route và state.

Ngày 10 │ Component TopBar
         │  Đọc: 08 · TopBar
         │  Mục tiêu: Hiểu conditional rendering (? :), luồng tìm kiếm
         │            từ lúc user gõ đến lúc URL thay đổi.
         │  Thực hành: Mở components/TopBar/index.jsx.

Ngày 11 │ Login & Register
         │  Đọc: 09 · Login & Register
         │  Mục tiêu: Hiểu Controlled Component, cách bắt lỗi từ API,
         │            hiển thị Snackbar thông báo.
         │  Thực hành: Mở components/Login/index.jsx và Register/index.jsx.

Ngày 12 │ Product List & Detail
         │  Đọc: 10 · Product List  +  11 · Product Detail
         │  Mục tiêu: Hiểu Promise.all gọi nhiều API song song,
         │            Array.map render danh sách, useParams đọc URL param.
         │  Thực hành: Mở UserList/index.jsx và UserDetail/index.jsx.

Ngày 13 │ Product Search
         │  Đọc: 12 · Product Search
         │  Mục tiêu: Hiểu dependency [nameproduct] trong useEffect,
         │            cách render empty state khi không có kết quả.
         │  Thực hành: Mở components/productSearch/index.jsx.

Ngày 14 │ Luồng xác thực & Tổng kết
         │  Đọc: 13 · Luồng Xác Thực
         │  Mục tiêu: Ghép toàn bộ kiến thức 2 tuần thành một bức tranh:
         │    - Cookie đi từ server → browser → request tiếp theo như thế nào
         │    - Session lưu ở MongoDB ra sao
         │    - withCredentials tại sao cần thiết khi gọi cross-origin
         │  Thực hành: Vẽ lại toàn bộ sơ đồ auth từ đăng ký đến đăng xuất.
```

---

## Kiểm tra bản thân sau 2 tuần

Nếu bạn có thể trả lời được những câu hỏi dưới đây mà **không cần mở tài liệu**, bạn đã hiểu dự án tốt:

**Backend**
- [ ] Server Express khởi động từ file nào? Middleware nào được gắn vào đầu tiên?
- [ ] Mongoose Schema khác gì với MongoDB Collection?
- [ ] Tại sao route `/search/:name` phải đặt **trước** `/:id`?
- [ ] MD5 hoạt động ra sao? Tại sao không thể "giải mã ngược" mật khẩu?
- [ ] Middleware `hasSessionRecord` làm gì khi không có cookie?

**Frontend**
- [ ] `useState` và `useEffect` khác nhau ở điểm gì?
- [ ] Tại sao `loginUser` được đặt ở `App.jsx` thay vì bên trong `TopBar`?
- [ ] `useParams()` lấy dữ liệu từ đâu?
- [ ] `Promise.all` khác gì với `await` từng cái một?
- [ ] `withCredentials: true` trong Axios cần thiết để làm gì?

**Luồng hệ thống**
- [ ] Mô tả toàn bộ quá trình từ lúc user nhấn "Đăng Nhập" đến lúc thấy tên mình trên TopBar.
- [ ] Khi user tắt trình duyệt và mở lại, làm sao app biết user đã đăng nhập?

---

## Công nghệ sử dụng

```
Frontend : React 18 · React Router 6 · Material-UI (MUI) · Axios · Vite
Backend  : Node.js · Express.js · Mongoose · MongoDB Atlas
Auth     : Cookie · express-session · connect-mongo · MD5
Upload   : Cloudinary · Multer · Streamifier
Deploy   : Vercel (Frontend + Backend)
```
