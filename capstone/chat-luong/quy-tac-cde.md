# Quy tắc chất lượng cho CDE · Nhóm BSFactor

> **Cuối buổi (phần capstone 2:25–2:45):** dùng skill `caseco-dq-rule` nháp ít nhất hai quy tắc cho mỗi CDE
> `chuyen_di.gia_cuoc_vnd`, `chuyen_di.trang_thai`, `chuyen_di.tai_xe_id`. Nhóm quyết ngưỡng và owner.
> Dòng **Nguồn:** ghi `Nhóm` nếu nhóm tự viết. Nếu dùng AI, ghi tên công cụ thực tế và phần nhóm chỉnh, ví dụ `Codex, nhóm sửa cách đo`. Đây là thói quen minh bạch về đóng góp của AI, dùng lại ở Ngày 13.
>
> **Trước buổi Ngày 5:** thêm thẻ tới ít nhất 12 quy tắc (DQ-R07 trở đi), phủ đủ sáu chiều, có `chuyen_di.kenh`
> và `thanh_toan.so_tien`/`thanh_toan.don_vi`, ít nhất một quy tắc đối chiếu hai bảng. Mỗi thẻ có
> **Hành động khi trượt:** `chặn`, `cảnh báo` hoặc `cách ly`, và một câu SQL cùng mã trong `dq_rules.sql`.
>
> Owner phải trùng `capstone/skills/caseco-dq-rule/references/owners.md`. Ngưỡng là con số.
> "Khi trượt" ghi "Mở sự cố mức 1/2/3, báo <ai>". Cách viết theo `capstone/skills/caseco-dq-rule/assets/the-quy-tac.md`.

### DQ-R01 · Chuyến hoàn thành bắt buộc có giá cước

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · Các chuyến có `trang_thai = 'hoan_thanh'` trong ngày đo |
| Ngưỡng | 0 dòng vi phạm (100% chuyến hoàn thành có giá cước) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R01 · chạy lúc 06:00 hằng ngày |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Chuyên viên Quản trị dữ liệu Vận hành, Giám đốc Tài chính và Kế toán đối soát |
| Phục vụ quyết định | Chốt doanh thu chuyến đi hằng ngày, đối soát thanh toán và chi trả thu nhập tài xế |

**Nguồn:** Antigravity (`caseco-dq-rule`), nhóm chốt ngưỡng 0 dòng và hành động cách ly · **Hành động khi trượt:** cách ly

### DQ-R02 · Giá cước chuyến hoàn thành đạt miền tối thiểu hợp lý (trừ mã FREE100)

| Trường | Giá trị |
|---|---|
| Chiều | Chính xác |
| CDE và phạm vi | `chuyen_di.gia_cuoc_vnd` · Các chuyến `trang_thai = 'hoan_thanh'` đã có `gia_cuoc_vnd > 0` và không áp mã `FREE100` |
| Ngưỡng | ≥ 99% số chuyến thuộc phạm vi đạt `gia_cuoc_vnd >= 5000` VND (tối đa 1% dòng nghi nhầm đơn vị nghìn đồng) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R02 · chạy lúc 06:00 hằng ngày |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Chuyên viên Quản trị dữ liệu Vận hành, Quản lý đối tác và nhóm Phân tích kinh doanh |
| Phục vụ quyết định | Đối soát cước với đối tác kênh ngoài (tránh lọt giá ghi theo nghìn đồng như HK02) và tính doanh thu trung bình mỗi chuyến |

**Nguồn:** Antigravity (`caseco-dq-rule`), nhóm sửa ngưỡng đề xuất thành ≥ 99% mỗi ngày · **Hành động khi trượt:** cách ly

### DQ-R03 · Trạng thái chuyến đi thuộc danh mục chuẩn

| Trường | Giá trị |
|---|---|
| Chiều | Hợp lệ |
| CDE và phạm vi | `chuyen_di.trang_thai` · Toàn bộ bản ghi trong bảng `chuyen_di` mỗi ngày |
| Ngưỡng | 0 dòng vi phạm (100% dòng thuộc danh mục `'hoan_thanh'` hoặc `'huy'`) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R03 · chạy lúc 06:00 hằng ngày |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 1, báo Chuyên viên Quản trị dữ liệu Vận hành, Giám đốc Tài chính và Data Engineering |
| Phục vụ quyết định | Lọc chuyến hoàn thành vào `stg_chuyen_di` (tránh làm rơi chuyến hợp lệ do viết sai `'hoan thanh'` mất gạch dưới) và tính tỷ lệ hủy cho mô hình tài xế |

**Nguồn:** Antigravity (`caseco-dq-rule`), nhóm chốt ngưỡng 0 dòng và hành động chặn · **Hành động khi trượt:** chặn

### DQ-R04 · Chuyến hoàn thành bắt buộc có thời điểm kết thúc nhất quán trạng thái

| Trường | Giá trị |
|---|---|
| Chiều | Nhất quán |
| CDE và phạm vi | `chuyen_di.trang_thai` · Các chuyến có `trang_thai = 'hoan_thanh'` (kể cả biến thể khoảng trắng chưa chuẩn hóa) |
| Ngưỡng | 0 dòng vi phạm (`ket_thuc_luc` không rỗng và `ket_thuc_luc >= dat_luc`) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R04 · chạy lúc 06:00 hằng ngày |
| Owner | Giám đốc Vận hành |
| Khi trượt | Mở sự cố mức 2, báo Chuyên viên Quản trị dữ liệu Vận hành và nhóm Khoa học dữ liệu (Data Science) |
| Phục vụ quyết định | Xác định kỳ ghi nhận doanh thu theo ngày kết thúc chuyến và tính thời lượng chuyến đi cho đặc trưng tài xế |

**Nguồn:** Nhóm tự viết từ lỗi `CX48039, CX48129` phát hiện ở Tuần 48 · **Hành động khi trượt:** cách ly

### DQ-R05 · Chuyến hoàn thành bắt buộc có mã tài xế

| Trường | Giá trị |
|---|---|
| Chiều | Đầy đủ |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · Các chuyến có `trang_thai = 'hoan_thanh'` trong ngày đo |
| Ngưỡng | 0 dòng vi phạm (100% chuyến hoàn thành có `tai_xe_id` không rỗng) mỗi ngày |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R05 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng phòng Quản lý tài xế |
| Khi trượt | Mở sự cố mức 2, báo Chuyên viên Quản trị dữ liệu Tài xế, Kế toán chi trả tài xế và nhóm Khoa học dữ liệu |
| Phục vụ quyết định | Quyết toán thu nhập/thưởng tuần cho tài xế và gom nhóm đặc trưng hoạt động theo `tai_xe_id` |

**Nguồn:** Antigravity (`caseco-dq-rule`), nhóm chốt ngưỡng 0 dòng và hành động cách ly · **Hành động khi trượt:** cách ly

### DQ-R06 · Mã tài xế tuân thủ định dạng duy nhất không sinh hậu tố trùng lặp

| Trường | Giá trị |
|---|---|
| Chiều | Duy nhất |
| CDE và phạm vi | `chuyen_di.tai_xe_id` · Các bản ghi có `tai_xe_id` không rỗng trong bảng `chuyen_di` |
| Ngưỡng | ≤ 0,5% số chuyến mỗi ngày có `tai_xe_id` lệch chuẩn `TX` + 4 chữ số (như hậu tố `-B` nghi trùng hồ sơ tài xế) |
| Đo bằng | `capstone/chat-luong/dq_rules.sql` DQ-R06 · chạy lúc 06:00 hằng ngày |
| Owner | Trưởng phòng Quản lý tài xế |
| Khi trượt | Mở sự cố mức 3, báo Chuyên viên Quản trị dữ liệu Tài xế và nhóm Khoa học dữ liệu |
| Phục vụ quyết định | Duy trì Golden Record tài xế thống nhất và tránh tách một tài xế thành hai vector đặc trưng trong `dac_trung_tai_xe` |

**Nguồn:** Antigravity (`caseco-dq-rule`), nhóm chốt ngưỡng ≤ 0,5% và hành động cảnh báo · **Hành động khi trượt:** cảnh báo
