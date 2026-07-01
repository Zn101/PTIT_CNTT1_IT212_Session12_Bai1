
---

# BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

**Đáp án lựa chọn:** Phương án B

### 1. Lý do Phương án B là lựa chọn tối ưu nhất
Phương án B phát huy tối đa sức mạnh của AI vì nó tuân thủ chặt chẽ cấu trúc Prompt 5 thành phần chuyên nghiệp, giúp thu hẹp phạm vi sáng tạo của AI và định hướng chính xác kết quả đầu ra:
* **Vai trò (Role):** "Đóng vai Senior Java Developer" thiết lập tiêu chuẩn mã nguồn ở mức chuyên gia, giúp code sinh ra tối ưu, tuân thủ Clean Code và nguyên lý thiết kế.
* **Mục tiêu (Goal):** Xác định rõ ràng việc cần làm là "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng".
* **Ngữ cảnh (Context):** "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán" giúp AI hiểu rõ luồng nghiệp vụ, từ đó ưu tiên hiệu năng và tính chính xác cao nhất.
* **Ràng buộc (Constraints):** Đưa ra các chỉ thị kỹ thuật nghiêm ngặt như dùng "Java 17", "triển khai thuật toán Luhn", và cách bẫy lỗi cụ thể ("ném ngoại lệ IllegalArgumentException nếu rỗng/chứa chữ cái"). Điều này ngăn chặn AI viết code theo chuẩn cũ (Java 8) hoặc bỏ sót các trường hợp kiểm thử biên (edge cases).
* **Định dạng đầu ra (Format):** "Chỉ trả về mã nguồn Java trong một code block, không giải thích" giúp lập trình viên copy/paste ngay lập tức mà không bị rác văn bản (verbose text).

### 2. Phân tích lỗ hổng và rủi ro của các phương án còn lại

**Phương án A (Prompt quá ngắn/Zero-shot):**
* **Thiếu ràng buộc kỹ thuật:** AI có thể tự do sinh code theo các phiên bản Java cũ, thiếu các kỹ thuật xử lý ngoại lệ an toàn hoặc không tối ưu bộ nhớ.
* **Bỏ sót lỗi biên (Edge Cases):** Do không được yêu cầu bẫy lỗi, AI có thể không kiểm tra trường hợp thẻ bị null, rỗng hoặc nhập nhầm chữ cái, dẫn đến lỗi sập chương trình (NullPointerException hoặc NumberFormatException) khi đưa vào dự án thực tế.
* **Đầu ra không kiểm soát:** AI sẽ tự động thêm vào những đoạn giải thích dài dòng không cần thiết, làm mất thời gian trích xuất mã nguồn.

**Phương án C (Tham lam yêu cầu / Scope Creep):**
* **Lệch ngữ cảnh và vi phạm SRP:** Yêu cầu AI vừa viết thuật toán kiểm tra, vừa sinh code SQL, vừa hướng dẫn cài DB và JDBC làm vi phạm nguyên tắc Đơn nhiệm (Single Responsibility Principle). Code sinh ra sẽ vô cùng cồng kềnh, trộn lẫn logic nghiệp vụ và logic truy cập dữ liệu.
* **Rủi ro bảo mật nghiêm trọng (Security Risk):** Việc lưu trữ trực tiếp số thẻ tín dụng vào Database SQL (như prompt yêu cầu) là vi phạm nghiêm trọng tiêu chuẩn bảo mật thanh toán quốc tế (PCI-DSS). AI có thể mù quáng tuân theo prompt và sinh ra các đoạn code chứa lỗ hổng bảo mật chết người này.
* **Ảo giác (Hallucination):** Khi nhồi nhét quá nhiều yêu cầu vào một prompt mà không có cấu trúc rõ ràng, AI rất dễ bị "loãng" ngữ cảnh, dẫn đến việc sinh sai thuật toán Luhn hoặc sinh ra các câu lệnh SQL không tương thích.