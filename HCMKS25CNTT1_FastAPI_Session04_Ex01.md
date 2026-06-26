# Phân Tích Lỗi: API Lấy Chi Tiết Sản Phẩm

---

## 1. Phân Tích Lỗi

### 1.1 Vì sao gọi `GET /products/1` trả về 404 Not Found?

Khi client gửi request `GET /products/1`, FastAPI sẽ so khớp URL này với danh sách các route đã đăng ký. Trong code hiện tại, route được khai báo là:

```python
@app.get("/products/product_id")
```

FastAPI hiểu đây là một **đường dẫn cố định (literal string)**, tức là chỉ khớp đúng với URL `/products/product_id` — không phải `/products/1`, `/products/2`, hay bất kỳ số nào khác.

Vì không có route nào khớp với `/products/1`, FastAPI trả về **404 Not Found**.

---

### 1.2 Dòng code nào đang khai báo sai Path Parameter?

Dòng khai báo route bị sai:

```python
@app.get("/products/product_id")   #  SAI
```

Đây là dòng gây ra toàn bộ vấn đề. Tên biến `product_id` được viết trực tiếp vào URL mà **không có dấu ngoặc nhọn `{}`**, nên FastAPI không nhận ra đây là một biến động.

---

### 1.3 Vì sao `/products/product_id` không phải là Path Parameter?

Trong FastAPI (và các framework REST nói chung), **Path Parameter** phải được bao trong dấu `{}`. Ví dụ:

| Khai báo | Ý nghĩa |
|---|---|
| `/products/product_id` | Đường dẫn **cố định**, chỉ khớp đúng chuỗi `/products/product_id` |
| `/products/{product_id}` | **Path Parameter**, khớp với mọi giá trị ở vị trí đó, ví dụ `/products/1`, `/products/99` |

Khi không có `{}`, FastAPI coi `product_id` là một phần cố định của URL, không phải biến. Hàm handler có nhận tham số `product_id: int`, nhưng do route không truyền giá trị nào vào, FastAPI sẽ tìm `product_id` ở query string — và vì không có, nó cũng báo lỗi validation hoặc 404 tùy phiên bản.

---

### 1.4 Endpoint đúng cần sửa thành gì?

```python
@app.get("/products/{product_id}")   # ✅ ĐÚNG
```

Tên biến trong `{}` phải **khớp chính xác** với tên tham số trong hàm (`product_id`). FastAPI sẽ tự động:
- Trích xuất giá trị từ URL.
- Chuyển đổi kiểu dữ liệu theo type hint (`int`).
- Báo lỗi validation nếu giá trị không hợp lệ (ví dụ `/products/abc`).

---

## 2. Source Code Sau Khi Sửa

```python
from fastapi import FastAPI

app = FastAPI()

products = [
    {"id": 1, "name": "Laptop Dell", "price": 15000000},
    {"id": 2, "name": "Chuột Logitech", "price": 350000},
    {"id": 3, "name": "Bàn phím cơ", "price": 1200000}
]

@app.get("/products/{product_id}")          # ✅ Sửa: thêm {} để khai báo Path Parameter
def get_product_detail(product_id: int):    # FastAPI tự map {product_id} → tham số này
    for product in products:
        if product["id"] == product_id:
            return product
    return {
        "message": f"Không tìm thấy sản phẩm với id = {product_id}"
    }
```

**Thay đổi duy nhất:** `/products/product_id` → `/products/{product_id}`

---

## 3. Giải Thích Cơ Chế Hoạt Động

```
Client gửi:   GET /products/1
                        │
FastAPI match route:  /products/{product_id}
                        │
FastAPI trích xuất:   product_id = "1"
                        │
Chuyển đổi type:      product_id = 1  (int)
                        │
Gọi hàm:              get_product_detail(product_id=1)
                        │
Trả về:               {"id": 1, "name": "Laptop Dell", "price": 15000000}
```

---

## 4. Kết Quả Test Case

| URL | Kết Quả Mong Muốn | Sau Khi Sửa |
|---|---|---|
| `GET /products/1` | Trả về Laptop Dell | ✅ `{"id": 1, "name": "Laptop Dell", "price": 15000000}` |
| `GET /products/2` | Trả về Chuột Logitech | ✅ `{"id": 2, "name": "Chuột Logitech", "price": 350000}` |
| `GET /products/10` | Thông báo không tìm thấy | ✅ `{"message": "Không tìm thấy sản phẩm với id = 10"}` |
| `GET /products/abc` | FastAPI báo lỗi validate | ✅ `422 Unprocessable Entity` (FastAPI tự xử lý) |

---

## 5. Tóm Tắt Bài Học

> **Path Parameter** trong FastAPI **bắt buộc** phải được khai báo trong dấu `{}` ở decorator route, và tên biến trong `{}` phải **khớp chính xác** với tên tham số trong hàm handler.

| ❌ Sai | ✅ Đúng |
|---|---|
| `@app.get("/products/product_id")` | `@app.get("/products/{product_id}")` |
| Chỉ khớp chuỗi cố định `/products/product_id` | Khớp động: `/products/1`, `/products/2`, ... |
| Luôn trả về 404 khi gọi `/products/1` | Trả về đúng sản phẩm theo ID |
