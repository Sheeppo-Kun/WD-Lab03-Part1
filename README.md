# Ảnh Thiên Nhiên — Nature Archive (WDLab03 Part 1)

## Ý tưởng
Cá nhân hóa ứng dụng mẫu **PhotoNest** thành **Ảnh Thiên Nhiên**, một thư viện lưu giữ ảnh thiên nhiên. Đối tượng sử dụng là người thích sưu tầm hình phong cảnh và muốn sắp xếp ảnh theo chủ đề.

## Cấu trúc
- `index.html` — trang thư viện, bộ lọc CSS, modal xem ảnh bằng `:target`, bộ sưu tập và form.
- `styles.css` — theme, Grid/Flexbox, card, modal và responsive media queries.
- `form-result.html` — trang xác nhận tĩnh.
- `assets/` — 12 hình SVG phong cảnh tự tạo, hoạt động offline.

## Mở ứng dụng
Mở `index.html` trực tiếp trong trình duyệt hoặc chạy PHP server trong thư mục này:

```bash
php -S localhost:8000
```
Sau đó truy cập `http://localhost:8000`.

## Chức năng và giới hạn
- Lọc chủ đề bằng radio và CSS `:checked`.
- Mở ảnh lớn bằng fragment và CSS `:target`.
- Tải SVG cục bộ.
- Form có label, name, required, select, radio, textarea và chuyển tới trang xác nhận.