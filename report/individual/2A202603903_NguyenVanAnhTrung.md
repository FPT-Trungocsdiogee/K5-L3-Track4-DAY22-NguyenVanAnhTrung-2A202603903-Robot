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




## 2. Mô hình tương đối và điểm thưa



| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7454| 0.0 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 0.99997 |

- Vì sao `lsq_disparity` tốt hơn? 
  - a / depth + b là đường thẳng theo biến 1/depth.
  - median khớp 1 ẩn, lsq_depth và lsq_disparity khớp 2 ẩn
  - lsq_depth và lsq_disparity cùng số ẩn nhưng kết quả khác nhau. Khác biệt nằm ở lsq_disparity bám s·pred + t ≈ 1/gt, nhưng lsq_depth bám theo s·(1/pred) + t ≈ gt. Vì 1/pred = depth/(a + b·depth) không tuyến tính theo depth, lỗi hệ thống vẫn còn
  - Dẫn chứng: AbsRel giảm từ 0.1222 (median) → 0.0786 (lsq_depth) → 0.0397 (lsq_disparity)
- Mô hình metric cần căn chỉnh thế nào?
  - Nếu chỉ lệch thang đo thì median scaling đủ
  - Nên báo thêm hàng `none` khi chấm, vì đó là số dùng được khi không có GT




**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):


| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | 90.98 | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54 | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76 | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88 | 0.0399 | 0.6944 |

- Mật độ thấp nhất chấp nhận được? 
  - Chọn **1.88 %** (mỗi 24 hàng), mật độ thấp nhất đã thử. Tiêu chí: `xyz_p95` lệch không quá 0.005 m so với `gt_dense`.
  - Ở 1.88 %, AbsRel là 0.0399 (`gt_dense`: 0.0397) và `xyz_p95` là 0.6944 m (`gt_dense`: 0.6929 m), chỉ lệch khoảng 0.0015 m. Hai mức 7.54 % và 3.76 % cũng đạt nhưng cần nhiều điểm hơn mà sai số gần như không đổi.
- Vì sao kết luận có thể không giữ trên dữ liệu thật?
  - Nhiễu giả lập có độc lập giữa các pixel. Nhiễu của mô hình thật không độc lập vì nó có tương quan: cả một vùng có thể lệch cùng chiều.
  - Điểm LiDAR thật phân bố trên ảnh dày hơn so với cách lấy mẫu ở `sparse_lidar_like`, vì chúng thường bị dồn một vài hàng, không trải đều như cái trên
  - Một cặp s, t không đủ cho cả ảnh thật





## 3. Ngưỡng mặt đường


| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

- Nhận xét đánh đổi:
  - Khi threshold tăng từ 0.1 lên 0.3, `ground_recall` tăng (0.9665 → 0.9999, tốt) nhưng `object_points_lost` (0.0270 → 0.1291) và `low_obstacle_points_lost` (0.2286 → 0.9798) cũng tăng (xấu). Chướng ngại thấp chỉ cao 0.2–0.35 m nên ngưỡng 0.3 m nuốt gần hết, và điểm đã gán là mặt đường bị loại trước DBSCAN nên không thể thành box. Ngược lại, ngưỡng quá nhỏ làm mặt đường dốc, cong không khớp hết một mặt phẳng, phần sót lại thành cụm giả (ở `eps` 0.6: 82.2 box/khung với 0.1 so với 41.8 với 0.15).
- Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?
  - Đặt mức `low_obstacle_points_lost` tối đa là 0.25, nên trong các ngưỡng đã thử chỉ có **0.1** đạt (0.2286). Cái giá là `ground_recall` giảm còn 0.9665, tức nhiều điểm mặt đường lọt vào bước gom cụm và sinh thêm box giả.




## 4. DBSCAN và box

<!-- HINT
results.json: ground_default_heldout.summary.boxes_per_frame and .truth_per_frame
  (same two fields under ground_tuned_heldout.summary)
Effect of eps: sweep.table[i].boxes_per_frame, precision, recall.
  Keep threshold fixed and compare eps = 0.4, 0.6, 0.8.
results/sweep.csv: columns boxes (detected), truth (labels), filtered by threshold and eps.
-->

- Số box mỗi khung so với số box nhãn:
  - Trên seed 5–9, cấu hình mặc định cho 38.2 box/khung và cấu hình F1 cao nhất (0.3 / 0.8) cho 15.0, trong khi chỉ có 9.2 box nhãn. Cột, tường, chướng ngại thấp không có nhãn nên cụm trên chúng bị tính là false positive, làm giảm precision (0.1937 ở mặc định) chứ không trực tiếp làm giảm recall.
- Khi nào DBSCAN gộp hoặc tách vật?
  - DBSCAN gộp hai vật khi có chuỗi điểm lõi nối chúng với các bước không quá `eps`, và tách một vật khi giữa các phần của nó có khoảng trống lớn hơn `eps`. Ở threshold 0.15 (seed 0–4), `eps` 0.4 / 0.6 / 0.8 cho 23.6 / 41.8 / 37.2 box/khung: tôi suy đoán từ 0.4 lên 0.6 nhiều nhóm điểm thưa đủ `min_points` để thành cụm thay vì nhiễu, còn từ 0.6 lên 0.8 các mảnh bắt đầu gộp lại.
- `eps` nên đổi theo khoảng cách thế nào? (suy luận, bài chỉ thử `eps` cố định)
  - Khoảng cách giữa hai điểm LiDAR kề nhau tăng gần tỉ lệ với tầm xa: với bước phương vị 0.4°, nó khoảng 0.07 m ở 10 m và 0.28 m ở 40 m. Vì vậy nên cho `eps` tăng theo khoảng cách, nhỏ ở gần để không gộp vật và lớn hơn ở xa để không tách hoặc bỏ sót vật.


## 5. Stereo và ảnh thật


| SGBM (chọn trên seed 0–4) | numDisparities | blockSize | độ phủ | AbsRel | xyz_p95 (m) |
|---|---|---|---|---|---|
| seed 5–9, có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| seed 5–9, không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |


| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | 0.1455 / 0.1416 | 0.0917 / 0.0537 | 0.0718 / 0.0329 |
| linear: RMSE / xyz_p95 | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

- Cấu hình SGBM:
  - `numDisparities` 32, `blockSize` 7 được chọn vì có `xyz_p95` nhỏ nhất (0.6845 m) trên seed 0–4 trong các cấu hình có độ phủ ≥ 0.8.
- Vì sao ảnh không kết cấu hỏng?
  - Trên mặt màu phẳng, các khối ứng viên dọc cùng một hàng gần như giống nhau nên SGBM không phân biệt được đâu là điểm tương ứng. Độ phủ giảm từ 0.8935 xuống 0.7721, còn AbsRel tăng từ 0.0428 lên 0.2884 và `xyz_p95` từ 0.6708 m lên 4.7306 m, dù hai chỉ số sai số này chỉ tính trên những pixel SGBM có trả depth.
- Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau?
  - `linear` nội suy bắc cầu qua mép giữa tiền cảnh và hậu cảnh, tạo các điểm "bay" nên p95 cao hơn (ở 1 %: 0.2621 so với 0.1416 m). `nearest` giữ depth của một trong hai phía, nhưng khi chọn nhầm phía thì sai cả bước nhảy depth; RMSE bình phương sai số nên phạt nặng các lỗi lớn đó (0.1455 so với 0.1268 m).
- Robot nên tin chỉ số nào?
  - Tôi tin `xyz_p95` hơn và chọn `nearest`, vì nó đo sai số 3D theo mét ở phần đuôi, nơi các điểm sai có thể gây va chạm hoặc tạo vật cản ảo. Tuy nhiên p95 không cho biết 5 % điểm còn lại sai đến mức nào.




## 6. Đề xuất và rủi ro


| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.2 | 0.8 | 0.3558 | 0.8043 | 0.4933 | 0.6321 |

- Lý do chọn:
  - Trên seed 0–4, chọn F1 cao nhất trong các cấu hình có `low_obstacle_points_lost` ≤ 0.6, được threshold 0.2 / `eps` 0.8 (F1 0.3333, low lost 0.5866); cấu hình 0.3 / 0.8 có F1 cao hơn (0.5045) nhưng mất 0.9798 điểm vật thấp. Trên seed 5–9, so với mặc định, P tăng từ 0.1937 lên 0.3558 và F1 từ 0.3122 lên 0.4933 với R giữ 0.8043, đổi lại low lost xấu hơn (0.4547 → 0.6321). Đây là thỏa hiệp cho phát hiện ô tô và người; robot bắt buộc tránh vật thấp nên dùng ngưỡng 0.1 như ở câu 3.
- Một rủi ro khi chuyển sang dữ liệu thật:
  - Mặt đường thật có dốc, lề và gờ nên một mặt phẳng RANSAC duy nhất có thể vừa để sót mặt đường thành box giả, vừa nuốt mất vật thấp. Tôi sẽ kiểm tra bằng cách chạy ít nhất 20 khung KITTI, xem số box và recall theo từng dải khoảng cách, và so với Patchwork++.





## Bonus (nếu làm)

## Dùng AI

Ghi ngắn bạn đã dùng AI vào việc gì (hoặc "không dùng").

Github Copilot: Gợi ý code
Claude Code: Gợi ý sửa code khi test fails, phân tích đầu vào, đầu ra của từng hàm, gợi ý các bước và gợi ý các trường thông tin mang từ `src/robot/results` vào báo cáo và viết gợi ý trả lời câu hỏi, viết nháp câu trả lời cho câu 3–6
