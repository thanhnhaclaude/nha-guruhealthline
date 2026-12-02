# Sổ luồng Hạ tầng & triển khai

## Trạng thái hiện tại
- Site chạy trên Hostinger (Node.js app), tự deploy mỗi lần push `main`.
- Site thật (02/12) vẫn trả `noindex, nofollow`: biến `SITE_STAGE` trên Hostinger chưa phải `production`.
- DNS và email của tên miền nằm ở Hostinger (nameserver `dns-parking.com`, MX `mx1.hostinger.com`).
- Link Amazon/iHerb trên site thật chưa có mã affiliate: chưa đặt `AMAZON_TAG`, `IHERB_RCODE`.
- Đã chuẩn bị chuyển sang Hawk Host: `.github/workflows/deploy-hawkhost.yml` (chỉ chạy khi có biến `HAWKHOST_HOST`), hướng dẫn trong README.
- Phụ thuộc đã vá: `next` 16.4.6, `mysql2` 3.26.0 (`npm audit` = 0 lỗ hổng, 01/12).
- Thư mục dự án trên máy: `D:\claude-hoa\guruhealthline`.

## Quyết định đã chốt
- Không xuất tĩnh (`output: export`): site có API route thanh toán, redirect và header SEO. Hawk Host chạy bản `standalone`, build trên GitHub Actions (Linux).
- Lịch sử Git trước 02/12/2026 đã xóa theo yêu cầu chủ shop. Luật "không bao giờ `push --force`" trong CLAUDE.md vẫn giữ cho mọi lần sau.

## Việc cần làm tiếp
- Chuyển Hawk Host: làm 6 bước trong README, mục "Deploy lên Hawk Host".
- Trước khi hủy Hostinger: dời DNS (nameserver hoặc bản ghi) và hộp thư sang nơi khác, nếu không tên miền và email ngừng chạy.
- Rời Hostinger thì đặt `SMTP_HOST`: mặc định trong `lib/shop/config.js` là `smtp.hostinger.com`.
- Khi luồng Nội dung và SEO báo xong checklist: đặt `SITE_STAGE=production`, deploy lại, kiểm tra `robots.txt` có dòng Sitemap.
- Đặt `AMAZON_TAG`, `IHERB_RCODE` sau khi luồng Cửa hàng có mã.
- Thêm header `Strict-Transport-Security` trong `next.config.mjs`.
- (đề xuất 30/10, từ luồng SEO) Thêm workflow `site-health.yml` và `build-check.yml`.

## Nhật ký
- 2026-12-02 — Gộp lịch sử Git thành 1 commit theo quyết định của chủ shop (một lần `push --force` có đồng ý)
- 2026-12-02 — Tạo luồng Hạ tầng; rà soát toàn dự án, `.gitignore` chặn mọi file `.env*` trừ `.env.example`
- 2026-12-01 — Thêm deploy Hawk Host qua GitHub Actions; vá `mysql2` và `next`
