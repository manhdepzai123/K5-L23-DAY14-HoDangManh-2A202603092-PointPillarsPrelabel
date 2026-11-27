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
| `best_config.json` | 10 | 7 | 0 | 10.0 |

Kết quả chi tiết của cấu hình gốc trên từng frame:

| Frame | Box AI | GT | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|---:|
| s01f27 | 29 | 18 | 17 | 12 | 1 | 0 | 4.6 |
| s02f17 | 31 | 15 | 15 | 16 | 0 | 0 | 4.8 |
| s05f48 | 37 | 5 | 4 | 33 | 1 | 0 | 10.9 |
| **Tổng** | **97** | **38** | **36** | **61** | **2** | **0** | **20.3** |

Chi phí sửa của cấu hình gốc:

C = 0.3 × 61 + 1.0 × 2 + 0.5 × 0 = 20.3.

Chi phí sửa của cấu hình tối ưu:

C = 0.3 × 10 + 1.0 × 7 + 0.5 × 0 = 10.0.

### Kết quả sweep 15 cấu hình

| score_thr | min_points = 0 | min_points = 5 | min_points = 10 |
|---|---:|---:|---:|
| 0.1 | 20.3 | 19.1 | 19.8 |
| 0.2 | 20.4 | 19.5 | 20.2 |
| 0.3 | 13.8 | 13.5 | 14.2 |
| 0.4 | 11.6 | 11.6 | 12.3 |
| 0.5 | 10.0 | 10.0 | 10.0 |

Tham số đã đổi trong `best_config.json`:

- `score_thr`: tăng từ 0.1 lên 0.5.
- `min_points`: giữ nguyên giá trị 0.
- Các tham số còn lại giữ nguyên cấu hình mặc định.

### Kết quả leave-one-out

Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):

- s01f27: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.6 (tốt nhất có thể 2.6).
- s02f17: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.6 (tốt nhất có thể 2.6).
- s05f48: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.8 (tốt nhất có thể 4.8).

### Nhận xét về độ ổn định của cấu hình

Tôi nhận thấy cấu hình tối ưu ổn định trên cả 3 frame của tập A vì cả 3 lượt leave-one-out đều chọn cùng cấu hình `score_thr = 0.5` và `min_points = 0`, đồng thời đạt chi phí thấp nhất có thể trên từng frame trong lưới tham số đã thử.

Vì vậy, tôi giữ nguyên cấu hình do chương trình lựa chọn trong `best_config.json` để thực hiện pre-label tập B. Tuy nhiên, tập A chỉ có 3 frame nên chưa đủ căn cứ để khẳng định cấu hình này luôn tối ưu trên toàn bộ dữ liệu VF.

## 3. Trước/sau (bước 8)

### Frame s01f27

![so sánh s01f27](../../d14_2A202603092/compare/s01f27.jpg)

### Frame s02f17

![so sánh s02f17](../../d14_2A202603092/compare/s02f17.jpg)

### Frame s05f48

![so sánh s05f48](../../d14_2A202603092/compare/s05f48.jpg)

### So sánh chi phí trước và sau khi tune

| Frame | Chi phí gốc | Chi phí tối ưu |
|---|---:|---:|
| s01f27 | 4.6 | 2.6 |
| s02f17 | 4.8 | 2.6 |
| s05f48 | 10.9 | 4.8 |
| **Tổng** | **20.3** | **10.0** |

Tỷ lệ giảm chi phí:

(20.3 - 10.0) / 20.3 × 100 = 50.74%.

`scripts/pp_compare.py` báo cấu hình tối ưu giảm 51% công sửa so với cấu hình gốc trên 3 frame tập A.

### Đối chiếu với dự đoán trước sweep

Dự đoán ở mục 1 của tôi đúng một phần.

Ban đầu, tôi dự đoán việc kết hợp tăng `score_thr` và `min_points` sẽ giúp giảm công sửa nhiều nhất. Tuy nhiên, kết quả sweep cho thấy việc tăng `score_thr` từ 0.1 lên 0.5 trong khi giữ nguyên `min_points = 0` đã đạt chi phí thấp nhất.

Cụ thể:

- Số box cần xóa giảm từ 61 xuống 10.
- Số box cần thêm tăng từ 2 lên 7.
- Số box được tính là cần sửa giữ nguyên ở mức 0.
- Tổng chi phí giảm từ 20.3 xuống 10.0.

Khi `score_thr = 0.5`, cả ba giá trị `min_points` là 0, 5 và 10 đều cho cùng chi phí 10.0. Điều này cho thấy việc tăng `min_points` tại ngưỡng tin cậy này không đem lại lợi ích bổ sung theo số đo trên tập A.

Việc tăng ngưỡng tin cậy giúp giảm đáng kể số box thừa, nhưng đồng thời làm tăng số vật thể bị bỏ sót. Đây là sự đánh đổi cần lưu ý khi sử dụng mô hình pre-label.

## 4. Tập B

Tôi sử dụng cấu hình `best_config.json` với `score_thr = 0.5` và `min_points = 0` để tạo nhãn tự động cho 12 frame tập B, sau đó kiểm tra và chỉnh sửa thủ công trên CVAT.

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603092/frames_B.txt --config d14_2A202603092/best_config.json --gt d14_2A202603092/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 36 | 9 | 0 | 19.8 |

### Kết quả chi tiết trên 12 frame

| Frame | Box AI | GT | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s01f17 | 14 | 10 | 5 | 1 | 0 | 2.5 |
| s01f34 | 8 | 4 | 4 | 0 | 0 | 1.2 |
| s01f51 | 17 | 15 | 2 | 0 | 0 | 0.6 |
| s02f00 | 7 | 7 | 1 | 1 | 0 | 1.3 |
| s02f25 | 16 | 11 | 5 | 0 | 0 | 1.5 |
| s02f40 | 12 | 6 | 6 | 0 | 0 | 1.8 |
| s03f00 | 13 | 13 | 1 | 1 | 0 | 1.3 |
| s03f34 | 7 | 5 | 5 | 3 | 0 | 4.5 |
| s03f57 | 10 | 7 | 4 | 1 | 0 | 2.2 |
| s04f11 | 14 | 13 | 2 | 1 | 0 | 1.6 |
| s04f29 | 14 | 14 | 1 | 1 | 0 | 1.3 |
| s04f55 | 8 | 8 | 0 | 0 | 0 | 0.0 |
| **Tổng** | **140** | **113** | **36** | **9** | **0** | **19.8** |

### Tổng kết tập B

- Số frame đã hoàn thành: 12/12.
- Tổng số box AI dự đoán: 140.
- Tổng số box tham chiếu sau khi sửa tay: 113.
- Tổng số box khớp: 104.
- Tổng số box cần xóa: 36.
- Tổng số box cần thêm: 9.
- Tổng số box được tính là cần sửa: 0.
- Tổng chi phí: 19.8.
- Chi phí trung bình mỗi frame: 19.8 / 12 = 1.65.

Chi phí sửa tập B:

C = 0.3 × 36 + 1.0 × 9 + 0.5 × 0 = 19.8.

Frame `s03f34` có chi phí sửa cao nhất là 4.5, với 5 box cần xóa và 3 box cần thêm. Frame `s04f55` có chi phí bằng 0 theo tiêu chí đánh giá của script.

### Loại box tốn công sửa nhất ở tập B

Trong quá trình thực hành, tôi nhận thấy Cyclist là loại box khiến tôi tốn công xử lý nhất. Đây là nhận xét cá nhân trong quá trình sửa nhãn, không phải kết quả thống kê chi phí theo từng class.

Đối với Cyclist, việc kiểm tra cần chú ý phân biệt người đang điều khiển phương tiện với phương tiện không có người, đồng thời xác định đúng kích thước và hướng của cuboid bao gồm cả người và phương tiện.

## 5. Giới hạn

- **Số lượng frame tune còn ít:** Tập A chỉ gồm 3 frame nên cấu hình tối ưu có thể chưa đại diện tốt cho toàn bộ dữ liệu. Kết quả có nguy cơ bị overfit và cần được kiểm chứng trên nhiều frame khác.

- **Giới hạn về class của mô hình:** PointPillars được huấn luyện trên KITTI, không nhận diện trực tiếp hai class Truck và Bus. Vì vậy, vẫn cần quy tắc hậu xử lý và con người kiểm tra để đảm bảo phân loại chính xác.

- **Chi phí chưa phản ánh thời gian thực tế:** Công sửa được tính theo công thức có trọng số cho các thao tác xóa, thêm và sửa. Chỉ số này chưa phản ánh đầy đủ thời gian và độ khó thực tế của từng thao tác gán nhãn.

- **Sự đánh đổi giữa box thừa và box sót:** Tăng `score_thr` giúp giảm số box thừa nhưng cũng có thể loại bỏ các dự đoán đúng có độ tin cậy thấp. Kết quả trên tập A cho thấy số box cần thêm tăng từ 2 lên 7 sau khi tune.

- **Giới hạn của tiêu chí đánh giá:** Số Edit bằng 0 không đồng nghĩa với việc toàn bộ cuboid hoàn toàn chính xác. Những sai lệch nhỏ chưa vượt ngưỡng đánh giá vẫn có thể tồn tại.

### Tổng kết

Qua bài thực hành Day 14, tôi đã hoàn thành việc kiểm tra và sửa nhãn trên 15 frame, bao gồm 3 frame tập A và 12 frame tập B, với tổng cộng 151 cuboid tham chiếu.

Sau khi thử nghiệm 15 cấu hình tham số, cấu hình được chọn giúp giảm khoảng 51% chi phí sửa trên tập A so với cấu hình mặc định.

Kết quả thực hành cho thấy mô hình pre-label có thể hỗ trợ quá trình gán nhãn 3D, nhưng vẫn cần con người kiểm tra chất lượng, bổ sung vật thể bị bỏ sót và loại bỏ các dự đoán không chính xác.