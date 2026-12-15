# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Trạm 2 · Value metric attack | AI khuyên không nên thu tiền theo "học viên đăng ký" (Outcome) vì chủ trung tâm sẽ tranh cãi rằng học viên chốt nhờ giáo viên dạy thử và tư vấn viên gọi điện, không phải nhờ chatbot | Chấp nhận | Đúng với thực tế Attribution chỉ ở mức Trung bình; chuyển sang đếm theo "một hội thoại hoàn thành" để tránh tranh chấp |
| Trạm 2 · So sánh đối thủ | AI ước lượng giá Intercom Fin là 1,50 USD/resolution và không dẫn link | Từ chối | AI nhớ nhầm giá; đã tự mở trang giá chính thức của Intercom (`intercom.com/pricing`, 15/12/2026) xác nhận là 0,99 USD/resolution và ghi đúng vào bảng |
| Trạm 3 · CFO stress test | AI cảnh báo nếu chia tổng chi phí 3.823.392đ cho 3.000 cuộc thử sẽ ra 1.274đ (thấp hơn thực tế 30%), phải chia cho 2.100 cuộc hoàn thành để ra 1.821đ và dùng số này tính giá sàn 5.462đ | Chấp nhận | Đúng hoàn toàn; đã đối chiếu lại bằng công thức `=B38/B8` ở `cost!B40` và kiểm tra ô xanh lá `cost!B51` báo Đạt |
| Trạm 3 · CFO stress test | AI cho rằng tỷ lệ retry thực tế phải đặt 15–20% thay vì 8% và nên chọn biến thể B (startup tự nhận ca chuyển người) để bán giá cao hơn | Từ chối | Đề bài A đã cho retry 8% từ log chạy thử; nếu chọn biến thể B sẽ cộng thêm 5.400.000đ/tháng chi phí chuyển người làm tổng chi phí lên 9,22 triệu đ/tháng và vượt trần nhân công |
| Trạm 4 · GTM channel review | AI phản biện rằng doanh thu 468,5 USD/tháng nằm trong vùng chết nhưng ngân sách CAC vẫn gấp 4 lần chi phí sales, nên đề xuất chạy song song cả Sales-led và Partner-led | Một phần | Chấp nhận phân tích về áp lực vốn lưu động ở vùng chết, nhưng từ chối chạy 2 kênh cùng lúc; chốt duy nhất 1 kênh Partner-led qua EduManager trong 90 ngày đầu để tập trung nguồn lực |
| Trạm 5 · IT security & procurement | AI chỉ ra câu trả lời về việc "không dùng dữ liệu train AI" cần nêu rõ từng loại dữ liệu nhạy cảm (tin nhắn phụ huynh, SĐT, bảng học phí) và bổ sung deadline cho phụ lục DPA | Chấp nhận | Đã bổ sung chi tiết danh mục dữ liệu và đặt deadline cụ thể cho phụ lục SLA & DPA (22/12/2026) trong bảng bộ bằng chứng |
