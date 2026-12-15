# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:`.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tự động trả lời tin nhắn Zalo OA và fanpage cho trung tâm tiếng Anh | Phần mềm | Quản lý marketing hoặc nhân sự IT của trung tâm | Các công cụ chatbot kịch bản giá 500.000đ – 2.000.000đ/tháng như Fchat, Pancake |
| Câu B · nhận một phần việc đang có người làm | Trợ lý tư vấn trực tin nhắn buổi tối (18h–23h) và cuối tuần trên Zalo OA, fanpage cho trung tâm tiếng Anh, tự trả lời học phí, lịch học và đặt lịch học thử | Nhân sự | Chủ trung tâm hoặc Giám đốc vận hành / Tuyển sinh | Chi phí thuê 2 tư vấn viên trực ca tối và cuối tuần (18.000.000đ/tháng) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Định vị theo Câu B đưa sản phẩm vào **túi ngân sách nhân sự** (18.000.000đ/tháng cho 2 tư vấn viên ca tối) thay vì túi phần mềm (vốn bị chủ trung tâm ép giá về mức 1–2 triệu/tháng như tool nhắn tin tự động). Chủ trung tâm là người trực tiếp ký chi cho bảng lương tuyển sinh nên quyết định nhanh khi thấy chi phí thấp hơn đáng kể so với thuê người mà không bỏ sót phụ huynh nhắn tin sau 18h.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, đặc biệt khung 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng (2 tư vấn viên × 9.000.000đ/người/tháng) để xử lý 3.000 cuộc hội thoại/tháng (45% rơi vào 18h–23h và cuối tuần), chưa kể rủi ro trễ phản hồi giờ cao điểm làm mất phụ huynh đặt học thử (mỗi khóa học trị giá 6.000.000đ) |
| 4. Ai duyệt khoản đó | Chủ trung tâm tiếng Anh hoặc Giám đốc vận hành / Trưởng bộ phận tuyển sinh |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi về học phí, lộ trình, lịch khai giảng, địa điểm | Sản phẩm nhận | Dựa trên bảng học phí và lịch học chuẩn của trung tâm (cache trong prompt) |
| Hỏi thông tin trình độ ban đầu và đặt lịch học thử | Sản phẩm nhận | Chốt khung giờ học thử và ghi nhận thông tin phụ huynh tự động |
| Tư vấn ca khó, thương lượng ưu đãi riêng hoặc xử lý khiếu nại | Vẫn để người | Chuyển sang tư vấn viên của trung tâm (30% cuộc hội thoại, tương đương 900 cuộc/tháng) |
| Gọi điện nhắc lịch, chăm sóc sau buổi học thử và chốt đóng học phí | Vẫn để người | Tư vấn viên và giáo viên phụ trách để đảm bảo tỷ lệ chuyển đổi khóa học |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý AI trả lời đủ câu hỏi của phụ huynh (hoặc đặt xong lịch học thử), kết thúc mà không cần chuyển cho tư vấn viên và phụ huynh không nhắn hỏi thêm trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Chủ trung tâm nhìn thấy rõ mỗi hội thoại hoàn thành là một phụ huynh đã được tư vấn trọn vẹn thay cho nhân viên trực ca tối, không phải số token hay lượt gọi kỹ thuật. |
| Đếm tự động được không? Đếm bằng gì? | Có. Đếm tự động trên log hệ thống Zalo OA / fanpage bằng trạng thái phiên hội thoại: cờ `handoff = false` và không có tin nhắn mới từ phụ huynh sau câu trả lời cuối trong 24 giờ. |
| Viết thành câu chặt được không? | Có. Ranh giới rất rõ: có chuyển người thì không tính là job hoàn thành; phụ huynh mở lại hỏi tiếp trong 24 giờ thì gộp vào cùng phiên, không tính đúp. |
