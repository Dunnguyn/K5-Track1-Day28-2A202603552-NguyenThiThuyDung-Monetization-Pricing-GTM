# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tự động hóa chăm sóc khách hàng đa kênh cho trung tâm tiếng Anh | Phần mềm | Quản lý marketing / Quản lý IT | Chatbot giá rẻ 500.000đ–2.000.000đ/tháng (ManyChat, Fchat, Pancake) |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn tư vấn ca tối (18h–23h) và cuối tuần trên Zalo OA, fanpage cho trung tâm tiếng Anh | Nhân sự | Chủ trung tâm / Giám đốc vận hành | Lương 2 tư vấn viên trực ca tối và cuối tuần: 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chọn Câu B để sản phẩm rơi vào **túi nhân sự** do **Chủ trung tâm / Giám đốc vận hành** trực tiếp duyệt chi. Ở túi nhân sự, sản phẩm được so với mức chi hiện tại 18.000.000đ/tháng cho 2 tư vấn viên ca tối (nên giá ~12,2 triệu/tháng dễ thấy rẻ hơn và hoàn vốn ngay), thay vì rơi vào túi phần mềm bị so với chatbot 1–2 triệu/tháng rồi bị ép giá.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn phụ huynh/học viên (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, đặc biệt khung 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần của trung tâm |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng lương cứng (2 người × 9.000.000đ/tháng) cho 3.000 cuộc hội thoại/tháng (trong đó 45% rơi vào 18h–23h và cuối tuần); chưa kể tỷ lệ rơi khách khi phản hồi chậm sau giờ hành chính |
| 4. Ai duyệt khoản đó | Chủ trung tâm / Giám đốc vận hành |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi chuẩn về học phí, lộ trình, lịch khai giảng, địa điểm | Sản phẩm nhận | Đọc từ bảng học phí và lịch học chuẩn của trung tâm |
| Hỏi nhu cầu cơ bản, gửi link kiểm tra trình độ và đặt lịch học thử | Sản phẩm nhận | Tự động xác nhận khung giờ trống và đẩy lịch về CRM/Zalo |
| Xử lý phàn nàn, yêu cầu giảm giá/ưu đãi đặc biệt, hoàn học phí | Vẫn để người | Chuyển ngay cho tư vấn viên kèm tóm tắt hội thoại |
| Tư vấn sâu lộ trình cá nhân hóa và gọi điện chốt đăng ký sau học thử | Vẫn để người | Tư vấn viên của trung tâm trực tiếp chăm sóc và chốt đơn |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý AI tự trả lời trọn vẹn câu hỏi (học phí, lịch học, kiểm tra trình độ hoặc đặt lịch học thử) và kết thúc mà không cần chuyển cho tư vấn viên, đồng thời phụ huynh không nhắn hỏi lại cùng vấn đề trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: mỗi cuộc hội thoại xong giúp trung tâm giảm trực tiếp tải việc cho tư vấn viên ca tối và giữ phụ huynh không bỏ đi |
| Đếm tự động được không? Đếm bằng gì? | Có: đếm tự động qua log hệ thống bằng điều kiện `handoff = false` và không có tin nhắn mở lại từ cùng `user_id` trong 24 giờ sau câu trả lời cuối |
| Viết thành câu chặt được không? | Có: có ranh giới rõ ràng giữa hội thoại hoàn thành (tính tiền) và hội thoại chuyển người (không tính tiền) |
