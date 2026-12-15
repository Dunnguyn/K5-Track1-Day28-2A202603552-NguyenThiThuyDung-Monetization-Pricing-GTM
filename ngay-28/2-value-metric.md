# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Đo được chính xác 100% hội thoại nào AI tự giải quyết xong qua log (`handoff = false`, không hỏi lại trong 24h) và eval Day 21 (containment 70%). Tuy nhiên, chưa chứng minh được 100% học viên đăng ký khóa học là do AI chứ không phải do tư vấn viên gọi chốt hay giáo viên dạy thử. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự xử lý trọn vẹn 70% cuộc hội thoại (2.100/3.000 cuộc/tháng); 30% ca khó hoặc phụ huynh muốn gặp người (900 cuộc) vẫn phải chuyển tư vấn viên trung tâm. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | AI tự trả lời hội thoại chăm sóc khách hàng trên chat và chuyển ca khó cho nhân viên | Outcome: mỗi hội thoại giải quyết xong (per resolution) | 0,99 USD / resolution (~25.700đ) | https://www.intercom.com/pricing | 15/12/2026 |
| Zendesk AI Agents | AI tự động hóa trả lời khách hàng trên kênh nhắn tin (web, social, messaging) | Outcome: mỗi hội thoại tự động giải quyết (per automated resolution) | 1,50–2,00 USD / automated resolution (~39.000–52.000đ) | https://www.zendesk.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: **Usage (theo khối lượng việc hoàn thành)** — tính tiền theo **một hội thoại hoàn thành** (AI tự trả lời xong, không chuyển người, không hỏi lại trong 24h).
2. Attribution và autonomy, bằng chứng: Cả Attribution và Autonomy hiện ở mức **Trung bình** theo kết quả eval Day 21 và log chạy thử (containment đạt 70% = 2.100/3.000 cuộc; đếm được hội thoại xong nhưng chưa tách bạch được đóng góp vào tỷ lệ chốt học phí 30%).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không chọn Outcome theo "học viên đăng ký" vì dễ tranh cãi attribution với đội tư vấn viên chốt đơn, cũng không chọn Seat vì trung tâm có lượng tin nhắn biến động mạnh theo mùa tuyển sinh; tính theo **hội thoại hoàn thành** vừa khớp mức Attribution/Autonomy trung bình, vừa đúng thói quen chi trả minh bạch theo sản lượng công việc của chủ trung tâm (chỉ trả tiền khi AI thực sự đỡ việc).

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid
