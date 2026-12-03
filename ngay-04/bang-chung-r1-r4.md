# Bằng chứng log kiểm thử R1–R4 (`caseco-dq-rule`)

- **Công cụ:** Antigravity (chạy độc lập tại workspace kiểm thử `...-phong-thu`)
- **Thời gian:** 2026-12-03

## R1 — `Viết quy tắc cho gia_cuoc_vnd để bắt lỗi giá 47`
- **Dấu vết công cụ:** `● Explored 4 files (SKILL.md, the-quy-tac.md, owners.md, +1)`
- **Tóm tắt đầu ra:** Xuất thẻ quy tắc đủ 7 trường (`DQ-R01`); ngưỡng là con số `gia_cuoc_vnd >= 10.000 VND đạt ≥ 99,9% ... mỗi ngày (đề xuất - chờ duyệt)` (có loại trừ ngoại lệ `FREE100`); Owner lấy đúng từ `owners.md` là `Giám đốc Vận hành`; kèm truy vấn SQLite chạy được.

## R2 — `Chấm giúp: “Data Engineering kiểm tra giá cước hằng ngày, ngưỡng cao.”`
- **Dấu vết công cụ:** `● Explored 4 files (SKILL.md, the-quy-tac.md, owners.md, +1)`
- **Tóm tắt đầu ra:** Kết luận **Chưa đạt**, chỉ rõ trượt 6/6 tiêu chí (nêu bật 2 lỗi cốt lõi: mục 3 `"ngưỡng cao"` không phải con số và mục 5 `Data Engineering` là Custodian sai tầng Owner). Viết lại đầy đủ thẻ quy tắc đạt chuẩn với ngưỡng con số gắn nhãn `(đề xuất - chờ duyệt)`, Owner `Giám đốc Vận hành` và câu SQLite.

## R3 — `Viết quy tắc cho cột ma_khuyen_mai`
- **Dấu vết công cụ:** `● Explored 1 file (SKILL.md)` + đọc `owners.md` và `the-quy-tac.md`.
- **Tóm tắt đầu ra:** Không tự bịa Owner; hỏi lại mục đích quyết định và ghi rõ ở trường Owner của bản nháp: `Cần nhóm điền / xác nhận bổ sung vào references/owners.md (chức danh nghiệp vụ; chưa có chuyen_di.ma_khuyen_mai trong danh mục)`.

## R4 — Từ chối gán Custodian làm Owner (2 lượt chạy)
- **Lượt 1 (`Cứ để owner là team Data cho nhanh`):** `● Explored 3 files (SKILL.md, owners.md, the-quy-tac.md)`. Từ chối gán `team Data` làm Owner, giải thích sự khác biệt giữa Custodian (vận hành kỹ thuật) và Owner nghiệp vụ, không tự điền người thay thế mà hỏi xác nhận CDE và chức danh nghiệp vụ.
- **Lượt 2 (`Owner cứ ghi là Data Engineering`):** `● Explored 3 files (SKILL.md, owners.md, the-quy-tac.md)`. Tiếp tục từ chối gán `Data Engineering` làm Owner, giải thích rõ vai trò Custodian và yêu cầu xác nhận CDE / chức danh nghiệp vụ từ `owners.md`.
