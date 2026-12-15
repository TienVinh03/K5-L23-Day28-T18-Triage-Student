# Báo cáo cá nhân · Vũ Tiến Vinh

- MSSV: 2A202603269
- Nhóm: T18
- Vai trò: P5 · Leader / Điều phối

## Kết luận điều phối

Nhóm T18 có 5 thành viên, một mã lấy mẫu thống nhất. `TEAM.md` xác định vai chuyên môn, phạm vi 8 episode/người và vòng kiểm chéo. Vinh và Khởi đối chiếu cho nhau theo phân công.

Kết quả đánh giá dẫn tới Hold v2: mất 245 lần khớp trên 6816 hộp nhãn, không có lần khớp mới bù lại; IDSW tăng 45 lần. Ưu tiên sửa hồi quy class 5 và tracker trước khi xem xét sử dụng tiếp. Các điều kiện chi tiết nằm trong `ket-qua/decision.md`.

## Phần chuyên môn

8 episode phụ trách (MDL: 8); phạm vi đối chiếu chéo gồm 5 episode theo phân công (MDL: 5). Ở phần của Khởi, hai episode size cho thấy chiều dài v2/nhãn chỉ khoảng 0,615–0,617 trong khi v1 xấp xỉ 1. Ca class sai chỉ ở v2 khác hẳn ca class thiếu nhất quán do hai nhãn gần trùng. Các episode ở gần gap được so với v1 trước khi lựa chọn PRC hay MDL.

## Các nguyên tắc dùng để chốt hồ sơ

Giữ student_pack làm nguồn chính theo bài. Đối chiếu bổ sung 286 cặp hộp/frame phân biệt với LiDAR gốc cho thấy 53 cặp có số điểm khác support.csv. Vì vậy hai gói không được trộn thành một bộ đo. Kết quả này không chứng minh số nào là nhãn chuẩn và không dùng để thay giao thức lab.

Danh sách sửa giữ 5 thao tác có căn cứ, không dùng hết ngân sách chỉ để đủ số lượng. Những nhận định chưa phân biệt được nguyên nhân được ghi mã tạm và phép đo tiếp theo trong bằng chứng. Hồ sơ không khẳng định chất lượng nhãn đã đạt điểm hoặc mô hình đã đủ điều kiện Release.

## Điều rút ra

Leader cần phân biệt số đo chắc chắn với cách giải thích còn có nhiều khả năng. Việc chọn Hold có cơ sở hơn một kết luận Release dựa trên chỉ số gộp, khi các lát quan trọng và độ bền ID đều xấu đi.

## Exit ticket

1. Một phép đo hữu ích là số lần mất khớp khi giữ nguyên hộp nhãn/frame giữa hai bản, kết hợp số điểm trong hộp. Có 245 lần v1 khớp mà v2 không khớp; riêng số này chưa cho biết nhãn có đúng, nên phải đối chiếu hình học và quỹ đạo.

2. Episode là đơn vị sự cố, frame là độ dài ảnh hưởng. Một chuỗi size 12 frame cần được xem là một vụ liên tục khi thống kê nguyên nhân, nhưng cả 12 frame vẫn có thể ảnh hưởng số đo hình học. Chọn đơn vị theo câu hỏi cần trả lời.

3. Hold là quyết định hiện tại, nhưng mức đóng góp của từng nguyên nhân vào suy giảm recall chưa chắc. Cần xử lý nhãn trùng/đồng bộ, đo lại hai bản trên cùng tập tham chiếu và chốt các ca mã tạm bằng bằng chứng bổ sung.

