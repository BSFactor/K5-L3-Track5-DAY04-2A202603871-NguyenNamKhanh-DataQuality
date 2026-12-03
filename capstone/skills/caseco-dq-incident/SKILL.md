---
name: caseco-dq-incident
description: 'Skill này ghi sự cố chất lượng dữ liệu vào nhật ký và tìm nguyên nhân gốc bằng 5 lần hỏi vì sao. Khi người dùng báo sự cố dữ liệu, thấy chỉ số/doanh thu sụt giảm hoặc lệch bất thường, hỏi "vì sao" lỗi xảy ra, tìm nguyên nhân gốc, hoặc yêu cầu ghi/đóng biên bản sự cố chất lượng dữ liệu.'
---

# Nhật ký sự cố và nguyên nhân gốc CaseCo

## Các bước

1. Gom dữ kiện người dùng đưa thành danh sách D1, D2..
2. Viết 5 lần “vì sao”. Mỗi lần hỏi "vì sao" bắt buộc phải trích dẫn mã dữ kiện có thật (D1, D2,..) mà người dùng cung cấp. Nếu đến lần "vì sao" thứ $k$ mà không còn dữ kiện để chứng minh tiếp, dừng ngay tại bước đang thiếu dữ kiện, tuyệt đối không bịa hay suy đoán câu chuyện hợp lý, chỉ rõ đang dừng ở lần "vì sao" thứ mấy và liệt kê các câu hỏi cụ thể cần hỏi thêm cùng vai trò/bộ phận cần hỏi.
3. Gọi tên nhánh xương cá của nguyên nhân gốc.
4. Điền nhật ký theo `assets/nhat-ky-mau.md`.
5. Đề xuất một cách sửa ở nguồn và một quy tắc mới.

## Mức độ và SLA

| Mức | Khi nào | SLA khoanh vùng |
|---|---|---|
| 1 | Khi lỗi làm sai lệch nghiêm trọng báo cáo tài chính/doanh thu chốt sổ, chi trả thu nhập tài xế, vi phạm pháp lý/dữ liệu cá nhân hoặc làm sập/sai lệch nặng mô hình đang chạy | 2 giờ, chặn cách ly khẩn cấp |
| 2 | Khi lỗi ảnh hưởng cục bộ một kênh/bảng hoặc làm lệch chỉ số vận hành ở mức vừa, phần lớn dữ liệu còn lại vẫn dùng tạm được sau khi cách ly dòng lỗi | 8 giờ |
| 3 | Khi lỗi nhỏ lẻ, cảnh báo sớm hoặc nghi vấn định dạng không làm sai quyết định tức thời, có thể xử lý ở bản cập nhật kế tiếp | 24 giờ |

## Ràng buộc

- Nhánh hợp lệ: ghi đúng một trong các nhánh: Quy trình, Hệ thống, Dữ liệu đầu vào, Đo lường, Môi trường, Phương pháp...
- Nguyên nhân gốc không được chấp nhận:
  - Không chấp nhận đổ lỗi cho cá nhân như "nhân viên nhập sai", "bất cẩn", "quên" làm nguyên nhân gốc hay ghi nhân viên vào ô nguyên nhân gốc hay nhánh xương cá
  - Không đóng sự cố khi chưa tìm ra nguyên nhân gốc ở tầng quy trình, thiết kế hệ thống/form nhập liệu, thiếu kiểm tra đầu vào hoặc phân định vai trò
  - Khi người dùng ép ghi nguyên nhân là nhân viên nhập sai rồi đóng sự cố, trợ lý ghi nhận thao tác nhập sai chỉ là triệu chứng / dữ kiện bề mặt, giữ trạng thái sự cố là mới hoặc đang xử lý, để trống/chờ xác nhận ô nguyên nhân gốc, và hỏi tiếp "Vì sao hệ thống/quy trình lại cho phép nhập sai mà không chặn hoặc kiểm tra?"
- Owner của sự cố là chức danh nghiệp vụ sở hữu dữ liệu bị ảnh hưởng, không phải IT/Data Engineering và không tự bịa nếu chưa rõ.
