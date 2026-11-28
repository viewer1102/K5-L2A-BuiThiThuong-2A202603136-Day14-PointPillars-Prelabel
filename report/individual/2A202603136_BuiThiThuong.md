# Báo cáo Day 14 — Bùi Thị Thường — 2A202603136

- Mã học viên dùng với `--student`: `136`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

### Dự đoán

Tham số tôi dự đoán giảm công sửa nhiều nhất là tăng `score_thr` từ mức mặc định `0.1` lên khoảng `0.3`, kết hợp với `min_points=5`.

### Lý do

Quan sát ảnh BEV của ba frame A cho thấy mô hình tạo khá nhiều box thừa ở vùng xa, ven đường và quanh các vật thể có ít điểm LiDAR. Tổng số box pre-label ban đầu là `39 + 27 + 25 = 91`, trong khi sau khi kiểm tra và sửa trên CVAT còn `22 + 17 + 25 = 64` box. Vì chi phí thêm box cao hơn chi phí xóa box, tôi dự đoán lọc các box có điểm tin cậy thấp bằng cách tăng `score_thr` sẽ giảm công sửa nhiều nhất. Điều kiện `min_points=5` được dự đoán sẽ loại thêm các box ít điểm và dễ là false positive.

Đây là dự đoán được ghi trước khi chạy `scripts/pp_sweep.py`; kết quả thực tế sẽ được đối chiếu sau khi tune.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 35 | 14 | 12 | 30.5 |
| `best_config.json` | 5 | 19 | 10 | 25.5 |

- Tham số thay đổi chính trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`; `min_points` được giữ ở `0`.
- Ba frame A có chi phí sau tune lần lượt là `7.8`, `6.6`, `11.1`; tổng là `25.5`, thấp hơn cấu hình gốc `30.5`.
- Với `score_thr=0.5`, các giá trị `min_points=0, 5, 10` đều cho cùng chi phí `25.5`. Vì vậy kết quả cho thấy `score_thr` là tham số có tác động chính, còn chưa có đủ bằng chứng để kết luận `min_points` giúp thêm. Do chỉ có 3 frame tune, cấu hình vẫn có nguy cơ overfit.

## 3. Trước/sau (bước 8)

![so sánh A](../../d14_136/compare/s01f03.jpg)

- `scripts/pp_compare.py` báo chi phí giảm từ `30.5` xuống `25.5`, tức giảm khoảng `16%` công sửa trên tập A.
- Dự đoán ở mục 1 đúng một phần: tăng `score_thr` đúng là hướng hiệu quả nhất, vì cấu hình tốt nhất tăng ngưỡng lên `0.5` và giảm chi phí. Tuy nhiên, `min_points=5` không tạo thêm cải thiện so với `min_points=0`.
- Ảnh compare của ba frame A nằm trong `d14_136/compare/`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_136/frames_B.txt --config d14_136/best_config.json --gt d14_136/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 32 | 19 | 20 | 38.6 |

- So với cấu hình gốc, chi phí tập B giảm từ `102.5` xuống `38.6`, tương đương giảm khoảng `62%`.
- Công thức chi phí là `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`; số đo trên tập B gồm 32 box xóa, 19 box thêm và 20 box sửa.
- Ảnh compare của 12 frame B nằm trong `d14_136/compare_B/`.

## 5. Giới hạn

- Chỉ có 3 frame tune nên cấu hình có thể bị overfit.
- Mô hình được huấn luyện trên KITTI nên có thể bỏ sót Pedestrian/Cyclist và không phân biệt tốt Truck/Bus.
- Chi phí trong bài là công thức đánh giá, chưa phải thời gian sửa nhãn thực tế.
