# Thành viên và phân công · Day 28

- Tên nhóm: T18.
- Mã nhóm dùng cho evalkit và giao diện: **T18**. Dùng cùng mã trong evalkit và giao diện, giữ nguyên đến lúc nộp.
- Trưởng nhóm: **Vũ Tiến Vinh**.
- Phân công dưới đây dựa trên yêu cầu bài và danh sách thành viên, chưa dựa trên đánh giá thế mạnh cá nhân.

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Lê Văn Khởi | 2A202603290 | P1 · Trưởng đánh giá | Dẫn T2–T3; giữ `ket-qua/metrics_repro.md`, `ket-qua/slices.md`; tính recall có trọng số cho T6; phân loại 8 episode và kiểm chéo với Vinh. |
| Hoàng Quốc Mạnh | 2A202603219 | P2 · Trưởng phân loại | Dẫn T4; chốt mẫu, chia 40 episode, hợp nhất và xử lý xung đột; giữ `ket-qua/triage.json`, `ket-qua/sample40.json`; phân loại 8 episode. |
| Nguyễn Mạnh Dũng | 2A202603197 | P3 · Trưởng sửa nhãn | Dẫn T5; tổng hợp ứng viên lỗi nhãn và căn cứ LiDAR; giữ `ket-qua/fixes.csv`, tối đa 30 thao tác cho cả nhóm; phân loại 8 episode. |
| Vũ Hoàng Nam | 2A202603268 | P4 · Trưởng báo cáo | Dẫn T6; giữ `report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf`; tổng hợp nội dung từ các trưởng chuyên môn; phân loại 8 episode. |
| Vũ Tiến Vinh | 2A202603269 | P5 · Leader / Điều phối | Chốt mã nhóm, giữ giờ và mốc nộp; điều phối xử lý bất đồng, duyệt hồ sơ; phụ trách commit/tag bài nộp và kiểm quyền đọc của coach; phân loại 8 episode và kiểm chéo với Khởi. |

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

## Kế hoạch theo chặng

Các mốc là số phút tính từ lúc bắt đầu lab. Người giữ tệp chịu trách nhiệm hợp nhất bản cuối; các thành viên còn lại cung cấp kết quả để làm song song.

| Chặng / hạn | Phụ trách | Phân việc cụ thể và đầu ra |
| --- | --- | --- |
| T1 · 0–10′ | Vinh; cả nhóm chuẩn bị máy | Vinh chốt tên/mã nhóm, phân vai, xác nhận phương án repo và quyền truy cập theo lớp. Mỗi người kiểm môi trường; Khởi hỗ trợ chạy `python check_setup.py` và đo thử `sequence_01`. Hoàn tất `TEAM.md` trước phút 10. |
| T2 · 10–30′ | Khởi | Đo v1/v2 theo từng sequence và gộp 5 sequence; ghi recall, precision, IDSW, Frag cùng tử số/mẫu số hoặc số đếm. Kiểm giao thức BEV IoU ≥ 0,3, khớp tham lam, không xét class; thử ngưỡng IoU khác và giải thích chênh lệch. Nam dựng khung báo cáo/slide, Mạnh chuẩn bị quy trình hợp nhất, Dũng đọc các thao tác sửa nhãn. |
| T3 · 30–45′ | Khởi tổng hợp; cả nhóm hỗ trợ | Khởi: khoảng cách và hợp nhất bảng; Mạnh: class; Dũng: số điểm LiDAR; Nam: đầu/giữa/cuối sequence; Vinh: gần khoảng đứt và nhiều track lỗi đồng thời. Dùng cùng điều kiện lọc cho v1/v2; các lát có tử số/mẫu số, đánh dấu mẫu số < 30. Khởi hoàn tất `ket-qua/slices.md` trước phút 45. |
| T4 · 45–90′ | Mạnh điều phối; cả 5 người phân loại | Mỗi người làm 8 episode và kiểm chéo ít nhất 5 episode theo bảng dưới. Mạnh hợp nhất, xử lý mục trùng/xung đột, kiểm đủ 40/40 mã và 40/40 bằng chứng có số; xuất và gửi `triage.json`, `sample40.json` qua kênh nội bộ do coach công bố trước phút 90. |
| T5 · 90–110′ | Dũng; Vinh phụ trách nộp | Mỗi người bàn giao ứng viên LBL có căn cứ từ T4. Dũng chọn thao tác có bằng chứng LiDAR rõ, kiểm bảng từ trên xuống và ID sau split/merge, xuất `ket-qua/fixes.csv`; giới hạn 30 thao tác cho cả nhóm, không bắt buộc dùng hết. Nam đưa căn cứ sửa vào báo cáo. Vinh commit và tạo/push tag `fixes-d28` đúng phút 110; tệp được nộp một lần. |
| T6 · 110–135′ | Nam tổng hợp; Vinh duyệt/nộp | Khởi cung cấp recall thường và recall có trọng số theo class cho cả v1/v2, cùng bộ trọng số dương, lý do chọn, tử số/mẫu số; báo IDSW riêng. Mạnh cung cấp thống kê MDL/LBL/SNS/PRC và giới hạn suy luận từ mẫu v2. Dũng viết căn cứ sửa nhãn. Nam hoàn thiện báo cáo nhóm một trang, quyết định có điều kiện và PDF 5 slide. Mỗi người hoàn thành báo cáo cá nhân. Vinh kiểm danh sách tệp, commit, tạo/push tag `nop-d28` và push nhánh nộp trước phút 135. |
| Trình bày · 135–175′ | Cả nhóm | Tập nói tổng 6 phút theo phân công slide dưới; dành 2 phút chất vấn theo lịch lớp. Mỗi người trả lời phần chuyên môn mình giữ; câu hỏi chất vấn nhóm khác phải trích ít nhất một con số trong bài của nhóm đó. |
| Exit ticket · 175–180′ | Từng thành viên | Mỗi người tự làm và gửi 3 câu trả lời theo kênh coach công bố. Mỗi thành viên tự nộp URL repo nhóm trên LMS theo hạn lớp xác nhận. |

## Chia 40 episode và kiểm chéo

**Đề có yêu cầu kiểm chéo:** mỗi người phản biện ít nhất 5 episode của người khác (`TEAM.md` gốc). Theo yêu cầu của leader, **Vinh và Khởi kiểm chéo cho nhau**; ba thành viên còn lại kiểm theo vòng.

Mạnh chốt một bản `sample40.json` từ mã nhóm đã thống nhất, đánh số thứ tự 01–40 theo danh sách trong bản đó rồi gửi bảng ánh xạ thứ tự → episode ID qua kênh nội bộ. Các khoảng dưới đây là **thứ tự trong mẫu**, không phải episode ID và không phải số sequence. Không đổi thứ tự bản mẫu sau khi chia.

| Người làm | Phân loại chính (8 episode/người) | Kiểm chéo tối thiểu 5 episode |
| --- | --- | --- |
| Vũ Tiến Vinh | 01–08 | Kiểm 09–13 do Khởi làm |
| Lê Văn Khởi | 09–16 | Kiểm 01–05 do Vinh làm |
| Hoàng Quốc Mạnh | 17–24 | Kiểm 25–29 do Dũng làm |
| Nguyễn Mạnh Dũng | 25–32 | Kiểm 33–37 do Nam làm |
| Vũ Hoàng Nam | 33–40 | Kiểm 17–21 do Mạnh làm |

- 45–50′: Mạnh chốt mẫu, bảng chia việc và cách bàn giao.
- 50–70′: mỗi người phân loại 8 episode, chọn MDL/LBL/SNS/PRC; mỗi bằng chứng có ít nhất một con số và lập luận. Khi thiếu chứng cứ, chọn mã tạm, nêu giả thuyết còn lại và phép đo phân biệt.
- 70–82′: kiểm chéo theo bảng; kiểm số đo có hỗ trợ kết luận không, đối chiếu frame trước/sau, khả năng nhãn/cảm biến/quy trình và v1 khi cần. Ghi nhận xét cùng episode ID trong kênh nội bộ; người làm cập nhật bản đã thống nhất.
- 82–90′: mỗi người xuất phần mình đã cập nhật; Mạnh nhập vào bản nhóm, rà xung đột/trùng, kiểm 40 mục đúng mẫu rồi xuất bản cuối. Vinh điều phối bất đồng, ưu tiên ghi rõ giới hạn bằng chứng khi chưa thể kết luận chắc chắn.

## Phân công 5 slide / 6 phút

Nam tổng hợp một tệp `ket-qua/present.pdf`; chỉ dùng số tổng hợp trong slide và báo cáo.

| Slide | Nội dung theo đề | Người trình bày | Thời lượng dự kiến |
| --- | --- | --- | --- |
| 1 | Giả thuyết và phương pháp | Vinh | 45 giây |
| 2 | Số liệu tái lập v1/v2 | Khởi | 75 giây |
| 3 | Các lát và phân tích thời gian | Nam, nhận số liệu từ Khởi và nhóm | 75 giây |
| 4 | Kết quả phân loại và bằng chứng tổng hợp; căn cứ sửa nhãn | Mạnh: phân loại; Dũng: sửa nhãn | 60 + 45 giây |
| 5 | Quyết định và điều kiện | Vinh | 60 giây |

## Phần việc cá nhân và phần nâng cao

Mỗi người sao chép [mẫu báo cáo cá nhân](templates/individual_report.md), tự ghi việc thực tế đã làm, một kết quả đã kiểm và điều đã học; hoàn thành trước phút 135. Không ghi kết quả dự kiến thành việc đã làm.

| Thành viên | Tệp báo cáo cá nhân |
| --- | --- |
| Lê Văn Khởi | `report/team/2A202603290_LeVanKhoi.md` |
| Hoàng Quốc Mạnh | `report/team/2A202603219_HoangQuocManh.md` |
| Nguyễn Mạnh Dũng | `report/team/2A202603197_NguyenManhDung.md` |
| Vũ Hoàng Nam | `report/team/2A202603268_VuHoangNam.md` |
| Vũ Tiến Vinh | `report/team/2A202603269_VuTienVinh.md` |

Phần nâng cao là tùy chọn (+10), chỉ triển khai khi nhóm còn đủ thời gian cho các mốc bắt buộc. Nếu làm: mỗi người đề xuất 1 tính năng có vấn đề và số đo thực tế; Mạnh tổng hợp ít nhất 5 tính năng vào `ket-qua/cvat_features.md`; Dũng phụ trách hiện thực ít nhất 1 tính năng trong `src/tinh-nang/`, Khởi hỗ trợ đo hiệu quả; Nam bổ sung slide 6 và hướng dẫn chạy tối đa 5 dòng; Vinh điều phối demo tối đa 2 phút nằm trong tổng 6 phút trình bày.

## Điểm cần giữ khi bàn giao

- Mã nhóm và mẫu 40 phải thống nhất giữa mọi người; không chọn lại mẫu để thuận tiện phân loại.
- Phần suy giảm recall chỉ quy cho từng nguyên nhân khi có so sánh cùng hộp/frame giữa v1 và v2 và giải thích thiên lệch lấy mẫu. Nếu chỉ đủ mô tả mẫu lỗi v2, ghi rõ chưa đủ chứng cứ để quy phần chênh lệch.
- Hồ sơ theo episode/track chỉ trao đổi qua kênh nội bộ được lớp duyệt; không đưa dữ liệu VinFast, ảnh BEV/bản đồ nhiệt hay nhãn đầu vào vào báo cáo/slide/chat. Chỉ commit các tệp bài nộp theo `SUBMISSION.md`.
- Vinh kiểm `git status --short` và danh sách stage trước các mốc nộp, kiểm tag và quyền đọc của coach. Các mốc và hồ sơ chi tiết xem [CHECKPOINTS.md](CHECKPOINTS.md) và [SUBMISSION.md](SUBMISSION.md).
