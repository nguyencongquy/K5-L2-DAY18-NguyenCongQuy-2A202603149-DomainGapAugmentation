# Báo cáo Day 18

Mã số: 2A202603149
Link fork GitHub: https://github.com/nguyencongquy/K5-L2-DAY18-NguyenCongQuy-2A202603149-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, NVIDIA T4
Hỗ trợ AI: đối chiếu nhãn test, cấu hình và chạy thí nghiệm, tổng hợp báo cáo từ đầu ra thực tế.

## 1. Dữ liệu và rà nhãn

Tập test 24 ảnh có giữ nguyên 139, chỉnh 0, thêm 0, xóa 4. Tập train 30 ảnh có giữ nguyên 154, chỉnh 0, thêm 12, xóa 23. Ở `r019.jpg` và `r030.jpg`, box ở đáy ảnh bao phần nắp ca-pô của xe gắn camera nên được bỏ. Ở `r031.jpg` và `r034.jpg`, bóng tối khiến người đi xe đạp dễ bị nhầm với người đi bộ. Có thể phân biệt nhờ bánh xe và tư thế ngồi, nên bỏ nhãn `person` ở hai vị trí đó.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 64.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 52.0 | 61.5 | 42.5 | 81.7 |
| synth_only | 31.3 | 38.0 | 24.6 | 95.5 |

Trong `results/synth_only_misses.jpg`, ảnh `r028.jpg` có một box `car` cỡ 12 × 12 pixel bị bỏ sót theo ngưỡng tin cậy 0,25 và IoU 0,5. Vật thể nhỏ chiếm ít pixel nên các tín hiệu hình dạng khó nhận ra. Ảnh đường thật có bóng cây, vùng ngược sáng và mức che khuất thay đổi, trong khi ảnh CARLA có ánh sáng và hình học từ trình mô phỏng. Chênh lệch giữa hai tập cho thấy cần kiểm tra trực tiếp trên ảnh thật.

## 3. Quá trình thử nghiệm

Dùng bộ chọn mặc định với seed 0. Không lọc theo thời tiết hay loại thủ công ảnh synthetic. Hai baseline lần lượt dùng 30 ảnh thật và 448 ảnh CARLA. Các lượt trộn dùng 30 ảnh thật cùng 200 hoặc 100 ảnh CARLA. Hai lượt augmentation lấy cùng hỗn hợp 100 ảnh để so trực tiếp với `thu2`.

- `thu1`. Thêm 200 ảnh CARLA để kiểm tra liệu dữ liệu mô phỏng có giúp mô hình tổng quát sang ảnh thật. AP50 thật 57.7, chênh +5.7 điểm so với `real_only`. Sau đó giảm lượng ảnh mô phỏng xuống 100 để so độ nhạy với tỷ lệ trộn.
- `thu2`. Giảm số ảnh CARLA từ 200 xuống 100, giữ nguyên ảnh thật và thông số train. AP50 thật 55.7, chênh -2.0 điểm so với `thu1`. Dùng hỗn hợp 100 ảnh làm mốc chung cho hai phép biến đổi ở các lượt sau.
- `thu3_flip`. Bật riêng lật ngang với xác suất 0,5 để kiểm tra ảnh hưởng của hướng xuất hiện vật thể. AP50 thật 56.5, chênh +0.8 điểm so với `thu2`. Tiếp theo thử mosaic riêng trên cùng mốc thu2 để so hai phương pháp.
- `thu4_mosaic`. Bật riêng mosaic với xác suất 0,5 để thử nhiều vị trí và tỷ lệ vật thể trong cùng một ảnh. AP50 thật 61.9, chênh +6.2 điểm so với `thu2`. Đối chiếu AP50 thật cùng ảnh batch trước khi chọn mô hình.

Trong `results/thu3_flip_batch.jpg`, ô `train-s-01-0056.jpg` có chữ trên thân xe bị đảo chiều, còn box người vẫn bao đúng người mặc đồ đỏ. Trong `results/thu4_mosaic_batch.jpg`, ô `train-s-01-0065.jpg` ghép mảnh xe đỏ với các cảnh khác và box dừng tại ranh giới phần xe còn thấy. Ở `r028.jpg` trong ảnh lỗi của baseline, khung đỏ trên chiếc xe trắng sát mép phải minh họa một lỗi bỏ sót ở xe bị cắt bởi mép ảnh, bên cạnh lỗi trên vật thể nhỏ.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 52.0 | 61.5 | 42.5 | 58.3 | 71.7 | 81.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.3 | 38.0 | 24.6 | 24.5 | 81.0 | 95.5 |
| thu4_mosaic | 30+100+0 | 400 | 480 | 10 | 61.9 | 70.9 | 52.8 | 58.3 | 77.9 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 57.7 | 64.9 | 50.4 | 50.4 | 78.7 | 99.8 |
| thu3_flip | 30+100+0 | 400 | 480 | 10 | 56.5 | 66.8 | 46.2 | 53.2 | 75.5 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 55.7 | 66.4 | 45.0 | 51.1 | 77.2 | 100.0 |

Chọn `thu4_mosaic` vì có AP50 thật cao nhất trong các lượt đã chạy, đạt 61.9 điểm, chênh +9.9 điểm so với `real_only`. Cùng 24 ảnh thật được dùng để đánh giá và chọn cấu hình, nên chênh lệch này có thể nhạy với vài ảnh khó và có thể lạc quan. Cần một tập ảnh thật độc lập để xác nhận mức cải thiện.
