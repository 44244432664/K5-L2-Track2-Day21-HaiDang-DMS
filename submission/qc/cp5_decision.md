# Quyết định QC cuối CP5

Kết quả hiện tại là `Release` trên mẫu đã kiểm tra. Phiếu 54 mục đã có kết quả và bằng chứng. Trước sửa là `Rework (batch)`; sau các lượt sửa, không còn lỗi xác nhận trong mẫu 97 frame state, 84 điểm landmark và 4 event được xem xét (gồm một event `pending` đúng quy tắc).

Đã xem overlay của đủ 12 ảnh, các mốc chuyển trạng thái của c2/c3 và bằng chứng gán độc lập c1. Danh sách mẫu và giới hạn nằm tại `visual_review_samples.json` và `final_visual_review.md`. Mẫu định lượng được chọn theo ca khó và cảnh báo, nên tỷ lệ không đại diện cho toàn bộ dữ liệu hoặc độ chính xác so với gold.

Bộ `after` mới nhất có 6 ZIP annotations-only đã làm sạch metadata, chuẩn hóa đủ 1440 frame và 600 điểm. Kiểm tra có 0 blocker, 0 error; 3 cảnh báo được chấp nhận theo `review_log.csv`. Hai mươi điểm sống mũi trên 5 ảnh c2/c3 được chỉnh trong lượt cuối, trong đó 12 tọa độ đã vượt dung sai; chi tiết tại `final_geometry_fixes.csv`.

`agreement.json` giữ phép đo độc lập trước phân xử. Bản chính sau sửa dùng thông tin R2, vì vậy `agreement_after_rework.json` phản ánh kết quả sau chỉnh. R2 do Cao Quang Linh gán thủ công, không sử dụng AI; hồ sơ tại `r2_provenance.md`.

Ảnh thật cần giới hạn độ chính xác ước lượng bằng mắt; các điểm `outside` tuân thủ visibility nhưng sẽ mất điểm vị trí theo cách chấm LaPa. Cần nêu trong báo cáo. Media và ảnh review được lưu cục bộ.

Đã kiểm tra đủ 14 ZIP của `before`/`after`/`overlap`; metadata cá nhân đã được làm sạch. Sẵn sàng đóng gói CP6 cùng quyết định về các giới hạn trên.
