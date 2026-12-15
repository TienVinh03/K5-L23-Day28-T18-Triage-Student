# Báo cáo cá nhân — Nguyễn Mạnh Dũng

- MSSV: 2A202603197
- Nhóm: T18
- Vai trò: P3 — Trưởng sửa nhãn

## Phạm vi phụ trách

Theo `TEAM.md`: hỗ trợ T3 với lát theo số điểm LiDAR; phân loại 8 episode ở vị trí 25–32 trong mẫu cố định; kiểm chéo ít nhất 5 episode ở vị trí 33–37; phụ trách T5 và `ket-qua/fixes.csv`; cung cấp căn cứ sửa nhãn cho T6 và phần trình bày slide 4.

## Việc đã thực hiện

Đối chiếu phân công với kết quả hiện có trong repo, tổng hợp phần mẫu được giao, bảng lát LiDAR và số lượng/loại thao tác sửa nhãn. Nội dung dưới đây phản ánh hồ sơ nhóm hiện có; không thay cho nhật ký xác nhận thao tác trực tiếp trên trình xem LiDAR.

### T3 — Lát theo số điểm LiDAR

Theo `ket-qua/slices.md`, hai bản dùng cùng điều kiện lọc, khớp BEV IoU ≥ 0,3 và không xét class:

| Số điểm | Recall v1 | Recall v2 | Chênh lệch v2 − v1 |
| --- | --- | --- | --- |
| <8 | 8,22% (73/888) | 8,00% (71/888) | −0,23 điểm phần trăm |
| 8–29 | 92,80% (1637/1764) | 89,34% (1576/1764) | −3,46 điểm phần trăm |
| ≥30 | 95,41% (3973/4164) | 91,04% (3791/4164) | −4,37 điểm phần trăm |

Tổng ba lát có 6.816 hộp nhãn; số khớp giảm từ 5.683 xuống 5.438, tức 245 lần. Riêng lát ≥30 điểm giảm 182 lần khớp. Thiếu điểm không giải thích đầy đủ mức giảm của v2; cần đối chiếu cùng hộp/frame và hình học nhãn trước khi quy nguyên nhân.

### T4 — Phần mẫu được phân công

Trong `ket-qua/triage.json`, vị trí 25–32 gồm 6 SNS, 1 LBL và 1 MDL. Phạm vi được giao kiểm chéo 33–37 gồm 2 MDL, 2 PRC và 1 SNS. Đây là thống kê bản phân loại hiện có; chưa xác nhận riêng việc hoàn tất kiểm chéo trực tiếp hay sự đồng thuận của người làm.

Các trường hợp thiếu hỗ trợ quan sát cần giữ giả thuyết SNS và LBL khi chưa đủ căn cứ phân biệt. Không coi số điểm bằng 0 là điều kiện đủ để xóa nhãn; không dùng mẫu lỗi v2 để suy ra tỷ trọng nguyên nhân của toàn bộ suy giảm recall.

### T5 — Căn cứ và giới hạn sửa nhãn

`ket-qua/fixes.csv` hiện có 5 thao tác: 3 `delete_label`, 1 `set_class`, 1 `set_size`; trong giới hạn tối đa 30 thao tác của cả nhóm. Báo cáo chỉ nêu số tổng hợp, không chép ID track hoặc nhãn đầu vào.

Căn cứ cần giữ khi duyệt: loại nhãn trùng phải dựa trên cùng vật và hỗ trợ LiDAR; sửa class phải xét tính nhất quán của vật theo thời gian; sửa kích thước phải bám cụm điểm và khung tham chiếu đáng tin cậy. Không chỉnh nhãn chỉ để khớp dự đoán v2. Ứng viên thiếu nhãn mà bộ thao tác không hỗ trợ thêm mới cần ghi khuyến nghị, không thay bằng thao tác xóa hoặc sửa khác.

Đếm đủ 5 dòng và kiểm loại thao tác chỉ xác nhận cấu trúc, chưa chứng minh các sửa đổi đúng trên dữ liệu gốc hoặc đã được coach chấp nhận. Chưa chạy lại đánh giá sau sửa trong lần đối chiếu này, nên không báo mức cải thiện do sửa nhãn.

## Kiểm chứng và điều đã học

Đã đối chiếu `TEAM.md`, thống kê phần mẫu trong `ket-qua/triage.json`, đếm thao tác trong `ket-qua/fixes.csv` và kiểm tổng tử số, mẫu số của ba lát LiDAR. Các số đo recall được dẫn lại từ `ket-qua/slices.md`, chưa tái chạy evalkit trên dữ liệu gốc.

Bài học từ kết quả: một vùng ít điểm có thể gây khó cho cả hai bản, nhưng hồi quy của v2 vẫn xuất hiện ở lát nhiều điểm. Cần tách bằng chứng về chất lượng quan sát, chất lượng nhãn và lỗi mô hình trước khi chọn cách sửa.

## Trạng thái bàn giao

Báo cáo được tổng hợp với hỗ trợ AI từ hồ sơ repo và kiểm lại bằng phép đếm, đối chiếu bảng; không bổ sung ảnh BEV hay dữ liệu đầu vào. Chưa xác nhận nhật ký kiểm chéo trực tiếp, kết quả coach chấm sửa nhãn, mốc tag nộp bài, exit ticket hoặc việc nộp LMS của cá nhân.
