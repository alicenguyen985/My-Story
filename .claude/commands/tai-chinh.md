---
description: Ghi thu/chi hoặc xem tình hình tài chính (giao cho kế toán)
argument-hint: <ví dụ: "chi 450000 hosting tháng 12" hoặc "báo cáo tháng này">
---

Yêu cầu tài chính từ chủ doanh nghiệp: $ARGUMENTS

Gọi `ke-toan` xử lý:
- Nếu là khoản thu/chi: ghi vào `van-phong/ke-toan/so-thu-chi.csv` (hỏi lại nếu thiếu số tiền, ngày hoặc nội dung),
  rồi báo số dư tháng và mức dùng ngân sách của danh mục đó.
- Nếu là yêu cầu báo cáo: tính từ sổ bằng script, lập báo cáo vào `van-phong/bao-cao/`.
- Nếu khoản chi làm một danh mục vượt ngân sách hoặc lớn hơn 5.000.000 ₫: gọi thêm `giam-doc` cho ý kiến
  và nhắc chủ doanh nghiệp xác nhận.

Báo lại ngắn gọn bằng tiếng Việt, tiền định dạng `1.250.000 ₫`.
