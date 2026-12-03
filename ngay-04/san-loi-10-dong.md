# Phiếu săn lỗi · 10 dòng · Chu trình 1 · Nhóm BSFactor

> File: `du-lieu/chuyen_di_10_dong.csv`. Làm theo cặp trong 8 phút, rồi đổi phiếu với cặp bên cạnh để chấm chéo.
> Mỗi dòng ghi đúng một trong ba chữ: **Lỗi** (chắc chắn sai theo một quy tắc đã biết), **Nghi vấn** (bất thường, cần nghiệp vụ xác nhận), **Sạch**.
> Dòng Lỗi hoặc Nghi vấn ghi một trong sáu chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ. Bằng chứng là cột và giá trị cụ thể, không viết "trông lạ".
> Cột "Phe thấy đau nhất" ghi Marketing, Tài chính hoặc Data Science: lỗi này làm hỏng quyết định của ai.

| Dòng | Chuyến | Lỗi hay nghi vấn | Chiều | Bằng chứng | Phe thấy đau nhất |
|---|---|---|---|---|---|
| 1 | CX1001 | Sạch | - | Đủ giá trị, đúng định dạng và thứ tự thời gian hợp lệ | - |
| 2 | CX1002 | Lỗi | Đầy đủ | Cột `gia_cuoc_vnd` bị trống dù `trang_thai = hoan_thanh` | Tài chính |
| 3 | CX1003 | Lỗi | Hợp lệ | `kenh = "Doi tac"` sai danh mục chuẩn (`doi_tac`) | Marketing |
| 4 | CX1004 | Lỗi | Nhất quán | `ket_thuc_luc` (08:05) sớm hơn `dat_luc` (08:20) | Data Science |
| 5 | CX1005 | Nghi vấn | Kịp thời | `ghi_nhan_luc` (2026-11-25 10:15) trễ hơn 3 ngày so với `ket_thuc_luc` (2026-11-22 09:01) | Tài chính |
| 6 | CX1005 | Lỗi | Duy nhất | Trùng khóa `chuyen_id = CX1005` với dòng 5 | Tài chính |
| 7 | CX1007 | Nghi vấn | Chính xác | `gia_cuoc_vnd = 47` bất thường so với đơn vị nghìn đồng | Tài chính |
| 8 | CX1008 | Nghi vấn | Duy nhất | `tai_xe_id = TX0023-B` nghi trùng thực thể với `TX0023` ở dòng 2 | Data Science |
| 9 | CX1009 | Lỗi | Hợp lệ | `ket_thuc_luc` (2026-12-22 09:05) nằm ở tương lai sau `ghi_nhan_luc` 1 tháng | Data Science |
| 10 | CX1010 | Lỗi | Hợp lệ | `gia_cuoc_vnd = -45000` nhận giá trị âm (< 0) | Tài chính |

**Cặp chấm chéo là:** Dòng 8
**Một dòng hai cặp ghi khác nhau, và nhóm chốt thế nào:** Dòng 8 (`CX1008`, `TX0023-B`) ban đầu phân loại là Hợp lệ do sai mẫu `TX00XX`, sau khi đối chiếu khái niệm sáu chiều chốt lại là Nghi vấn về tính Duy nhất (nghi cùng một tài xế với `TX0023`).
