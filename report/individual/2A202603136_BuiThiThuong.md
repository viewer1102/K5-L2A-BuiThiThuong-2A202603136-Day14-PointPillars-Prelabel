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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out: ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_136/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_136/frames_B.txt --config d14_136/best_config.json --gt d14_136/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Chỉ có 3 frame tune nên cấu hình có thể bị overfit.
- Mô hình được huấn luyện trên KITTI nên có thể bỏ sót Pedestrian/Cyclist và không phân biệt tốt Truck/Bus.
- Chi phí trong bài là công thức đánh giá, chưa phải thời gian sửa nhãn thực tế.
