# Sổ luồng Hạ tầng & triển khai

## Trạng thái hiện tại
- Site chạy trên Hostinger (Node.js app), tự deploy mỗi lần push `main`.
- Site thật (02/12) vẫn trả `noindex, nofollow`: biến `SITE_STAGE` trên Hostinger chưa phải `production`.
- DNS và email của tên miền nằm ở Hostinger (nameserver `dns-parking.com`, MX `mx1.hostinger.com`).
- Link Amazon/iHerb trên site thật chưa có mã affiliate: chưa đặt `AMAZON_TAG`, `IHERB_RCODE`.
- Đã chuẩn bị chuyển sang Hawk Host: `.github/workflows/deploy-hawkhost.yml` (chỉ chạy khi có biến `HAWKHOST_HOST`), hướng dẫn trong README.
- Thư viện tự cập nhật bản vá mỗi thứ Hai 09:00 UTC (16:00 Việt Nam) bằng `.github/workflows/security-patch.yml`: build, thử 6 trang, rồi mới push. Bản đang dùng xem `package-lock.json`.
- Repo GitHub `thanhnhaclaude/nha-guruhealthline` đang để công khai (public).
- Thư mục dự án trên máy: `D:\claude-hoa\guruhealthline`.

## Quyết định đã chốt
- Không xuất tĩnh (`output: export`): site có API route thanh toán, redirect và header SEO. Hawk Host chạy bản `standalone`, build trên GitHub Actions (Linux).
- Lịch sử Git trước 02/12/2026 đã xóa theo yêu cầu chủ shop. Luật "không bao giờ `push --force`" trong CLAUDE.md vẫn giữ cho mọi lần sau.
- `package.json` dùng khoảng `^` để workflow tự vá trong cùng bản lớn; bản chính xác khóa trong `package-lock.json`. Lên bản lớn (major) thì làm tay. Không chỉ dựa vào `npm audit`: Hostinger báo lỗ hổng sớm hơn npm vài ngày.

## Việc cần làm tiếp
- Khi GitHub gửi email "Security patch" chạy lỗi: vá tay (lỗ hổng đòi bản lớn, hoặc build hay thử trang hỏng sau khi cập nhật).
- Repo công khai nên GitHub tắt lịch chạy nếu 60 ngày repo không có hoạt động; khi đó bật lại trong tab Actions.
- Chuyển Hawk Host: làm 6 bước trong README, mục "Deploy lên Hawk Host".
- Trước khi hủy Hostinger: dời DNS (nameserver hoặc bản ghi) và hộp thư sang nơi khác, nếu không tên miền và email ngừng chạy.
- Rời Hostinger thì đặt `SMTP_HOST`: mặc định trong `lib/shop/config.js` là `smtp.hostinger.com`.
- Khi luồng Nội dung và SEO báo xong checklist: đặt `SITE_STAGE=production`, deploy lại, kiểm tra `robots.txt` có dòng Sitemap.
- Đặt `AMAZON_TAG`, `IHERB_RCODE` sau khi luồng Cửa hàng có mã.
- Thêm header `Strict-Transport-Security` trong `next.config.mjs`.
- (đề xuất 30/10, từ luồng SEO) Thêm workflow `site-health.yml` và `build-check.yml`.

## Nhật ký
- 2026-12-03 — Thêm workflow vá lỗ hổng hàng tuần; cập nhật `nodemailer` 10.6.3 (GHSA-w5r8-mmxv-957g), `next` 16.5.0, `react` 19.3.1, `stripe` 23.2.0, `mysql2` 3.26.1
- 2026-12-02 — Gộp lịch sử Git thành 1 commit theo quyết định của chủ shop (một lần `push --force` có đồng ý)
- 2026-12-02 — Tạo luồng Hạ tầng; rà soát toàn dự án, `.gitignore` chặn mọi file `.env*` trừ `.env.example`
- 2026-12-01 — Thêm deploy Hawk Host qua GitHub Actions; vá `mysql2` và `next`
