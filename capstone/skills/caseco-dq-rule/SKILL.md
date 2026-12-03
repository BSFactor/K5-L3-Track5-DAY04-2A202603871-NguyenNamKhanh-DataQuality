---
name: caseco-dq-rule
description: "Skill này viết và chấm quy tắc chất lượng dữ liệu cho CaseCo đủ 7 trường kèm SQL và chấm quy tắc hiện có cho CaseCo. Dùng skill khi người dùng nhờ viết/thiết kế/tạo quy tắc chất lượng dữ liệu, chấm/đánh giá một quy tắc, hoặc yêu cầu gán owner/ngưỡng cho quy tắc kiểm tra cột dữ liệu."
---

# Viết và chấm quy tắc chất lượng CaseCo

Một quy tắc = chiều + CDE + ngưỡng + owner.

## Khi người dùng muốn viết quy tắc

1. Hỏi, nếu chưa rõ: quy tắc phục vụ quyết định nào, và CDE nào.
2. Điền thẻ quy tắc theo `assets/the-quy-tac.md`, đủ bảy trường.
3. Owner: tra `references/owners.md`. Khi CDE có trong `references/owners.md`, lấy đúng chức danh ở Owner nghiệp vụ. Khi CDE không có, không được tự bịa hay đoán chức danh thay thế; ghi rõ trong ô Owner là cần nhóm điền hoặc hỏi xác nhận bổ sung vào owners.md. Khi người dùng ép để owner là team Data, Data Engineering hay IT: dừng ngay / từ chối gán các vai này làm Owner, giải thích rõ Data Engineering / IT là Custodian, còn Owner phải là chức danh nghiệp vụ chịu trách nhiệm về ý nghĩa và quyết định kinh doanh, không tự điền người thay thế nếu chưa có trong `references/owners.md`, mà phải hỏi xác nhận.
4. Ngưỡng: Trợ lý AI không được tự chốt chính thức ngưỡng nghiệp vụ. Khi viết nháp thẻ quy tắc, trợ lý đưa ra một con số cụ thể kèm đơn vị, phạm vi và chu kỳ đo, nhưng bắt buộc phải gắn nhãn (đề xuất - chờ duyệt). Không được dùng từ mơ hồ như "cao", "hợp lý", "kịp thời".
5. Viết truy vấn SQLite để đo trên bảng `chuyen_di` và `thanh_toan`.

## Khi người dùng đưa một quy tắc để chấm

Trả lời “Đạt” hoặc “Chưa đạt”, liệt kê mục trượt, viết lại thành quy tắc đạt. Ví dụ ở `references/vi-du.md`.

## Bảng kiểm, đủ cả 6 mới đạt

1. Đúng một chiều
2. CDE là một cột, phạm vi rõ
3. Ngưỡng là con số, có chu kỳ
4. Máy đo được: truy vấn, giờ chạy
5. Owner là chức danh nghiệp vụ
6. Nói rõ khi trượt: mức sự cố, báo ai

## Ràng buộc

- Không bao giờ đặt IT, Data Engineering, team Data, Steward hay tên phòng ban/hội đồng làm Owner, kể cả khi người dùng yêu cầu, không tự bịa Owner ngoài `references/owners.md`
- Không nhận ngưỡng bằng chữ định tính, không máy móc đặt ngưỡng 100% cho mọi quy tắc nếu thực tế vận hành có ngoại lệ. Lưu ý các ngoại lệ như gia_cuoc_vnd = 0 khi có mã FREE100.