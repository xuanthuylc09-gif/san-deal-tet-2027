# Săn Deal Tết 2027

Landing page trưng bày 100 sản phẩm Tết bán chạy, hoa hồng cao trên Shopee.

- Dữ liệu cập nhật: 22/12/2026
- Nút "Mua ngay" hiện tạm mở link Shopee gốc; sẽ thay bằng link Shopee Affiliate khi có.
- Deploy: Vercel (static site, không cần build command, output là thư mục gốc).

## Cập nhật link affiliate

Mỗi sản phẩm có trường `affiliate_url` riêng trong `index.html`. Điền link affiliate vào trường đó, nút "Mua ngay" sẽ tự ưu tiên link affiliate; để trống thì mở link Shopee gốc.
