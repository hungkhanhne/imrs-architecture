# ADR-0005: Chuyển dự phòng LLM nội bộ

- **Trạng thái:** Đề xuất tổng hợp từ yêu cầu Lab 1 và thiết kế Lab 5; cần đo và được vận hành/bác sĩ xác nhận trước khi triển khai.
- **Ngày:** 2026-12-03

## Bối cảnh

Yêu cầu khả dụng của IMRS quy định khi LLM nội bộ chính mất kết nối, ứng dụng không được sập và cần chuyển sang mô hình dự phòng ngoại tuyến. Lab 1 nêu mục tiêu phục hồi không quá 5 giây; đây là mục tiêu cần kiểm chứng. Lab 5 đã mô tả `CircuitBreaker` với các trạng thái Closed, Open và Half-Open, Primary/Fallback Worker và cờ `degraded=true`. Năng lực, chất lượng và timeout của Fallback chưa được benchmark.

Ràng buộc CON-1 yêu cầu dữ liệu y tế và suy luận ở mạng bệnh viện. Vì vậy dịch vụ dự phòng cũng phải chạy nội bộ; không chuyển yêu cầu sang API AI công cộng.

## Quyết định

Đề xuất dùng `CircuitBreaker` trong LLM Serving Gateway để quản lý luồng Primary/Fallback:

1. Ở trạng thái Closed, Gateway gọi Primary. Timeout/lỗi được phân loại và tính vào bộ đếm; retry chỉ giới hạn trong deadline và có backoff.
2. Khi đạt ngưỡng cấu hình, breaker chuyển Open và ngừng gọi Primary; yêu cầu mới được chuyển tới Fallback nội bộ.
3. Sau thời gian phục hồi cấu hình, breaker chuyển Half-Open và chỉ cho phép một probe tới Primary. Probe thành công đóng breaker; thất bại mở lại.
4. Phản hồi từ Fallback mang `degraded=true` để giao diện thông báo chế độ suy giảm. Nếu cả Primary và Fallback lỗi, Backend trả lỗi có kiểm soát, không dựng câu trả lời thành công.
5. Timeout, failure threshold, retry budget/backoff, reset timeout và deadline là cấu hình cần xác lập qua thử nghiệm; ADR này không tự đặt giá trị.

## Các phương án đã cân nhắc

| Phương án | Đánh giá |
|---|---|
| Chỉ dùng Primary, báo lỗi khi mất kết nối | Đơn giản nhưng không đáp ứng mục tiêu tiếp tục hoạt động khi Primary lỗi. |
| Retry liên tục tới Primary | Có thể khuếch đại tải và kéo dài sự cố; không có chuyển hướng dự phòng rõ ràng. |
| Chuyển sang dịch vụ AI bên ngoài | Không phù hợp ràng buộc dữ liệu nội bộ CON-1. |
| Circuit Breaker với Fallback nội bộ | Phù hợp yêu cầu khả dụng và ranh giới mạng; cần benchmark năng lực/chất lượng Fallback và kiểm thử chuyển trạng thái. |

## Hệ quả

### Tích cực

- Sự cố Primary không làm ứng dụng chính sập theo luồng thiết kế.
- Breaker ngăn tiếp tục gọi dịch vụ đang lỗi; Fallback giúp duy trì một phần chức năng.
- Cờ `degraded=true` giúp người dùng biết kết quả đến từ chế độ dự phòng.
- Không cần gửi câu hỏi hoặc dữ liệu ra ngoài mạng bệnh viện.

### Đánh đổi và rủi ro

- Fallback có thể chậm hơn hoặc có chất lượng khác; chưa có phép đo để xác nhận phạm vi yêu cầu nào phù hợp.
- Retry, timeout và ngưỡng breaker sai có thể gây chuyển dự phòng giả hoặc phục hồi chậm.
- Khi cả hai mô hình lỗi, chức năng sinh câu trả lời không khả dụng; hệ thống phải báo lỗi rõ ràng.
- Primary, embedding và các tác vụ AI dùng chung GPU; tải tổng có thể ảnh hưởng khả năng phục vụ.
- Mục tiêu phục hồi ≤5 giây chưa được xác minh bằng phép thử.

## Việc cần làm trước khi chấp nhận vận hành

- Đo thời gian phát hiện lỗi, chuyển Fallback và phục hồi Primary trong tải đại diện.
- Đo chất lượng/độ trễ Fallback và xác định loại yêu cầu có thể phục vụ an toàn ở chế độ suy giảm.
- Kiểm thử lỗi Primary, lỗi Fallback, timeout, retry, breaker Half-Open và lỗi kép.
- Xác định ngưỡng, deadline, thông báo giao diện và quy trình bác sĩ khi kết quả bị suy giảm.
- Cập nhật trạng thái ADR theo kết quả thử nghiệm và phê duyệt của bên vận hành.

## Căn cứ

- `context-pack.md`: ràng buộc dữ liệu nội bộ, GPU, mục tiêu TTFT và phục hồi.
- `lab5/LAB5_C4_SERVING.md`: C4, sequence lỗi Primary, Circuit Breaker, Fallback và cờ degraded.
- `adr/0003-cau-hinh-dynamic-batching.md`: giới hạn batch/queue và các tham số serving chưa đo.
- `SAD-Lab-Manual-v3.pdf`: yêu cầu Lab 7 và ràng buộc kế thừa từ Lab 1.
