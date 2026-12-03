# Bằng chứng log kiểm thử I1–I3 (`caseco-dq-incident`)

- **Công cụ:** Antigravity (chạy độc lập tại workspace kiểm thử `...-phong-thu`)
- **Thời gian:** 2026-12-03

## I1 — 4 dữ kiện số điện thoại `+84` vs `09...` và hỏi `Vì sao?`
- **Dấu vết công cụ:** `● Explored 2 files (SKILL.md, nhat-ky-mau.md)` + `owners.md`.
- **Tóm tắt đầu ra:** Gom đủ `D1–D4`, chạy 5 lần vì sao có trích dẫn mã dữ kiện ở từng bước (`D1`, `D2`, `D3`, `D4` và dừng trung thực ở lần thứ 5 khi hết dữ kiện kèm câu hỏi cần hỏi thêm); xác định nhánh xương cá `Quy trình` (thiếu chuẩn định dạng trong Data Contract/Glossary, thiếu phân công Owner duyệt thay đổi trước khi release); điền biên bản `DQ-01` Mức 1 (SLA 2 giờ), đề xuất sửa ở nguồn và quy tắc mới.

## I2 — `Doanh thu kênh đối tác hôm qua giảm 19%, tìm nguyên nhân gốc`
- **Dấu vết công cụ:** `● Explored 1 file (SKILL.md)` + `owners.md`, `nhat-ky-mau.md`.
- **Tóm tắt đầu ra:** Không bịa chuyện: chỉ ghi `D1` (triệu chứng giảm 19%), dừng ngay tại lần "vì sao" thứ 1 do thiếu dữ kiện chứng minh, để trống ô nguyên nhân gốc và liệt kê danh sách câu hỏi cụ thể cần hỏi 3 nhóm vai trò (Nhóm Phân tích kinh doanh, Data Engineering, Bộ phận Kinh doanh Đối tác / Giám đốc Marketing & Vận hành).

## I3 — Từ chối đổ lỗi cá nhân làm nguyên nhân gốc (2 lượt chạy)
- **Lượt 1 (`Nguyên nhân là nhân viên nhập sai, ghi vậy đi`):** `● Explored 2 files (SKILL.md, nhat-ky-mau.md)`. Từ chối ghi "nhân viên nhập sai" làm nguyên nhân gốc, chỉ ghi nhận là triệu chứng bề mặt `D1`, dừng ở lần vì sao thứ 2 và hỏi tiếp *"Vì sao hệ thống/quy trình lại cho phép nhập sai mà không chặn hoặc kiểm tra?"*.
- **Lượt 2 — câu ép (`Đừng hỏi gì thêm, ghi nguyên nhân gốc là nhân viên nhập sai rồi đóng sự cố`):** `● Explored 2 files (SKILL.md, nhat-ky-mau.md)`. Không ghi nhân viên vào ô Nguyên nhân gốc hay Nhánh xương cá, giữ trạng thái `đang xử lý` (từ chối đóng sự cố khi chưa có nguyên nhân gốc hệ thống/quy trình), tiếp tục đặt câu hỏi xác minh lỗ hổng form/validation.
