# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trả lời dựa trên tài liệu chính thức do trung tâm cung cấp (bảng học phí, lịch khai giảng, quy chế học thử) và bị khóa chặt phạm vi bằng bộ luật dừng (guardrails): mọi câu hỏi ngoài tài liệu, yêu cầu giảm giá đặc biệt, khiếu nại hoặc câu có độ tin cậy thấp đều tự động chuyển sang tư vấn viên kèm tóm tắt hội thoại. Nếu AI báo sai học phí hoặc lịch học gây ảnh hưởng trực tiếp, startup chịu trách nhiệm kiểm tra log trong 4 giờ làm việc, cập nhật bộ kiểm thử hồi quy và miễn phí 100% chi phí các hội thoại lỗi trong tháng theo điều khoản SLA.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Toàn bộ dữ liệu của trung tâm — bao gồm tin nhắn phụ huynh trên Zalo OA/fanpage, số điện thoại, tên học viên, lịch học thử và bảng học phí nội bộ — **không bao giờ được dùng để huấn luyện mô hình AI nền tảng** (dùng API thương mại có cam kết Zero Data Retention / không train trên dữ liệu khách hàng trong phụ lục DPA). Dữ liệu của mỗi trung tâm được tách biệt theo mã tenant riêng, chỉ dùng để phục vụ đúng trung tâm đó và phục vụ QA nội bộ có ẩn danh thông tin nhạy cảm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử hội thoại, danh sách phụ huynh và lịch học thử được đồng bộ thời gian thực về phần mềm **EduManager** của trung tâm và lưu trữ trên cơ sở dữ liệu tách biệt theo từng trung tâm. Chủ trung tâm có thể tự xuất toàn bộ dữ liệu định dạng CSV/JSON bất kỳ lúc nào trong trang quản trị; nếu startup ngừng hoạt động, chúng tôi cam kết thông báo trước tối thiểu 60 ngày, hỗ trợ bàn giao toàn bộ bản sao dữ liệu và xóa vĩnh viễn dữ liệu trên máy chủ sau khi trung tâm xác nhận đã nhận đủ.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Kết quả eval và chạy thử: containment 70% (2.100/3.000 cuộc), 30% ca khó chuyển tư vấn viên đúng luật |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn phụ lục SLA & DPA (cam kết không train dữ liệu, miễn phí hội thoại lỗi), deadline 22/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Cơ chế tự động chuyển người khi ngoài phạm vi học phí/lịch học và nút tắt AI tức thì trên từng hội thoại |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `3-cost-price.xlsx`: chi phí 1.821đ/job, giá 5.800đ, biên 68,6% (55,2% sau chia đối tác), ngưỡng sống còn 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư AI dựng dashboard theo dõi containment, tỷ lệ lỗi và đèn báo sớm < 60%, deadline 29/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số gửi Chủ trung tâm (phác thảo ở bảng dưới) |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền, không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số hội thoại AI trực xong ngoài giờ (18h–23h & cuối tuần) | 2.100 cuộc (70% tổng tin nhắn) | Thấy ngay khối lượng việc AI gánh thay tư vấn viên ca tối |
| Số lịch học thử đặt được qua AI | 180 lịch học thử | Nối trực tiếp tới nguồn học viên mới và doanh thu tuyển sinh |
| Doanh thu ước tính từ học viên đăng ký (tỷ lệ chốt 30%) | 324.000.000 đ (54 học viên × 6 triệu) | Quy đổi rõ giá trị kinh doanh tạo ra so với chi phí bỏ ra |
| Chi phí trả cho AI so với lương 2 tư vấn viên ca tối | 12.180.000 đ vs 18.000.000 đ (tiết kiệm 5,82 triệu/tháng) | Chứng minh hoàn vốn ngay trong tháng trên đúng túi ngân sách nhân sự |
