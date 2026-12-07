# Bài nộp Day 21 · DMS · Nhóm Hải Đăng (`G01`)

Thư mục `submission/` chứa toàn bộ nhãn chuẩn hóa, tệp xuất CVAT đã làm sạch metadata cá nhân (`before`, `after`, `overlap`), manifest, kết quả kiểm tra và hồ sơ QC của nhóm **G01**. Không chứa video `.mp4`, ảnh `.png`/`.jpg`, gói đề hoặc `.env`.

## 1. Phiên bản công cụ & chuẩn áp dụng

| Thành phần          | Phiên bản / Cấu hình                    | Ghi chú                                                                                                                                           |
| ------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Toolkit             | `dms_lab 1.1.0`                         | Khớp `pyproject.toml` và `normalization_report.json`                                                                                              |
| Guideline           | `dms-lab-v1.1`                          | `config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`                                                                                             |
| CVAT local          | `2.83.0` (`http://localhost:8080`)      | Preflight trả `0 FAIL, 1 WARN` (chênh với bản chuẩn `2.75`)                                                                                       |
| Python & Môi trường | `Python 3.11.9` (`.venv`), `FFmpeg 9.1` | Chạy trên Windows với `PYTHONUTF8=1`                                                                                                              |
| Người gán nhãn      | Nhóm `G01` gồm Nguyễn Hải Đăng, Nguyễn Tuấn Hưng, Đặng Minh Quân, Đặng Quốc Thái và Cao Quang Linh | Phân công chi tiết và luân phiên vai trò được ghi tại mục 4. |

## 2. Cấu trúc thư mục `submission/`

- `manifest/`: `clips.csv`, `frame_map.csv` của gói `G01` (`3` video `480` frame @ `30 fps` + `12` ảnh anchor gồm `9` ảnh tổng hợp và `3` ảnh thật LaPa).
- `exports/before/` (`6` ZIP) & `exports/after/` (`6` ZIP): toàn bộ xuất annotations-only (`state` + `landmark`) cho Tasks `45..50`, đã làm sạch thẻ `<owner>`/`<assignee>`.
- `exports/overlap/` (`2` ZIP): xuất annotations-only bản gán độc lập `replica 2` cho `g01-c1` (`day21-g01-state-g01-c1-r2.zip`, `day21-g01-landmark-g01-c1-r2.zip`).
- `normalized/`: kết quả chuẩn hóa đầy đủ từ `exports/after/` (`states.csv`, `events.csv`, `landmarks.csv`, `faces.csv`, `unknown.csv`, `normalization_report.json`).
- `qc/`:
  - `before/` và `after/`: `issues.csv`, `summary.json`, `report.html` của 2 lượt kiểm tra.
  - `review_log.csv`, `agreement.json`, `agreement_after_rework.json`, `adjudication.csv`, `r2_provenance.md`, `cp4_comparison.json`, `cp5_decision.md`, `final_geometry_fixes.csv`, `final_visual_review.md`, `qc_form.csv`, `qc_input_before.yaml`, `qc_input_after.yaml`, `qc_summary.json`, `visual_review_samples.json`.
- `REPORT.md`: báo cáo phân tích ca khó, số liệu trước/sau sửa, kết quả đồng thuận/phân xử và hạn chế.

## 3. Lệnh chạy lại kết quả (`python -m dms_lab`)

Chạy từ gốc repo trong PowerShell (đặt `$env:PYTHONUTF8 = "1"`):

```powershell
# 1. Kiểm tra môi trường & chuẩn bị media cục bộ
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21

# 2. Tạo task trên CVAT local và xuất bản trước/sau sửa
python -m dms_lab create-tasks --clips all --apply
python -m dms_lab export --out exports/before
# ... rà soát và sửa nhãn trên CVAT, sau đó xuất lại exports/after ...

# 3. Chuẩn hóa & kiểm tra trước sửa (CP3) và sau sửa (CP4/CP5)
python -m dms_lab normalize --input exports/before --manifest data/manifests --out work/before
python -m dms_lab check --input work/before --out reports/before

python -m dms_lab normalize --input exports/after --manifest data/manifests --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Chuẩn hóa overlap r2, đo đồng thuận & chốt quyết định QC (CP5)
python -m dms_lab normalize --input exports/overlap --manifest data/manifests --out work/overlap
python -m dms_lab check --input work/overlap --out reports/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement_after_rework.json
python -m dms_lab qc --before qc/qc_input_before.yaml --input qc/qc_input_after.yaml --out qc/qc_summary.json

# 5. Tự kiểm tra tái tạo trực tiếp từ gói submission/
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/verify_sub_after
python -m dms_lab check --input work/verify_sub_after --out work/verify_sub_report
```

Ghi chú kiểm thử mã nguồn & offline demo: `python -m pytest -q` (`84 passed, 1 skipped`) và `python -m dms_lab demo rehearse --mode offline` (`PASS`).

## 4. Phân vai và thời lượng ước tính

| Thành viên | Vai trò chính | Phần việc tóm tắt | Ước tính |
|---|---|---|---|
| Nguyễn Hải Đăng | Data engineer / QC và báo cáo | Gom exports, chạy `normalize`, `check`, `compare`, hoàn thành phiếu QC và tổng hợp README/REPORT. | ≈ 30 phút QC + 30 phút báo cáo |
| Nguyễn Tuấn Hưng | Annotator A — c1 | Gán state cho clip c1 và landmark cho 3 ảnh tổng hợp cùng 1 ảnh thật. | ≈ 1 giờ |
| Đặng Minh Quân | Annotator B — c2 | Gán state cho clip c2 và landmark cho 3 ảnh tổng hợp cùng 1 ảnh thật. | ≈ 1 giờ |
| Đặng Quốc Thái | Annotator C — c3 | Gán state cho clip c3 và landmark cho 3 ảnh tổng hợp cùng 1 ảnh thật. | ≈ 1 giờ |
| Cao Quang Linh | Annotator độc lập — R2; reviewer/adjudicator | Gán độc lập c1 và 3 ảnh tổng hợp; sau khi khóa R2, rà soát flag và phân xử bất đồng. | ≈ 1 giờ gán + 45 phút rà soát |

Vai trò hỗ trợ có thể luân phiên; người gán R2 không xem bản chính trước khi hoàn tất bản độc lập.

Thời lượng là ước tính sau khi hoàn thành E1–E4 tại [STUDENT_LAB.md](../STUDENT_LAB.md) §5.1 (khoảng 15 phút). Thực hiện theo các [checkpoint](../CHECKPOINTS.md) để tự kiểm tra trước khi chuyển bước.
