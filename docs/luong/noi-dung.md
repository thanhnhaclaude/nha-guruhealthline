# Sổ luồng Nội dung

## Trạng thái hiện tại
- 145 trang nội dung: 36 hướng dẫn và so sánh, 50 thành phần, 49 chủ đề, 10 bài articles; thêm 22 sản phẩm, 9 trang tĩnh.
- `npm run check:seo` (02/12): 0 lỗi, 0 cảnh báo.
- 2 review trong `content/reviews/` đều là bản mẫu (`example: true`), đang hiện trên site thật vì site chưa ở `production`.

## Quyết định đã chốt
- Bài mới làm theo khung frontmatter trong README (seoTitle, description, primaryKeyword, answer, products).

## Việc cần làm tiếp
- [từ rà soát 02/12] Thay "GuruHealthline Editorial Team" trong `lib/authors.js` bằng tác giả thật có chuyên môn. Đây là điều kiện để chuyển `production`.
- [từ rà soát 02/12] Viết review thật thay 2 bản mẫu, hoặc bỏ mục Reviews khỏi menu khi lên `production` (lúc đó trang Reviews trống).
- [từ rà soát 02/12] Kiểm tra hộp thư `editor@guruhealthline.com` có nhận được thư không; địa chỉ này hiện trên site và trong email đơn hàng.
- [từ rà soát 02/12] `lib/content.js` đọc lại toàn bộ file Markdown ở mỗi lượt xem `/shop/` và `/search`. Nên nhớ kết quả trong `readDir`.
- (đề xuất 30/10) Soát lại các bài so với thuốc (`berberine-vs-ozempic`, `berberine-vs-metformin`): mọi khẳng định có nguồn.

## Nhật ký
- 2026-12-02 — Rà soát toàn dự án; xóa `getPostsByCategory` không nơi nào dùng
- 2026-10-30 — Tạo sổ luồng từ CLAUDE.md và lịch sử commit
