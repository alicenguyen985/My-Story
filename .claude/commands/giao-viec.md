---
description: Giao một yêu cầu cho văn phòng ảo — điều phối tự phân công cho đúng người
argument-hint: <mô tả công việc>
---

Chủ doanh nghiệp giao việc: $ARGUMENTS

1. Gọi `dieu-phoi` để lập Phiếu điều phối cho yêu cầu trên.
2. Nếu phiếu có câu hỏi bắt buộc phải hỏi chủ doanh nghiệp, dừng lại và hỏi.
3. Nếu phiếu ghi "Cần giám đốc xem xét: có", gọi `giam-doc` trước. Nếu giám đốc ghi
   "Cần chủ doanh nghiệp xác nhận: có", trình bày ý kiến và chờ chủ doanh nghiệp đồng ý rồi mới làm tiếp.
4. Thực hiện từng bước trong phiếu: các việc cùng bước gọi song song; kết quả bước trước làm đầu vào bước sau.
5. Cuối cùng gọi `quan-ly-du-an` cập nhật `van-phong/du-an/bang-cong-viec.md`, và `ke-toan` nếu có phát sinh tiền.
6. Báo lại: ai đã làm gì, file nào được tạo/sửa, việc gì còn chờ duyệt.
