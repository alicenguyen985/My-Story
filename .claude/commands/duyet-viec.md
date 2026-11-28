---
description: Duyệt việc để văn phòng chuẩn bị hồ sơ và nộp đơn ứng tuyển
argument-hint: <mã việc, ví dụ VL-012 VL-015>
---

Chủ duyệt các việc sau để ứng tuyển: $ARGUMENTS

Danh sách mã này là sự đồng ý của chủ cho việc nộp đơn, chỉ áp dụng cho đúng các mã đã ghi.

1. Gọi `tiep-nhan-viec` với danh sách mã: kiểm tra tin, lập Gói hồ sơ và Phiếu giao nộp.
2. Mã nào cần CV theo vị trí mà chưa có → gọi `co-van-cv` chỉnh CV (các mã độc lập chạy song song),
   rồi chuyển kết quả lại cho `tiep-nhan-viec` hoàn tất phiếu.
3. Phiếu có câu hỏi chủ chưa trả lời → hỏi chủ một lần, gom tất cả câu hỏi lại.
4. Gọi song song `ung-tuyen-quoc-te` và `ung-tuyen-trong-nuoc`, mỗi người nhận phần phiếu của mình.
5. Chuyển kết quả của hai chuyên viên về `tiep-nhan-viec` để cập nhật Sheet và lập Báo cáo tiến độ.
6. Gửi chủ Báo cáo tiến độ đó: đã nộp, thư nháp chờ chủ gửi, chưa nộp được và lý do, việc cần chủ làm.
