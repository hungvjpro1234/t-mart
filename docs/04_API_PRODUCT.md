# API - Product Endpoints

## 1. Tổng quan

**File:** `Backend/routes/ProductRouter.js`
**Base URL:** `/api/product`

Router này xử lý tất cả thao tác liên quan đến sản phẩm: lấy danh sách, lọc theo danh mục, xem chi tiết, và tìm kiếm.

> **Lưu ý quan trọng về thứ tự route:** Express khớp route theo thứ tự từ trên xuống dưới. Route cụ thể hơn (như `/search/:name`) phải được khai báo **trước** route tổng quát hơn (`/:id`) để tránh nhầm lẫn.

---

## 2. GET `/api/product/list` - Lấy tất cả sản phẩm

### Mục đích
Trả về danh sách đầy đủ tất cả sản phẩm trong database.

### Request
```
Method: GET
URL: /api/product/list
(Không cần authentication)
```

### Logic xử lý
```javascript
router.get("/list", async (req, res) => {
  try {
    // Lấy tất cả products, chỉ select 4 field cần thiết
    // "_id name price description file_name" → projection trong Mongoose
    const products = await Product.find(
      {},                                          // filter: {} = lấy tất cả
      "_id name price description file_name"      // fields cần lấy
    );

    return res.status(200).json(products);
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Giải thích Mongoose `find()`
```javascript
// Cú pháp: Model.find(filter, projection)
// filter: {} → lấy tất cả document
// projection: chỉ lấy những field này (tiết kiệm băng thông)

Product.find({}, "name price")
// Tương đương SQL: SELECT name, price FROM products
```

### Response (200)
```json
[
  {
    "_id": "660a1b2c3d4e5f6g7h",
    "name": "Apple MacBook Air M2",
    "price": "$1,099",
    "description": "Laptop siêu mỏng với chip M2",
    "file_name": "https://..."
  },
  {
    "_id": "660b2c3d4e5f6g7h8i",
    "name": "iPhone 15 Pro",
    "price": "$999",
    ...
  }
  // ... 28 sản phẩm tổng cộng
]
```

---

## 3. GET `/api/product/:id` - Lấy chi tiết sản phẩm

### Mục đích
Trả về thông tin đầy đủ của một sản phẩm theo ID.

### Request
```
Method: GET
URL: /api/product/660a1b2c3d4e5f6g7h8i9j0k
```

### Logic xử lý
```javascript
router.get("/:id", async (req, res) => {
  try {
    const { id } = req.params;  // Lấy id từ URL

    // findById là shorthand của findOne({ _id: id })
    const product = await Product.findById(id);

    if (!product) {
      return res.status(400).json({ message: "Product not found" });
    }

    return res.status(200).json(product);
  } catch (error) {
    // Bắt lỗi khi id không đúng định dạng ObjectId
    return res.status(500).json({ message: error.message });
  }
});
```

### Response (200)
```json
{
  "_id": "660a1b2c3d4e5f6g7h8i9j0k",
  "name": "Apple MacBook Air M2",
  "price": "$1,099",
  "file_name": "https://cloudinary.com/.../macbook.jpg",
  "description": "Laptop siêu mỏng chip M2, pin 18 tiếng",
  "type_product": "laptop"
}
```

---

## 4. GET `/api/product/search/:name` - Tìm kiếm sản phẩm

### Mục đích
Tìm kiếm sản phẩm theo tên, không phân biệt hoa/thường, tìm kiếm mờ (partial match).

### Request
```
Method: GET
URL: /api/product/search/macbook
URL: /api/product/search/iphone 15
```

### Logic xử lý
```javascript
router.get("/search/:name", async (req, res) => {
  try {
    const { name } = req.params;  // vd: "macbook"

    // Tìm kiếm regex: không phân biệt hoa/thường (i flag)
    // new RegExp(name, "i") tạo pattern tìm kiếm
    const products = await Product.find(
      { name: new RegExp(name, "i") },  // Điều kiện: name chứa "macbook" (bất kỳ case)
      "_id name price description file_name"
    );

    return res.status(200).json(products);
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Giải thích Regex Search
```javascript
// new RegExp("macbook", "i") tương đương /macbook/i
// "i" flag → case-insensitive (không phân biệt hoa/thường)

// Ví dụ:
/macbook/i.test("Apple MacBook Air M2")  // → true  ✓
/macbook/i.test("macbook pro")           // → true  ✓
/macbook/i.test("MACBOOK")              // → true  ✓
/macbook/i.test("iPhone 15")            // → false ✗

// Trong MongoDB (Mongoose):
Product.find({ name: /macbook/i })
// Tương đương SQL: SELECT * FROM products WHERE LOWER(name) LIKE '%macbook%'
```

### Response (200)
```json
[
  {
    "_id": "660a...",
    "name": "Apple MacBook Air M2",
    "price": "$1,099",
    "description": "...",
    "file_name": "..."
  }
]
```

**Nếu không tìm thấy:**
```json
[]   // Mảng rỗng
```

---

## 5. GET `/api/product/list1/laptop` - Lọc Laptop

### Request
```
Method: GET
URL: /api/product/list1/laptop
```

### Logic xử lý
```javascript
router.get("/list1/laptop", async (req, res) => {
  try {
    // Tìm sản phẩm có type_product = "laptop"
    const products = await Product.find(
      { type_product: "laptop" },   // filter theo danh mục
      "_id name price description file_name"
    );

    return res.status(200).json(products);
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
});
```

### Response (200) - 7 sản phẩm laptop
```json
[
  { "_id": "...", "name": "Apple MacBook Air M2", "price": "$1,099", ... },
  { "_id": "...", "name": "Dell XPS 15", "price": "$899", ... },
  // ... 5 laptop khác
]
```

---

## 6. GET `/api/product/list2/smartphone` - Lọc Smartphone

```javascript
router.get("/list2/smartphone", async (req, res) => {
  const products = await Product.find(
    { type_product: "smartphone" },
    "_id name price description file_name"
  );
  return res.status(200).json(products);
});
```

**URL:** `/api/product/list2/smartphone`
**Trả về:** 7 sản phẩm smartphone

---

## 7. GET `/api/product/list3/keyboard` - Lọc Keyboard

```javascript
router.get("/list3/keyboard", async (req, res) => {
  const products = await Product.find(
    { type_product: "keyboard" },
    "_id name price description file_name"
  );
  return res.status(200).json(products);
});
```

**URL:** `/api/product/list3/keyboard`
**Trả về:** 6 sản phẩm keyboard

---

## 8. GET `/api/product/list4/mouse` - Lọc Mouse

```javascript
router.get("/list4/mouse", async (req, res) => {
  const products = await Product.find(
    { type_product: "mouse" },
    "_id name price description file_name"
  );
  return res.status(200).json(products);
});
```

**URL:** `/api/product/list4/mouse`
**Trả về:** 8 sản phẩm mouse

---

## 9. Bảng tóm tắt API Product

| Method | Endpoint | Mô tả | Có filter |
|--------|----------|-------|-----------|
| GET | `/api/product/list` | Tất cả sản phẩm | Không |
| GET | `/api/product/:id` | Chi tiết 1 sản phẩm | Theo ID |
| GET | `/api/product/search/:name` | Tìm kiếm theo tên | Regex |
| GET | `/api/product/list1/laptop` | Sản phẩm Laptop | type_product |
| GET | `/api/product/list2/smartphone` | Sản phẩm Smartphone | type_product |
| GET | `/api/product/list3/keyboard` | Sản phẩm Keyboard | type_product |
| GET | `/api/product/list4/mouse` | Sản phẩm Mouse | type_product |

---

## 10. Thứ tự quan trọng của Routes

```javascript
// ✅ ĐÚNG - Khai báo route cụ thể trước route tổng quát
router.get("/list", ...)              // 1. /list
router.get("/search/:name", ...)      // 2. /search/:name  ← Phải trước /:id
router.get("/list1/laptop", ...)      // 3. /list1/laptop  ← Phải trước /:id
router.get("/:id", ...)               // 4. /:id  ← Route tổng quát nhất, đặt cuối

// ❌ SAI - Nếu /:id đặt trước, Express sẽ hiểu "list" là một id
router.get("/:id", ...)               // /:id bắt mọi thứ, kể cả /list, /search...
router.get("/list", ...)              // Không bao giờ được gọi đến!
```

---

## 11. Mongoose Query Methods

| Method | Mô tả | SQL tương đương |
|--------|-------|-----------------|
| `Model.find({})` | Lấy tất cả | `SELECT * FROM table` |
| `Model.find({type: "laptop"})` | Lọc theo điều kiện | `SELECT * WHERE type='laptop'` |
| `Model.findById(id)` | Tìm theo _id | `SELECT * WHERE id=id` |
| `Model.findOne({...})` | Tìm document đầu tiên khớp | `SELECT * WHERE... LIMIT 1` |
| `Model.create({...})` | Tạo mới | `INSERT INTO...` |
| `Model.deleteMany({})` | Xóa nhiều | `DELETE FROM...` |

---

## 12. Ví dụ gọi API từ Frontend

```javascript
// Dùng axios trong Frontend (React)
import axios from "axios";
import sysVar from "../../systemVariable";  // URL: "https://t-mart-ebon.vercel.app"

// Lấy tất cả sản phẩm
const response = await axios.get(`${sysVar.API}/api/product/list`);
const products = response.data;  // Mảng sản phẩm

// Tìm kiếm
const searchResult = await axios.get(`${sysVar.API}/api/product/search/macbook`);

// Lấy chi tiết
const detail = await axios.get(`${sysVar.API}/api/product/660a1b2c...`);
```
