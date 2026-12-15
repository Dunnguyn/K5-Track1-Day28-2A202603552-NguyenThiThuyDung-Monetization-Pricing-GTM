# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `py scripts/tom_tat.py` để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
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
- Lý do (một câu): Chọn biến thể A vì trung tâm tiếng Anh đã có sẵn đội tư vấn viên xử lý các ca khó và gọi chốt đơn (900 cuộc chuyển/tháng), nên phần chuyển người không nằm trong chi phí của startup mà chỉ tính QA nội bộ (450.000đ/tháng) vào chi phí; nếu chọn biến thể B sẽ cộng thêm 5.400.000đ/tháng làm gãy biên lãi gộp.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9,0–12,6 triệu đ/tháng (50–70% lương 2 tư vấn viên ca tối = 18 triệu đ/tháng, tương đương 6.000đ/hội thoại hoàn thành ở mức trần), trong khi trần theo giá trị là 32,4–81,0 triệu đ/tháng (10–25% doanh thu 324 triệu đ từ 180 lịch học thử), chênh nhau gấp 3,6–6,4 lần; chọn **Nhân công** vì đây là khoản chi cố định chủ trung tâm đang thấy rõ trên bảng lương hàng tháng và dễ tự kiểm nhất.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là containment ≥ 54,9% để giữ biên lãi gộp 60%, trong khi eval hiện tại đạt 70,0% — đang dư 15,1 điểm phần trăm nên mô hình có vùng đệm an toàn trước biến động chất lượng; nếu containment tụt dưới 58% cần kích hoạt cảnh báo sớm và tối ưu prompt/dữ liệu trung tâm thay vì chờ chạm ngưỡng.
