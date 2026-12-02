# Sổ luồng Cửa hàng & đối tác

## Trạng thái hiện tại
- Cửa hàng dropship: shop, giỏ, Stripe Checkout + PayPal, đơn MySQL, admin, Supliful qua Shopify.
- 22 sản phẩm Supliful thay listing mẫu.
- Site thật (02/12) chưa bán được: chưa có database, khóa Stripe, khóa PayPal, nên giỏ hàng báo "Checkout is not open yet". Cả 22 sản phẩm chưa có `shopifyVariantId`.

## Quyết định đã chốt
- (chưa có)

## Việc cần làm tiếp
- Mở bán: tạo MySQL, điền khóa Stripe và PayPal bản test, chạy thử một đơn, rồi mới đổi sang khóa live. Điền `shopifyVariantId` ở `/admin/products/`.
- Lấy mã Amazon Associates và iHerb, rồi báo luồng Hạ tầng đặt `AMAZON_TAG`, `IHERB_RCODE`. Hiện link affiliate không có mã.
- [từ rà soát 02/12] Webhook Stripe: nếu bước sau thanh toán lỗi giữa chừng, lần Stripe gửi lại không chạy nữa. Đơn "paid" nhưng không gửi Supliful, không email (`app/api/webhooks/stripe/route.js:30`).
- [từ rà soát 02/12] Chưa có test cho `priceCart` và `markPaid` (tính tiền, chống ghi nhận hai lần).
- [từ rà soát 02/12] Trang sản phẩm khai "InStock" trong dữ liệu Product khi checkout chưa mở (`app/shop/[slug]/page.js`).
- [từ rà soát 02/12] Khóa đăng nhập admin dùng chung một bộ đếm: ai gõ sai 5 lần mỗi phút là chủ shop cũng bị khóa (`app/admin/actions.js`).
- [từ rà soát 02/12] Nhập giá `0` ở `/admin/products/` làm sản phẩm miễn phí; nhập sai variant ID thì không báo lỗi.
- (đề xuất 30/10) Link affiliate đi qua route `/go/<id>` (302, noindex, chặn trong robots, sự kiện GA4).

## Nhật ký
- 2026-12-02 — Rà soát toàn dự án: PayPal đang chờ hoặc lệch tiền giờ email cho chủ shop; chặn gửi Supliful hai lần
- 2026-10-30 — Tạo sổ luồng từ CLAUDE.md và lịch sử commit
