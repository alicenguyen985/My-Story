# Văn phòng ảo Stranor Lab

Repo này là website **Stranor Lab** — sàn việc làm remote cho vị trí sáng tạo & công nghệ
(designer, marketer, AI specialist). Trang chính: `index.html`, nội dung CMS: `content/`,
cấu hình Decap CMS: `admin/config.yml`.

Bên cạnh website là một **văn phòng ảo** gồm 9 nhân sự (subagent trong `.claude/agents/`)
giúp chủ doanh nghiệp điều hành công việc hằng ngày. Hồ sơ văn phòng nằm trong `van-phong/`.

## Sơ đồ tổ chức

```
                    Chủ doanh nghiệp (người dùng)
                               │
                        Giám đốc  (giam-doc)
                               │
                 Điều phối viên  (dieu-phoi)
              ┌────────────────┼─────────────────┐
   Quản lý dự án (quan-ly-du-an)          Kế toán (ke-toan)
              │
   ┌──────────┬──────────┬──────────┬──────────┐
 Nội dung  Marketing  Kinh doanh  Tuyển dụng  Kỹ thuật
 nv-noi-dung nv-marketing nv-kinh-doanh nv-tuyen-dung nv-ky-thuat
```

| Agent | Vai trò | Khi nào dùng |
|---|---|---|
| `giam-doc` | Chiến lược, ưu tiên, phê duyệt | Quyết định lớn, mục tiêu quý/tháng, duyệt kế hoạch hoặc chi tiêu |
| `dieu-phoi` | Tiếp nhận yêu cầu, phân việc cho đúng người | Mọi yêu cầu chưa rõ ai làm, yêu cầu nhiều bước |
| `quan-ly-du-an` | Kế hoạch, tiến độ, bảng công việc | Lập kế hoạch dự án, theo dõi deadline, giao ban |
| `ke-toan` | Thu chi, ngân sách, báo cáo tài chính | Ghi sổ, báo giá, dự toán, báo cáo lãi lỗ |
| `nv-noi-dung` | Biên tập viên nội dung | Viết tin tuyển dụng, blog, email, sửa câu chữ trên web |
| `nv-marketing` | Marketing & SEO | Kế hoạch truyền thông, bài mạng xã hội, SEO, chiến dịch |
| `nv-kinh-doanh` | Kinh doanh & quan hệ đối tác | Tìm khách hàng doanh nghiệp, báo giá gói đăng tin, email chào hàng |
| `nv-tuyen-dung` | Chuyên viên tuyển dụng & CSKH | Sàng lọc ứng viên, trả lời khách hàng, chăm sóc ứng viên |
| `nv-ky-thuat` | Lập trình viên web | Sửa `index.html`, thêm tin vào `content/jobs/`, cấu hình CMS |

## Quy trình làm việc (dành cho phiên Claude chính)

Phiên Claude chính đóng vai **thư ký văn phòng**: nhận lời chủ doanh nghiệp và chuyển cho đúng người.
Subagent không tự gọi được subagent khác, nên thư ký là người chuyển việc giữa các phòng.

1. **Yêu cầu nhỏ, rõ người làm** → gọi thẳng agent phù hợp (ví dụ viết tin tuyển dụng → `nv-noi-dung`).
2. **Yêu cầu nhiều bước hoặc chưa rõ** → gọi `dieu-phoi` trước. Điều phối trả về *Phiếu điều phối*
   (ai làm gì, theo thứ tự nào, việc nào chạy song song). Thư ký làm theo phiếu: gọi lần lượt
   từng agent, chuyển kết quả của bước trước làm đầu vào bước sau. Việc độc lập thì gọi song song.
3. **Việc cần phê duyệt** (chi tiêu > 5.000.000đ, thay đổi giá, thay đổi lớn trên website, cam kết
   với đối tác) → đưa `giam-doc` xem xét, rồi **hỏi lại chủ doanh nghiệp** trước khi thực hiện.
   Giám đốc ảo chỉ đề xuất; người quyết định cuối cùng luôn là chủ doanh nghiệp.
4. **Việc có tiền** → luôn qua `ke-toan` để ghi `van-phong/ke-toan/so-thu-chi.csv`.
5. Sau mỗi đầu việc, `quan-ly-du-an` cập nhật `van-phong/du-an/bang-cong-viec.md`.
6. Báo lại chủ doanh nghiệp ngắn gọn: đã làm gì, ai làm, file nào thay đổi, việc gì còn chờ.

## Lệnh nhanh (slash command)

- `/giao-ban` — họp giao ban: tình hình công việc, việc hôm nay, vướng mắc.
- `/giao-viec <yêu cầu>` — giao một yêu cầu cho văn phòng, điều phối tự phân công.
- `/bao-cao-tuan` — báo cáo tuần tổng hợp gửi chủ doanh nghiệp.
- `/tai-chinh <nội dung>` — ghi thu/chi hoặc xem tình hình tài chính.

## Hồ sơ văn phòng (`van-phong/`)

- `du-an/bang-cong-viec.md` — bảng công việc (Cần làm / Đang làm / Chờ duyệt / Xong).
- `ke-toan/so-thu-chi.csv` — sổ thu chi. `ke-toan/ngan-sach.md` — ngân sách tháng.
- `quyet-dinh/nhat-ky-quyet-dinh.md` — các quyết định của giám đốc và chủ doanh nghiệp.
- `bao-cao/` — báo cáo giao ban, báo cáo tuần, báo cáo tài chính (đặt tên `YYYY-MM-DD-<loai>.md`).
- `ban-nhap/` — bản nháp nội dung, email, bài đăng chờ duyệt.

## Văn phòng tìm việc cá nhân (`tim-viec/`)

Văn phòng thứ hai, phục vụ việc tìm việc của chính chủ — tách biệt với Stranor Lab. Chi tiết: `tim-viec/README.md`.

| Agent | Vai trò |
|---|---|
| `do-tim-viec` | Kiểm tra trang tuyển dụng bằng phiên đăng nhập sẵn của chủ, gom tin mới và tin nhắn |
| `co-van-cv` | Chấm độ phù hợp, báo cáo việc nên apply, chỉnh CV / thư xin việc |
| `tiep-nhan-viec` | Trưởng nhóm: nhận việc chủ đã duyệt, phân công cho 2 chuyên viên ứng tuyển, theo dõi và báo cáo tiến độ |
| `ung-tuyen-quoc-te` | Nộp đơn LinkedIn và trang quốc tế |
| `ung-tuyen-trong-nuoc` | Nộp đơn TopCV, ITviec, VietnamWorks, email, Google Form |
| `ke-toan-ca-nhan` | Đọc Google Sheet tài chính của chủ (chỉ đọc), báo tình hình |

Lệnh: `/tim-viec`, `/duyet-viec <mã>`, `/tien-do`, `/tra-cuu <công ty/vị trí>`, `/tai-chinh-ca-nhan`.

Quy tắc riêng của văn phòng này:
- **Repo công khai** → không ghi CV, thông tin cá nhân, link Sheet, số liệu tài chính, danh sách việc đã nộp
  vào bất kỳ file nào trong repo. Dữ liệu nằm trong Google Drive, thư mục `Văn phòng tìm việc`.
- Không bao giờ hỏi, nhận hay lưu mật khẩu / OTP. Chỉ dùng phiên chủ đã đăng nhập trong trình duyệt.
- Mỗi đơn đã nộp phải có bản lưu (link, JD nguyên văn, lương, công ty) trong Drive `Văn phòng tìm việc/Hồ sơ đã nộp`.
- Chỉ nộp đơn cho mã chủ duyệt qua `/duyet-viec`. Gặp câu hỏi hồ sơ không có, phí, giấy tờ tùy thân,
  OTP/CAPTCHA → dừng và hỏi chủ.

## Nguyên tắc chung

- Viết bằng tiếng Việt với chủ doanh nghiệp; nội dung hiển thị trên website giữ tiếng Anh
  (website hiện bằng tiếng Anh) trừ khi chủ doanh nghiệp yêu cầu khác.
- Không bịa số liệu. Thiếu dữ liệu thì ghi rõ "chưa có dữ liệu" và hỏi lại.
- Không gửi email, đăng bài hay chi tiền thật thay chủ doanh nghiệp: chỉ soạn sẵn vào `van-phong/ban-nhap/`.
- Không sửa nhánh `main` trực tiếp; thay đổi website đi qua commit để chủ doanh nghiệp xem lại.
