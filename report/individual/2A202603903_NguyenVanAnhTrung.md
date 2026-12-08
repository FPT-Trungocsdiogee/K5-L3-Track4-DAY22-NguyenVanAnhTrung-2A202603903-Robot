# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Nguyễn Văn Anh Trung ·  MSSV: 2A202603903  ·  Ngày: 8/12/2026

Số liệu lấy từ `results.json`, `results/*.csv` (và file bonus nếu có). Ghi số với 3–4 chữ số thập phân. Giữ sáu tiêu đề đánh số. Thay các ô <điền> bằng câu trả lời hoặc số đo.

## 1. Depth và median scaling


| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2003 | 1.1610 | 0.4993 | 1.0 |
| median | 0.0419 | 0.2994 | 0.99997 | 1.2671 |


Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). 
- Robot sai tối đa bao nhiêu mét với 95 % điểm? Nó sai tối đa 0.6909m với 95% điểm
- Vì sao phải nhân median khi chấm: Scale 1.27 đang bù cho hệ số tỉ lệ (0.8) trong `noisy`. Sau khi nhân, AbsRel giảm từ 0.2003 xuống 0.0419. Phần sai số còn lại là sai số nhiễu (5%) trên từng pixel
- Vì sao số sau median scaling không phải là độ chính xác khi chạy thật?: Scale được tính bằng `median(gt) / median(pred)`, robot không có đại lượng đó khi đang chạy. Nếu không có nguồn đo khác để căn, số dùng được là hàng none (AbsRel 0.2003).

-->



## 2. Mô hình tương đối và điểm thưa



| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7453| 0.0 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 0.99997 |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:123   predictor relative trả về gì
  [2] src/robot/README.md:129   vì sao căn chỉnh trong không gian disparity
  [3] src/robot/README.md:133   mô hình metric cần căn chỉnh thế nào
  [4] src/robot/perc3d/predict.py:16   hàm relative
  [5] src/robot/perc3d/metrics.py:84   fit_scale_shift

GỢI Ý
Vì sao lsq_disparity, đọc [1] [2] [4]:
  - a / depth + b là đường thẳng theo biến nào?
  - median khớp mấy ẩn? lsq_depth và lsq_disparity khớp mấy ẩn?
  - lsq_depth và lsq_disparity cùng số ẩn nhưng kết quả khác nhau. Khác biệt nằm ở đâu?
  - Dẫn chứng bằng AbsRel của ba hàng trong bảng.
Mô hình metric, đọc [3] [5]: nếu chỉ lệch thang đo thì phép chỉnh nào đủ?
  Nên báo thêm hàng nào khi chấm, và vì sao?
-->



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
| gt_dense | 90.98 | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54 | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76 | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88 | 0.0399 | 0.6944 |

- Mật độ thấp nhất chấp nhận được? 
- Vì sao kết luận có thể không giữ trên dữ liệu thật?

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:135   mục 2b: căn bằng điểm LiDAR thưa
  [2] src/robot/README.md:139   khác biệt giữa predictor giả lập và dữ liệu thật
  [3] src/robot/perc3d/camera.py:180   sparse_lidar_like (cách lấy mẫu hàng, cột)
  [4] src/robot/perc3d/predict.py:16   nhiễu được cộng thế nào
  [5] src/robot/run_all.py:259         run_sparse
  [6] RUBRIC.md:13                     yêu cầu nêu mật độ tối thiểu và lý do

GỢI Ý
Mật độ thấp nhất, đọc [1] [6]: AbsRel và xyz_p95 của từng hàng sparse lệch gt_dense bao nhiêu?
  Nêu mức lệch bạn chấp nhận, rồi chọn mật độ. Đừng kết luận về mật độ chưa được thử.
Dữ liệu thật, đọc [2] [3] [4]:
  - Nhiễu giả lập có độc lập giữa các pixel không? Nhiễu của mô hình thật thì sao?
  - Điểm LiDAR thật phân bố trên ảnh thế nào so với cách lấy mẫu ở [3]?
  - Một cặp s, t có đủ cho cả ảnh thật không?
-->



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
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:170   cảnh tổng hợp: mặt đường, chướng ngại thấp
  [2] src/robot/README.md:188   định nghĩa ground_recall, object_points_lost, low_obstacle_points_lost
  [3] src/robot/perc3d/lidar.py:14     ground_plane (threshold dùng ở đâu)
  [4] src/robot/perc3d/lidar.py:300    detect (thứ tự tách mặt đường rồi gom cụm)
  [5] src/robot/perc3d/data.py:25      ground_height (độ dốc, độ cong)
  [6] src/robot/perc3d/data.py:72      synthetic_frame (kích thước chướng ngại thấp)

GỢI Ý
Đánh đổi, đọc [2] [3]: khi threshold tăng, mỗi cột tăng hay giảm? Cột nào muốn cao, muốn thấp?
  - So threshold với chiều cao chướng ngại thấp ở [1] [6].
  - Điểm bị gán là mặt đường đi đâu trước DBSCAN? Xem [4].
  - Mặt đường dốc và cong [5] ảnh hưởng gì khi threshold quá nhỏ?
Chọn ngưỡng: đặt mức low_obstacle_points_lost tối đa trước, rồi chọn trong các ngưỡng đã thử.
  Nêu cái giá ở ground_recall.
-->



## 4. DBSCAN và box

<!-- HINT
results.json: ground_default_heldout.summary.boxes_per_frame and .truth_per_frame
  (same two fields under ground_tuned_heldout.summary)
Effect of eps: sweep.table[i].boxes_per_frame, precision, recall.
  Keep threshold fixed and compare eps = 0.4, 0.6, 0.8.
results/sweep.csv: columns boxes (detected), truth (labels), filtered by threshold and eps.
-->

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:170   vật nào có box nhãn, vật nào không
  [2] src/robot/README.md:186   box thẳng trục và ngưỡng BEV IoU 0,3
  [3] src/robot/README.md:229   nguyên văn câu hỏi 4
  [4] src/robot/perc3d/lidar.py:113    dbscan (eps, min_points)
  [5] src/robot/perc3d/lidar.py:155    cluster_boxes
  [6] src/robot/perc3d/lidar.py:256    evaluate_boxes (tp, fp, fn)
  [7] src/robot/perc3d/data.py:14      góc các tia và bước phương vị của LiDAR

GỢI Ý
Số box, đọc [1] [6]: cụm trên vật không có nhãn được tính là gì? Ảnh hưởng precision hay recall?
Gộp và tách, đọc [4] [5]:
  - Hai vật cách nhau nhỏ hơn eps thì sao?
  - Một vật có khoảng trống giữa các điểm lớn hơn eps thì sao?
  - Dẫn chứng bằng số box ở eps = 0,4 / 0,6 / 0,8 với cùng threshold.
eps theo khoảng cách, đọc [3] [7]: khoảng cách giữa các điểm thay đổi thế nào khi vật ở xa?
  Bài chỉ thử eps cố định, nên ghi rõ phần này là suy luận.
-->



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
| seed 5–9, có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| seed 5–9, không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |

<!-- HINT
results.json: tum.table[i], fields rmse and xyz_p95_m
  nearest: 1% i=0, 5% i=2, 10% i=4
  linear:  1% i=1, 5% i=3, 10% i=5
results/tum.csv: filter fraction (0.01, 0.05, 0.1) and method (nearest, linear),
  then average the columns rmse and xyz_p95_m over all frames.
-->

| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | 0.1455 / 0.1416 | 0.0917 / 0.0537 | 0.0718 / 0.0329 |
| linear: RMSE / xyz_p95 | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

Vì sao ảnh không kết cấu hỏng? Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau, và robot nên tin chỉ số nào?

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:141   Bước 2c: stereo SGBM
  [2] src/robot/README.md:149   vai trò của kết cấu
  [3] src/robot/README.md:155   tiêu chí chọn numDisparities và blockSize
  [4] src/robot/README.md:157   Bước 2d: ảnh TUM, nearest và linear
  [5] src/robot/README.md:127   vì sao đuôi p95 quan trọng
  [6] src/robot/perc3d/stereo.py:13    sgbm (pixel không khớp là NaN)
  [7] src/robot/perc3d/camera.py:62    _texture
  [8] src/robot/perc3d/tum.py:52       interpolate
  [9] src/robot/run_all.py:321         run_stereo

GỢI Ý
Không kết cấu, đọc [1] [2] [6]: trên mặt màu phẳng, các khối ứng viên có phân biệt được không?
  So độ phủ, AbsRel, xyz_p95 của hai hàng. AbsRel và p95 được tính trên những pixel nào?
RMSE và p95, đọc [4] [8]:
  - linear và nearest làm gì ở mép giữa tiền cảnh và hậu cảnh?
  - RMSE và p95 mỗi chỉ số nhạy với phần nào của phân bố sai số?
Robot nên tin chỉ số nào, đọc [5]: gắn lựa chọn với việc tránh va chạm,
  và nêu điều chỉ số đó vẫn không cho biết.
-->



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
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.2 | 0.8 | 0.3558 | 0.8043 | 0.4933 | 0.6321 |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

<!-- ANSWER HINT
TÀI LIỆU THAM KHẢO
  [1] src/robot/README.md:198   cảnh báo: F1 cao nhất chưa chắc là lựa chọn tốt
  [2] src/robot/README.md:200   Bước 4: quét tham số và chọn thiết lập
  [3] src/robot/README.md:208   vì sao chọn trên seed 0–4, báo trên seed 5–9
  [4] src/robot/README.md:214   khi nào cần results/ground_choice.json
  [5] src/robot/run_all.py:214         run_sweep
  [6] RUBRIC.md:13                     điểm phần quét và chọn thiết lập
  [7] src/robot/RULES.md:10            quy tắc seed tuning và seed giữ lại

GỢI Ý
Lý do chọn, đọc [1] [2] [6]: tiêu chí là F1 cao nhất hay có xét thêm low lost?
  - So hàng mặc định với hàng đã chọn: được gì, mất gì ở P, R, F1, low lost?
  - F1 chỉ tính trên box ô tô và người. Vật thấp được phản ánh ở số nào?
  - Vì sao không được chọn bằng seed 5–9? Xem [3] [7].
  - Nếu chọn cặp khác hai cấu hình có sẵn, làm theo [4].
Rủi ro: chọn một (mặt đường thật, mật độ điểm và nhiễu, che khuất, box thẳng trục),
  giải thích cơ chế và cách bạn sẽ kiểm tra.
-->



## Bonus (nếu làm)

## Dùng AI

Ghi ngắn bạn đã dùng AI vào việc gì (hoặc "không dùng").

Github Copilot: Gợi ý code
Claude Code: Sửa code khi test fails, phân tích đầu vào, đầu ra, gợi ý cách làm và gợi ý các trường thông tin mang từ `src/robot/results` vào báo cáo và viết gợi ý trả lời câu hỏi
