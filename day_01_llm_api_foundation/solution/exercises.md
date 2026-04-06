 -**Họ và tên:** Dương Quang Đông
 -**Mã HV:** 2A202600445
# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> Ở temperature thấp (0.0–0.5), mô hình cho ra các phản hồi gần như giống hệt nhau và tập trung vào cùng một sự kiện (hang Sơn Đoòng), phản ánh sự nhất quán và quyết đoán cao. Khi temperature tăng lên (1.0–1.5), câu trả lời vẫn cùng chủ đề nhưng có thêm nhiều chi tiết đa dạng hơn về cách diễn đạt và thông tin bổ sung, thể hiện tính sáng tạo và biến thiên ngôn ngữ cao hơn. Ở temperature 1.5, mô hình thậm chí sử dụng tên tiếng Việt có dấu (Sơn Đoòng, Phong Nha-Kẻ Bàng), cho thấy sự đa dạng hơn trong lựa chọn token.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Tôi sẽ chọn temperature **0.2**, vì chatbot hỗ trợ khách hàng cần ưu tiên tính chính xác, nhất quán và đáng tin cậy. Temperature thấp giúp mô hình đưa ra câu trả lời tập trung, ít mắc lỗi thực tế, và dễ kiểm soát nội dung hơn — điều này quan trọng khi xử lý các vấn đề về đơn hàng, chính sách hay thông tin sản phẩm. Tránh dùng temperature cao sẽ giảm rủi ro mô hình "sáng tạo" ra thông tin sai hoặc không nhất quán giữa các lần gọi.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> Tổng số token output mỗi ngày = 10.000 × 3 × 350 = **10.500.000 token** (~10.500 K token).
>
> - Chi phí GPT-4o: 10.500 × $0.010 = **$105/ngày**
> - Chi phí GPT-4o-mini: 10.500 × $0.0006 = **$6.3/ngày**
>
> GPT-4o đắt hơn GPT-4o-mini khoảng **~16.7 lần** cho cùng workload này.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> **GPT-4o xứng đáng:** Phân tích hợp đồng pháp lý hoặc hỗ trợ chẩn đoán y tế — những tình huống yêu cầu lý luận phức tạp, độ chính xác cao và hậu quả nghiêm trọng nếu sai. Chi phí cao được bù đắp bởi giá trị kinh doanh và độ tin cậy.
>
> **GPT-4o-mini là lựa chọn tốt hơn:** Tự động phân loại email phản hồi khách hàng hoặc gắn nhãn nội dung hàng loạt — tác vụ đơn giản, lặp đi lặp lại, không đòi hỏi lý luận sâu. GPT-4o-mini tiết kiệm ~16× chi phí trong khi vẫn đủ khả năng xử lý tốt.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> Streaming quan trọng nhất khi người dùng phải chờ phản hồi dài — ví dụ chatbot hội thoại, trình soạn thảo văn bản AI, hay tóm tắt tài liệu — vì hiển thị token ngay lập tức giúp trải nghiệm cảm thấy nhanh và sống động hơn, giảm cảm giác "chờ đợi". Ngược lại, non-streaming phù hợp hơn khi ứng dụng cần toàn bộ kết quả trước khi xử lý tiếp — ví dụ: phân loại văn bản để ghi database, gọi API backend tuần tự, hay khi kết quả cần được validate/parse trước khi hiển thị. Non-streaming cũng đơn giản hóa code và phù hợp với các tác vụ batch không yêu cầu giao diện thời gian thực.

## Danh Sách Kiểm Tra Nộp Bài

- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
