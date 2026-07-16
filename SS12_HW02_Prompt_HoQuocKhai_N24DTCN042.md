# BÀI TẬP 02 - FILE PROMPT: Xây Dựng Tài Liệu SRS Cho Tính Năng eKYC

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## Prompt 1: Sinh tài liệu SRS chuẩn IEEE

```text
Hãy đóng vai một Senior Business Analyst kiêm Technical Writer chuyên về tài liệu kỹ thuật ngành Ngân hàng.

[Ngữ cảnh]:
Ban Giám Đốc ABC Bank đã phê duyệt phạm vi (scope) dự án eKYC. Bây giờ cần viết tài liệu SRS (Software Requirements Specification) chính thức theo chuẩn IEEE 830 để bàn giao (Handover) cho đội Development và QA.

[Dữ liệu đầu vào - từ Bài 01]:
- Hệ thống eKYC cho phép khách hàng mở tài khoản ngân hàng trực tuyến qua app di động.
- Luồng: Đăng ký thông tin → OTP → Chụp CCCD → OCR → Đối chiếu CSDL Quốc gia → Liveness Check → Face Matching → Cấp tài khoản tự động.
- Mục tiêu: "Zero Manual Operation".
- Actors: Khách hàng, eKYC System, OCR Engine, Liveness Detection, Face Matching, CSDL Quốc gia, Core Banking, Admin, Notification Gateway.
- 13 Functional Requirements (FR-001 → FR-013), 10 Non-Functional Requirements (NFR-001 → NFR-010), 10 Business Rules.

[Mục tiêu]:
Sinh tài liệu SRS hoàn chỉnh với cấu trúc bắt buộc gồm 5 phần:
1. **Introduction**: Purpose, Scope, Definitions/Acronyms.
2. **Overall Description**: Product Perspective, User Classes, Constraints.
3. **Specific Functional Requirements**: Module Đăng ký, Module OCR, Module Liveness/Face Matching, Module Kích hoạt tài khoản.
4. **Non-Functional Requirements**: Security, Performance, Availability.
5. **Visual Diagram**: Sinh mã Mermaid cho Use Case Diagram.

[Ràng buộc]:
- Tài liệu phải đạt chuẩn chuyên nghiệp, đủ chi tiết để đội Dev có thể code mà không cần hỏi lại BA.
- Bảng thuật ngữ phải đầy đủ (eKYC, OCR, Liveness Check, CCCD, CIF, CSDL, OTP, SLA, RPO, RTO...).
- Phần Functional Requirements phải mô tả chi tiết Input/Output/Business Logic cho mỗi module.
- Sơ đồ Mermaid phải là Use Case Diagram thể hiện đầy đủ Actor và Use Case.

[Định dạng]: Markdown với heading phân cấp rõ ràng, bảng biểu khi cần, code block Mermaid cho sơ đồ.
```

---

## Prompt 2: Bổ sung Use Case Diagram bằng Mermaid

```text
Tiếp tục đóng vai Technical Writer. Hãy sinh mã Mermaid hoàn chỉnh để vẽ Use Case Diagram cho hệ thống eKYC của ABC Bank.

[Ràng buộc]:
- Sơ đồ phải thể hiện đầy đủ các Actor: Customer, eKYC System, OCR Engine, Liveness System, Core Banking, Admin.
- Phải bao gồm các Use Case chính: Đăng ký thông tin, Xác thực OTP, Upload CCCD, OCR xử lý, Đối chiếu CSDL Quốc gia, Liveness Check, Face Matching, Cấp tài khoản, Manual Review.
- Thể hiện mối quan hệ include/extend giữa các Use Case.

[Định dạng]: Code block Mermaid, không giải thích thêm.
```
