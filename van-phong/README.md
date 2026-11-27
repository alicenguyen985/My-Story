# Văn phòng ảo Stranor Lab

Đội ngũ 9 nhân sự ảo (subagent Claude Code) giúp chủ doanh nghiệp điều hành Stranor Lab.
Định nghĩa từng người nằm trong `.claude/agents/`, quy trình chung trong `CLAUDE.md` ở gốc repo.

## Nhân sự

| # | Chức vụ | Agent | Việc chính |
|---|---|---|---|
| 1 | Giám đốc | `giam-doc` | Chiến lược, ưu tiên, ý kiến phê duyệt |
| 2 | Điều phối viên | `dieu-phoi` | Nhận yêu cầu, lập phiếu phân công |
| 3 | Quản lý dự án | `quan-ly-du-an` | Kế hoạch, deadline, bảng công việc, giao ban |
| 4 | Kế toán | `ke-toan` | Sổ thu chi, ngân sách, báo giá, báo cáo tài chính |
| 5 | NV Nội dung | `nv-noi-dung` | Tin tuyển dụng, blog, email, câu chữ website |
| 6 | NV Marketing & SEO | `nv-marketing` | Mạng xã hội, SEO, chiến dịch |
| 7 | NV Kinh doanh | `nv-kinh-doanh` | Tìm khách doanh nghiệp, chào hàng, pipeline |
| 8 | NV Tuyển dụng & CSKH | `nv-tuyen-dung` | Sàng lọc ứng viên, FAQ, trả lời khách |
| 9 | NV Kỹ thuật | `nv-ky-thuat` | Sửa website, đăng tin lên `content/jobs/`, CMS |

## Xem văn phòng hoạt động

Mở `van-phong/van-phong-ao.html` trong trình duyệt (hoặc `/van-phong/van-phong-ao.html` trên website):
chín nhân viên đi lại, lấy yêu cầu ở hộp thư, xin giám đốc duyệt, làm việc tại bàn, nộp kết quả,
họp giao ban lúc 9:00 và ra về lúc 17:30. Có thể giao việc mới ngay trên trang.

## Cách dùng

Mở Claude Code trong repo này rồi:

- **Giao việc tự nhiên:** "Viết tin tuyển dụng Senior UI Designer cho công ty X, lương 3–4k USD"
  → thư ký tự chuyển cho `nv-noi-dung`, rồi `nv-ky-thuat` đăng lên web nếu bạn muốn.
- **Gọi đích danh:** "Nhờ kế toán ghi khoản chi 450.000đ tiền hosting hôm nay."
- **Lệnh nhanh:**
  - `/giao-ban` — họp giao ban đầu ngày
  - `/giao-viec <yêu cầu>` — giao việc lớn, điều phối tự chia
  - `/bao-cao-tuan` — báo cáo tuần
  - `/tai-chinh <nội dung>` — ghi thu chi / xem tài chính

## Thư mục

- `du-an/` — bảng công việc, pipeline kinh doanh, kế hoạch từng dự án
- `ke-toan/` — sổ thu chi (CSV, mở bằng Excel/Google Sheets được), ngân sách
- `quyet-dinh/` — nhật ký quyết định
- `bao-cao/` — biên bản giao ban, báo cáo tuần, báo cáo tài chính
- `ban-nhap/` — bản nháp chờ bạn duyệt (email, bài đăng, tin tuyển dụng)

## Giới hạn cần biết

- Nhân viên ảo **soạn sẵn** chứ không tự gửi email, đăng mạng xã hội hay chi tiền thật.
- Mọi khoản chi > 5.000.000 ₫, thay đổi giá, cam kết với đối tác đều cần bạn xác nhận.
- Sổ kế toán là sổ quản trị nội bộ; báo cáo thuế chính thức cần kế toán có chứng chỉ rà soát.
