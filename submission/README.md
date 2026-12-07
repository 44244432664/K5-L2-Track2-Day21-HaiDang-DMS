# Bài nộp Day 21 · DMS · Nhóm Hải Đăng (`G01`)

Thư mục `submission/` chứa toàn bộ nhãn chuẩn hóa, tệp xuất CVAT đã làm sạch metadata cá nhân (`before`, `after`, `overlap`), manifest, kết quả kiểm tra và hồ sơ QC của nhóm **G01**. Không chứa video `.mp4`, ảnh `.png`/`.jpg`, gói đề hoặc `.env`.

## 1. Phiên bản công cụ & chuẩn áp dụng

| Thành phần                        | Phiên bản / Cấu hình                                                                                                                | Ghi chú                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Toolkit                           | `dms_lab 1.1.0`                                                                                                                     | Khớp `pyproject.toml` và `normalization_report.json`                              |
| Guideline                         | `dms-lab-v1.1`                                                                                                                      | `config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`                             |
| CVAT local                        | `2.83.0` (`http://localhost:8080`)                                                                                                  | Preflight trả `0 FAIL, 1 WARN` (chênh với bản chuẩn `2.75`)                       |
| Python & Môi trường               | `Python 3.11.9` (`.venv`), `FFmpeg 9.1`                                                                                             | Chạy trên Windows với `PYTHONUTF8=1`                                              |
| Mô hình AI local hỗ trợ pre-label | **InsightFace `buffalo_l`** (`det_10g.onnx`, `2d106det.onnx`, `1k3d68.onnx`)                                                        | `onnxruntime 1.31.0`, `CPUExecutionProvider`; ảnh & tọa độ giữ hoàn toàn trên máy |
| Công cụ hỗ trợ quy trình          | `Antigravity` / `Codex` hỗ trợ pre-label, rà soát và đóng gói theo các bước đã công bố; bản overlap `r2` do thành viên gán thủ công | Nguồn gốc R2 tại `qc/r2_provenance.md`                                            |

## 2. Cấu trúc thư mục `submission/`

- `manifest/`: `clips.csv`, `frame_map.csv` của gói `G01` (`3` video `480` frame @ `30 fps` + `12` ảnh anchor gồm `9` ảnh tổng hợp và `3` ảnh thật LaPa).
- `exports/before/` (`6` ZIP) & `exports/after/` (`6` ZIP): toàn bộ xuất annotations-only (`state` + `landmark`) cho Tasks `45..50`, đã làm sạch thẻ `<owner>`/`<assignee>`.
- `exports/overlap/` (`2` ZIP): xuất annotations-only bản gán độc lập `replica 2` cho `g01-c1` (`day21-g01-state-g01-c1-r2.zip`, `day21-g01-landmark-g01-c1-r2.zip`).
- `normalized/`: kết quả chuẩn hóa đầy đủ từ `exports/after/` (`states.csv`, `events.csv`, `landmarks.csv`, `faces.csv`, `unknown.csv`, `normalization_report.json`).
- `qc/`:
  - `before/` và `after/`: `issues.csv`, `summary.json`, `report.html` của 2 lượt kiểm tra.
  - `review_log.csv`, `agreement.json`, `agreement_after_rework.json`, `adjudication.csv`, `r2_provenance.md`, `cp4_comparison.json`, `cp5_decision.md`, `final_geometry_fixes.csv`, `final_visual_review.md`, `qc_form.csv`, `qc_input_before.yaml`, `qc_input_after.yaml`, `qc_summary.json`, `visual_review_samples.json`.
- `report.md`: báo cáo phân tích ca khó, số liệu trước/sau sửa, kết quả đồng thuận/phân xử và hạn chế.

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

## 4. Bảng đóng góp

| Thành viên / Tác nhân | Vai trò                           | Đóng góp cụ thể                                                                                                                                              |
| --------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Nguyễn Hải Đăng       | Trưởng nhóm, điều phối & tích hợp | Thiết lập và quản lý CVAT/môi trường, điều phối tiến độ, tổng hợp các exports, kiểm tra đầu ra và hoàn thiện báo cáo nộp.                                    |
| Nguyễn Tuấn Hưng      | Gán chính `g01-c1`                | Gán state/event cho clip `c1` và landmark cho 3 ảnh anchor tổng hợp cùng ảnh LaPa tương ứng; xuất bản chính để đối chiếu overlap.                            |
| Đặng Minh Quân        | Gán chính `g01-c2`                | Gán state/event cho clip `c2` và landmark cho 3 ảnh anchor tổng hợp cùng ảnh LaPa tương ứng.                                                                 |
| Đặng Quốc Thái        | Gán chính `g01-c3`                | Gán state/event cho clip `c3` và landmark cho 3 ảnh anchor tổng hợp cùng ảnh LaPa tương ứng.                                                                 |
| Cao Quang Linh        | Gán độc lập `replica 2`           | Tự gán overlap `r2` cho `g01-c1` và 3 ảnh anchor tổng hợp, không xem nhãn chính và không sử dụng AI; kết quả được dùng để tính đồng thuận và hỗ trợ phân xử. |

Các thành viên phối hợp rà soát QC theo phần việc được giao; người phụ trách chính tổng hợp kết quả và chốt báo cáo.
