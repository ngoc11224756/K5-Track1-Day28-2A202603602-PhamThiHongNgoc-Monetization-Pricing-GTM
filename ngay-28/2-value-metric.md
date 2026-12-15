# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Với "hội thoại tư vấn hoàn thành", log Zalo OA/fanpage chứng minh được 100% tin nhắn do AI xử lý không chuyển người (70% containment từ eval và chạy thử). Tuy nhiên với kết quả cuối là "phụ huynh đóng tiền học", attribution thấp vì còn phụ thuộc giáo viên dạy thử và nhân viên chốt sale. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự xử lý hoàn chỉnh 70% cuộc hội thoại (2.100/3.000 cuộc/tháng); 30% còn lại (900 cuộc ca khó hoặc phụ huynh đòi gặp người) vẫn phải chuyển tư vấn viên trung tâm. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời hội thoại hỗ trợ khách hàng, chuyển ca khó cho nhân viên | Outcome (hội thoại AI tự giải quyết xong, không tính phí ca chuyển người) | 0,99 USD / resolution (chat và email; ~25.740đ theo tỷ giá 26.000đ) | https://www.intercom.com/pricing | 15/12/2026 |
| ManyChat (Pro Plan) | Tự động hóa tin nhắn tư vấn, đặt lịch trên Messenger và kênh chat | Usage theo số Active Contacts mỗi tháng | Từ 29 – 39 USD / tháng (mốc 2.500 Active Contacts, tùy trả năm/tháng) | https://manychat.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Chọn **Usage theo hội thoại tư vấn hoàn thành** (chỉ tính tiền trên 2.100 cuộc/tháng mà AI tự trả lời xong không cần chuyển người, không thu phí trên 900 cuộc chuyển nhân viên).
2. Attribution và autonomy, bằng chứng: Cả Attribution và Autonomy hiện ở mức **Trung bình** (eval và log chạy thử chứng minh containment 70% tương đương 2.100/3.000 cuộc hoàn thành, nhưng không đủ bằng chứng attribution để thu tiền theo số học viên đóng học phí cuối cùng).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Lựa chọn khớp với vùng giữa của ma trận (Usage trên đầu việc hoàn thành, tương đồng cơ chế không thu phí ca handoff của Intercom Fin) và phù hợp thói quen trung tâm tiếng Anh Việt Nam: họ ngại rủi ro trả tiền theo ghế khi lượng tin nhắn theo mùa tuyển sinh biến động mạnh, đồng thời không muốn tranh cãi nguồn gốc học viên nếu tính theo outcome đóng học phí.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid ở giai đoạn 90 ngày đầu để đơn giản hóa việc ra quyết định cho chủ trung tâm (chỉ trả tiền cho hội thoại AI thực sự làm xong); nếu sau 6 tháng có trung tâm quá nhỏ dưới 800 cuộc/tháng sẽ cân nhắc thêm gói nền tối thiểu để bù chi phí hạ tầng 1.200.000đ/tháng.
