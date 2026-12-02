# Lab 7 — Rà soát và bàn giao

## 1. Kết quả đối chiếu

| Nguồn | Nội dung dùng để hợp nhất | Cách thể hiện trong bản Lab 7 |
|---|---|---|
| Lab 1 và `context-pack.md` | Phạm vi IMRS, ASR, dữ liệu nội bộ, GPU, ngân sách và tiến độ | SAD mục 1, 2, 10; mọi mục tiêu chưa đo đều ghi rõ trạng thái |
| Lab 2 và Lab 4 | Web App/API Gateway, Backend, Qdrant, PostgreSQL, `VectorDBConnector`, `EmbeddingService`, lọc role | SAD mục 4, 5, 6, 8; ADR-0001/0002 |
| Lab 3 | `RabbitMQ`, `TranscriptionWorker`, xử lý âm thanh bất đồng bộ | SAD mục 5.1, 6.3 |
| Lab 5 | C4, LLM Serving Gateway, batch, Circuit Breaker, Fallback, deployment | SAD mục 5–7; ADR-0003 và ADR-0005 |
| Lab 6 | CAAN, Utility Tree, rủi ro và guardrails | SAD mục 5.4, 6.4, 8.2, 10, 11; ADR-0004 |
| `lab7.zip` và đề cương Lab 7 | Arc42, LLMOps, Docs-as-code, truy vết và yêu cầu review | SAD đủ 12 mục; workflow, markdownlint, nhật ký và bảng rà soát |

## 2. Rà soát nhất quán

| Kiểm tra | Kết quả |
|---|---|
| SAD có đủ 12 mục arc42 | Có; mục 1–12 nằm trong `docs/SAD.md`. |
| ASR truy vết tới quyết định, thành phần và sơ đồ | Có ma trận tại SAD mục 11.3. ASR-4 có ADR-0005 mới; ASR-5 vẫn cần quy trình migration embedding chi tiết. |
| Tên thành phần nhất quán | Giữ tên từ Labs 2–6 như `QueryOrchestrator`, `VectorDBConnector`, `CircuitBreaker`, `Execution Governor` và `Tool Policy Gateway`. |
| Số liệu có nguồn | Giá trị đầu vào được gắn với Lab 1/5; ngưỡng LLMOps không có căn cứ thực nghiệm nên không tự đặt. Xem bảng dưới. |
| Ghi chú biên tập trong bản tham khảo | Đã bỏ các nhãn biên tập và lời nhắc điền biểu mẫu khỏi SAD cuối; giữ lại thông tin thiết kế, rủi ro và yêu cầu chưa được xác nhận. |
| GitHub Actions | [Lần lỗi đầu](https://github.com/hungkhanhne/imrs-architecture/actions/runs/46938925702) báo MD060 ở bảng và MD022 ở Lab 6. [Lần lỗi tiếp theo](https://github.com/hungkhanhne/imrs-architecture/actions/runs/46940364278) báo ADR-0003 thiếu mục Hệ quả. Sau khi sửa, [lần chạy thành công](https://github.com/hungkhanhne/imrs-architecture/actions/runs/46940857647) đã qua toàn bộ job kiểm tra. |
| Peer review | Chưa có Pull Request hoặc nhận xét thật của nhóm khác; không tạo nhận xét thay người review. |

## 3. Truy vết số liệu và giả định

| Giá trị | Nguồn | Cách dùng trong SAD |
|---|---|---|
| Khoảng 5.000 tài liệu PDF | Lab 4 | Mô tả quy mô corpus RAG, không coi là phép đo hiện hành. |
| 100 kết nối đồng thời; TTFT mục tiêu <1,5 giây | Lab 1 / `context-pack.md` | Ghi là mục tiêu cần benchmark, không phải kết quả đã đạt. |
| Một GPU RTX 4090, 24 GB VRAM | Lab 1 | Ràng buộc môi trường mục tiêu; dùng chung cho LLM/embedding. |
| 15.000 USD; bốn tháng | Lab 1 | Giới hạn dự án; dự toán và kế hoạch chi tiết còn thiếu. |
| Batch tối đa 4; `MAX_WAIT_TIME=50 ms` | Lab 5, ADR-0003 | Cấu hình thử nghiệm có điều kiện, chưa được coi là tối ưu. |
| Thời gian batch 0,4/0,6/0,9 giây | Lab 5 | Giả định worksheet; không dùng thay TTFT hoặc benchmark. |
| Phục hồi ≤5 giây | Lab 1 / `context-pack.md` | Mục tiêu cần đo, không phải SLA đạt được. |
| Ngưỡng cổng triển khai/cảnh báo LLMOps | Chưa có nguồn số đo | Không gán con số; yêu cầu nhóm/vận hành xác lập sau khi có baseline. |

## 4. Rà soát nội dung kiến trúc

- Đã hợp nhất Container View Lab 5 với các guardrails CAAN Lab 6 để tránh để CAAN chỉ xuất hiện ở một sơ đồ riêng.
- Đã bổ sung ADR-0005 vì yêu cầu Availability cần một quyết định truy vết rõ ràng; trạng thái là đề xuất cho tới khi kiểm thử/phê duyệt.
- Đã giữ phân biệt giữa mục tiêu và kết quả đo, đặc biệt với TTFT, phục hồi, batch, năng lực fallback và ngưỡng LLMOps.
- Đã nêu rõ Redis phục vụ hai miền dữ liệu và cần cách ly; không khẳng định thiết kế ban đầu đã có ACL/TTL nếu tài liệu không chứng minh.
- Bài gốc Lab 2–3 nay được lưu trong repo dưới dạng Word; SAD dùng các tên/thành phần đã đối chiếu, còn sơ đồ nhúng chưa được chuyển toàn bộ sang Markdown.

## 5. Hai cách trình bày cho hai nhóm độc giả

| Tiêu chí | Bản kỹ thuật trong SAD | Tóm tắt điều hành |
|---|---|---|
| Độc giả | Nhóm phát triển, kiến trúc sư và quản trị CNTT | Ban giám đốc bệnh viện |
| Cách gọi | Giữ tên thành phần và thuật ngữ như RAG, Qdrant, TTFT, Circuit Breaker | Diễn đạt bằng lợi ích, rủi ro, ngân sách và tiến độ |
| Nội dung | Ranh giới, luồng, quyết định, số liệu và giới hạn | Giá trị dự kiến, rủi ro chính và điều cần phê duyệt |
| Mức chắc chắn | Phân biệt quyết định đã chọn với giả định/chưa benchmark | Không trình bày mục tiêu như kết quả đạt được |

## 6. Việc cần người thực hiện xác nhận

Đây là các bằng chứng cần thao tác trên GitHub hoặc ý kiến cá nhân; tài liệu không giả lập thay người dùng:

1. Lưu ảnh lần chạy workflow thất bại và thành công từ các đường dẫn GitHub Actions thực tế trong báo cáo.
2. Mở Pull Request với nhóm khác, nhận tối thiểu năm góp ý thực tế, phản hồi từng góp ý và ghi điểm AI review đã bỏ sót.
3. Viết lại phần phản tư bằng trải nghiệm/lời của người nộp bài.
4. Xác nhận tên sinh viên, MSSV, lớp nếu mẫu nộp yêu cầu.
5. Xác nhận các giả định vận hành, dự toán và ngưỡng LLMOps với giảng viên/bệnh viện trước khi trình bày như quyết định đã duyệt.
