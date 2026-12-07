# Hồ sơ nguồn gốc bản gán độc lập R2

- **Người gán:** Cao Quang Linh, thành viên nhóm G01.
- **Phạm vi:** overlap `g01-c1-r2` — video `g01-c1` và 3 ảnh anchor tổng hợp tương ứng.
- **Cách thực hiện:** gán thủ công, độc lập với bản chính. Người gán không xem nhãn chính trước khi hoàn tất R2.
- **Sử dụng AI:** không sử dụng AI, mô hình thị giác máy tính hoặc pre-label tự động để tạo nhãn R2.
- **Đầu ra:** hai gói CVAT annotations-only trong `submission/exports/overlap/` (state và landmark).

Kết quả đồng thuận ban đầu được ghi trong `agreement.json`. Sau khi phân xử và sửa bản chính, kết quả được ghi trong `agreement_after_rework.json`; đây vẫn là phép đo đồng thuận, không phải đánh giá độ chính xác so với gold. Chi tiết bất đồng và quyết định phân xử nằm trong `adjudication.csv`.
