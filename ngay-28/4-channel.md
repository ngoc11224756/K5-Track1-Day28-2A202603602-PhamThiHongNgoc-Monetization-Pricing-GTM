# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h tối thứ Năm hoặc sáng Chủ Nhật (khung 18h–23h và cuối tuần chiếm 45% lượng tin nhắn) |
| Khách đang làm gì | Chủ trung tâm hoặc trưởng tuyển sinh kiểm tra tin nhắn tồn đọng thì thấy hàng chục phụ huynh hỏi học phí và lịch học thử bị bỏ qua hoặc trả lời chậm quá 2 tiếng vì tư vấn viên ca tối quá tải hoặc xin nghỉ đột xuất |
| Đang nhìn vào app, kênh nào | Hộp thư Zalo OA Official Account Manager, Facebook Page Inbox (Meta Business Suite) và màn hình danh sách lead chưa xử lý trên phần mềm quản lý trung tâm EduManager |

## Điểm nhúng

- Sản phẩm nằm ở: Tích hợp trực tiếp vào hộp thư Zalo OA, fanpage Facebook của trung tâm và nút kích hoạt "Trợ lý tư vấn buổi tối" ngay trong màn hình quản lý lead của phần mềm EduManager (nơi chủ trung tâm đang mở kiểm tra tin nhắn và lịch học thử mỗi tối).

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.180.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 468,5 USD | channel, B14 |
| Ngân sách CAC | 100.279.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,0 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,2% | channel, B18 |

- Kết luận vùng chết: Doanh thu một khách là **468,5 USD/tháng**, nằm gọn trong **vùng chết (50 – 1.000 USD/tháng)**: quá đắt để chủ trung tâm tự quẹt thẻ mua theo kiểu PLG (12,2 triệu/tháng cần người tin cậy giới thiệu), nhưng dù ngân sách CAC 12 tháng (100,3 triệu đ) gấp 4,0 lần chi phí sales (25 triệu đ), việc tự nuôi đội sales đi gõ cửa từng trung tâm vẫn tốn vốn lưu động (mất 3 tháng lãi gộp mới hoàn CAC) và chậm mở rộng; vì vậy đi qua đối tác đã có sẵn tệp khách là lối thoát vùng chết hợp lý nhất.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 468,5 USD/tháng nằm trong vùng chết, nhưng khi đi qua đối tác EduManager (đang phục vụ 1.200 trung tâm) và chia 30% doanh thu, biên lãi gộp vẫn đạt **55,2%** (trên ngưỡng an toàn 50%) trong khi startup không phải ứng trước 25.000.000đ CAC tiền mặt cho mỗi trung tâm và chạm đúng pain moment ngay trong phần mềm quản lý lead của khách.
- Tên công ty đối tác: EduManager
- Đối tác được gì ngoài hoa hồng: Giảm tỷ lệ trung tâm hủy gói EduManager nhờ biến phần mềm từ công cụ lưu trữ thành hệ thống tự kéo thêm 180 lịch học thử/tháng, đồng thời có tính năng AI bán chéo (upsell) mà không cần tự nuôi đội kỹ sư AI.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất nguồn thu chia sẻ 30% định kỳ (~3,65 triệu đ/trung tâm/tháng) và mất lợi thế giữ chân các trung tâm đã quen dùng luồng đồng bộ lịch học thử AI tự động giữa Zalo OA và EduManager.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Triển khai tận tay cho 5 trung tâm đầu tiên do EduManager giới thiệu; đạt containment ≥ 70% và dưới 2% câu trả lời sai học phí | Founder + 1 kỹ sư sản phẩm | Cài đặt trực tiếp Zalo OA/fanpage, đọc lại 100% ca chuyển người trong 2 tuần đầu, đo containment thực tế, thời gian phản hồi và tỷ lệ đặt lịch học thử so với tháng trước |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký 25 trung tâm qua danh sách 1.200 khách hàng của EduManager (tỷ lệ kích hoạt chạy thử → trả phí ≥ 40%) | Trưởng phát triển đối tác (BD) + Customer Success của EduManager | Nhúng nút bật dùng thử 14 ngày trong dashboard EduManager, tổ chức 2 buổi webinar chung; theo dõi đèn báo sớm Day 27: containment < 60% hoặc tỷ lệ khách tắt bot > 10% thì dừng mở rộng để sửa |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Mở rộng lên 80 trung tâm tiếng Anh trên tệp EduManager trước khi xét sang ngành đào tạo khác | CEO + Trưởng phát triển đối tác | Điều kiện mở rộng: duy trì biên lãi gộp sau chia đối tác ≥ 55%, tỷ lệ giữ chân sau 3 tháng ≥ 85% và containment trung bình toàn hệ thống ≥ 70% |
