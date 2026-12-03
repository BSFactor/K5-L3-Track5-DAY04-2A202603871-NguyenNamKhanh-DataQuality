---
name: caseco-dq-profile
description: "Skill này lập hồ sơ chất lượng dữ liệu theo 6 chiều: Chính xác, Đầy đủ, Nhất quán, Kịp thời, Duy nhất, Hợp lệ, chỉ ra các dòng lỗi/nghi vấn mà không sửa file. Sử dụng skill khi người dùng hỏi về vấn đề của file/bảng dữ liệu, kiểm tra chất lượng dữ liệu hay khi người dùng cần làm sạch / sửa lỗi file dữ liệu. Không sử dụng khi người dùng yêu cầu không liên quan đến dữ liệu."
---

# Lập hồ sơ chất lượng dữ liệu CaseCo

Mục tiêu: chỉ ra từng lỗi, ở dòng nào, thuộc chiều nào, với bằng chứng, để owner dữ liệu quyết định. Bạn không sửa dữ liệu.

## Các bước

1. Xác định bảng: chuyến đi, thanh toán hay tài xế.
2. Kiểm tra từng dòng theo sáu câu hỏi bên dưới. Nếu có file CSV, chạy `python3 scripts/profile.py <chuyen_di.csv> --thanh-toan <thanh_toan.csv> --ngay-trich "2026-11-30 06:00"`, đừng đếm bằng mắt. scripts/profile.py nhận tham số đầu tiên là bảng chuyen_di (nếu người dùng chỉ đưa riêng bảng thanh_toan mà không có chuyen_di thì báo rõ giới hạn của profile.py / kiểm tra riêng các cột của thanh_toan, không truyền nhầm thanh_toan.csv vào vị trí tham số chuyen_di và không đếm trùng 1 dòng nghin_VND vào hai chiều).
3. Trình bày theo mẫu đầu ra.

## Sáu câu hỏi, một cho mỗi chiều

| Chiều | Câu hỏi | Kiểm tra ở CaseCo |
|---|---|---|
| Chính xác | Con số có phản ánh đúng điều xảy ra trong thực tế? | So gia_cuoc_vnd với thanh_toan.so_tien của cùng chuyến; nghi lỗi nếu giá quá nhỏ như 47 (nhầm đơn vị nghìn đồng). Giá 0 kèm mã FREE100 thì hợp lệ. |
| Đầy đủ | Có thiếu dòng, thiếu ô nào không? | Lọc các chuyến trang_thai = hoan_thanh rồi đếm ô trống ở gia_cuoc_vnd, ket_thuc_luc, tai_xe_id (ví dụ CX1002). |
| Nhất quán | Các dữ liệu có mâu thuẫn với nhau không? | Trong cùng một dòng, kiểm ket_thuc_luc có sớm hơn dat_luc không; đối chiếu số tiền và trạng thái giữa chuyen_di và thanh_toan (ví dụ CX1004). |
| Kịp thời | Dữ liệu có được đưa ra kịp thời, đúng thời hạn? | Tính ghi_nhan_luc - ket_thuc_luc cho từng chuyến; đánh dấu bản ghi vào kho trễ nhiều giờ hoặc nhiều ngày (ví dụ CX1005). |
| Duy nhất | Cùng một dữ liệu có bị ghi nhiều lần? | Đếm chuyen_id xuất hiện hơn một lần; rà tai_xe_id có hậu tố -B xem có phải cùng một người (ví dụ CX1005, CX1008). |
| Hợp lệ | Giá trị có đang nằm trong khoảng cho phép? | Kiểm kenh, trang_thai, don_vi có thuộc danh mục chuẩn (chữ thường, gạch dưới) không; gia_cuoc_vnd không âm; dat_luc, ket_thuc_luc không ở tương lai (ví dụ CX1003, CX1009, CX1010). |

## Phân biệt lỗi và nghi vấn

Lỗi là khi vi phạm chắc chắn một quy tắc; không cần ai xác nhận.
Ví dụ lỗi: giá cước âm; kênh ngoài danh sách hợp lệ

Nghi vấn là những bất thường cần xác nhận của bên nghiệp vụ
Ví dụ nghi vấn: giá 47 đồng, có thể theo đơn vị nghìn đồng, cần xác nhận. 

## Mẫu đầu ra

- Đưa ra 1 câu tóm tắt ( có bao nhiêu dòng, số dòng sạch, số lỗi, số nghi vấn )
- Đưa ra 1 bảng tổng hợp theo đủ 6 chiều chất lượng
- Đưa ra 1 bảng chi tiết theo từng dòng phát hiện `Dòng | Chiều | Cột | Bằng chứng` 

## Không làm

- Không sửa hay xóa dữ liệu trong câu trả lời.
- Không sửa đè lên file gốc hay tạo file mới "đã làm sạch / đã chuẩn hóa", kể cả khi công cụ có quyền ghi file
- Không tự ý xóa dòng trùng, tự điền giá trị khuyết hay tự đoán giá cước đúng
- Không bịa chức danh Owner dữ liệu hoặc tự chốt ngưỡng nghiệp vụ.

- Thay vào đó hãy giải thích sửa dữ liệu ở file đích sẽ che giấu lỗi nguồn, chỉ rõ cần chuyển báo cáo cho Owner nghiệp vụ quyết định và đề nghị bước tiếp theo. 