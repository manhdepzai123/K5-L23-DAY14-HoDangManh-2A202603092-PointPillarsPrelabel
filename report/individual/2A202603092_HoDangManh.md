# Báo cáo Day 14 — Hồ Đăng Mạnh — 2A202603092

- Mã học viên dùng với `--student`: `2A202603092`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- **Tham số tôi nghĩ giảm công sửa nhiều nhất:** Kết hợp tăng `score_thr` và `min_points`.
- **Vì sao:** Qua quan sát ảnh BEV và quá trình chỉnh sửa tập A trên CVAT, tôi nhận thấy mô hình tạo ra quá nhiều box thừa tại những vị trí không có vật thể thật. Trong 97 box dự đoán ban đầu, có 61 box cần xóa, 2 box cần thêm và 0 box được tính là cần sửa, với tổng chi phí là 20.3.

Tôi dự đoán việc tăng `score_thr` sẽ giúp loại bỏ các box có độ tin cậy thấp, đồng thời tăng `min_points` sẽ giúp loại bỏ các box chứa quá ít điểm LiDAR. Kết hợp hai tham số này có thể giảm số box thừa và giảm công sửa thủ công. Tuy nhiên, nếu đặt ngưỡng quá cao, mô hình có thể bỏ sót những vật thể thật, đặc biệt là vật thể ở xa hoặc bị che khuất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 61 | 2 | 0 | 20.3 |
| `best_config.json` | ... | ... | ... | ... |

Kết quả chi tiết của cấu hình gốc trên từng frame:

| Frame | Box AI | GT | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|---:|
| s01f27 | 29 | 18 | 17 | 12 | 1 | 0 | 4.6 |
| s02f17 | 31 | 15 | 15 | 16 | 0 | 0 | 4.8 |
| s05f48 | 37 | 5 | 4 | 33 | 1 | 0 | 10.9 |
| **Tổng** | **97** | **38** | **36** | **61** | **2** | **0** | **20.3** |

Chi phí sửa của cấu hình gốc:

C = 0.3 × 61 + 1.0 × 2 + 0.5 × 0 = 20.3.

- Tổng số cuboid AI dự đoán: 97.
- Tổng số cuboid tham chiếu sau khi sửa tay: 38.
- Số cuboid khớp: 36.
- Tham số đã đổi trong `best_config.json`: [Bổ sung sau khi chạy sweep].
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): [Chưa thực hiện].
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: [Bổ sung sau khi chạy sweep].

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603092/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: [Bổ sung sau khi có kết quả so sánh].

## 4. Tập B

Danh sách 12 frame được giao:

- `s01f17`
- `s01f34`
- `s01f51`
- `s02f00`
- `s02f25`
- `s02f40`
- `s03f00`
- `s03f34`
- `s03f57`
- `s04f11`
- `s04f29`
- `s04f55`

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603092/frames_B.txt --config d14_2A202603092/best_config.json --gt d14_2A202603092/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| ... | ... | ... | ... |

- Loại box tốn công sửa nhất ở tập B: [Bổ sung sau khi hoàn thành tập B].

## 5. Giới hạn

- Tập A chỉ gồm 3 frame nên cấu hình được chọn có thể chưa đại diện tốt cho toàn bộ dữ liệu. Kết quả tune có nguy cơ bị overfit và cần được kiểm chứng trên tập B.
- Mô hình PointPillars được huấn luyện trên dữ liệu KITTI, không nhận diện trực tiếp hai class Truck và Bus, vì vậy vẫn cần con người kiểm tra và điều chỉnh nhãn.
- Chi phí sửa được tính bằng công thức có trọng số, chưa phản ánh chính xác thời gian và công sức thực tế của người gán nhãn.

[Bổ sung nhận xét cá nhân sau khi hoàn thành toàn bộ bài Lab].