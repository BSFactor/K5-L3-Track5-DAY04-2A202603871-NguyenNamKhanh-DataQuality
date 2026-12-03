# Nhật ký sự cố chất lượng dữ liệu · Nhóm BSFactor

> Mỗi sự cố một mục, đánh mã DQ-1, DQ-2… theo thứ tự. Lab 4 cần ít nhất một mục cho lỗi nặng nhất của tuần 48.
> Skill 3 nháp, nhóm duyệt. Mỗi lần "vì sao" dẫn một dữ kiện trong danh sách, ví dụ "(D2)". Thiếu dữ kiện thì dừng và ghi **Cần hỏi thêm:**, không bịa.
> Nhánh xương cá chọn một trong: con người, quy trình, hệ thống, dữ liệu đầu vào, đo lường, môi trường.
> Owner là chức danh nghiệp vụ trong `references/owners.md`, không phải Data Engineering hay IT.
> Đổi dòng tiêu đề dưới đây thành `### DQ-1 · <tên ngắn của sự cố>` rồi điền.

### DQ-1 · Lệch đơn vị tiền tệ nghin_VND ở dữ liệu đối tác HK02 Tuần 48

| Trường | Giá trị |
|---|---|
| Quy tắc trượt | Chưa có quy tắc (API mới kiểm kiểu số nguyên dương, chưa kiểm `don_vi = 'VND'` và miền giá trị tối thiểu) |
| Phát hiện lúc, bởi | 2026-11-30 06:00 · Hồ sơ chất lượng dữ liệu Tuần 48 (`caseco-dq-profile` + `scripts/profile.py`) |
| Mức độ | 1 · Làm hụt 99,9% doanh thu của toàn bộ 15 giao dịch đối tác HK02 trên bảng tổng hợp doanh thu theo kênh |
| Owner | Giám đốc Tài chính |
| SLA | 2 giờ, chặn cách ly khẩn cấp |
| Ảnh hưởng | Bảng `doanh_thu_theo_kenh`, báo cáo chốt sổ Tài chính, đối soát công nợ đối tác HK02 và phân bổ ngân sách Marketing |
| Trạng thái | đang xử lý |

**Dữ kiện:** D1: Trong `thanh_toan_tuan48.csv` có 15 giao dịch thuộc đối tác `HK02` ghi `don_vi = 'nghin_VND'` thay vì `'VND'` (ví dụ `so_tien = 160` thay vì `160000`) và 4 chuyến `HK02` trong `chuyen_di_tuan48.csv` (`CX48150, CX48192, CX48230, CX48306`) ghi `gia_cuoc_vnd` theo nghìn đồng (`26, 90, 105, 107`). D2: Pipeline `doanh_thu_theo_kenh` cộng thẳng `so_tien` mà không kiểm tra hay quy đổi theo `don_vi`, làm hụt 99,9% doanh thu 15 chuyến `HK02`. D3: API tiếp nhận từ `HK02` chỉ kiểm tra kiểu `INTEGER > 0` nên các số hàng chục/trăm theo nghìn đồng vẫn lọt qua. D4: Đầu tuần 48 đối tác `HK02` nâng cấp hệ thống kế toán và đổi payload sang nghìn đồng không báo trước. D5: Giữa CaseCo và `HK02` chưa ký Data Contract ràng buộc cứng `don_vi = 'VND'`, miền giá trị tối thiểu và SLA báo trước tối thiểu 14 ngày.

**5 lần vì sao**

1. Vì sao báo cáo `doanh_thu_theo_kenh` bị hụt 99,9% doanh thu của 15 chuyến thuộc đối tác `HK02`? Vì pipeline cộng thẳng `so_tien` mà không kiểm tra `don_vi` (D2), trong khi 15 giao dịch `HK02` gửi `don_vi = 'nghin_VND'` (D1).
2. Vì sao 15 giao dịch `nghin_VND` và 4 chuyến giá nhỏ (`26, 90, 105, 107`) lại lọt vào kho dữ liệu CaseCo? Vì cổng API tiếp nhận chỉ kiểm tra kiểu `INTEGER > 0`, thiếu kiểm tra `don_vi = 'VND'` và ngưỡng tối thiểu (D3, D1).
3. Vì sao payload từ `HK02` ở Tuần 48 lại đổi từ `VND` sang `nghin_VND`? Vì đầu tuần 48 `HK02` nâng cấp hệ thống kế toán và đổi đơn vị payload sang nghìn đồng (D4).
4. Vì sao `HK02` đổi đơn vị mà CaseCo không biết trước để chặn hoặc cập nhật quy đổi? Vì `HK02` triển khai thay đổi payload mà không thông báo trước cho CaseCo (D4).
5. Vì sao `HK02` có thể tự ý thay đổi đơn vị không báo trước mà không vướng ràng buộc kiểm soát tích hợp? Vì hai bên chưa ký Data Contract quy định cứng `don_vi = 'VND'`, miền giá trị tối thiểu và nghĩa vụ báo trước tối thiểu 14 ngày trước khi đổi schema/đơn vị (D5).

**Nguyên nhân gốc:** Thiếu Hợp đồng chất lượng dữ liệu (Data Contract) và cổng kiểm duyệt thay đổi tích hợp với đối tác bên ngoài bắt buộc `don_vi = 'VND'` và báo trước 14 ngày (D5), kết hợp với API chỉ kiểm kiểu dữ liệu mà thiếu kiểm tra miền giá trị/đơn vị (D2, D3). · **Nhánh xương cá:** Quy trình

**Sửa ở nguồn:** Cách ly ngay 15 dòng `nghin_VND` và 4 chuyến lỗi giá cước khỏi luồng chốt sổ; ký Data Contract với `HK02` bắt buộc `don_vi = 'VND'` và báo trước 14 ngày, đồng thời chặn ngay tại API Gateway mọi bản ghi `don_vi <> 'VND'`. · **Quy tắc mới:** Quy tắc Hợp lệ `thanh_toan.don_vi = 'VND'` đạt 100% (0 dòng vi phạm) trên giao dịch `thanh_cong` mỗi ngày (Owner: Giám đốc Tài chính, trượt mở sự cố Mức 1 cách ly dòng lỗi) kèm quy tắc miền giá trị `chuyen_di.gia_cuoc_vnd >= 5000` khi không có mã `FREE100`. · **Cần hỏi thêm:** Hỏi Quản lý đối tác và Data Engineering vì sao trong 15 chuyến `HK02` sai đơn vị bên `thanh_toan` chỉ có 4 chuyến bị ghi theo nghìn đồng bên `chuyen_di` còn 11 chuyến vẫn ghi đúng VND (hai luồng API tách rời hay nâng cấp giữa chừng).
