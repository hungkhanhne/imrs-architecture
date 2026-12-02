# Kho bài thực hành `imrs-architecture`

Kho bài làm Lab 1–7 của hệ thống IMRS. Lab 1–3 được lưu theo tệp bài làm gốc; Lab 4–7 gồm tài liệu Markdown, sơ đồ và hồ sơ kiến trúc tổng hợp.

## Cấu trúc

```text
README.md
AI_LOG.md
context-pack.md
lab1/
  L1_PhanHungKhanh.pdf
lab2/
  LAB2_MVC.docx
lab3/
  LAB3_DYNAMIC.docx
adr/
  0001-chon-vector-store.md
  0002-co-che-phan-quyen-truy-xuat.md
  0003-cau-hinh-dynamic-batching.md
  0004-guardrails-cho-he-da-tac-nhan.md
lab4/
  LAB4_RAG_DESIGN.md
  images/
lab5/
  LAB5_C4_SERVING.md
  LAB5_REVIEW_REPORT.md
lab6/
  LAB6_EVALUATION_REPORT.md
lab7/
  LAB7_REVIEW.md
docs/
  SAD.md
  (hồ sơ kiến trúc arc42 tổng hợp Lab 1-7)
.github/
  workflows/
    docs-check.yml
.markdownlint.jsonc
```

## Nội dung hiện có

- [Lab 1 - Yêu cầu và ASR](lab1/L1_PhanHungKhanh.pdf): tệp PDF bài làm gốc.
- [Lab 2 - MVC và cấu trúc](lab2/LAB2_MVC.docx): tệp Word bài làm gốc.
- [Lab 3 - Hành vi động](lab3/LAB3_DYNAMIC.docx): tệp Word bài làm gốc.
- [Lab 4 - Thiết kế RAG](lab4/LAB4_RAG_DESIGN.md): drivers, so sánh D1-D3, kiểm chứng kỹ thuật, sơ đồ, nhật ký lỗi sơ đồ.
- [ADR-0001 - Kho vector](adr/0001-chon-vector-store.md): quyết định chọn Qdrant nội bộ.
- [ADR-0002 - Phân quyền truy xuất](adr/0002-co-che-phan-quyen-truy-xuat.md): lọc role trong yêu cầu tìm kiếm và kiểm tra quyền lần hai.
- [ADR-0003 - Dynamic Batching](adr/0003-cau-hinh-dynamic-batching.md): cấu hình batch khởi điểm có điều kiện và các rủi ro/đánh đổi.
- [Lab 5 - C4 và phục vụ mô hình](lab5/LAB5_C4_SERVING.md): tactic mapping, C4 Level 1-3, luồng lỗi, deployment, capacity và quyết định serving.
- [Báo cáo rà soát chéo tài liệu Lab 5](lab5/LAB5_REVIEW_REPORT.md): phát hiện đối chiếu Word/Excel và căn cứ theo section/sheet/cell.
- [Lab 6 - Đánh giá CAAN theo ATAM rút gọn](lab6/LAB6_EVALUATION_REPORT.md): approaches, Utility Tree, bốn kịch bản red-team, Risk Themes, guardrails, sơ đồ và phản tư.
- [ADR-0004 - Guardrails CAAN](adr/0004-guardrails-cho-he-da-tac-nhan.md): đề xuất giới hạn vòng lặp, sandbox, xác nhận thao tác ghi và tách trạng thái.
- [ADR-0005 - Chuyển dự phòng LLM nội bộ](adr/0005-failover-llm-noi-bo.md): đề xuất chuyển Primary/Fallback bằng Circuit Breaker và đánh dấu chế độ suy giảm.
- [Lab 7 - Rà soát và bàn giao](lab7/LAB7_REVIEW.md): đối chiếu nguồn, truy vết số liệu, rà soát nhất quán và các bằng chứng cần thực hiện trên GitHub.
- [Gói ngữ cảnh](context-pack.md): các ràng buộc Lab 1 và baseline Lab 2-5.
- [Nhật ký công cụ](AI_LOG.md): nhật ký Lab 4-7 theo yêu cầu của đề cương.
- [Hồ sơ kiến trúc](docs/SAD.md): SAD arc42 tổng hợp Lab 1-7, gồm ma trận truy vết và khung LLMOps.
- [Workflow kiểm tra tài liệu](.github/workflows/docs-check.yml): kiểm tra Markdown, cấu trúc ADR, file Lab 7 và chuỗi khóa API phổ biến.

Các mục tiêu hiệu năng, cấu hình dự phòng và ngưỡng LLMOps trong hồ sơ chưa được xem là kết quả đo. Bằng chứng workflow, peer review và phản tư cá nhân được ghi rõ trong `lab7/LAB7_REVIEW.md` để người nộp bổ sung từ hoạt động thực tế. Tệp Word tham khảo Lab 4 và tài liệu hướng dẫn thực hành được giữ ngoài repository.
