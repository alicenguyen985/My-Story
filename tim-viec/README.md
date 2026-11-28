# Văn phòng tìm việc cá nhân

Sáu nhân sự ảo giúp chủ tìm việc, chỉnh CV, nộp đơn và theo dõi tài chính.
Định nghĩa từng người nằm trong `.claude/agents/`.

| # | Vai trò | Agent | Làm gì |
|---|---|---|---|
| 1 | Người dò việc | `do-tim-viec` | Kiểm tra các trang tuyển dụng bằng tài khoản bạn đã đăng nhập, gom tin mới và tin nhắn nhà tuyển dụng |
| 2 | Cố vấn việc làm & CV | `co-van-cv` | Chấm độ phù hợp, báo cáo việc nên apply, chỉnh CV và thư xin việc theo từng vị trí |
| 3 | Người tiếp nhận (trưởng nhóm) | `tiep-nhan-viec` | Nhận việc bạn duyệt, phân công cho 2 chuyên viên ứng tuyển, theo dõi và báo cáo tiến độ cho bạn |
| 4 | Chuyên viên ứng tuyển A | `ung-tuyen-quoc-te` | Nộp đơn trên LinkedIn và trang quốc tế (tiếng Anh) |
| 5 | Chuyên viên ứng tuyển B | `ung-tuyen-trong-nuoc` | Nộp đơn trên TopCV, ITviec, VietnamWorks, email, Google Form |
| 6 | Kế toán cá nhân | `ke-toan-ca-nhan` | Đọc các Google Sheet tài chính của bạn, báo tình hình thu chi và số tháng trang trải được |

## Xem văn phòng hoạt động

Mở `tim-viec/van-phong-tim-viec.html` trong trình duyệt: sáu nhân viên đi lại, dò việc, chấm điểm,
đặt đề xuất lên Bàn của bạn, chỉnh CV, nộp đơn, họp tiến độ lúc 9:00. Tin việc trên trang là ví dụ minh họa.

## Luồng làm việc

```
/tim-viec ──► Người dò việc ──► Cố vấn CV chấm điểm ──► Báo cáo "việc nên apply"
                                                              │
                                                bạn chọn: /duyet-viec VL-012 VL-015
                                                              │
                     Người tiếp nhận ──► (Cố vấn chỉnh CV) ──► Phiếu giao nộp
                                                              │
                                  Ứng tuyển A (quốc tế)  +  Ứng tuyển B (trong nước)
                                                              │
                                            Sheet "Theo dõi việc làm" cập nhật "Đã nộp"
                                                              │
                          /tien-do ──► Người tiếp nhận báo cáo tiến độ cho bạn

/tai-chinh-ca-nhan ──► Kế toán cá nhân đọc các Sheet ──► báo cáo tài chính
```

## Dữ liệu ở đâu — và vì sao không ở repo

Repo `My-Story` đang **công khai**: ai cũng đọc được. Vì vậy CV, thông tin cá nhân, link Sheet,
số liệu tài chính và danh sách việc đã nộp **không lưu trong repo**. Tất cả nằm trong Google Drive của bạn:

```
Google Drive / Văn phòng tìm việc/
  Cấu hình              (Google Doc — mẫu: tim-viec/mau/cau-hinh.md)
  Hồ sơ cá nhân         (Google Doc — mẫu: tim-viec/mau/ho-so-ca-nhan.md)
  CV gốc                (PDF hoặc Google Doc)
  CV theo vị trí/       (các bản CV đã chỉnh)
  Thư nháp/             (email ứng tuyển chờ bạn gửi)
  Hồ sơ đã nộp/         (mỗi đơn đã nộp một bản lưu: link, JD nguyên văn, lương, công ty — mẫu: tim-viec/mau/ban-luu-don.md)
  Theo dõi việc làm     (Google Sheet — mẫu: tim-viec/mau/bang-theo-doi.md)
```

## Về tài khoản các trang tuyển dụng

- **Không gửi mật khẩu** cho văn phòng — không qua chat, không qua file.
- Cách dùng tài khoản của bạn: bạn đăng nhập sẵn các trang trong trình duyệt, rồi chạy văn phòng từ
  ứng dụng Claude trên máy tính với Claude in Chrome (hoặc trình duyệt trong ứng dụng). Nhân viên làm
  trong phiên đăng nhập đó. Gặp OTP, CAPTCHA, đăng nhập lại → họ dừng để bạn tự xử lý.
- Phiên Claude Code chạy trên cloud không có trình duyệt của bạn: lúc đó văn phòng chỉ đọc được tin
  công khai và chuẩn bị sẵn hồ sơ (`Sẵn sàng nộp — chờ trình duyệt`), chưa nộp được.
- Một số trang (LinkedIn chẳng hạn) cấm công cụ tự động trong điều khoản và có thể hạn chế tài khoản.
  Văn phòng đi chậm, nộp tối đa 10 đơn mỗi lượt, nhưng rủi ro này vẫn còn — bạn cân nhắc.

## Lệnh nhanh

- `/tim-viec` — dò việc mới, báo cáo việc nên apply, nhắc hạn và lịch phỏng vấn.
- `/duyet-viec VL-012 VL-015` — duyệt việc; văn phòng chuẩn bị hồ sơ và nộp đơn.
- `/tra-cuu <công ty hoặc vị trí>` — khi có email đậu/mời phỏng vấn: tra ra vị trí, JD, lương, công ty của đơn đã nộp.
- `/tien-do` — người tiếp nhận báo cáo: ai đang làm gì, đã nộp gì, vướng gì, hạn và lịch phỏng vấn.
- `/tai-chinh-ca-nhan [câu hỏi]` — tình hình tài chính từ các Sheet của bạn.

## Ranh giới an toàn

- Chỉ nộp đơn cho mã bạn đã duyệt bằng `/duyet-viec`.
- Không bịa kinh nghiệm, bằng cấp hay số liệu trong CV.
- Không trả phí, không gửi CCCD/số tài khoản; tin đòi những thứ đó bị gắn cờ nghi lừa đảo.
- Kế toán chỉ đọc Sheet, không sửa.
