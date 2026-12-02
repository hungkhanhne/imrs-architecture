# Hồ sơ kiến trúc phần mềm IMRS

**Phiên bản:** 1.0 (tổng hợp Lab 1–7)

**Trạng thái:** Hồ sơ thiết kế học thuật; mục tiêu và cấu hình chưa đo được nêu rõ là mục tiêu/đề xuất.

**Phạm vi dữ liệu:** Dữ liệu giả lập; không sử dụng hồ sơ bệnh nhân thật.

## Tóm tắt điều hành

IMRS hỗ trợ bác sĩ tra cứu phác đồ trong kho tài liệu nội bộ và nhận câu trả lời có dẫn nguồn. Hệ thống còn có các luồng xử lý hồ sơ, nhận dạng thực thể y khoa, xử lý âm thanh bất đồng bộ và trợ lý hành chính lâm sàng đa tác nhân. Dữ liệu y tế, câu hỏi và suy luận được thiết kế ở trong mạng bệnh viện; bác sĩ kiểm tra câu trả lời và xác nhận trước hành động ghi.

Thiết kế dùng Web App, API Gateway và backend FastAPI; Qdrant cho tìm kiếm vector, PostgreSQL cho dữ liệu quan hệ/nhật ký, Redis cho cache/trạng thái, RabbitMQ cho công việc bất đồng bộ và các mô hình AI nội bộ. LLM và embedding dùng chung một GPU RTX 4090 24 GB. Khi LLM chính lỗi, Circuit Breaker chuyển sang mô hình dự phòng nội bộ và đánh dấu phản hồi ở chế độ suy giảm.

Lợi ích dự kiến là tra cứu có nguồn, kiểm soát quyền theo vai trò và giữ dữ liệu trong mạng bệnh viện. Rủi ro chính gồm câu trả lời sai, prompt injection, tranh chấp GPU, năng lực fallback chưa đo và chi phí vận hành dịch vụ tự quản lý. Giới hạn ngân sách là 15.000 USD và thời hạn bốn tháng; hiện chưa có dự toán chi tiết hoặc benchmark để khẳng định đã đạt. Đề nghị ưu tiên kiểm thử RAG và các kiểm soát dữ liệu trước khi mở rộng CAAN; quyết định vận hành cần dựa trên thử nghiệm và phê duyệt của bệnh viện.

## 1. Giới thiệu và mục tiêu

### 1.1 Phạm vi

Hồ sơ hợp nhất yêu cầu/ASR Lab 1, mô hình cấu trúc Lab 2, hành vi động Lab 3, thiết kế RAG Lab 4, C4 và serving Lab 5, cùng đánh giá CAAN Lab 6. Đây là thiết kế mục tiêu; không khẳng định hệ thống đã triển khai hoặc đạt các chỉ tiêu hiệu năng/an toàn.

### 1.2 Mục tiêu hệ thống

- Bác sĩ tra cứu phác đồ bằng câu hỏi tự nhiên trên khoảng 5.000 PDF nội bộ và nhận câu trả lời có nguồn.
- Nạp hồ sơ không cấu trúc, trích xuất thực thể y khoa và xử lý tệp âm thanh bất đồng bộ.
- Hỗ trợ trợ lý đa tác nhân cho tóm tắt, kiểm tra tương tác thuốc, đề xuất lịch và phân tích chỉ số.
- Bảo vệ dữ liệu y tế, duy trì hoạt động khi LLM chính lỗi và lưu dấu vết kiểm toán phù hợp.

### 1.3 Bên liên quan

| Bên liên quan | Mối quan tâm | Mục SAD |
|---|---|---|
| Bác sĩ | Câu trả lời nhanh, đúng, có nguồn; quyền duyệt thao tác ghi | 1, 6, 8, 10 |
| Ban giám đốc | Lợi ích, rủi ro, ngân sách 15.000 USD, tiến độ bốn tháng | Tóm tắt, 2, 11 |
| Quản trị CNTT | Triển khai nội bộ, vận hành, giám sát, an ninh mạng | 5, 7, 8 |
| Nhóm phát triển | Ranh giới thành phần, quyết định, khả năng thay đổi | 4, 5, 9 |
| Bệnh nhân | Bảo vệ thông tin cá nhân và nội dung y tế | 3, 8 |

## 2. Ràng buộc kiến trúc

| Mã | Ràng buộc | Căn cứ |
|---|---|---|
| CON-1 | Tài liệu, truy vấn, vector, prompt và suy luận không rời mạng nội bộ bệnh viện; không gửi dữ liệu y tế đến dịch vụ AI/vector công cộng. | Lab 1, Lab 4 |
| CON-2 | Môi trường mục tiêu có một GPU NVIDIA RTX 4090 24 GB dùng chung cho LLM và embedding; tác vụ tóm tắt phải được tính trong đánh giá tải. | Lab 1, Labs 4–6 |
| CON-3 | Ngân sách dự án tối đa 15.000 USD. | Lab 1 |
| CON-4 | Mục tiêu tiến độ triển khai và kiểm thử lâm sàng là bốn tháng. | Lab 1 |
| CON-5 | Mục tiêu hiệu năng là 100 kết nối đồng thời, TTFT dưới 1,5 giây; đây là mục tiêu cần xác nhận, không phải số đo. | Lab 1, context-pack.md |
| CON-6 | Bài thực hành dùng dữ liệu giả lập, không xử lý hồ sơ bệnh nhân thật. | Phạm vi bài thực hành |

Quy định pháp lý cụ thể, thời hạn lưu log, cấu hình khôi phục thảm họa và hạ tầng triển khai chi tiết chưa có trong đầu vào; bệnh viện cần xác nhận trước triển khai.

## 3. Ngữ cảnh và phạm vi

### 3.1 Ngữ cảnh nghiệp vụ

```mermaid
flowchart LR
  Doctor["Bác sĩ"] -->|Đăng nhập, tải hồ sơ, hỏi phác đồ| IMRS["IMRS"]
  Patient["Bệnh nhân"] -->|Nhận hướng dẫn qua bác sĩ| Doctor
  HIS["HIS / nguồn hồ sơ bệnh viện"] <-->|Trao đổi hồ sơ theo quyền| IMRS
  Admin["Quản trị CNTT"] -->|Cấu hình và giám sát| IMRS
```

IMRS gồm giao diện, backend, dịch vụ AI và kho dữ liệu nội bộ. HIS nằm ngoài ranh giới IMRS; giao thức và hợp đồng tích hợp chưa được chốt trong đầu vào.

### 3.2 Ngữ cảnh kỹ thuật

Người dùng truy cập qua Web App và API Gateway. Backend thực hiện xác thực/ủy quyền, nghiệp vụ, RAG và điều phối CAAN. Qdrant, PostgreSQL, Redis, RabbitMQ và worker là các dịch vụ nội bộ. Kết nối Internet từ máy chủ IMRS bị chặn theo ràng buộc dữ liệu; quy trình cập nhật mô hình phải được thiết kế riêng và không mang dữ liệu y tế ra ngoài.

## 4. Chiến lược giải pháp

| Mối quan tâm | Chiến lược | Căn cứ |
|---|---|---|
| Truy xuất tài liệu | Ingestion trích xuất, chia đoạn, embedding; query tìm tương đồng và lọc quyền ngay trong truy vấn. | ADR-0001, ADR-0002 |
| Lưu trữ | Qdrant cho vector/payload; PostgreSQL cho dữ liệu quan hệ và audit; Redis cho cache/trạng thái với ACL/namespace phù hợp. | ADR-0001, ADR-0002, ADR-0004 |
| Phục vụ LLM | Gateway điều phối Primary/Fallback, batching, giới hạn tần suất và Circuit Breaker. Batch 4, MAX_WAIT 50 ms chỉ là điểm thử nghiệm. | ADR-0003 |
| An toàn CAAN | Governor, quyền tối thiểu, Tool Policy Gateway, sandbox, xác nhận trước thao tác ghi, audit. | ADR-0004; đề xuất |
| Khả dụng | Circuit Breaker chuyển sang fallback nội bộ; phản hồi có `degraded=true`. | ADR-0005 |
| LLMOps | Quản lý phiên bản, đánh giá offline, phê duyệt, triển khai, giám sát và rollback. | Mục 8.3 |

Tên/phiên bản embedding, kích thước chunk, top-k và cấu hình Qdrant cần được chốt bằng đánh giá phù hợp; chưa có benchmark tương ứng trong hồ sơ.

## 5. Khối xây dựng

### 5.1 Sơ đồ container tích hợp

```mermaid
flowchart TB
  Doctor["Bác sĩ / nhân viên y tế"] -->|HTTPS nội bộ| Web["Web App"]
  Web -->|HTTPS / REST| API["API Gateway"]
  API -->|REST nội bộ| Backend["IMRS Backend<br/>Python / FastAPI"]
  Backend -->|Truy vấn nghiệp vụ| PG["PostgreSQL<br/>dữ liệu quan hệ, AILog"]
  Backend -->|Cache / trạng thái phiên| Redis["Redis<br/>cache và trạng thái CAAN"]
  Backend -->|AMQP| MQ["RabbitMQ"]
  MQ -->|AMQP| ASR["TranscriptionWorker"]
  Backend -->|Tìm vector + lọc role| Qdrant["Qdrant<br/>Vector Store nội bộ"]
  Backend -->|REST nội bộ| Gateway["LLM Serving Gateway"]
  Gateway -->|Inference nội bộ| Primary["LLM chính<br/>GPU RTX 4090"]
  Gateway -->|Fallback nội bộ| Fallback["Fallback LLM Worker<br/>CPU"]
  Gateway -->|Embedding| Embed["EmbeddingService<br/>GPU dùng chung"]
  Backend --> Governor["Execution Governor"]
  Governor -->|Lệnh theo allowlist| Policy["Tool Policy Gateway"]
  Policy -->|Tác vụ cô lập| Sandbox["Sandbox Runner<br/>không mạng"]
  Backend --> Audit["AuditLogger"]
  Audit --> PG
  HIS["HIS"] <-->|Tích hợp theo hợp đồng được duyệt| API
```

**Chú giải:** Hộp biểu diễn hệ thống/container/dịch vụ logic theo nhãn. Mũi tên mô tả giao tiếp/chức năng; HTTPS, REST và AMQP chỉ gắn tại luồng có căn cứ trong Lab. Giao thức HIS cần được chốt. CAAN là thiết kế sau cải tiến Lab 6; Redis cần cách ly ACL/namespace hoặc tách instance trước vận hành.

### 5.2 Backend và RAG

IMRS Backend gồm `WebUIController`, `QueryOrchestrator`, `AccessPolicy`, `PIIRedactor`, `VectorDBConnector` và `RelationalDBConnector`. `EmbeddingService` dùng chung cho ingestion và query; hai luồng phải cùng model/phiên bản. `VectorDBConnector` là đường truy cập Qdrant. Role lấy từ phiên xác thực phía máy chủ, không tin role trình duyệt tự gửi. Sơ đồ MVC và cấu trúc gốc nằm trong [Lab 2](../lab2/LAB2_MVC.docx).

### 5.3 LLM Serving Gateway

Các component gồm `RequestRouter`, `RateLimiter`, `ResponseCache`, `BatchScheduler`, `CircuitBreaker` và `MetricsExporter`. Primary và Fallback là worker riêng. Batch tối đa 4 và `MAX_WAIT_TIME=50 ms` là cấu hình thử nghiệm theo ADR-0003; queue capacity, deadline, timeout và ngưỡng breaker chưa đo.

```mermaid
flowchart LR
  Backend["IMRS Backend"] --> Limiter["RateLimiter"]
  Limiter --> Router["RequestRouter"]
  Router --> Cache["ResponseCache"]
  Cache -->|Cache miss| Batch["BatchScheduler"]
  Batch --> Breaker["CircuitBreaker"]
  Breaker -->|Closed / probe| Primary["Primary LLM Worker"]
  Breaker -->|Open| Fallback["Fallback LLM Worker"]
  Primary --> Metrics["MetricsExporter"]
  Fallback --> Metrics
  Primary -->|Kết quả| Router
  Fallback -->|Kết quả + degraded| Router
  Router --> Backend
```

**Chú giải:** Các hộp bên trong Gateway là component; Backend và model worker là thành phần gọi/được gọi bên ngoài ranh giới Gateway. Sơ đồ mô tả trách nhiệm, không định nghĩa giao thức nội bộ chưa có trong nguồn.

### 5.4 CAAN sau cải tiến

`OrchestratorAgent` chỉ lập kế hoạch; `SummaryAgent` và `DrugInteractionAgent` chỉ đọc; `SchedulingAgent` chỉ tạo đề xuất; `DataAnalysisAgent` chỉ nhận tệp đã duyệt. `Execution Governor` giới hạn vòng đời tác vụ. `Tool Policy Gateway` kiểm tra công cụ, tham số và quyền. `Sandbox Runner` chạy mã trong môi trường giới hạn. Hành động ghi chờ người có quyền xác nhận; trạng thái CAAN và cache phản hồi dùng Redis nhưng cần ACL và namespace riêng.

## 6. Hành vi thời gian chạy

### 6.1 Truy vấn RAG có lọc quyền

```mermaid
sequenceDiagram
  actor B as Bác sĩ
  participant W as Web App
  participant API as API Gateway
  participant O as QueryOrchestrator
  participant P as AccessPolicy
  participant E as EmbeddingService
  participant V as VectorDBConnector
  participant Q as Qdrant
  participant R as PIIRedactor
  participant G as LLM Serving Gateway
  participant A as AuditLogger
  B->>W: Gửi câu hỏi
  W->>API: HTTPS: câu hỏi + phiên xác thực
  API->>O: Chuyển yêu cầu
  O->>P: Lấy principal/role đã xác thực
  P-->>O: Principal và quyền
  O->>E: Tạo embedding câu hỏi
  E-->>O: Vector truy vấn
  O->>V: Tìm kiếm kèm allowed_roles
  V->>Q: Truy vấn vector + bộ lọc payload
  Q-->>V: Đoạn và metadata
  V-->>O: Kết quả truy xuất
  O->>P: Kiểm tra quyền lần hai
  P-->>O: Cho phép hoặc từ chối
  O->>R: Giảm thiểu PII
  R->>G: Ngữ cảnh đã kiểm tra + câu hỏi
  G-->>O: Câu trả lời + trích dẫn + degraded
  O->>A: Ghi quyết định và ID nguồn
  O-->>W: Trả lời có nguồn/trạng thái
  W-->>B: Hiển thị để bác sĩ kiểm tra
```

### 6.2 LLM chính lỗi và chuyển fallback

```mermaid
sequenceDiagram
  participant O as QueryOrchestrator
  participant G as LLM Serving Gateway
  participant CB as CircuitBreaker
  participant P as Primary LLM Worker
  participant F as Fallback LLM Worker
  O->>G: Yêu cầu sinh câu trả lời
  G->>CB: Kiểm tra trạng thái
  alt Closed
    CB->>P: Gửi yêu cầu
    P-->>CB: Timeout/lỗi
    CB->>CB: Tăng bộ đếm lỗi
    opt Đạt ngưỡng cấu hình
      CB->>CB: Chuyển Open
    end
    CB->>F: Chuyển yêu cầu dự phòng
    F-->>CB: Kết quả dự phòng
    CB-->>G: Kết quả degraded=true
  else Open
    CB->>F: Gửi thẳng fallback
    F-->>CB: Kết quả dự phòng
    CB-->>G: Kết quả degraded=true
  else Half-Open
    CB->>P: Một probe
    P-->>CB: Kết quả probe
    CB->>CB: Đóng lại khi probe thành công
  end
  G-->>O: Kết quả và trạng thái
```

Nếu Fallback cũng lỗi, yêu cầu kết thúc bằng lỗi có kiểm soát; không giả lập thành công. Ngưỡng, timeout và deadline chưa được đo.

### 6.3 Xử lý âm thanh bất đồng bộ

[Lab 3](../lab3/LAB3_DYNAMIC.docx) mô tả `RabbitMQ` và `TranscriptionWorker` cho xử lý tệp âm thanh bất đồng bộ. Tệp được tiếp nhận, đưa thông điệp vào hàng đợi và worker xử lý; kết quả theo cơ chế callback/trạng thái trong luồng Lab 3. Tên exchange/queue, giao thức giao diện, retry và dead-letter chưa được chốt trong hồ sơ tổng hợp này.

### 6.4 Vòng đời tác vụ CAAN

Yêu cầu đi qua Governor; agent chỉ gọi công cụ qua Tool Policy Gateway. Kết quả đọc/đề xuất được trả cho bác sĩ; thao tác ghi chờ xác nhận. Khi hết ngân sách hoặc timeout, Governor hủy tác vụ con và chuyển trạng thái thất bại. Sandbox không có mạng và không kế thừa quyền Backend.

## 7. Triển khai

```mermaid
flowchart TB
  subgraph LAN["Mạng nội bộ bệnh viện"]
    Client["Máy trạm bác sĩ"] -->|HTTPS nội bộ| Web["Web App / API Gateway"]
    Web --> Backend["IMRS Backend"]
    Backend --> DB["PostgreSQL"]
    Backend --> VDB["Qdrant"]
    Backend --> Cache["Redis"]
    Backend --> MQ["RabbitMQ"]
    MQ --> Worker["TranscriptionWorker"]
    Backend -->|REST nội bộ| Serve["LLM Serving Gateway"]
    subgraph GPU["Máy chủ AI nội bộ — RTX 4090, 24 GB"]
      Serve --> Main["LLM chính"]
      Serve --> Emb["EmbeddingService"]
    end
    Serve --> Fallback["Fallback LLM Worker — CPU"]
    Backend --> Policy["Tool Policy Gateway"]
    Policy --> Sandbox["Sandbox Runner — network none"]
    Backend --> HIS["HIS"]
  end
  Internet["Internet"] -. "Egress bị chặn theo CON-1" .- Firewall["Firewall biên"]
  Firewall -. "Không có luồng dữ liệu y tế ra ngoài" .- LAN
```

Ứng dụng, kho dữ liệu và mô hình đặt trong LAN bệnh viện. GPU dùng chung cho LLM, embedding và tác vụ tóm tắt; cần đo tranh chấp. Sơ đồ yêu cầu sandbox không mạng; cấu hình mạng thực tế do quản trị CNTT xác nhận. Vị trí tiến trình `EmbeddingService` là giả định thiết kế chưa có ADR.

## 8. Khái niệm xuyên suốt

### 8.1 Bảo mật, quyền và PII

- Xác thực phía máy chủ; `AccessPolicy` lấy role từ principal tin cậy.
- Query Qdrant kèm `allowed_roles`; Backend kiểm tra quyền từng đoạn lần hai trước prompt/cache.
- Cache key gồm role, phiên bản chính sách và corpus; kiểm tra quyền cả khi cache hit.
- `PIIRedactor` giảm thiểu PII trước khi tạo ngữ cảnh cho LLM nội bộ.
- Nội dung truy xuất là dữ liệu không tin cậy; prompt không phải ranh giới cưỡng chế quyền.
- Audit chỉ lưu sự kiện cần thiết và ID nguồn, không lưu câu hỏi/bệnh án thô. Cần chốt ACL, retention và quy trình xóa log.

### 8.2 Guardrails CAAN

Execution Governor giới hạn bước, token, deadline và retry. Tool Policy Gateway áp dụng allowlist, kiểm tra quyền và tham số. Sandbox chạy mã không root, không mạng, filesystem giới hạn và quota tài nguyên theo ADR-0004. Thao tác ghi cần xác nhận, kiểm tra quyền cuối và idempotency. Backend không được cấp quyền Docker daemon/socket.

### 8.3 LLMOps

Quản lý phiên bản cho LLM chính/dự phòng, embedding, prompt và corpus/chỉ mục RAG. Mỗi phiên bản phát hành là bất biến; alias phiên bản đang chạy chỉ đổi sau phê duyệt. Cơ chế alias Qdrant cần được xác nhận với phiên bản triển khai.

```mermaid
flowchart LR
  Change["Thay đổi model / prompt / corpus"] --> Registry["Đăng ký phiên bản"]
  Registry --> Offline["Đánh giá offline trên golden set"]
  Offline -->|Đạt ngưỡng đã phê duyệt| Approval["Phê duyệt kiến trúc sư và đại diện lâm sàng"]
  Offline -->|Không đạt| Change
  Approval --> Canary["Triển khai canary nội bộ"]
  Canary --> Monitor["Giám sát runtime và phản hồi bác sĩ"]
  Monitor --> Drift{"Trôi lệch hoặc suy giảm?"}
  Drift -->|Có| Triage["Điều tra, rollback hoặc tạo bản sửa"]
  Triage --> Change
  Drift -->|Không| Monitor
  Approval -. "Ghi phiên bản, người duyệt, đánh giá, triển khai/rollback" .-> Audit["Audit log"]
```

| Khâu | Quy trình |
|---|---|
| Phiên bản/rollback | Quản lý model trong registry/kho nội bộ, prompt bằng Git, corpus/chỉ mục theo ID phiên bản. Rollback về bản đã đánh giá và lưu audit. |
| Golden set | Câu hỏi phác đồ có trích dẫn kỳ vọng, câu hỏi ngoài phạm vi, ca phân quyền, indirect prompt injection và lỗi công cụ; dùng dữ liệu giả lập/đã giảm định danh. |
| Cổng triển khai | Đánh giá độ đúng trích dẫn, từ chối ngoài phạm vi, không rò quyền/PII và không suy giảm chỉ số đã duyệt. Chưa có căn cứ đo cho ngưỡng cụ thể. |
| Telemetry | TTFT/p95, queue depth, timeout/fallback, breaker, lỗi công cụ, bước agent và phản hồi bác sĩ; không ghi văn bản y tế thô. Ngưỡng cảnh báo cần được vận hành xác nhận sau baseline. |
| Drift | Theo dõi độ dài/chủ đề câu hỏi đã giảm định danh; dùng kiểm định phù hợp loại dữ liệu. K-S phù hợp cho phân phối liên tục; dữ liệu phân loại cần phép kiểm định khác. Khi lệch: điều tra, cập nhật corpus/prompt nếu cần, chạy lại golden set. |
| Phê duyệt/audit | Kiến trúc sư và đại diện lâm sàng phê duyệt; ghi người duyệt, phiên bản, kết quả đánh giá, triển khai và rollback. |

### 8.4 Khả dụng và chế độ suy giảm

Circuit Breaker quản lý Closed/Open/Half-Open. Retry có giới hạn và backoff trong deadline; khi Open, Gateway gọi Fallback nội bộ. Phản hồi dự phòng mang `degraded=true`. Nếu cả hai lỗi, trả lỗi có kiểm soát. Mục tiêu phục hồi ≤5 giây của Lab 1 là mục tiêu cần đo, không phải SLA đã đạt.

### 8.5 Cache, hàng đợi và tài nguyên

Redis phục vụ response cache và trạng thái agent; cần ACL, namespace và TTL riêng hoặc tách instance. Queue cần giới hạn và chính sách khi đầy; không để request chờ vô hạn. GPU dùng chung nên capacity batch riêng không đại diện tổng tải.

## 9. Quyết định kiến trúc

| ADR | Quyết định | Trạng thái |
|---|---|---|
| [ADR-0001](../adr/0001-chon-vector-store.md) | Qdrant nội bộ làm kho vector RAG. | Chấp nhận cho thiết kế; cần benchmark |
| [ADR-0002](../adr/0002-co-che-phan-quyen-truy-xuat.md) | Lọc role trong truy vấn và kiểm tra lại ở Backend. | Chấp nhận cho thiết kế; cần rà soát |
| [ADR-0003](../adr/0003-cau-hinh-dynamic-batching.md) | Batch tối đa 4, MAX_WAIT 50 ms làm điểm thử nghiệm. | Có điều kiện; chưa benchmark |
| [ADR-0004](../adr/0004-guardrails-cho-he-da-tac-nhan.md) | Guardrails ngoài prompt cho CAAN. | Đề xuất; chưa phê duyệt triển khai |
| [ADR-0005](../adr/0005-failover-llm-noi-bo.md) | Circuit Breaker chuyển Primary/Fallback; đánh dấu suy giảm. | Đề xuất hợp nhất Lab 1/5 |

## 10. Yêu cầu chất lượng

### 10.1 Kịch bản ASR

| ID | Thuộc tính | Kịch bản/tiêu chí | Đáp ứng kiến trúc | Nguồn/trạng thái |
|---|---|---|---|---|
| ASR-1 | Hiệu năng | 100 kết nối đồng thời; TTFT mục tiêu <1,5 giây. | Gateway, RateLimiter, BatchScheduler, Cache; đo end-to-end gồm RAG/embedding. | Lab 1 QA01; cần xác nhận và benchmark |
| ASR-2 | Bảo mật | Truy vấn trái quyền bị từ chối trước khi ngữ cảnh được dùng. | AccessPolicy, Qdrant payload filter, kiểm tra lần hai. | Lab 1 QA02; ADR-0002 |
| ASR-3 | Bảo mật/PII | Bộ thử SQL/prompt injection bị chặn và ghi nhận; mục tiêu rò PII bằng 0 trong bộ thử. | Kiểm tra đầu vào, quyền, PIIRedactor, guardrails, audit. | Lab 1 QA02; chưa chứng minh đạt |
| ASR-4 | Khả dụng | LLM chính lỗi, ứng dụng không sập và chuyển sang fallback nội bộ; phục hồi ≤5 giây là mục tiêu. | CircuitBreaker, Fallback Worker, `degraded=true`, xử lý lỗi kép. | Lab 1 QA03; ADR-0005; cần đo |
| ASR-5 | Khả năng sửa đổi | Thay embedding mà không đổi tầng gọi; ingestion/query dùng cùng model version. | EmbeddingService, VectorDBConnector. | Lab 4; cần quy trình tái nhúng |
| ASR-6 | Kiểm toán | Truy vết quyết định quyền và nguồn mà không lưu văn bản y tế thô. | AuditLogger, PostgreSQL. | Lab 1 UC06; cần chốt retention/ACL |
| Q-7 | An toàn lâm sàng | Hành động ghi do trợ lý đề xuất chỉ thực hiện sau xác nhận người có quyền. | Hàng đợi đề xuất, kiểm tra quyền cuối, idempotency. | Lab 6 U4; ADR-0004 đề xuất |

### 10.2 Cây chất lượng rút gọn

| Thuộc tính | Kịch bản Lab 6 | Ưu tiên | Điều kiện đánh giá |
|---|---|---|---|
| Bảo mật/PII | Indirect prompt injection qua tài liệu (U1). | Cao | Không có truy xuất trái quyền/PII trong bộ kiểm thử; sự kiện được ghi. |
| Cô lập thực thi | Mã sinh vượt ranh giới (U2). | Cao | Không truy cập mạng/tệp ngoài phạm vi; quota được cưỡng chế. |
| Hiệu năng/khả dụng | Vòng lặp công cụ lỗi chiếm tài nguyên (U5). | Cao | Governor kết thúc tác vụ khi hết ngân sách; đo tài nguyên và thời gian. |
| Bảo mật trạng thái | Truy cập chéo phiên/bệnh nhân (U11). | Cao | Không đọc/ghi chéo trong bộ thử; ACL/namespace được xác minh. |

Các tiêu chí là mục tiêu thiết kế; chỉ ghi đạt/chưa đạt sau khi có phép thử và bằng chứng.

## 11. Rủi ro và nợ kỹ thuật

### 11.1 Rủi ro

| ID | Rủi ro | Tác động | Giảm thiểu/việc cần làm |
|---|---|---|---|
| R1 | Câu trả lời sai hoặc prompt injection qua tài liệu. | Sai quyết định hoặc lộ thông tin. | Trích dẫn, golden set, coi RAG là dữ liệu không tin cậy, bác sĩ kiểm tra. |
| R2 | ACL/payload/cache sai. | Đoạn trái quyền vào prompt/phản hồi. | Lọc trong query, kiểm tra lần hai, khóa cache theo quyền/corpus, kiểm thử âm tính. |
| R3 | GPU dùng chung gây tranh chấp. | TTFT và năng lực giảm. | Benchmark phối hợp RAG/tóm tắt/embedding. |
| R4 | Fallback yếu hoặc cũng lỗi. | Chậm, chất lượng thấp hoặc gián đoạn. | Đo fallback, báo degraded, xử lý lỗi kép. |
| R5 | Queue/retry không giới hạn phù hợp. | Backlog, trễ hoặc khuếch đại lỗi. | Chốt queue cap, deadline, back-pressure và retry bằng thử nghiệm. |
| R6 | Sandbox Runner có đặc quyền. | Lỗi runner mở rộng phạm vi truy cập. | Tách khỏi backend, không cấp Docker socket cho backend, rà soát quyền. |
| R7 | Redis dùng chung cache và trạng thái agent. | Rò chéo hoặc xung đột vòng đời dữ liệu. | Tách instance hoặc ACL/namespace/TTL riêng; kiểm thử. |
| R8 | Ngưỡng LLMOps và chi phí chưa có căn cứ. | Triển khai sai chất lượng hoặc vượt ngân sách/tiến độ. | Đo baseline, dự toán và phê duyệt trước vận hành. |

### 11.2 Nợ kỹ thuật

| Mã | Nội dung | Điều kiện đóng |
|---|---|---|
| TD1 | Thời gian batch là giả định; chưa đo TTFT end-to-end. | Benchmark tải phối hợp và cập nhật ADR-0003. |
| TD2 | Chưa tính tải tóm tắt/embedding vào capacity. | Đo trên GPU dùng chung. |
| TD3 | Chưa chốt queue cap, hành vi queue đầy, timeout/deadline. | Thử burst/queue đầy, thống nhất vận hành. |
| TD4 | Chưa có quy trình/ADR migration embedding. | Chốt version, migration, xác minh và rollback. |
| TD5 | Sandbox chưa được kiểm chứng trên hạ tầng đích. | Rà soát quyền runner và kiểm thử cô lập. |
| TD6 | Chưa xác nhận cách ly Redis bằng ACL/TTL. | Phê duyệt và kiểm thử truy cập chéo. |
| TD7 | Ngưỡng LLMOps/drift chưa có baseline. | Đo baseline giả lập và phê duyệt ngưỡng. |
| TD8 | Chưa có dự toán chi tiết cho giới hạn 15.000 USD. | Xác nhận chi phí và dự phòng. |
| TD9 | Hợp đồng tích hợp HIS chưa được chốt; sơ đồ Lab 2–3 còn ở định dạng Word gốc. | Chốt hợp đồng HIS và chuyển sơ đồ cần dùng sang tài sản docs-as-code nếu tiếp tục bảo trì SAD. |

### 11.3 Ma trận truy vết ASR → ADR → thành phần → sơ đồ

| ASR | ADR | Thành phần | Sơ đồ |
|---|---|---|---|
| ASR-1 Hiệu năng | ADR-0003, ADR-0001 | BatchScheduler, RateLimiter, ResponseCache, VectorDBConnector, Qdrant | Mục 5, 6.1; [C4 Lab 5](../lab5/LAB5_C4_SERVING.md) |
| ASR-2/3 Bảo mật, PII | ADR-0001, ADR-0002, ADR-0004 | AccessPolicy, PIIRedactor, Qdrant, Tool Policy Gateway, Sandbox Runner, firewall | Mục 5, 6.1, 7 |
| ASR-4 Khả dụng | ADR-0005, ADR-0003 | CircuitBreaker, Primary/Fallback Worker, MetricsExporter | Mục 5.3, 6.2, 7 |
| ASR-5 Khả năng sửa đổi | ADR-0001 | EmbeddingService, VectorDBConnector | Mục 5.2; [luồng RAG Lab 4](../lab4/LAB4_RAG_DESIGN.md) |
| ASR-6 Kiểm toán | ADR-0002, ADR-0004 | AuditLogger, PostgreSQL, Tool Policy Gateway | Mục 5, 6.1, 8.3 |
| Q-7 An toàn lâm sàng | ADR-0004 | Execution Governor, hàng đợi đề xuất, Tool Policy Gateway | Mục 5.4, 6.4 |

## 12. Thuật ngữ

| Thuật ngữ | Định nghĩa |
|---|---|
| ADR | Bản ghi quyết định kiến trúc, bối cảnh, phương án và hệ quả. |
| ASR | Yêu cầu có ý nghĩa lớn đối với kiến trúc, thường là yêu cầu chất lượng. |
| CAAN | Trợ lý hành chính lâm sàng đa tác nhân trong phạm vi Lab 6. |
| Circuit Breaker | Mẫu thiết kế ngừng gọi dịch vụ lỗi và thử phục hồi theo trạng thái. |
| Embedding | Vector số biểu diễn nội dung để tìm kiếm tương đồng. |
| Fallback | Dịch vụ/mô hình dự phòng khi đường phục vụ chính lỗi. |
| Golden set | Bộ ca kiểm thử chuẩn dùng đánh giá trước triển khai. |
| Human-in-the-loop | Quy trình yêu cầu con người xem xét/phê duyệt trước hành động quan trọng. |
| LLMOps | Quản lý vòng đời mô hình ngôn ngữ, prompt, đánh giá, giám sát và rollback. |
| PII | Thông tin nhận dạng cá nhân; ở đây gồm dữ liệu y tế nhạy cảm. |
| Qdrant | Công nghệ Vector Store được chọn cho thiết kế RAG nội bộ. |
| RAG | Truy xuất tài liệu liên quan rồi dùng làm ngữ cảnh tạo câu trả lời. |
| Redis | Kho dữ liệu trong bộ nhớ cho response cache và trạng thái CAAN. |
| TTFT | Thời gian từ lúc gửi câu hỏi đến khi nhận token đầu tiên. |
| Utility Tree | Cây kịch bản chất lượng được ưu tiên theo mức quan trọng và độ khó. |

## Giới hạn hồ sơ

Đã tổng hợp sản phẩm có trong repo và tài liệu Lab 7 tham khảo. Bài Lab 1–3 gốc được lưu trong `lab1/`, `lab2/`, `lab3/`; sơ đồ nhúng trong Word chưa được chuyển toàn bộ sang Markdown. Bằng chứng chạy GitHub Actions có trong [báo cáo rà soát Lab 7](../lab7/LAB7_REVIEW.md). Benchmark, dự toán, phê duyệt stakeholder, Pull Request peer review và hợp đồng HIS chưa có trong đầu vào; hồ sơ không mô tả các nội dung đó như đã xác minh. Các mục tiêu và ngưỡng chưa đo vẫn được ghi là mục tiêu/đề xuất.
