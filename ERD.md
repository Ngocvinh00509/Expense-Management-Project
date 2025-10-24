# ERD — QUANLITHUCHI

Dưới đây là sơ đồ ER (Mermaid) mô tả cấu trúc bảng SQLite được định nghĩa trong `Database.java` cùng các chú giải.

```mermaid
erDiagram
    THUCHI {
        INTEGER maKhoan PK "Primary key, AUTOINCREMENT"
        TEXT tenKhoan
        INTEGER loaiKhoan "0 = thu, 1 = chi"
    }

    GIAODICH {
        INTEGER maGd PK "Primary key, AUTOINCREMENT"
        TEXT moTaGd
        DATE ngayGd
        INTEGER soTien
        TEXT ghiChu
        INTEGER maKhoan FK "references THUCHI(maKhoan)"
    }

    THUCHI ||--o{ GIAODICH : "has"
```

## Giải thích bảng

- THUCHI
  - `maKhoan` (INTEGER, PK, AUTOINCREMENT): mã loại khoản (mã danh mục thu/chi).
  - `tenKhoan` (TEXT): tên khoản (ví dụ Lương, Mua sắm,...).
  - `loaiKhoan` (INTEGER): phân loại 0 = thu (income), 1 = chi (expense).

- GIAODICH
  - `maGd` (INTEGER, PK, AUTOINCREMENT): mã giao dịch.
  - `moTaGd` (TEXT): mô tả giao dịch.
  - `ngayGd` (DATE): ngày giao dịch (lưu dạng text/ISO nếu dùng SQLite).
  - `soTien` (INTEGER): số tiền (đơn vị nhỏ nhất mà bạn chọn).
  - `ghiChu` (TEXT): ghi chú kèm theo giao dịch.
  - `maKhoan` (INTEGER, FK): khoá ngoại tham chiếu `THUCHI(maKhoan)` — mỗi giao dịch thuộc về 1 khoản.

## Quan hệ
- THUCHI (1) — (N) GIAODICH: Một khoản (danh mục) có thể có nhiều giao dịch; một giao dịch thuộc đúng một khoản.

## DDL (dựa trên `Database.java`)

CREATE TABLE THUCHI(
  maKhoan integer PRIMARY KEY AUTOINCREMENT,
  tenKhoan text,
  loaiKhoan integer
);

CREATE TABLE GIAODICH(
  maGd integer PRIMARY KEY AUTOINCREMENT,
  moTaGd text,
  ngayGd date,
  soTien integer,
  ghiChu text,
  maKhoan integer REFERENCES thuchi(maKhoan)
);

## Ghi chú & đề xuất cải tiến

- `ngayGd` nên lưu theo định dạng ISO ("YYYY-MM-DD") hoặc lưu timestamp (INTEGER) để dễ sắp xếp và truy vấn khoảng thời gian.
- Nên thêm ràng buộc ON DELETE (ví dụ `ON DELETE SET NULL` hoặc `ON DELETE CASCADE`) tuỳ mong muốn khi xóa khoản:
  - Nếu muốn giữ lịch sử giao dịch khi xóa khoản: `ON DELETE SET NULL` và cho `maKhoan` nullable.
  - Nếu muốn xóa tất cả giao dịch khi xóa khoản: `ON DELETE CASCADE`.
- Thêm bảng `TaiKhoan` (users/accounts) nếu muốn mỗi người dùng có dữ liệu riêng. Trong `Database.java` có dòng đã comment:
  ```sql
  CREATE TABLE taiKhoan(tenTaiKhoan text primary key, matKhau text)
  ```
  Bạn có thể bật lại và liên kết giao dịch với `tenTaiKhoan` (FK) hoặc thêm `userId` vào `GIAODICH`.
- Tạo chỉ mục (INDEX) trên `GIAODICH(ngayGd)` và `GIAODICH(maKhoan)` để tăng tốc truy vấn lọc theo ngày hoặc khoản.
- `soTien` lưu integer: cân nhắc lưu kiểu INTEGER (đơn vị đồng) hoặc lưu số nguyên số tiền tính theo xu để tránh lỗi dấu phẩy động.

## Mở rộng ERD (gợi ý)
Nếu mở rộng tính năng (đa người dùng, nhiều ví, thẻ, lịch định kỳ...), bạn có thể thêm:
- Bảng `USER(id, username, passwordHash, email)`
- Bảng `WALLET(id, userId, name, balance)`
- Bảng `CATEGORY(id, userId, name, type)` (thay `THUCHI` thành category có liên hệ user)

---

File này đã được tạo ở dự án: `ERD.md`. Mở file trong VS Code hoặc render phần Mermaid để xem sơ đồ trực quan.