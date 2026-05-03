# Database - MongoDB, Mongoose và Schema

## 1. MongoDB là gì?

**MongoDB** là một cơ sở dữ liệu **NoSQL** (không dùng SQL như MySQL). Thay vì lưu dữ liệu trong bảng (table/row), MongoDB lưu dữ liệu dưới dạng **Document** (giống JSON).

### So sánh MongoDB vs SQL

| SQL | MongoDB |
|-----|---------|
| Database | Database |
| Table (bảng) | Collection |
| Row (hàng) | Document |
| Column (cột) | Field |
| `SELECT * FROM users` | `db.users.find({})` |
| `WHERE id = 5` | `{_id: ObjectId("5...")}` |

### Ví dụ Document trong MongoDB
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john",
  "password": "abc123hashed",
  "first_name": "John",
  "last_name": "Doe"
}
```

---

## 2. Mongoose là gì?

**Mongoose** là thư viện **ODM (Object Document Mapper)** giúp làm việc với MongoDB trong Node.js dễ dàng hơn. Mongoose cho phép:
- Định nghĩa **Schema** (cấu trúc dữ liệu)
- Tạo **Model** (đối tượng tương tác với collection)
- Thực hiện các thao tác CRUD (Create, Read, Update, Delete)

---

## 3. Kết nối MongoDB - `dbConnect.js`

**Đường dẫn:** `Backend/db/dbConnect.js`

```javascript
const mongoose = require("mongoose");

async function dbConnect() {
  try {
    // Kết nối tới MongoDB Atlas sử dụng URL từ biến môi trường
    await mongoose.connect(process.env.DB_URL);
    console.log("Connected to MongoDB");
  } catch (error) {
    console.log("Connection failed:", error);
  }
}

module.exports = dbConnect;
```

**Giải thích:**
- `mongoose.connect(url)` tạo kết nối tới MongoDB
- `process.env.DB_URL` đọc URL kết nối từ file `.env`
- URL có dạng: `mongodb+srv://user:pass@cluster.mongodb.net/dbname`
- Hàm này được gọi trong `index.js` khi server khởi động

---

## 4. Schema User - `userModel.js`

**Đường dẫn:** `Backend/db/userModel.js`

```javascript
const mongoose = require("mongoose");

// Định nghĩa cấu trúc document User
const userSchema = new mongoose.Schema({
  username: String,                    // Tên đăng nhập
  password: String,                    // Mật khẩu (đã mã hóa MD5)
  first_name: String,                  // Tên
  last_name: String,                   // Họ
  location: { type: String, default: "" },    // Địa chỉ (mặc định rỗng)
  description: { type: String, default: "" }, // Mô tả (mặc định rỗng)
  occupation: { type: String, default: "" },  // Nghề nghiệp (mặc định rỗng)
});

// Tạo Model từ Schema
// "User" → tên Model (Mongoose tự tạo collection "users" trong MongoDB)
const User = mongoose.model("User", userSchema);

module.exports = User;
```

### Giải thích Schema
- `new mongoose.Schema({...})` định nghĩa cấu trúc document
- Mỗi field có kiểu dữ liệu: `String`, `Number`, `Date`, `Boolean`
- `default: ""` đặt giá trị mặc định nếu không cung cấp
- `mongoose.model("User", userSchema)` tạo Model từ schema
- MongoDB tự động thêm field `_id` (ObjectId) cho mỗi document

### Document User trong MongoDB
```json
{
  "_id": "660a1b2c3d4e5f6g7h8i9j0k",
  "username": "john123",
  "password": "abc123...(MD5 hash)",
  "first_name": "John",
  "last_name": "Doe",
  "location": "",
  "description": "",
  "occupation": ""
}
```

---

## 5. Schema Product - `productModel.js`

**Đường dẫn:** `Backend/db/productModel.js`

```javascript
const mongoose = require("mongoose");

const productSchema = new mongoose.Schema({
  name: String,           // Tên sản phẩm
  price: String,          // Giá (lưu dạng String vd: "$699")
  file_name: String,      // URL ảnh sản phẩm
  description: { type: String, default: "" }, // Mô tả sản phẩm
  type_product: String,   // Danh mục: "laptop", "smartphone", "keyboard", "mouse"
});

const Product = mongoose.model("Product", productSchema);

module.exports = Product;
```

### Document Product trong MongoDB
```json
{
  "_id": "660b2c3d4e5f6g7h8i9j0k1l",
  "name": "Apple MacBook Air M2",
  "price": "$1,099",
  "file_name": "https://cloudinary.com/.../macbook.jpg",
  "description": "Laptop siêu mỏng với chip M2",
  "type_product": "laptop"
}
```

### Lưu ý về Schema Product
- `price` được lưu dạng **String** thay vì Number → không thể so sánh, sắp xếp theo giá số học
- `file_name` lưu URL ảnh (từ Cloudinary hoặc đường dẫn local)

---

## 6. Schema Photo - `photoModel.js` (Legacy)

**Đường dẫn:** `Backend/db/photoModel.js`

> **Lưu ý:** Schema này là từ dự án gốc (photo-sharing app) và chưa được sử dụng trong TMart

```javascript
const mongoose = require("mongoose");

// Schema cho Comment (lồng bên trong Photo)
const commentSchema = new mongoose.Schema({
  comment: String,         // Nội dung bình luận
  date_time: Date,         // Thời điểm bình luận
  user_id: mongoose.Schema.Types.ObjectId, // ID người bình luận
});

// Schema cho Photo
const photoSchema = new mongoose.Schema({
  file_name: String,       // URL ảnh
  date_time: Date,         // Thời điểm đăng
  user_id: mongoose.Schema.Types.ObjectId, // ID người đăng
  comments: [commentSchema], // Mảng các comment (embedded document)
});

const Photo = mongoose.model("Photo", photoSchema);
module.exports = Photo;
```

---

## 7. Schema Info - `schemaInfo.js`

**Đường dẫn:** `Backend/db/schemaInfo.js`

```javascript
const mongoose = require("mongoose");

const schemaInfoSchema = new mongoose.Schema({
  version: String,            // Phiên bản schema (vd: "1.0")
  load_date_time: Date,       // Thời gian load dữ liệu
});

const SchemaInfo = mongoose.model("SchemaInfo", schemaInfoSchema);
module.exports = SchemaInfo;
```

Dùng để tracking phiên bản dữ liệu (schema versioning).

---

## 8. Seed Data - `dbLoad.js`

**Đường dẫn:** `Backend/db/dbLoad.js`

Script này nạp dữ liệu mẫu vào MongoDB. Chạy một lần khi setup hoặc khi muốn reset data.

```javascript
// Toàn bộ logic của dbLoad.js

require("dotenv").config();
const mongoose = require("mongoose");
const models = require("../modelData/models.js");

// Import các Model
const User = require("./userModel.js");
const Product = require("./productModel.js");
const Photo = require("./photoModel.js");
const SchemaInfo = require("./schemaInfo.js");

async function loadDatabase() {
  await mongoose.connect(process.env.DB_URL);

  // BƯỚC 1: Xóa toàn bộ dữ liệu cũ
  await User.deleteMany({});
  await Product.deleteMany({});
  await Photo.deleteMany({});
  await SchemaInfo.deleteMany({});

  // BƯỚC 2: Load users từ models.js và lưu vào DB
  const userModels = models.userListModel();
  const users = await User.create(userModels);
  // users là mảng các User document đã được lưu, mỗi user có _id

  // BƯỚC 3: Load products từ models.js và lưu vào DB
  const productModels = models.productListModel();
  await Product.create(productModels);

  // BƯỚC 4: Load photos và gắn user_id thực từ DB
  const photoModels = models.photoOfUserModel();
  for (const photoData of photoModels) {
    // Tìm user tương ứng theo index trong mảng users
    const user = users[photoData.user_index];
    const photo = await Photo.create({
      file_name: photoData.file_name,
      date_time: photoData.date_time,
      user_id: user._id,   // Gắn ObjectId thực của user
      comments: photoData.comments.map(c => ({
        comment: c.comment,
        date_time: c.date_time,
        user_id: users[c.user_index]._id,
      }))
    });
  }

  // BƯỚC 5: Tạo bản ghi SchemaInfo
  await SchemaInfo.create({
    version: "1.0",
    load_date_time: new Date()
  });

  console.log("Database loaded successfully");
  mongoose.disconnect();
}

loadDatabase();
```

### Chạy seed data
```bash
cd Backend
node db/dbLoad.js
```

---

## 9. Dữ liệu mẫu - `models.js`

**Đường dẫn:** `Backend/modelData/models.js`

File này chứa dữ liệu mẫu được export ra để `dbLoad.js` sử dụng.

### Users mẫu (6 người dùng)
```javascript
[
  { first_name: "Ian", last_name: "Malcolm", username: "ian", password: "xxx" },
  { first_name: "Ellen", last_name: "Ripley", username: "ellen", password: "xxx" },
  { first_name: "Peregrin", last_name: "Took", username: "pippin", password: "xxx" },
  { first_name: "Rey", last_name: "Kenobi", username: "rey", password: "xxx" },
  { first_name: "April", last_name: "Ludgate", username: "april", password: "xxx" },
  { first_name: "John", last_name: "Ousterhout", username: "jooust", password: "xxx" },
]
```

### Products mẫu (28 sản phẩm)

**Laptop (7 sp):** MacBook Air, Dell XPS, HP Spectre, Lenovo ThinkPad, ASUS ZenBook, Acer Swift, MSI Modern — giá $600–$950

**Smartphone (7 sp):** iPhone 15 Pro, Samsung Galaxy S24, Google Pixel 8, OnePlus 12, Sony Xperia, Xiaomi 14, Motorola Edge — giá $450–$1,500

**Keyboard (6 sp):** Logitech MX Keys, Corsair K95, Keychron K6, Anne Pro 2, Ducky One 3, HyperX Alloy — giá $20–$65

**Mouse (8 sp):** Logitech G502, Razer DeathAdder, SteelSeries Rival, Corsair Harpoon, ... — giá $8–$35

---

## 10. Sơ đồ quan hệ giữa các Collections

```
┌─────────────────┐       ┌─────────────────┐
│    Users        │       │    Products     │
│─────────────────│       │─────────────────│
│ _id (ObjectId)  │       │ _id (ObjectId)  │
│ username        │       │ name            │
│ password (MD5)  │       │ price           │
│ first_name      │       │ file_name (URL) │
│ last_name       │       │ description     │
│ location        │       │ type_product    │
│ description     │       └─────────────────┘
│ occupation      │
└─────────────────┘
        │
        │ user_id (reference)
        ▼
┌─────────────────────────────┐
│    Photos (Legacy)          │
│─────────────────────────────│
│ _id (ObjectId)              │
│ file_name                   │
│ date_time                   │
│ user_id → Users._id         │
│ comments: [                 │
│   {                         │
│     comment: String         │
│     date_time: Date         │
│     user_id → Users._id     │
│   }                         │
│ ]                           │
└─────────────────────────────┘
```

> **Lưu ý:** Users và Products **không có quan hệ** trực tiếp trong schema hiện tại. Mỗi product không có trường "người bán" hay "người tạo".
