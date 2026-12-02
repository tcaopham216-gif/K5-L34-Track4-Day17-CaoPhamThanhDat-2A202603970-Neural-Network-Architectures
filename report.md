# Báo cáo Day 17 · Neural Network Architectures

**MSSV** 2A202603970 · **MNIST** 55.000 ảnh train mỗi lượt phân loại · **Seed** 0, 1, 2 · [Số liệu](results.csv)

## 1. MLP và CNN gốc

Qua ba seed, CNN đạt **98.12 ± 0.16%** validation với **9.098** tham số, còn MLP đạt **95.26 ± 0.37%** với **50.890** tham số. MLP có số tham số gấp 5.59 lần CNN. Mỗi bộ lọc 3×3 dùng chung trọng số ở mọi vị trí, nên bộ lọc có thể nhận ra cùng một nét ở nhiều chỗ. Pooling giảm kích thước bản đồ đặc trưng trước lớp phân loại. Head dạng flatten vẫn giữ thông tin vị trí và ở seed 0, dịch phải 4 pixel làm validation của CNN giảm từ 98.22% xuống 61.52%.

## 2. Xáo pixel ở seed 0

| Mô hình | Val gốc → xáo | Test gốc → xáo |
| --- | ---: | ---: |
| MLP | 94.90% → 95.28% (+0.38 điểm %) | 95.51% → 95.86% |
| CNN | 98.22% → 94.50% (−3.72 điểm %) | 98.43% → 94.92% |

Cùng một hoán vị được áp dụng cho train, validation và test. Hoán vị giữ mọi giá trị pixel nhưng phá quan hệ lân cận của các nét. MLP dùng kết nối đầy đủ nên vẫn học từ các tọa độ đã đổi. CNN đọc các ô cục bộ 3×3 nên mất lợi thế từ những nét liền nhau.

## 3. Thử từng thay đổi ở seed 0

| Mô hình · cấu hình | Val (%) | Val dịch 4 px (%) | Tham số | p95 CPU (ms) | Train (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| CNN · `w8-flatten` | 98.22 | 61.52 | 9.098 | 2.756 | 115.7 |
| CNN · `w8-flatten-aug2` | 97.88 | 90.50 | 9.098 | 3.506 | 130.5 |
| CNN · `w8-flatten-bn` | 98.16 | 63.94 | 9.146 | 3.720 | 135.3 |
| LSTM · `default` | 96.78 | 46.78 | 24.714 | 8.916 | 57.6 |

Ngưỡng là 98.22% − 0.50 điểm phần trăm = **97.72%**. Augmentation giảm val gốc 0.34 điểm và tăng val dịch 4 px 28.98 điểm với cùng số tham số. Phép dịch chỉ chạy lúc huấn luyện nên phần suy luận dùng cùng kiến trúc CNN gốc.

LSTM đọc ảnh theo 28 hàng. Quan hệ giữa các cột được học trong đầu vào của từng bước, còn CNN có sẵn bộ lọc cục bộ dùng chung theo vị trí. LSTM train nhanh hơn trong lượt này (57.6 so với 115.7 s) nhưng có nhiều tham số hơn, p95 cao hơn và không đạt ngưỡng val.

## 4. Cấu hình đề xuất và kết quả ba seed

Chọn **CNN `w8-flatten-aug2`** vì đạt ngưỡng val gốc và có val dịch 4 px cao nhất trong các lượt đạt ngưỡng, vượt BatchNorm **26.56 điểm phần trăm** ở seed 0.

| Cấu hình | Val (%) | Val dịch 4 px (%) | Test (%) | Test dịch 4 px (%) |
| --- | ---: | ---: | ---: | ---: |
| CNN gốc, trung bình ± độ lệch chuẩn | 98.12 ± 0.16 | 60.35 ± 1.54 | 98.45 ± 0.09 | 62.95 ± 1.17 |
| CNN aug2, seed 0 | 97.88 | 90.50 | 98.50 | 92.18 |
| CNN aug2, seed 1 | 98.04 | 90.54 | 98.46 | 91.46 |
| CNN aug2, seed 2 | 97.94 | 88.14 | 98.52 | 89.64 |
| CNN aug2, trung bình ± độ lệch chuẩn | 97.95 ± 0.08 | 89.73 ± 1.37 | 98.49 ± 0.03 | 91.09 ± 1.31 |

So với CNN gốc, aug2 tăng **28.14 điểm phần trăm** trên test dịch 4 px và giữ test gốc quanh 98.5%. Thời gian train trung bình của aug2 và CNN gốc lần lượt là 127.1 s và 129.1 s. Trung vị của p95 qua ba seed lần lượt là 2.809 ms và 3.166 ms.

Trong thực tế, chữ số sát mép ảnh có thể bị cắt mất nét. Phép dịch trong bài chỉ đo lệch phải trên nền MNIST, nên kết quả chưa cho biết mô hình chịu được ảnh chụp với nền phức tạp hoặc mức cắt mạnh đến đâu.

## Bonus diffusion

Tiny U-Net huấn luyện 3 epoch trên 55.000 ảnh với seed 0. DDIM (`eta=1`) sinh từng lô 64 ảnh trong **10.08 s** ở 200 bước, **1.00 s** ở 20 bước và **0.26 s** ở 5 bước. Mỗi lượt gọi mạng mất khoảng 50 ms. Hai lưới 200 và 20 bước có nhiều nét sáng rõ trên nền tối. Lưới 5 bước còn nhiều nhiễu quanh nét. Trong lần đo này, 20 bước rút thời gian xuống khoảng một phần mười so với 200 bước và vẫn cho nhiều chữ số dễ nhận ra. [Số đo](diffusion.csv) · [200 bước](samples_200.png) · [20 bước](samples_20.png) · [5 bước](samples_5.png)
