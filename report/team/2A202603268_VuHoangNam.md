# Báo cáo cá nhân · Vũ Hoàng Nam

- MSSV: 2A202603268
- Nhóm: T18
- Vai trò: P4 · Trưởng báo cáo

## Báo cáo gửi đội mô hình

Báo cáo nhóm một trang đặt trọng tâm vào quyết định Hold cho v2. Recall giảm 3,59 điểm phần trăm và IDSW tăng 49 lên 94. Lát class 5 giảm 40,23 điểm phần trăm, vì thế chỉ trình bày recall gộp sẽ làm nhẹ vấn đề cần xử lý. Nội dung ở `report/team/group_report.md`, `ket-qua/decision.md` và `ket-qua/present.pdf`.

Phần trình bày gồm 5 trang theo đề: phương pháp, số liệu tái lập, lát dữ liệu, phân loại và sửa nhãn, quyết định có điều kiện. Slide và báo cáo chỉ dùng số tổng hợp. Bộ trọng số theo class làm mức giảm tăng từ 3,59 lên 5,42 điểm phần trăm; cần nói rõ đây là kịch bản ưu tiên, chưa phải mô hình rủi ro triển khai.

## Nhận xét từ phần episode

8 episode phụ trách (MDL: 4, LBL: 1, SNS: 1, PRC: 2); phạm vi đối chiếu chéo gồm 5 episode theo phân công (MDL: 2, LBL: 2, SNS: 1). Các trường hợp nằm gần gap không có cùng nguyên nhân. Hai FP sau gap đồng thời với nhiều track lệch nhãn hỗ trợ PRC. Một episode class 5 ở vùng gần gap vẫn có 5 lần mất khớp riêng của v2 khi so cùng frame với v1, nên giữ MDL là giả thuyết chính.

Phần đối chiếu chéo của Mạnh cho thấy nhãn trùng có overlap đo được, trong khi một ID switch sau 3 frame không có điểm là ca tái bắt còn mơ hồ. Episode size gần gap lại có chiều dài v2 co riêng so với v1. Cần đặt các bằng chứng cạnh nhau thay vì đọc tên loại lỗi rồi chọn nguyên nhân.

## Điều đã học

Một khuyến nghị có ích cần nêu được phần cần sửa và điều kiện để đổi quyết định. Tỉ lệ nguyên nhân trong mẫu v2 không đủ cho kết luận “bao nhiêu phần trăm suy giảm do nhãn”. Báo cáo giữ giới hạn đó và tách việc sửa nhãn khỏi việc đo hồi quy mô hình trên tập tham chiếu cố định.

## Exit ticket

1. Giữ cùng nhãn/frame rồi so v1 với v2 và xem điểm LiDAR. Nếu chỉ v2 mất khớp ở các frame còn đủ điểm thì có bằng chứng hồi quy mô hình. Nếu cả hai cùng lệch nhãn sau một gap và nhiều track cùng lỗi, cần điều tra quy trình trước.

2. Trong mẫu, lỗi size 12 frame sẽ thành 12 lỗi nếu đếm theo frame, còn một đổi ID chỉ thành 1. Gộp episode giúp trình bày số sự cố liên tục rõ hơn. Khi nói về recall, vẫn phải quay lại đơn vị hộp/frame.

3. PRC ở vùng sau gap có dấu hiệu mạnh nhưng chưa định lượng độ lệch đồng bộ. Cần đo độ lệch nhãn–scan trên nhiều track đồng thời, trước và sau gap, rồi kiểm cả v1/v2 theo cùng quy ước.

