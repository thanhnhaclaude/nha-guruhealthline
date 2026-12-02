# Sổ luồng Công cụ & giao diện

## Trạng thái hiện tại
- 17 công cụ, quiz, trang chủ 50 thành phần, top picks theo mục tiêu.
- `app/globals.css` đã bỏ CSS của giao diện cũ (02/12): 61 KB xuống 53 KB.

## Quyết định đã chốt
- Mỗi trang công cụ nhắm đúng một từ khóa chính.

## Việc cần làm tiếp
- [từ rà soát 02/12] `components/shop/ShopLinks.js` ghi cứng "$50", trong khi ngưỡng miễn phí vận chuyển chỉnh bằng `FREE_SHIPPING_FROM_USD`.
- [từ rà soát 02/12] Chưa rà soát `app/page.js`, Header, Footer và 10 công cụ (Quiz, StackBuilder, LabelDecoder...).

## Nhật ký
- 2026-12-02 — Xóa 77 đoạn CSS và 6 biến màu không còn nơi dùng, xóa `DRUG_SUPPLEMENTS` thừa trong `lib/tooldata.js`
- 2026-10-30 — Tạo sổ luồng từ CLAUDE.md và lịch sử commit
