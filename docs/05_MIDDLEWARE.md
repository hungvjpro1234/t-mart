# Middleware - Xác thực và Upload

## 1. Middleware là gì?

**Middleware** trong Express.js là các hàm nằm "giữa" request và response. Chúng được thực thi theo thứ tự trước khi request đến được route handler.

```
Request → [Middleware 1] → [Middleware 2] → [Route Handler] → Response
```

Mỗi middleware nhận 3 tham số:
- `req` - Đối tượng request (thông tin request đến)
- `res` - Đối tượng response (để gửi response về)
- `next` - Hàm để chuyển sang middleware/handler tiếp theo

---

## 2. Auth Middleware - `auth.middleware.js`

**Đường dẫn:** `Backend/middleware/auth.middleware.js`

### Mục đích
Kiểm tra xem người dùng đã đăng nhập chưa trước khi cho phép truy cập các API yêu cầu xác thực.

### Code đầy đủ
```javascript
const User = require("../db/userModel");

// hasSessionRecord: middleware kiểm tra đăng nhập
async function hasSessionRecord(req, res, next) {
  try {
    // BƯỚC 1: Đọc cookie user_id từ request
    // req.cookies chứa tất cả cookie (được parse bởi cookie-parser)
    const userId = req.cookies.user_id;

    // BƯỚC 2: Nếu không có cookie → chưa đăng nhập
    if (!userId) {
      return res.status(400).json({ message: "Not logged in" });
    }

    // BƯỚC 3: Kiểm tra userId trong database có hợp lệ không
    const user = await User.findById(userId);

    // BƯỚC 4: Nếu không tìm thấy user → cookie giả/hết hạn
    if (!user) {
      // Xóa cookie không hợp lệ
      res.clearCookie("user_id");
      return res.status(400).json({ message: "User not found" });
    }

    // BƯỚC 5: Hợp lệ → cho phép tiếp tục (gọi next())
    // Gắn thông tin user vào request để route handler dùng
    req.user = user;
    next();

  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
}

module.exports = { hasSessionRecord };
```

### Cách sử dụng trong Route

```javascript
const { hasSessionRecord } = require("../middleware/auth.middleware");

// Route được bảo vệ bởi middleware
router.get("/list", hasSessionRecord, async (req, res) => {
  //                ↑ Middleware chạy trước
  //                  Nếu không đăng nhập → trả về 400 ngay
  //                  Nếu đã đăng nhập → vào hàm này

  const users = await User.find({});
  return res.status(200).json(users);
});
```

### Sơ đồ luồng xử lý

```
Request GET /api/user/list
        │
        ▼
  hasSessionRecord middleware
        │
        ├── Không có cookie user_id
        │       └── → 400 "Not logged in"
        │
        ├── Có cookie nhưng user không tồn tại trong DB
        │       └── Xóa cookie → 400 "User not found"
        │
        └── Có cookie + user tồn tại trong DB
                └── next() → Route handler tiếp tục
                        └── Trả về danh sách users (200)
```

### Các API được bảo vệ bởi middleware này

| API | Lý do cần đăng nhập |
|-----|---------------------|
| `GET /api/user/list` | Chỉ user đăng nhập mới xem được danh sách |
| `GET /api/user/:id` | Chỉ user đăng nhập mới xem thông tin user khác |

> **Lưu ý:** Các Product API hiện tại **không** yêu cầu đăng nhập

---

## 3. Upload Cloud Middleware - `ulpoadCloud.middleware.js`

**Đường dẫn:** `Backend/middleware/ulpoadCloud.middleware.js`

> **Lưu ý:** Tên file có lỗi đánh máy ("ulpoad" thay vì "upload") - đây là lỗi nhỏ trong dự án.

### Mục đích
Xử lý upload ảnh lên Cloudinary (dịch vụ lưu trữ ảnh trên cloud).

### Luồng Upload Ảnh

```
Client gửi file ảnh (multipart/form-data)
        │
        ▼
    Multer (đọc file vào RAM, lưu vào req.file.buffer)
        │
        ▼
    Cloudinary Middleware
    (chuyển buffer → stream → upload lên Cloudinary)
        │
        ▼
    req.body.file_name = URL ảnh trên Cloudinary
        │
        ▼
    Route Handler (lưu URL vào MongoDB)
```

### Code đầy đủ
```javascript
const cloudinary = require("cloudinary").v2;
const multer = require("multer");
const streamifier = require("streamifier");

// Cấu hình Cloudinary với credentials từ .env
cloudinary.config({
  cloud_name: process.env.CLOUD_NAME,
  api_key: process.env.API_KEY,
  api_secret: process.env.API_SECRET,
});

// Multer: đọc file upload vào bộ nhớ RAM (không lưu ổ đĩa)
// memoryStorage() → req.file.buffer chứa dữ liệu ảnh dạng binary
const storage = multer.memoryStorage();
const multerUpload = multer({ storage });

// Middleware upload lên Cloudinary
const upload = [
  // BƯỚC 1: Multer đọc file từ form-data (field name "image")
  multerUpload.single("image"),

  // BƯỚC 2: Upload buffer lên Cloudinary
  async (req, res, next) => {
    try {
      // Nếu không có file → bỏ qua
      if (!req.file) return next();

      // Tạo Promise để upload async
      const uploadToCloud = () => {
        return new Promise((resolve, reject) => {
          // upload_stream: upload theo dạng stream (không cần file path)
          const uploadStream = cloudinary.uploader.upload_stream(
            { folder: "tmart" },  // Lưu vào folder "tmart" trên Cloudinary
            (error, result) => {
              if (error) reject(error);
              else resolve(result);
            }
          );

          // Chuyển buffer → stream và pipe vào Cloudinary
          streamifier.createReadStream(req.file.buffer).pipe(uploadStream);
        });
      };

      const result = await uploadToCloud();

      // Lưu URL ảnh vào req.body để route handler dùng
      req.body.file_name = result.secure_url;
      // vd: "https://res.cloudinary.com/tmart/image/upload/v1234/tmart/abc123.jpg"

      next();  // Chuyển sang route handler
    } catch (error) {
      return res.status(500).json({ message: "Upload failed: " + error.message });
    }
  }
];

module.exports = { upload };
```

### Giải thích các thư viện

#### Multer
```
Multer là middleware xử lý multipart/form-data (dùng để upload file)
- memoryStorage(): Lưu file vào RAM thay vì ổ đĩa
- multerUpload.single("image"): Xử lý 1 file duy nhất từ field "image"
- Kết quả: req.file = { buffer, originalname, mimetype, size, ... }
```

#### Cloudinary
```
Cloudinary là dịch vụ cloud lưu trữ và xử lý ảnh
- upload_stream: Upload theo dạng stream (phù hợp với buffer từ Multer)
- result.secure_url: URL HTTPS của ảnh đã upload
```

#### Streamifier
```
Chuyển đổi Buffer (dữ liệu nhị phân trong RAM) → ReadStream
Cần thiết vì Cloudinary upload_stream yêu cầu dạng stream, không phải buffer
```

### Cách dùng trong Route (ví dụ)
```javascript
const { upload } = require("../middleware/ulpoadCloud.middleware");

// Route tạo sản phẩm với ảnh
router.post("/create", upload, async (req, res) => {
  // Sau khi upload middleware chạy:
  // req.body.file_name = "https://res.cloudinary.com/.../image.jpg"

  const product = await Product.create({
    name: req.body.name,
    price: req.body.price,
    file_name: req.body.file_name,  // URL ảnh từ Cloudinary
    type_product: req.body.type_product,
  });

  return res.status(200).json(product);
});
```

> **Lưu ý hiện tại:** Middleware upload đã được xây dựng nhưng chưa được gắn vào bất kỳ route nào trong code ProductRouter.js. Tức là tính năng upload ảnh qua UI chưa được implement.

---

## 4. Middleware tích hợp trong `index.js`

Ngoài middleware custom, dự án còn dùng các middleware tích hợp sẵn:

```javascript
// CORS - Cho phép Frontend (domain khác) gọi API
app.use(cors({ origin: true, credentials: true }));
// origin: true → chấp nhận mọi origin
// credentials: true → cho phép gửi cookie trong cross-origin request

// Body Parser - Đọc JSON từ request body
app.use(bodyParser.json());
// Không có middleware này, req.body sẽ là undefined

// Cookie Parser - Đọc cookie
app.use(cookieParser("hahaha"));
// "hahaha" là secret để verify signed cookies

// Session
app.use(session({
  secret: "hahaha",
  cookie: { maxAge: 30 * 60 * 1000 },  // 30 phút
  store: MongoStore.create({ mongoUrl: process.env.DB_URL })
}));
// Session lưu vào MongoDB (connect-mongo)
// Nếu không có MongoStore, session mất khi restart server
```

---

## 5. So sánh Cookie vs Session

| | Cookie | Session |
|--|--------|---------|
| Lưu ở | Trình duyệt (client) | Server (MongoDB) |
| Nội dung | `user_id` (ID của user) | Thông tin user đầy đủ |
| Kích thước | Nhỏ (vài bytes) | Có thể lớn hơn |
| Bảo mật | Có thể bị đọc bởi JS | An toàn hơn (server-side) |
| Trong dự án | Dùng để xác định user | Dùng để lưu thông tin user |

**Luồng trong dự án:**
```
1. User đăng nhập thành công
2. Server tạo Session → lưu vào MongoDB
3. Server gửi Cookie user_id về client
4. Lần sau client gửi request kèm Cookie
5. Server đọc Cookie → lấy user_id → tìm trong DB
6. Xác thực thành công → cho phép truy cập
```
