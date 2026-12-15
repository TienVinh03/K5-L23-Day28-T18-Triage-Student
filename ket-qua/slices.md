# Cắt lát và thời gian — Lê Văn Khởi

Dùng cùng hộp nhãn và điều kiện lọc cho v1/v2; khớp BEV IoU ≥ 0,3, không xét class. Khoảng cách là khoảng cách BEV từ tâm nhãn tới ego; số điểm lấy từ `support.csv` với `src=label`. Frame bắt đầu từ 0. Với khoảng đứt tại g (ego[g] không có biến đổi), vùng gần là |frame − g| ≤ 2. Quy ước này được giữ nguyên cho cả hai bản.

| Lát | Recall v1 (TP/nhãn) | Recall v2 (TP/nhãn) | Δ v2 − v1 (điểm %) | Ghi chú |
| --- | --- | --- | ---: | --- |
| Khoảng cách 0–10 m | 92.31% (492/533) | 91.18% (486/533) | -1.13 |  |
| Khoảng cách 10–20 m | 89.15% (1044/1171) | 80.79% (946/1171) | -8.37 |  |
| Khoảng cách 20–40 m | 83.98% (2234/2660) | 78.98% (2101/2660) | -5.00 |  |
| Khoảng cách ≥40 m | 78.02% (1913/2452) | 77.69% (1905/2452) | -0.33 |  |
| Class 1 | 82.84% (3808/4597) | 82.38% (3787/4597) | -0.46 |  |
| Class 2 | 90.99% (202/222) | 90.99% (202/222) | +0.00 |  |
| Class 3 | 80.65% (125/155) | 80.65% (125/155) | +0.00 |  |
| Class 4 | 83.86% (1107/1320) | 82.80% (1093/1320) | -1.06 |  |
| Class 5 | 84.48% (441/522) | 44.25% (231/522) | -40.23 |  |
| LiDAR <8 điểm | 8.22% (73/888) | 8.00% (71/888) | -0.23 |  |
| LiDAR 8–29 điểm | 92.80% (1637/1764) | 89.34% (1576/1764) | -3.46 |  |
| LiDAR ≥30 điểm | 95.41% (3973/4164) | 91.04% (3791/4164) | -4.37 |  |
| Đầu sequence: frame 0–19 | 88.00% (2427/2758) | 83.76% (2310/2758) | -4.24 |  |
| Giữa sequence: frame 20–39 | 83.16% (1808/2174) | 79.21% (1722/2174) | -3.96 |  |
| Cuối sequence: frame 40–59 | 76.86% (1448/1884) | 74.63% (1406/1884) | -2.23 |  |
| Gần khoảng đứt: cách g tối đa 2 frame | 88.46% (1127/1274) | 84.77% (1080/1274) | -3.69 |  |
| Ngoài vùng gần khoảng đứt | 82.21% (4556/5542) | 78.64% (4358/5542) | -3.57 |  |

## Khoảng đứt theo sequence

| Sequence | Frame g | v1 gần | v2 gần | v1 ngoài | v2 ngoài |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | Không có | không có mẫu (0/0) | không có mẫu (0/0) | 86.10% (1431/1662) | 81.23% (1350/1662) |
| sequence_02 | 28, 49, 52 | 93.38% (141/151) | 90.73% (137/151) | 91.16% (846/928) | 85.56% (794/928) |
| sequence_03 | 5, 21 | 77.60% (239/308) | 71.43% (220/308) | 74.38% (630/847) | 71.43% (605/847) |
| sequence_04 | 4, 7 | 89.71% (183/204) | 83.33% (170/204) | 76.11% (927/1218) | 73.97% (901/1218) |
| sequence_05 | 3, 20, 26, 29, 36 | 92.31% (564/611) | 90.51% (553/611) | 81.40% (722/887) | 79.82% (708/887) |

## Diễn giải

Các lát có thể chồng lấn; không cộng số hộp hoặc số lỗi của các lát để suy ra tổng. Recall thấp ở cả hai bản gợi ý vấn đề dùng chung, nhưng cần đối chiếu nhãn và LiDAR trước khi quy nguyên nhân. Lát gần khoảng đứt là kiểm định theo thời gian, không tự động biến mọi episode trong vùng thành PRC.

Trong nhóm lát theo khoảng cách, mức giảm lớn nhất nằm ở **Khoảng cách 10–20 m**: 89.15% (1044/1171) → 80.79% (946/1171), chênh -8.37 điểm phần trăm.

Trong nhóm lát theo class, mức giảm lớn nhất nằm ở **Class 5**: 84.48% (441/522) → 44.25% (231/522), chênh -40.23 điểm phần trăm.

Trong nhóm lát theo số điểm, mức giảm lớn nhất nằm ở **LiDAR ≥30 điểm**: 95.41% (3973/4164) → 91.04% (3791/4164), chênh -4.37 điểm phần trăm.

Trong nhóm lát theo vị trí trong sequence, mức giảm lớn nhất nằm ở **Đầu sequence: frame 0–19**: 88.00% (2427/2758) → 83.76% (2310/2758), chênh -4.24 điểm phần trăm.

## Đồng thời nhiều track lỗi

Đếm track lỗi phân biệt theo cặp (phía L/P, ID) trong mỗi frame, gồm cả sáu loại lỗi. Chỉ số này khác số episode: một track có nhiều loại lỗi tại cùng frame chỉ tính một lần.

| Bản | Sequence | TB track lỗi/frame gần khoảng đứt | TB track lỗi/frame ngoài vùng gần | Đỉnh track lỗi và frame |
| --- | --- | --- | --- | --- |
| v1 | sequence_01 | Không có vùng gần (0 frame) | 5.40 (324/60) | 14 tại 48, 50 |
| v1 | sequence_02 | 0.77 (10/13) | 1.74 (82/47) | 6 tại 8 |
| v1 | sequence_03 | 14.50 (145/10) | 5.86 (293/50) | 71 tại 22 |
| v1 | sequence_04 | 2.75 (22/8) | 6.33 (329/52) | 29 tại 23, 24 |
| v1 | sequence_05 | 2.70 (62/23) | 5.46 (202/37) | 22 tại 45 |
| v2 | sequence_01 | Không có vùng gần (0 frame) | 7.93 (476/60) | 17 tại 48 |
| v2 | sequence_02 | 1.15 (15/13) | 4.28 (201/47) | 13 tại 10 |
| v2 | sequence_03 | 16.20 (162/10) | 7.38 (369/50) | 67 tại 22 |
| v2 | sequence_04 | 5.12 (41/8) | 7.75 (403/52) | 40 tại 23 |
| v2 | sequence_05 | 4.57 (105/23) | 6.81 (252/37) | 22 tại 45 |

Recall gần khoảng đứt và mật độ track lỗi phải đọc cùng nhau: nhiều track cùng lỗi có thể gồm fp/class/yaw/size mà recall không phản ánh hết. Một đỉnh cùng thời điểm là dấu hiệu để kiểm đồng bộ, chưa chứng minh quan hệ nhân quả.
