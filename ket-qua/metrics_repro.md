# Tái lập số liệu — Lê Văn Khởi

## Phương pháp

Đo cả 5 sequence bằng BEV IoU ≥ 0,3, khớp tham lam theo IoU giảm dần, không lọc class và không thêm ngưỡng score. Cộng TP, số hộp nhãn và số dự đoán trước khi chia. IDSW mặc định so với lần khớp gần nhất; Frag đếm số đoạn khớp trừ một theo từng track.

```sh
python check_setup.py
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

Kiểm cấu trúc gói: `Sẵn sàng.`; 5 sequence × 60 frame = 300 frame.

## Đối chiếu số công bố

| Chỉ số | Bản | Công bố | Đo lại | Chênh lệch | Tử số / mẫu số hoặc cách đếm |
| --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83.4% | 83.3773% | -0.0227 điểm % | 5683/6816 |
| Recall | v2 | 79.8% | 79.7829% | -0.0171 điểm % | 5438/6816 |
| Precision | v1 | 96.8% | 96.8308% | +0.0308 điểm % | 5683/5869 |
| Precision | v2 | 95.9% | 95.8576% | -0.0424 điểm % | 5438/5673 |
| IDSW | v1 | 49 | 49 | +0 | Số lần đổi ID giữa các lần khớp |
| IDSW | v2 | 94 | 94 | +0 | Số lần đổi ID giữa các lần khớp |
| Frag | v1 | 207 | 207 | +0 | Tổng max(số đoạn khớp − 1, 0) |
| Frag | v2 | 225 | 225 | +0 | Tổng max(số đoạn khớp − 1, 0) |

Các tỉ lệ đo lại khớp số công bố khi làm tròn một chữ số thập phân. Chênh lệch với số phần trăm hiển thị là do làm tròn; không cần thay đổi giao thức để đạt số công bố.

## Theo sequence

| Bản | Sequence | Nhãn | Dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | ---: | ---: | ---: | --- | --- | ---: | ---: |
| v1 | sequence_01 | 1662 | 1450 | 1431 | 86.10% (1431/1662) | 98.69% (1431/1450) | 18 | 57 |
| v1 | sequence_02 | 1079 | 987 | 987 | 91.47% (987/1079) | 100.00% (987/987) | 0 | 26 |
| v1 | sequence_03 | 1155 | 1006 | 869 | 75.24% (869/1155) | 86.38% (869/1006) | 12 | 33 |
| v1 | sequence_04 | 1422 | 1125 | 1110 | 78.06% (1110/1422) | 98.67% (1110/1125) | 10 | 50 |
| v1 | sequence_05 | 1498 | 1301 | 1286 | 85.85% (1286/1498) | 98.85% (1286/1301) | 9 | 41 |
| v2 | sequence_01 | 1662 | 1378 | 1350 | 81.23% (1350/1662) | 97.97% (1350/1378) | 25 | 62 |
| v2 | sequence_02 | 1079 | 941 | 931 | 86.28% (931/1079) | 98.94% (931/941) | 11 | 32 |
| v2 | sequence_03 | 1155 | 969 | 825 | 71.43% (825/1155) | 85.14% (825/969) | 22 | 34 |
| v2 | sequence_04 | 1422 | 1099 | 1071 | 75.32% (1071/1422) | 97.45% (1071/1099) | 20 | 54 |
| v2 | sequence_05 | 1498 | 1286 | 1261 | 84.18% (1261/1498) | 98.06% (1261/1286) | 16 | 43 |

## Độ nhạy giao thức

| Phép thử | Bản | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | ---: | ---: |
| IoU 0,3; IDSW mặc định | v1 | 83.38% (5683/6816) | 96.83% (5683/5869) | 49 | 207 |
| IoU 0,3; IDSW mặc định | v2 | 79.78% (5438/6816) | 95.86% (5438/5673) | 94 | 225 |
| Chỉ đổi IoU thành 0,5 | v1 | 82.13% (5598/6816) | 95.38% (5598/5869) | 48 | 221 |
| Chỉ đổi IoU thành 0,5 | v2 | 78.62% (5359/6816) | 94.47% (5359/5673) | 92 | 233 |
| Chỉ đếm IDSW ở frame liền kề | v1 | 83.38% (5683/6816) | 96.83% (5683/5869) | 27 | 207 |
| Chỉ đếm IDSW ở frame liền kề | v2 | 79.78% (5438/6816) | 95.86% (5438/5673) | 51 | 225 |

## Nhận định

Recall giảm 3.5945 điểm phần trăm, tương ứng mất ròng 245 lần khớp trên 6816 hộp nhãn. IDSW tăng 45 lần (49 → 94); Frag tăng 18. Cả năm sequence đều giảm recall. Đây là suy giảm theo bộ nhãn đang có, chưa phải kết luận mọi trường hợp đều do mô hình.

Ở IoU 0,5, chênh lệch recall v2 − v1 là -3.5065 điểm phần trăm. Đọc cùng bảng độ nhạy để tránh gắn kết luận với một ngưỡng duy nhất.
