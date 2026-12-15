# Báo cáo cá nhân · Hoàng Quốc Mạnh

- MSSV: 2A202603219
- Nhóm: T18
- Vai trò: P2 · Trưởng phân loại

## Kết quả phân loại

Mẫu T18 cố định gồm 40 episode. Có 24 episode thuộc nhóm ID/class/yaw/size và 16 episode miss/fp. `ket-qua/sample40.json` lưu đúng thứ tự mẫu; `ket-qua/triage.json` chứa 40 mã nguyên nhân, mỗi mục có số đo và lý do.

Phần phụ trách: 8 episode phụ trách (MDL: 4, LBL: 3, SNS: 1); phạm vi đối chiếu chéo gồm 5 episode theo phân công (LBL: 1, SNS: 4).

Điểm đáng chú ý nhất là nhãn trùng. Hai cặp nhãn có IoU BEV lần lượt 0,9953 và 0,943–0,970. Phép khớp có thể luân phiên chọn một trong hai nhãn cho cùng cụm điểm, tạo ID switch dù vật không đổi. Những ca này được tách khỏi các ca tracker v2 hoán đổi giữa hai vật riêng biệt.

## Các điểm giữ lại khi đối chiếu chéo

Năm episode của Dũng có hai dạng khác nhau: một ca vật xa thưa điểm; một FP có cụm điểm rõ nhưng nhãn chỉ bắt đầu muộn; ba đoạn có 0 điểm trong tất cả frame lỗi. FP đầu track được xếp LBL vì quan sát thấy vật trước khi nhãn xuất hiện. Các đoạn 0 điểm giữ mã SNS tạm và nêu khả năng LBL kéo dài thừa; không dùng chung một kết luận cho mọi miss.

## Giới hạn kết luận

Toàn mẫu hiện có 23 MDL, 6 LBL, 9 SNS và 2 PRC. Trong đó 9 mục ghi mã tạm và phép đo phân biệt. Những số đếm này mô tả mẫu lỗi v2. Chúng không đại diện trực tiếp cho tần suất toàn bộ lỗi hoặc tỉ trọng nguyên nhân của 245 lần mất khớp.

Điều học được: nhãn trùng là một nguyên nhân cụ thể có thể đo bằng overlap nhãn–nhãn. Ngược lại, một hộp 0 điểm chỉ là dấu hiệu thiếu hỗ trợ quan sát, chưa đủ chứng minh nhãn giả.

## Exit ticket

1. Kiểm overlap giữa các nhãn cùng frame trước. Hai nhãn gần trùng cùng phủ một cụm điểm, IoU 0,943–0,9953, là bằng chứng LBL cụ thể. Một miss có nhãn duy nhất hợp lý và v1 vẫn khớp trên cùng frame lại nghiêng về mô hình.

2. Mẫu có một chuỗi size 12 frame nhưng cũng có những lần đổi ID chỉ một frame. Theo frame, chuỗi size lấn át; theo episode, mỗi vụ liên tục được tính một đơn vị. Vì thế cần nêu rõ đơn vị khi đếm nguyên nhân.

3. Các ca 0 điểm vẫn chưa chắc SNS hay LBL. Phép đo tiếp theo là kiểm đúng phiên bản scan, vùng quét và che khuất trước/sau; không chỉ đọc số 0 rồi gán nhãn giả.

