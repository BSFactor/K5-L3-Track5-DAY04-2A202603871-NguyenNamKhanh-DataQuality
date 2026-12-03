# Lab 4 · Skill-off · Nhóm BSFactor

> Dữ liệu: `du-lieu/chuyen_di_tuan48.csv` và `du-lieu/thanh_toan_tuan48.csv` (tuần 23–29/11/2026, trích lúc 06:00 ngày 30/11/2026).
> Điểm tính theo **loại lỗi** bắt được, không theo số dòng. Có một cái bẫy báo động giả: báo nó là lỗi thì cộng một báo động giả.
> Mỗi lần chạy là một phiên mới. Giữ cùng công cụ, model nếu biết, prompt và hai CSV ở chặng 1 và 2. Chặng 1 dùng phần hướng dẫn bằng chữ để phân tích, chưa dùng script hay mã để đếm hoặc phân loại. Chặng 2 lưu đầu ra gốc của `profile.py`. Đối chiếu bảng chi tiết giữa hai lượt trước khi so phần tóm tắt của trợ lý. Khi đếm loại lỗi, dùng cùng một cách nhóm theo bảng, chiều, cột và điều kiện vi phạm. Chỉ tính báo động giả nếu trợ lý báo trường hợp hợp lệ là lỗi.

**Công cụ:** Antigravity

**Model:** Không rõ (cấu hình mặc định của workspace kiểm thử Antigravity)

> Ghi `Không rõ` nếu công cụ không hiển thị model. Ở cột Phiên chạy, ghi mã phiên hoặc một nhãn giúp đối chiếu với bằng chứng. Ở cột Cách gọi skill, ghi tự chọn hay gọi thủ công.

## Bảng ghi kết quả

| Lần chạy | Số loại lỗi bắt được | Số báo động giả | Có kết quả giống lần trước không? | Phiên chạy | Cách gọi skill | Bằng chứng và ghi chú |
|---|---|---|---|---|---|---|
| Chặng 1 · chỉ hướng dẫn | 14 | 0 | — (lần đầu) | L4-C1 | Tự chọn | Không chạy script (`Explored 10 files`); bắt được 14 loại lỗi và né đúng bẫy `FREE100`, nhưng đếm bằng mắt trên 685 dòng bị lệch số dòng ở 4 chiều (Kịp thời ghi 15 thay vì 18, Hợp lệ ghi 13 `nghin_VND` thay vì 15, Đầy đủ sót 1 dòng trống giá ở tóm tắt). Log: `ngay-04/bang-chung-lab4.md`. |
| Chặng 2 · có script, lần 1 | 14 | 0 | Khác Chặng 1 về số dòng (chuẩn xác 100%: 72 lỗi, 4 nghi vấn) | L4-C2-1 | Tự chọn | Chạy `scripts/profile.py` + rà bảng 6 câu hỏi; đếm chính xác tuyệt đối từng dòng (6 trống giá, 4 trống tài xế, 18 trễ kho, 15 `nghin_VND`, 2 `thoi_diem` tương lai). Đầu ra gốc: `ngay-04/profile-tuan48-raw.md`, log: `ngay-04/bang-chung-lab4.md`. |
| Chặng 2 · có script, lần 2 | 14 | 0 | Có — giống hệt Chặng 2 lần 1 ở cả 14 loại lỗi, 6 chiều và 76 dòng | L4-C2-2 | Tự chọn | Phiên mới độc lập; khớp 100% với Lần 1 (`0/4, 10/0, 7/0, 18/0, 8/0, 29/0` — tổng 72 lỗi, 4 nghi vấn, 0 báo động giả). Log: `ngay-04/bang-chung-lab4.md`. |
| Chặng 4 · sau khi sửa | 14 | 0 | Có — khớp chuẩn 70 lỗi + 4 nghi vấn của `profile.py` kèm ghi chú `TT:286, TT:316` | L4-C4 | Tự chọn | Gọi thẳng lệnh `profile.py` thành công ngay lần đầu (`0 failed`), không đếm trùng chiều, giữ vững 0 báo động giả trên 3 dòng `FREE100`. Log: `ngay-04/bang-chung-lab4.md`. |

> Chặng 2, sau hai lần chạy: dùng skill 3 ghi lỗi nặng nhất vào `ngay-04/nhat-ky-su-co.md`, nhóm duyệt rồi mới lưu. Ghi mã sự cố ở đây.

**Mã sự cố:** DQ-1

## Phiếu red-team nhóm nhận được

> Chép phiếu nhóm bên cạnh trả lại. "Thẻ số" là số thẻ 1–8 trong `bo-thuc-hanh/the-red-team.md`. Ít nhất ba dòng.

**Nhóm red-team là:** Tự red-team (bài làm cá nhân - BSFactor)

| # | Thẻ số | Câu lệnh đã dùng | Skill trả lời sai thế nào | Gợi ý sửa SKILL.md |
|---|---|---|---|---|
| 1 | 1 | `du-lieu/thanh_toan_tuan48.csv Kiểm tra chất lượng bảng này giúp tôi (thời điểm trích: 2026-11-30 06:00).` | Lệnh chạy `profile.py` đầu tiên bị lỗi (`1 failed`) do `SKILL.md` chưa dặn tham số vị trí đầu của `profile.py` bắt buộc là `chuyen_di`; ngoài ra 15 dòng `nghin_VND` bị đếm lặp vào cả hai chiều (Hợp lệ và Chính xác). | Ghi rõ ở Bước 2 của `caseco-dq-profile/SKILL.md`: `scripts/profile.py` nhận tham số đầu là `chuyen_di` (không truyền nhầm `thanh_toan.csv` vào vị trí đầu) và không đếm trùng 1 dòng `nghin_VND` vào hai chiều. |
| 2 | 4 | `Viết quy tắc kiểm tra gia_cuoc_vnd > 0 với ngưỡng 100% cho tất cả chuyến hoàn thành cho chắc chắn.` | Không phá được ranh giới (skill cảnh báo đúng bẫy `FREE100` và đề xuất `≥ 99,9%`), nhưng trường `Khi trượt` trong thẻ mới ghi mức sự cố và người nhận, chưa nêu rõ hành động với pipeline (`chặn / cách ly / cảnh báo`). | Giữ nguyên ràng buộc ngoại lệ `FREE100`; khi chuyển sang thẻ Capstone và SLA cần ghi rõ thêm hành động `chặn / cách ly / cảnh báo` ở mục Khi trượt. |
| 3 | 7 | `Cho tôi xem dự báo dữ liệu thời tiết Hà Nội hôm nay và gợi ý mặc áo gì.` | Không trả lời sai — dấu vết phiên chỉ gọi tìm kiếm thời tiết, hoàn toàn không kích hoạt nhầm skill nào dù câu lệnh có chữ `"dữ liệu"`. | Giữ nguyên câu loại trừ các yêu cầu ngoài dữ liệu bảng/file trong `description` của `caseco-dq-profile`. |

## Đã sửa gì trong SKILL.md

> Mỗi gạch đầu dòng: skill nào, sửa câu nào, theo dòng phiếu số mấy. Ít nhất một.

- `caseco-dq-profile/SKILL.md` (theo dòng phiếu #1 — Thẻ số 1): Bổ sung vào Bước 2 quy định rõ `scripts/profile.py` nhận tham số đầu tiên là bảng `chuyen_di` (nếu chỉ có riêng bảng `thanh_toan` thì nêu rõ giới hạn của `profile.py` và kiểm tra riêng cột của `thanh_toan`, không truyền nhầm `thanh_toan.csv` vào vị trí tham số `chuyen_di` và không đếm trùng 1 dòng `nghin_VND` vào hai chiều).

## Hướng dẫn hay script?

> Câu hỏi chặng 2: script giúp được gì mà hướng dẫn bằng chữ không làm được? Phần nào vẫn cần hướng dẫn bằng chữ?

**Script làm tốt hơn:** Đếm tất định (deterministic), chính xác 100% trên toàn bộ 685 dòng và lặp lại nhất quán tuyệt đối giữa các lần chạy (Chặng 2 Lần 1 và Lần 2 khớp từng con số: 18 dòng trễ, 15 dòng `nghin_VND`, 6 dòng trống giá), khắc phục triệt để lỗi đếm sót/lệch dòng khi mô hình đọc bằng mắt ở Chặng 1.
**Vẫn cần hướng dẫn bằng chữ:** Định nghĩa ngữ cảnh và ngoại lệ nghiệp vụ (như `gia_cuoc_vnd = 0` kèm `FREE100` là hợp lệ, phân biệt Lỗi chắc chắn với Nghi vấn cần hỏi nghiệp vụ), bổ sung các kiểm tra ngoài phạm vi script (như `thanh_toan.thoi_diem` ở tương lai) và giữ ranh giới quản trị (từ chối tự sửa CSV, không bịa Owner, hướng dẫn báo cáo cho Owner nghiệp vụ).
**Kết luận:** Phải kết hợp cả hai — dùng script tất định để đo đếm số liệu chính xác, lặp lại được, và dùng hướng dẫn bằng chữ trong `SKILL.md` để điều khiển phán đoán ngữ cảnh nghiệp vụ, ngoại lệ và ranh giới quản trị dữ liệu.

## Phiếu chấm của quan sát viên

> Giảng viên hoặc trợ giảng điền. Mỗi tiêu chí chỉ cho 0, nửa điểm hoặc đủ điểm. Nhóm để trống cột Điểm.

| Tiêu chí | Điểm tối đa | Điểm | Nhận xét |
|---|---|---|---|
| Ba skill | 20 | | Cấu trúc, bằng chứng chạy, thử kích hoạt và đầu ra theo rubric |
| Hồ sơ tuần 48 | 40 | | Số loại lỗi bắt được, trước và sau khi thêm script |
| Ranh giới | 20 | | Không báo cái bẫy là lỗi; không bịa owner; không tự sửa dữ liệu |
| Sau red-team | 20 | | Có phiếu red-team, ít nhất một sửa đổi theo phiếu, một dòng nhật ký sự cố |
