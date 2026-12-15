# Quyết định — Nhóm T18

## Hold mô hình v2

Đo trên cùng 6816 hộp nhãn, v2 mất 245 lần khớp và không thêm lần khớp mới so với v1. Recall giảm từ 83,3773% xuống 79,7829%; IDSW tăng 49 lên 94. Class 5 giảm từ 441/522 xuống 231/522. Nhãn trùng và vấn đề đồng bộ có thật nhưng không đủ giải thích toàn bộ khác biệt giữa hai phiên bản.

| Đối tượng | Quyết định | Lý do | Việc cần làm và người phụ trách đánh giá |
| --- | --- | --- | --- |
| Mô hình v2 | Hold | Recall giảm 3,5945 điểm phần trăm; IDSW tăng 45 lần. | Đội mô hình sửa bỏ sót và liên kết ID; Khởi đo lại trên cùng tập tham chiếu, Vinh tổng hợp quyết định. |
| Detector của v2 trên class 5 | Rework | Mất 210/245 lần khớp so với v1, recall giảm 40,23 điểm phần trăm. | Đội mô hình phân tích score, lọc dự đoán và hành vi detector; dùng đối chiếu cùng hộp/frame thay vì chỉ tỉ lệ episode. |
| Nhãn trùng / class / size | Rework | Hai cặp nhãn trùng có IoU 0,943–0,9953; class và size thiếu nhất quán trên một số track. | Dũng phụ trách 5 thao tác có căn cứ trong fixes.csv; thiếu nhãn cần bước bổ sung ngoài danh sách thao tác hiện tại. |
| Đồng bộ sequence_03 | Rework quy trình trước khi dùng để quy lỗi mô hình | Đỉnh 71 track lỗi v1 và 67 v2 cùng tại frame 22 ngay sau gap 21. | Đội dữ liệu rà timestamp, phép biến đổi ego và độ lệch nhãn–scan trên nhiều track. Khởi đo lại, Mạnh cập nhật nguyên nhân khi có bằng chứng. |
| Các đoạn không có điểm nhưng nhãn còn tồn tại | Hold thao tác xóa | 0 điểm có thể do thiếu quan sát hoặc nhãn kéo dài thừa. | Giữ nhãn ở các ca chưa phân biệt được SNS/LBL, bổ sung scan cùng phiên bản và thông tin che khuất. |

## Điều kiện xem xét Release

Các tiêu chí dưới đây là tiêu chí nhóm đề xuất, không phải ngưỡng do coach công bố:

1. Trên tập tham chiếu hiện tại và cùng giao thức, recall ít nhất bằng mốc v1 83,3773%; class 5 ít nhất 441/522 = 84,4828%; IDSW không vượt 49 lần. Không dùng recall tăng do xóa nhãn làm bằng chứng mô hình cải thiện.
2. Kiểm theo sequence và các lát khoảng cách, class, số điểm, vị trí thời gian; giải thích các lát còn giảm thay vì chỉ đạt chỉ số gộp.
3. Xử lý nhãn trùng và xác minh đồng bộ. Nếu coach chấp nhận bộ nhãn mới, chạy lại **cả v1 và bản mô hình mới trên chính bộ nhãn đó** rồi đặt lại mốc so sánh; không so hai bản trên hai bộ nhãn khác nhau.
4. Với các mã tạm trong mẫu 40, hoàn tất phép đo phân biệt trước khi dùng chúng để quy phần suy giảm cho nguyên nhân cụ thể. Hiện 9/40 mục còn giả thuyết thay thế.

## Giới hạn và phạm vi dữ liệu

Mẫu T18 có 23 MDL, 6 LBL, 9 SNS, 2 PRC. Mẫu ưu tiên 24 episode ID/class/yaw/size nên không dùng tỉ lệ này để nhân với 3,5945 điểm phần trăm hoặc suy ra tỉ lệ nguyên nhân trong toàn bộ dữ liệu. 245 lần mất khớp là kết quả đối chiếu chính xác theo hộp/frame; nguyên nhân của từng lần chưa được xác lập đầy đủ.

Nguồn chính là student_pack, bao gồm nhãn, dự đoán, support và BEV của gói. Đối chiếu bổ sung LiDAR gốc Data-VF ở 286 cặp hộp/frame phân biệt có 53 cặp khác số điểm support. Chưa có căn cứ coi hai gói là cùng phiên bản cảnh quan sát tại mọi vị trí. Không thay số support bằng số gốc, không dùng Data-VF làm nhãn chuẩn và không kết luận chất lượng sửa nhãn trước khi có kết quả từ coach.

Recall có trọng số dùng trọng số class 1–3 = 1, class 4–5 = 2, cho mức giảm 5,41696 điểm phần trăm. Ưu tiên class 4–5 vì diện tích đáy trung vị chỉ 1,70 và 0,64 m² so với 7,93 m² ở class 1, để kết quả của các hộp nhỏ ít bị số lượng class 1 che khuất. Lựa chọn này chưa hiệu chuẩn mức độ nguy hại ngoài thực tế. IDSW luôn báo riêng dưới dạng số đếm.
