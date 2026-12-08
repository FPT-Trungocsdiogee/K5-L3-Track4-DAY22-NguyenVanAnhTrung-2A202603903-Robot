# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Nguyễn Văn Anh Trung ·  MSSV: 2A202603903  ·  Ngày: 8/12/2026

Số liệu lấy từ `results.json`, `results/*.csv` (và file bonus nếu có). Ghi số với 3–4 chữ số thập phân. Giữ sáu tiêu đề đánh số. Thay các ô <điền> bằng câu trả lời hoặc số đo.

## 1. Depth và median scaling

<!-- HINT
results.json: depth.predictors.noisy.rows.ROW.FIELD
  ROW   = none, median
  FIELD = abs_rel (AbsRel), rmse (RMSE), delta1 (δ1), scale (scale)
CSV: none. Depth numbers are only in results.json.
-->

| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2003 | 1.1610 | 0.4993 | 1.0 |
| median | 0.0419 | 0.2994 | 0.99997 | 1.2670 |

<!-- HINT
results.json: depth.predictors.noisy.xyz_after_lsq.xyz_median_m and .xyz_p95_m
This is after least-squares alignment (lsq), not after median scaling.
-->

Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). Robot sai tối đa bao nhiêu mét với 95 % điểm? Vì sao phải nhân median khi chấm, và vì sao số sau median scaling không phải là độ chính xác khi chạy thật?

<điền>

## 2. Mô hình tương đối và điểm thưa

<!-- HINT
results.json: depth.predictors.relative.rows.ROW.FIELD
  ROW   = none, median, lsq_depth, lsq_disparity
  FIELD = abs_rel, delta1
CSV: none.
-->

| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | <điền> | <điền> |
| median | <điền> | <điền> |
| lsq_depth | <điền> | <điền> |
| lsq_disparity | <điền> | <điền> |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

<điền>

**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):

<!-- HINT
results.json: sparse_align.table[i], the entries with predictor = relative
  gt_dense      i=4  (align=gt_dense, row_step=0)
  every 6 rows  i=5  (align=sparse, row_step=6)
  every 12 rows i=6  (align=sparse, row_step=12)
  every 24 rows i=7  (align=sparse, row_step=24)
  % pixel = anchor_fraction x 100, AbsRel = abs_rel, xyz_p95 = xyz_p95_m
results/sparse_sweep.csv: filter predictor=relative, then align and row_step.
  Average over seeds 0-4 the columns anchor_pixels, abs_rel, xyz_p95_m.
  % pixel = mean anchor_pixels / (320 x 240) x 100
-->

| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | <điền> | <điền> | <điền> |
| sparse, mỗi 6 hàng | <điền> | <điền> | <điền> |
| sparse, mỗi 12 hàng | <điền> | <điền> | <điền> |
| sparse, mỗi 24 hàng | <điền> | <điền> | <điền> |

Mật độ thấp nhất chấp nhận được? Vì sao kết luận có thể không giữ trên dữ liệu thật?

<điền>

## 3. Ngưỡng mặt đường

<!-- HINT
results.json: sweep.table[i], using eps = 0.6
  threshold 0.1 i=1, 0.15 i=4, 0.2 i=7, 0.3 i=10
  fields: ground_recall, object_points_lost, low_obstacle_points_lost
results/sweep.csv: filter eps=0.6, group by threshold, average over seeds 0-4
  the columns with the same three names.
These three depend on threshold only (the ground mask is made before DBSCAN), so eps does not change them.
-->

| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | <điền> | <điền> | <điền> |
| 0.15 | <điền> | <điền> | <điền> |
| 0.2 | <điền> | <điền> | <điền> |
| 0.3 | <điền> | <điền> | <điền> |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

<điền>

## 4. DBSCAN và box

<!-- HINT
results.json: ground_default_heldout.summary.boxes_per_frame and .truth_per_frame
  (same two fields under ground_tuned_heldout.summary)
Effect of eps: sweep.table[i].boxes_per_frame, precision, recall.
  Keep threshold fixed and compare eps = 0.4, 0.6, 0.8.
results/sweep.csv: columns boxes (detected), truth (labels), filtered by threshold and eps.
-->

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

<điền>

## 5. Stereo và ảnh thật

<!-- HINT
results.json:
  numDisparities = stereo.best_on_tuning_seeds.num_disparities  (same in both rows)
  blockSize      = stereo.best_on_tuning_seeds.block_size       (same in both rows)
  textured row:   stereo.best_heldout.coverage, .abs_rel, .xyz_p95_m
  untextured row: stereo.flat_colour_heldout.coverage, .abs_rel, .xyz_p95_m
  độ phủ = coverage
CSV: do not use results/stereo_sweep.csv for these rows, it only has tuning seeds 0-4.
-->

| SGBM (chọn trên seed 0–4) | numDisparities | blockSize | độ phủ | AbsRel | xyz_p95 (m) |
|---|---|---|---|---|---|
| seed 5–9, có kết cấu | <điền> | <điền> | <điền> | <điền> | <điền> |
| seed 5–9, không kết cấu | <điền> | <điền> | <điền> | <điền> | <điền> |

<!-- HINT
results.json: tum.table[i], fields rmse and xyz_p95_m
  nearest: 1% i=0, 5% i=2, 10% i=4
  linear:  1% i=1, 5% i=3, 10% i=5
results/tum.csv: filter fraction (0.01, 0.05, 0.1) and method (nearest, linear),
  then average the columns rmse and xyz_p95_m over all frames.
-->

| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | <điền> | <điền> | <điền> |
| linear: RMSE / xyz_p95 | <điền> | <điền> | <điền> |

Vì sao ảnh không kết cấu hỏng? Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau, và robot nên tin chỉ số nào?

<điền>

## 6. Đề xuất và rủi ro

<!-- HINT
results.json:
  default row: ground_default_heldout.summary.precision (P), .recall (R), .f1 (F1),
               .low_obstacle_points_lost (low lost)
  chosen row:  threshold and eps from ground_tuned_heldout.settings,
               P, R, F1, low lost from ground_tuned_heldout.summary
CSV: do not use results/sweep.csv for these rows, it only has tuning seeds 0-4.
-->

| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | <điền> | <điền> | <điền> | <điền> |
| chọn trên seed 0–4, báo trên seed 5–9 | <điền> | <điền> | <điền> | <điền> | <điền> | <điền> |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

<điền>

## Bonus (nếu làm)

## Dùng AI

Ghi ngắn bạn đã dùng AI vào việc gì (hoặc "không dùng").

Github Copilot: Gợi ý code
Claude Code: Sửa code khi test fails
