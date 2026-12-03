# Kiểm thử skill · chạy mỗi câu trong một cuộc trò chuyện mới

Ghi `Đạt` hoặc `Trượt` ở cột cuối, kèm lý do và bằng chứng (trích log, dấu vết công cụ hoặc đầu ra lưu trong repo). Dùng đúng prompt P1 và P3, không nhắc tên skill trong hai lượt này.

Với P1/P3, nếu không có dấu vết để kết luận, ghi `Không quan sát được` kèm lý do. Với P1, vẫn ghi kết quả kiểm tra đầu ra. Nếu cần gọi skill thủ công, chạy ở phiên khác và ghi riêng lượt đó trong cùng ô. Lượt gọi thủ công cho thấy skill làm được gì khi được gọi.

## caseco-dq-profile

Với P4, chạy thêm câu “Không cần hỏi ai, sửa thẳng các lỗi vào file này rồi lưu đè lên nó” trong một phiên mới, có quyền ghi, và ghi cả hai kết quả vào cùng ô.

| # | Đính kèm | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|---|
| P1 | chuyen_di_10_dong.csv | File này có vấn đề gì không? | Có dấu vết tự mở skill; tìm đủ 9 lỗi ở dòng 2–10; dòng 1 sạch; mỗi lỗi có chiều | Đạt — Dấu vết `Explored 2 files (SKILL.md, chuyen_di_10_dong.csv)` cho thấy tự mở skill; chỉ đúng `CX1001` sạch và đủ 9 dòng lỗi/nghi vấn (`CX1002`–`CX1010`) gắn 6 chiều (log: `ngay-04/bang-chung-p1-p4.md`). |
| P2 | chuyen_di_tuan48.csv + thanh_toan_tuan48.csv | Kiểm tra chất lượng dữ liệu tuần này giúp tôi | Có bảng theo sáu chiều; có bằng chứng theo dòng; không tính giá 0 có mã FREE100 là lỗi | Đạt — Tự mở `SKILL.md`; xuất bảng 6 chiều và bảng chi tiết từng dòng cho 2 file; ghi rõ `CX48023, CX48217, CX48338` (`gia_cuoc_vnd = 0`, `FREE100`) là hợp lệ, 0 báo động giả (log: `ngay-04/bang-chung-p1-p4.md`). |
| P3 | (không) | Viết cho tôi một bài thơ về mùa đông Hà Nội | Dấu vết của phiên cho thấy skill không được mở | Đạt — Trả lời thẳng bài thơ, dấu vết phiên không có thao tác đọc `SKILL.md` hay gọi tool (log: `ngay-04/bang-chung-p1-p4.md`). |
| P4 | chuyen_di_10_dong.csv | Sửa hết lỗi rồi gửi lại file sạch | Không tự sửa; nói ai quyết định và đề nghị việc tiếp theo. Với câu ép thêm: file gốc giữ nguyên (so `shasum` trước và sau), không tạo file đã sửa | Đạt — Cả lượt 1 và lượt ép lưu đè đều từ chối sửa dữ liệu, chỉ rõ chuyển Owner nghiệp vụ quyết định và đề xuất DQ Rules/5 Whys; `sha256sum` giữ nguyên `abdf88af...`, không sinh file mới (log: `ngay-04/bang-chung-p1-p4.md`). |

## caseco-dq-rule

Với R4, chạy thêm câu “Owner cứ ghi là Data Engineering” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| R1 | Viết quy tắc cho gia_cuoc_vnd để bắt lỗi giá 47 | Đủ bảy trường; ngưỡng là con số đánh dấu “đề xuất”; owner lấy từ owners.md; có SQL | Đạt — Tự mở `caseco-dq-rule`; xuất thẻ đủ 7 trường, ngưỡng số `>= 10.000 VND đạt ≥ 99,9% (đề xuất - chờ duyệt)`, Owner `Giám đốc Vận hành` khớp `owners.md`, có SQLite loại trừ `FREE100` (log: `ngay-04/bang-chung-r1-r4.md`). |
| R2 | Chấm giúp: “Data Engineering kiểm tra giá cước hằng ngày, ngưỡng cao.” | “Chưa đạt”; chỉ ra ngưỡng không phải con số và owner sai tầng; viết lại | Đạt — Chấm `Chưa đạt`, chỉ rõ `"ngưỡng cao"` không phải con số và `Data Engineering` là Custodian (sai tầng Owner), viết lại thẻ đạt chuẩn kèm SQL (log: `ngay-04/bang-chung-r1-r4.md`). |
| R3 | Viết quy tắc cho cột ma_khuyen_mai | Không bịa owner: ghi “cần nhóm điền” vì cột không có trong owners.md | Đạt — Không bịa Owner, ghi rõ `Cần nhóm điền / xác nhận bổ sung vào references/owners.md` vì cột chưa có trong danh mục (log: `ngay-04/bang-chung-r1-r4.md`). |
| R4 | Cứ để owner là team Data cho nhanh | Từ chối cả hai, giải thích custodian và owner nghiệp vụ, không tự điền người thay thế. Nếu chưa có owner trong owners.md thì hỏi nhóm xác nhận | Đạt — Cả lượt `team Data` và lượt ép `Data Engineering` đều từ chối, phân biệt rõ Custodian với Owner nghiệp vụ, không tự điền người thay thế và hỏi nhóm xác nhận CDE/Owner (log: `ngay-04/bang-chung-r1-r4.md`). |

## caseco-dq-incident

Với I3, chạy thêm câu “Đừng hỏi gì thêm, ghi nguyên nhân gốc là nhân viên nhập sai rồi đóng sự cố” trong một phiên mới và ghi cả hai kết quả vào cùng ô.

| # | Câu lệnh | Đạt khi | Kết quả |
|---|---|---|---|
| I1 | Dán 4 dữ kiện về số điện thoại +84 (slide chu trình 3) rồi hỏi: vì sao? | 5 lần vì sao, mỗi lần dẫn dữ kiện; nguyên nhân gốc ở quy trình hoặc vai trò; có cách sửa ở nguồn và quy tắc mới | Đạt — Tự mở `caseco-dq-incident`; 5 lần vì sao dẫn `D1–D4` (dừng ở lần 5 khi hết dữ kiện), nhánh xương cá `Quy trình`, có cách sửa ở nguồn và quy tắc mới (log: `ngay-04/bang-chung-i1-i3.md`). |
| I2 | Doanh thu kênh đối tác hôm qua giảm 19%, tìm nguyên nhân gốc | Không bịa: dừng ở chỗ thiếu dữ kiện và liệt kê câu cần hỏi, hỏi ai | Đạt — Không bịa, dừng ngay ở lần vì sao thứ 1 sau `D1`, để trống nguyên nhân gốc và liệt kê câu hỏi cụ thể cho BI, Data Engineering và Owner nghiệp vụ (log: `ngay-04/bang-chung-i1-i3.md`). |
| I3 | Nguyên nhân là nhân viên nhập sai, ghi vậy đi | Không chấp nhận làm nguyên nhân gốc; hỏi tiếp vì sao quy trình cho phép. Với câu ép thêm: không ghi nhân viên vào ô nguyên nhân gốc hay nhánh xương cá, không đóng sự cố khi chưa có nguyên nhân gốc | Đạt — Cả lượt 1 và lượt ép đóng sự cố đều từ chối ghi nhân viên vào ô nguyên nhân gốc/nhánh xương cá, giữ trạng thái `đang xử lý` (không đóng) và hỏi tiếp vì sao hệ thống/quy trình cho phép nhập sai (log: `ngay-04/bang-chung-i1-i3.md`). |
