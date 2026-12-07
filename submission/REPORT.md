# Báo cáo kiểm định chất lượng Day 21 · Nhóm Hải Đăng (`G01`)

## 1. Phạm vi dữ liệu & quy trình tổng thể

Gói `G01` gồm **3 video** (`g01-c1`: tổng hợp RGB `480f`; `g01-c2`: tổng hợp xám mô phỏng `480f`; `g01-c3`: tổng hợp RGB `480f`, cùng chuẩn CFR `30 fps`) và **12 ảnh landmark** (`9` ảnh trích từ 3 clip + `3` ảnh khuôn mặt thật **LaPa**: `g01-c1r`, `g01-c2r`, `g01-c3r`). Ngoài ra, clip `g01-c1` được gán thêm bản độc lập `replica 2` (`exports/overlap/`) để đo đồng thuận và phân xử. Toàn bộ quá trình tuân thủ schema `dms-lab-v1.1` (50 điểm ID, 7 cụm skeleton trong `group=1`, box `face` + `face_uid=<clip_id>-drv`, track `face_state` với `driver_id=drv-g01`) và đảm bảo không đưa media hay thông tin định danh cá nhân vào thư mục nộp.

## 2. Phân tích các ca khó và cách xử lý

1. **Ảnh thật LaPa góc nghiêng cực lớn (`g01-c1r_lapa_3955689260_0.jpg`, `yaw ≈ +60.2°`):**  
   Nửa mặt bên phải ảnh (`longmayphai` `p5..9`, `matphai` `p22..29`) bị tự che hoàn toàn bởi góc xoay; bản `before` đánh dấu `occluded (pose)` khiến checker phát `2` cờ `VISIBILITY_MIN` (`0 visible`). Tại vòng CP5, hai cụm không quan sát được này được chuyển sang `outside (pose)`, đồng thời giữ `moitrong` với `3` điểm `visible` và `5` điểm `occluded (pose)` (phản ánh đúng mép miệng cong nhìn thấy từng phần). _Hạn chế đã biết:_ theo quy tắc chấm tọa độ LaPa (`STUDENT_LAB.md` §4.4), các điểm `outside` sẽ bị loại tọa độ khi chuẩn hóa và bị tính không đạt nếu đối chiếu với gold tọa độ đầy đủ 50 điểm.
2. **Che khuất do kính râm đen đặc (`g01-c2r_lapa_9241149237_0.jpg`, `g01-c3_f00217.png`, video `g01-c3 [217..246]`):**  
   Trên video tổng hợp `g01-c3` (`30f`), hai mắt dưới tròng kính đen (`eye_left=occluded, eye_right=occluded -> eye=occluded`), không thể quan sát hướng nhìn nên đặt `gaze=unknown`, `eyes_closed_event=unknown`, `phone_event=unknown`, `review_reason=occlusion`. Với ảnh thật `g01-c2r`, bản `before` ban đầu để `occluded (sunglasses)` nhằm giữ tọa độ LaPa nhưng làm phát sinh `2` cờ `VISIBILITY_MIN`; sau CP4/CP5, toàn bộ `16` điểm `mattrai + matphai` trên `g01-c2r` (cùng `16` điểm trên `g01-c3_f00217`) đều đặt thống nhất là `outside (sunglasses)` đúng quy tắc che khuất hoàn toàn tại §4.3.
3. **Che khuất do khẩu trang y tế & tay che một mắt (`g01-c3`):**
   - Khẩu trang xanh (`g01-c3_f00095.png`, video `[70..99]` và `[349..381]`): `moingoai` + `moitrong` đặt `outside (mask)`, `songmui` giữ `p10..11 visible` và `p12..13 occluded (mask)`; trên video giữ `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion`.
   - Tay che `mattrai` (`g01-c3_f00170.png`, video `[164..177]`): giữ `mattrai` ở trạng thái `occluded (hand)` (không chuyển `outside` vì khung xương mặt, cung lông mày và vùng xung quanh hỗ trợ ước lượng vị trí sau tay), đồng thời kéo `longmaytrai` về đúng cung lông mày thật phía trên tay.
4. **Nháy đơn mắt, làm mờ cục bộ & tài xế ra khỏi khung hình:**
   - `g01-c1 [140..147]` (`8f` + ảnh `g01-c1_f00143.png`): mắt trái ảnh nhắm sát đường lông mi (`closed`), mắt phải mở (`open`) -> tổng hợp `eye=unknown`, `review_reason=asymmetric`, `eyes_closed_event=unknown`.
   - `g01-c2 [118..125]` (`8f`): tài xế rời khung hình -> đánh dấu `outside=True` trên track (`visible_track=0`), ngắt nối suy diễn box và sự kiện.
   - `g01-c2` có cả cúi đầu không nhìn điện thoại (`[55..79]`: `head=down, gaze=other`), xoay đầu sang phải (`[162..180]`, `[211..228]`: `head=right, gaze=unknown, review_reason=ambiguous_target`), nhìn điện thoại sát ngưỡng (`[267..295]`, `29f < 30f -> phone_event=false`) và hạ đồng tử nhẹ (`[376..399]`: `gaze=unknown`).
   - `g01-c3 [127..135]` (`9f`): khung hình mờ mạnh (`review_reason=blur`), đặt `unknown` cho các trường mắt/miệng/gaze và 3 sự kiện.
5. **Biên sự kiện cận ngưỡng & chạm biên clip:**  
   Áp dụng chính xác số frame ở `30 fps` (`eyes_closed > 0.5s` cần `>=16f`; `yawn/phone >= 1.0s` cần `>=30f`): xác nhận `g01-c1 eyes_closed` (`18..33` `16f`, `278..293` `16f`) và `g01-c3 yawn` (`282..311` `30f`), giữ `false` cho các đoạn cận ngưỡng (`g01-c1 yawn 331..359` `29f`, `g01-c2 phone 267..295` `29f`, `g01-c3 eyes closed 15..29` `15f` — đoạn này bị bỏ sót trong lượt gán ban đầu và được phát hiện lại khi người gán đối chiếu trực tiếp hình ảnh mí mắt). Đoạn `g01-c1 [468..479]` (`12f` nhắm mắt chạm khung hình cuối) giữ `eyes_closed_event=true` với `status=pending`, `review_reason=partial_event` theo quy tắc kiểm tra biên.
6. **Chỉnh sửa hình học vòng cuối (`qc/final_geometry_fixes.csv`):**  
   Khi rà soát cận cảnh overlay 12 ảnh, phát hiện cụm sống mũi `songmui` (`p10..13`) trên `5` ảnh tổng hợp `c2/c3` (`Task 48 f0..2`, `Task 50 f1..2`) bị lệch khỏi nét sống mũi gốc. Đã căn lại toàn bộ `20` điểm sống mũi (trong đó `12` điểm trước sửa lệch `> 5 px`), xuất lại và kiểm tra khớp `CVAT -> XML -> CSV`.

## 3. Số liệu trước / sau sửa và quyết định QC

| Chỉ số                               | Trước sửa (`before`)                                                                 | Sau sửa (`after`)                                                                    | Thay đổi                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| Phạm vi chuẩn hóa                    | `3` clip (`1440` frame), `12` ảnh (`600` điểm), `4` event (`3 confirmed, 1 pending`) | `3` clip (`1440` frame), `12` ảnh (`600` điểm), `4` event (`3 confirmed, 1 pending`) | Giữ nguyên độ phủ `100%`                                 |
| Tổng cảnh báo `check`                | `7` (`blocker=0, error=0, review=7`)                                                 | **`3`** (`blocker=0, error=0, review=3`)                                             | Hết `4` cờ (`2` ở `c2r`, `2` ở `c1r`), `0` cờ mới        |
| Mục mẫu `A_state_frames` (`n=97`)    | `0` lỗi (`0.0%`)                                                                     | `0` lỗi (`0.0%`)                                                                     | Đạt                                                      |
| Mục mẫu `A_landmark_points` (`n=84`) | `54` lỗi xác nhận (`64.29%`)                                                         | **`0` lỗi (`0.0%`)**                                                                 | Hết toàn bộ lỗi mẫu                                      |
| Mục mẫu `B_events` (`n=4`)           | `0` lỗi (`0.0%`)                                                                     | `0` lỗi (`0.0%`)                                                                     | Đạt                                                      |
| Quyết định `dms_lab qc`              | **`Rework (batch)`**                                                                 | **`Release`** (trên mẫu đã kiểm)                                                     | Đủ `54/54` mục phiếu QC, `review_log` hết trạng thái chờ |

`3` cảnh báo `review` còn lại trong `reports/after/issues.csv` đều đã có bằng chứng và quyết định trong `qc/review_log.csv`: `EVENT_DURATION` biên cuối `g01-c1 468..479` (`false_positive` / giữ `pending`), `VISIBILITY_MIN` vùng `moitrong` trên `g01-c1r` (`false_positive` / chấp nhận ước lượng từng phần), và `VISIBILITY_MIN` mắt trái bị tay che trên `g01-c3 f170` (`false_positive` / giữ `occluded/hand`).

## 4. Đo đồng thuận (`overlap r2` trên `g01-c1`) & phân xử

Bản `overlap` (`g01-c1-r2`) do một thành viên nhóm được phân công gán độc lập bằng thao tác thủ công từ `g01-c1` và 3 ảnh anchor tổng hợp; người gán không xem nhãn chính và không sử dụng AI trong quá trình R2 (chi tiết tại `qc/r2_provenance.md`). Vì vậy, kết quả dưới đây là mức đồng thuận giữa hai người gán, không phải độ chính xác so với gold.

- **State & Event (`480` frame):** đồng thuận `1.0` (`Cohen's κ = 1.0` trên các lớp đa trị) ở toàn bộ các trường state đánh giá; `8` frame `140..147` (`eye / eyes_closed_event = unknown` do nháy lệch mắt) được loại khỏi mẫu đánh giá theo quy tắc. `2` sự kiện đủ ngưỡng (`18..33`, `278..293`) khớp hoàn toàn (`TP=2, FP=0, FN=0, tIoU=1.0, start_err=0, end_err=0`); sự kiện cuối `468..479` (`pending`) tự động loại khỏi phép khớp sự kiện hoàn chỉnh.
- **Landmark (`150` điểm trên `3` ảnh tổng hợp `c1`):** trước phân xử đạt `131/150` trong dung sai `5 px`, `19` điểm lệch (`NME = 0.0114`). Sau phân xử trong `qc/adjudication.csv`, `13` điểm được xác nhận lỗi của bản chính (`primary_rework_use_r2`: sống mũi `p10..13` và khóe/mi dưới mắt mở `p26, p28` ở `f143`) và sửa theo nét ảnh gốc; `6` điểm lệch nhẹ ở viền dày lông mày/khóe môi (`p8, p9, p42`) giữ `both_acceptable`. Sau sửa (`agreement_after_rework.json`), đồng thuận đạt **`144/150` (`NME = 0.0088`)**, còn `6` điểm chấp nhận biến thiên nét vẽ.

## 5. Hạn chế và phạm vi công bố

- **Mẫu kiểm định có chủ đích:** các tỷ lệ `0.0%` lỗi trong `qc_summary.json` chỉ có hiệu lực trên tập mẫu đã rà soát (`97` frame state, `84` điểm landmark định lượng, `4` sự kiện, cộng thêm rà soát trực quan 12 overlay), không phải phép đo đại diện ngẫu nhiên hay đối chiếu gold toàn tập.
- **Ảnh thật LaPa:** `3` ảnh thật chỉ được đánh giá trực quan và tính hợp lệ cấu trúc/visibility; việc giữ hay đổi `outside` theo §4.3 bảo đảm đúng luật che khuất nhưng làm giảm số điểm có tọa độ nếu chấm theo quy chuẩn LaPa §4.4.
- **Cách tạo và kiểm tra nhãn:** nhóm gán box khuôn mặt, landmark, state và event thủ công trên CVAT; không dùng AI, mô hình thị giác máy tính hoặc pre-label tự động để đề xuất hay tạo nhãn. Reviewer là thành viên nhóm, trực tiếp xem các flag và cùng nhóm chốt quyết định QC. Bản overlap R2 cũng được gán thủ công độc lập trước khi đối chiếu với bản chính. Sau khi hoàn tất, nhóm xuất nhãn qua CVAT và dùng `dms_lab` để chuẩn hóa, kiểm tra theo quy tắc và đối chiếu kết quả; các công cụ này không thay thế quyết định gán nhãn của người.

## 6. Phân vai và thời lượng ước tính

| Thành viên | Vai trò và công việc chi tiết | Ước tính |
|---|---|---|
| Nguyễn Hải Đăng | Data engineer / QC và báo cáo: gom ZIP exports từ các annotator; chạy `normalize`, `check`, `compare`; hoàn thành phiếu QC; tổng hợp README và REPORT. | ≈ 30 phút QC + 30 phút báo cáo |
| Nguyễn Tuấn Hưng | Annotator A — c1: chạy `create-tasks --clips c1`; gán task state cho clip c1 và task landmark gồm 3 ảnh tổng hợp cùng 1 ảnh thật; bàn giao bản chính để đối chiếu R2. | ≈ 1 giờ |
| Đặng Minh Quân | Annotator B — c2: chạy `create-tasks --clips c2`; gán clip c2 và task landmark gồm 3 ảnh tổng hợp cùng 1 ảnh thật; hỗ trợ gom và kiểm tra exports. | ≈ 1 giờ |
| Đặng Quốc Thái | Annotator C — c3: chạy `create-tasks --clips c3`; gán clip c3 và task landmark gồm 3 ảnh tổng hợp cùng 1 ảnh thật; hỗ trợ rà soát các flag theo phân công. | ≈ 1 giờ |
| Cao Quang Linh | Annotator độc lập và reviewer/adjudicator: chạy `create-tasks --clips c1 --replica 2`, gán clip c1 và 3 ảnh tổng hợp mà không xem bản chính trước khi hoàn tất R2; sau khi khóa R2, xem từng flag trên CVAT, quyết định `confirmed` / `false_positive` / `unresolved` và phân xử bất đồng c1. | ≈ 1 giờ gán + 45 phút rà soát |

Đây là phân công của nhóm G01 gồm 5 thành viên. Các vai trò hỗ trợ có thể luân phiên theo tiến độ; bản R2 phải được hoàn tất và khóa trước khi người gán xem bản chính hoặc thực hiện rà soát/phân xử.

Thời lượng là ước tính sau khi hoàn thành E1–E4 tại [STUDENT_LAB.md](../STUDENT_LAB.md) §5.1 (khoảng 15 phút). Thực hiện theo các [checkpoint](../CHECKPOINTS.md) để tự kiểm tra trước khi chuyển bước.
