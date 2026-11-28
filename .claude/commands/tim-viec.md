---
description: Văn phòng tìm việc - dò việc mới trên các trang và báo cáo việc nên apply
argument-hint: [ghi chú thêm, ví dụ "chỉ remote"]
---

Chạy một lượt tìm việc cho chủ. Ghi chú thêm: $ARGUMENTS

1. Gọi `do-tim-viec`: kiểm tra các trang trong tài liệu `Cấu hình`, ghi tin mới vào Sheet `Theo dõi việc làm`,
   báo tin nhắn/lời mời phỏng vấn.
2. Gọi `co-van-cv`: chấm điểm các tin `Mới tìm thấy`, lập Báo cáo đề xuất.
3. Gọi `tiep-nhan-viec` (chỉ phần theo dõi): việc sắp hết hạn, hồ sơ đã nộp chưa phản hồi, lịch phỏng vấn.
4. Báo lại chủ bằng tiếng Việt theo thứ tự:
   - Tin nhắn / lời mời phỏng vấn mới (nếu có).
   - Bảng việc nên apply (mã, vị trí, công ty, điểm, vì sao hợp, hạn).
   - Việc cần chủ làm: duyệt mã nào (`/duyet-viec VL-...`), câu hỏi cần trả lời, trang cần đăng nhập lại.
