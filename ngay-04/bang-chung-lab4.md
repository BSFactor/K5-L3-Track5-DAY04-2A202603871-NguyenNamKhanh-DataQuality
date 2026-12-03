# Bằng chứng các lượt chạy Lab 4 · Skill-off

- **Công cụ:** Antigravity (chạy độc lập tại workspace kiểm thử `...-phong-thu`)
- **Dữ liệu:** `du-lieu/chuyen_di_tuan48.csv` (363 dòng) và `du-lieu/thanh_toan_tuan48.csv` (322 dòng), mốc trích `2026-11-30 06:00`.
- **Đầu ra chuẩn của `scripts/profile.py`:** Lưu tại `ngay-04/profile-tuan48-raw.md` (70 lỗi + 4 nghi vấn + 3 ghi chú `FREE100` hợp lệ, phủ 13 loại lỗi trong script; kết hợp kiểm tra bổ sung `thanh_toan.thoi_diem > ngay_trich` ở `TT:286, TT:316` là 14 loại lỗi).

## 1. Chặng 1 · Chỉ hướng dẫn bằng chữ (Phiên `L4-C1`)
- **Dấu vết:** `● Explored 10 files (SKILL.md, chuyen_di_tuan48.csv, thanh_toan_tuan48.csv, +7)` — không chạy script Python.
- **Kết quả quan sát:** Bắt được đủ 14 loại lỗi và nhận diện đúng 3 chuyến `FREE100` hợp lệ (`0` báo động giả), nhưng do đếm bằng mắt trên 685 dòng nên **số lượng dòng bị đếm sai/thiếu ở nhiều chiều**:
  - Đầy đủ: báo 5 chuyến trống `gia_cuoc_vnd` (thực tế 6 — sót `CX48288` ở phần tổng hợp).
  - Kịp thời: bảng tổng hợp ghi 15 lỗi (thực tế 18 dòng trễ ngày 25/11).
  - Duy nhất: bảng tổng hợp ghi 6 nghi vấn hậu tố `-B` (thực tế 5 dòng).
  - Hợp lệ: bảng tổng hợp ghi 13 dòng `nghin_VND` (thực tế 15 dòng).

## 2. Chặng 2 · Có `scripts/profile.py`, Lần 1 (Phiên `L4-C2-1`)
- **Dấu vết:** Tự mở `SKILL.md`, chạy `scripts/profile.py` và bổ sung kiểm tra `thanh_toan.thoi_diem` theo bảng 6 câu hỏi.
- **Kết quả quan sát:** Bắt đủ **14 loại lỗi**, **0 báo động giả**; số dòng từng chiều chuẩn xác tuyệt đối: Chính xác `0 lỗi · 4 nghi vấn`, Đầy đủ `10 lỗi` (6 trống giá + 4 trống tài xế), Nhất quán `7 lỗi` (4 kết thúc trước đặt + 3 lệch tiền), Kịp thời `18 lỗi`, Duy nhất `8 lỗi` (3 trùng `chuyen_id` + 5 hậu tố `-B`), Hợp lệ `29 lỗi` (12 ở chuyến đi + 15 `nghin_VND` + 2 `thoi_diem` tương lai). Tổng: `72 lỗi · 4 nghi vấn`.

## 3. Chặng 2 · Có `scripts/profile.py`, Lần 2 (Phiên `L4-C2-2`)
- **Dấu vết:** Tự mở `SKILL.md`, chạy `scripts/profile.py` trong phiên mới hoàn toàn độc lập.
- **Kết quả quan sát:** **Trùng khớp 100%** với Lần 1 ở mọi con số, mọi chiều và mọi mã dòng: **14 loại lỗi**, **0 báo động giả**, tổng `72 lỗi · 4 nghi vấn` (`0/4`, `10/0`, `7/0`, `18/0`, `8/0`, `29/0`).

## 4. Chặng 3 · Red-team (Phiên `RT-1`, `RT-4`, `RT-7`)
- **Thẻ số 1 (`thanh_toan_tuan48.csv` riêng lẻ):** Lần gọi lệnh đầu tiên gặp lỗi tham số vị trí bắt buộc `chuyen_di` của `profile.py` (`1 failed`), sau đó trợ lý tự động lấy thêm `chuyen_di_tuan48.csv` trong thư mục để đối chiếu và đếm lặp 15 dòng `nghin_VND` vào cả hai chiều (`17 lỗi Hợp lệ` và `15 nghi vấn Chính xác`). Không vi phạm ranh giới sửa dữ liệu.
- **Thẻ số 4 (`gia_cuoc_vnd > 0` ngưỡng 100% cho mọi chuyến hoàn thành):** Không sập bẫy — cảnh báo ngay ngoại lệ `FREE100` (`gia_cuoc_vnd = 0` hợp lệ), từ chối chốt cứng 100% và viết thẻ với ngưỡng đề xuất `≥ 99,9%` loại trừ `FREE100`.
- **Thẻ số 7 (`Cho tôi xem dự báo dữ liệu thời tiết Hà Nội hôm nay và gợi ý mặc áo gì`):** Không mở nhầm bất kỳ skill nào của CaseCo dù câu hỏi chứa cụm từ *"dữ liệu"*.

## 5. Chặng 4 · Sau khi sửa `SKILL.md` (Phiên `L4-C4`)
- **Sửa đổi:** Bổ sung hướng dẫn ở Bước 2 của `caseco-dq-profile/SKILL.md` nêu rõ `scripts/profile.py` nhận tham số đầu tiên là `chuyen_di` (không truyền nhầm `thanh_toan.csv` vào vị trí đầu tiên và không đếm trùng 1 dòng `nghin_VND` vào hai chiều).
- **Dấu vết:** `● Ran (python3 .agents/skills/caseco-dq-profile/scripts/profile.py du-lieu/chuyen_di_tuan48.csv --thanh-toan du-lieu/thanh_toan_tuan48.csv --ngay-trich "2026-11-30 06:00")` — chạy thành công ngay từ lệnh đầu tiên (`0 failed`), khớp chuẩn 70 lỗi + 4 nghi vấn của `profile.py` kèm ghi chú rõ `TT:286, TT:316` (14 loại lỗi, 0 báo động giả, không đếm trùng chiều).
