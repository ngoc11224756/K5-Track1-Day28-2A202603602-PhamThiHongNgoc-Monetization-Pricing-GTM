# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trả lời dựa trên bảng học phí, lịch khai giảng và chính sách do chính trung tâm duyệt (nạp cứng trong vùng ngữ cảnh có cache), không tự suy diễn ưu đãi hay cam kết đầu ra. Trên bộ eval chạy thử, AI tự hoàn thành 70% cuộc hội thoại; mọi câu hỏi ngoài bảng dữ liệu, yêu cầu giảm giá riêng hoặc khi phụ huynh tỏ ý không hài lòng sẽ tự động chuyển ngay cho tư vấn viên trung tâm kèm tóm tắt hội thoại. Ngoài ra, đội QA nội bộ đọc lại ngẫu nhiên 5% hội thoại mỗi tháng; nếu phát hiện báo sai học phí gây thiệt hại, startup cam kết bồi hoàn phí sử dụng của tháng đó cho trung tâm và khóa ngay kịch bản lỗi trong vòng 2 giờ.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ tin nhắn Zalo OA, fanpage, số điện thoại và thông tin học lực của phụ huynh/học viên chỉ dùng để xử lý hội thoại và đồng bộ lịch học thử về phần mềm quản lý của trung tâm. Chúng tôi gọi API mô hình doanh nghiệp có cam kết Zero Data Retention / không dùng dữ liệu đầu vào để huấn luyện lại mô hình, và điều khoản bảo mật dữ liệu (DPA) được ký kèm hợp đồng dịch vụ với từng trung tâm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử hội thoại, danh sách phụ huynh quan tâm và lịch học thử được đồng bộ theo thời gian thực về hệ thống EduManager (hoặc Google Sheet/CRM của trung tâm) và lưu riêng theo từng khách hàng. Trung tâm có nút xuất toàn bộ dữ liệu dạng CSV/JSON bất kỳ lúc nào; trong trường hợp công ty ngừng hoạt động, hợp đồng cam kết thông báo trước tối thiểu 60 ngày và duy trì cổng tải dữ liệu trong suốt thời gian chuyển giao để trung tâm không mất danh sách phụ huynh tiềm năng.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Kết quả eval và chạy thử: containment 70% (2.100/3.000 cuộc/tháng), 30% ca khó và yêu cầu gặp người chuyển tư vấn viên |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn Phụ lục SLA & điều khoản bồi hoàn khi báo sai học phí, hạn hoàn thành 22/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư sản phẩm cấu hình nút tắt khẩn cấp (kill-switch) và luật tự động chuyển người khi tin nhắn có từ khóa khiếu nại, hạn hoàn thành 20/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `3-cost-price.xlsx`: chi phí 1.821đ/job hoàn thành, giá bán 5.800đ, biên lãi gộp 68,6% (sau chia đối tác 55,2%), ngưỡng sống còn 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư sản phẩm dựng dashboard theo dõi containment hằng ngày, tỷ lệ lỗi retry và cảnh báo khi containment < 60%, hạn hoàn thành 25/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng gửi chủ trung tâm gồm 4 chỉ số: số hội thoại ca tối xử lý xong, số lịch học thử đặt được, doanh thu khóa học ước tính và chi phí tiết kiệm so với thuê ca tối |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền, không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số hội thoại tư vấn AI tự xử lý xong | 2.100 cuộc (trong đó 945 cuộc khung 18h–23h và cuối tuần) | Thấy ngay khối lượng tin nhắn không còn bị bỏ sót ngoài giờ hành chính mà không phải trả lương làm thêm giờ |
| Số lịch học thử đặt thành công qua trợ lý | 180 lịch học thử | Chỉ số đầu vào trực tiếp của phòng tuyển sinh để giao cho giáo viên và tư vấn viên chốt khóa |
| Doanh thu khóa học ước tính từ lịch học thử | 324.000.000 đ (180 lịch × 30% đăng ký × 6.000.000đ/khóa) | So sánh trực tiếp hiệu quả mang tiền về so với khoản phí 12.180.000đ/tháng phải trả |
| Chi phí tiết kiệm so với duy trì 2 tư vấn viên ca tối | 5.820.000 đ / tháng (18.000.000đ − 12.180.000đ, giảm 32,3%) | Khẳng định quyết định chi từ túi nhân sự đang mang lại lợi ích tiền mặt ngay trong tháng |
