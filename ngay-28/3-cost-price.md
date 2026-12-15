# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ / hội thoại hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ / tháng (6.000 đ / hội thoại hoàn thành) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / hội thoại hoàn thành (12.180.000 đ / tháng) | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% (tỷ lệ containment tối thiểu để đạt biên 60%) | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tiếng Anh đã có sẵn đội tư vấn viên nắm rõ nghiệp vụ để xử lý 900 ca chuyển người mỗi tháng, nên startup chỉ tính chi phí QA nội bộ (450.000đ/tháng) vào giá vốn thay vì gánh thêm 5.400.000đ/tháng chi phí trực ca chuyển người của biến thể B.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công ra 9.000.000 – 12.600.000đ/tháng (50–70% chi phí 18.000.000đ của 2 tư vấn viên ca tối), còn trần theo giá trị ra 32.400.000 – 81.000.000đ/tháng (10–25% của 324.000.000đ doanh thu khóa học), chênh nhau tới 2,6–6,4 lần; ta chọn trần **Nhân công (12.600.000đ/tháng, tức 6.000đ/hội thoại hoàn thành)** vì chủ trung tâm tự kiểm chứng được ngay trên bảng lương hiện tại và không tranh cãi về việc doanh thu khóa học do chatbot hay giáo viên dạy thử tạo ra.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là containment tối thiểu **54,9%** để giữ biên lãi gộp đạt mục tiêu 60%, trong khi eval hiện tại đạt **70,0%**, tức đang dư an toàn **15,1 điểm phần trăm**; nếu containment tụt dưới 60% ở khách thật, sẽ ưu tiên tinh chỉnh prompt và bảng học phí trước khi cân nhắc tăng giá bán hoặc siết phạm vi câu hỏi.
