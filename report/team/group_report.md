# Báo cáo gửi đội mô hình — T18

**Hold v2:** recall giảm 3,59 điểm phần trăm, IDSW tăng 49 lên 94. Có bằng chứng hồi quy riêng của v2, đồng thời tồn tại nhãn trùng và lệch đồng bộ dùng chung; chưa đủ căn cứ quy toàn bộ suy giảm cho nhãn.

**Số đo:** BEV IoU ≥ 0,3, khớp tham lam, không xét class, gộp 5 sequence. Recall v1 = 5683/6816 = 83,38%, v2 = 5438/6816 = 79,78%. So cùng hộp/frame: mất 245 lần khớp, thêm 0; class 5 chiếm 210 trường hợp mất khớp. IoU 0,5 vẫn giảm 3,51 điểm phần trăm.

## Nguyên nhân trong mẫu lỗi v2

| Nguyên nhân | Số episode | Mẫu số |
| --- | ---: | ---: |
| MDL | 23 | 40 |
| LBL | 6 | 40 |
| SNS | 9 | 40 |
| PRC | 2 | 40 |

9/40 mục dùng mã tạm, có giả thuyết còn lại và phép đo phân biệt. Mẫu ưu tiên 24 episode ID/class/yaw/size. **Chưa đủ chứng cứ để quy phần chênh lệch recall theo từng nguyên nhân**: episode khác đơn vị hộp/frame, mẫu không phân bố đều theo loại lỗi.

## Căn cứ sửa nhãn

5/30 thao tác trong `fixes.csv`, theo thứ tự:

| Dòng | Thao tác và căn cứ |
| --- | --- |
| 1 | Xóa nhãn trùng ở 1 frame: IoU nhãn–nhãn 0,9953, cùng cụm điểm. |
| 2 | Xóa nhãn trùng ở 2 frame: IoU 0,943 và 0,970; giữ track dài hơn. |
| 3 | Thống nhất class: 4/5 frame là class 2, một frame đổi thành 1 trên cùng vật. |
| 4 | Khôi phục size theo nhãn mốc đầu và cụm điểm; diện tích đáy nhảy 4,71 m². Số điểm gốc khớp support ở 5/5 frame của track. |
| 5 | Xóa track giả: 5/5 frame không điểm, hình học cố định, tốc độ bù ego ≈0,00079 m/s; lân cận vẫn có cấu trúc điểm. |

Giữ các đoạn mất điểm còn mơ hồ. Thiếu nhãn đầu track cần bổ sung ngoài bộ thao tác hiện có. Chưa có kết quả chất lượng nhãn từ coach.

## Phát hiện và khuyến nghị

| Nguyên nhân | Bằng chứng tổng hợp | Khuyến nghị / ưu tiên |
| --- | --- | --- |
| MDL | Class 5: 441/522 còn 231/522; IDSW 49 lên 94. | Sửa bỏ sót class 5 và liên kết ID / P0. |
| LBL | 2 cặp nhãn gần trùng, IoU 0,943–0,9953. | Loại nhãn trùng, kiểm class và size / P1. |
| PRC | Sau gap: đỉnh 71 track lỗi v1, 67 v2; sequence_03 v2 có 16,20 track lỗi/frame gần gap, ngoài vùng 7,38. | Rà timestamp và biến đổi ego / P1. |

## Recall có trọng số theo class

Chọn trọng số class 1–3 = 1, class 4–5 = 2 vì diện tích đáy trung vị của class 4–5 chỉ 1,70 và 0,64 m², so với 7,93 m² ở class 1; tăng trọng số giúp các hộp nhỏ ít bị số lượng hộp lớn che khuất. Đây là kịch bản đánh giá, chưa phải trọng số rủi ro đã hiệu chuẩn. Dùng cùng bộ trọng số cho hai bản.

| Bản | Tổng trọng số đã khớp | Tổng trọng số nhãn | Recall |
| --- | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,52% |
| v2 | 6762 | 8658 | 78,10% |

Mức giảm có trọng số **5,42 điểm phần trăm**, lớn hơn mức thường 3,59. IDSW báo riêng: 49 và 94 lần.

**Điều kiện đổi quyết định:** khắc phục hồi quy, đo lại v1/v2 trên cùng tập tham chiếu và xử lý lệch đồng bộ. Giữ `student_pack` làm nguồn chính; 53/286 cặp hộp/frame đối chiếu bổ sung có số điểm khác LiDAR gốc, nên không trộn hai gói. Chi tiết trong `ket-qua/decision.md`.
