# TÀI LIỆU ĐẶC TẢ PHẦN MỀM (SRS)
# Hệ Thống eKYC – Mở Tài Khoản Ngân Hàng Trực Tuyến
## ABC Bank Digital

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

| Thuộc tính | Giá trị |
|------------|---------|
| Tên dự án | ABC Bank eKYC System |
| Phiên bản tài liệu | 1.0 |
| Ngày tạo | 16/07/2026 |
| Tác giả | Hồ Quốc Khải (BA Team) |
| Trạng thái | Draft → Chờ phê duyệt |
| Chuẩn áp dụng | IEEE 830 – Software Requirements Specification |

---

# PHẦN 1: INTRODUCTION (GIỚI THIỆU)

## 1.1. Purpose (Mục Đích Tài Liệu)

Tài liệu SRS này được viết nhằm mục đích:
- **Đặc tả chi tiết** toàn bộ yêu cầu chức năng và phi chức năng của hệ thống eKYC (Electronic Know Your Customer) cho ứng dụng di động ABC Bank.
- **Làm cơ sở hợp đồng** (Contract Baseline) giữa đội Business Analysis, Development và Quality Assurance để đảm bảo sản phẩm đáp ứng đúng nhu cầu kinh doanh.
- **Cung cấp tài liệu tham chiếu** cho các bên liên quan (Stakeholders): Ban Giám Đốc, Product Owner, Developers, QA Engineers, DevOps.

**Đối tượng đọc:** Development Team, QA Team, DevOps, Product Owner, System Architect, Security Team.

## 1.2. Scope (Phạm Vi Hệ Thống)

Hệ thống eKYC thuộc dự án "ABC Bank Digital Transformation", cho phép khách hàng mở tài khoản ngân hàng hoàn toàn trực tuyến thông qua ứng dụng di động, **không cần ra quầy giao dịch**.

**Trong phạm vi (In-Scope):**
- Module đăng ký thông tin cơ bản & xác thực OTP.
- Module upload & đọc CCCD bằng OCR.
- Module xác thực khuôn mặt (Liveness Check & Face Matching).
- Module kích hoạt tài khoản tự động.
- Tích hợp CSDL Quốc gia về Dân cư.
- Dashboard quản trị cho Admin (Manual Review).

**Ngoài phạm vi (Out-of-Scope):**
- Mở tài khoản cho khách hàng nước ngoài (Foreigner) / pháp nhân doanh nghiệp.
- Tính năng chuyển tiền, thanh toán (thuộc phase 2).
- Tích hợp với hệ thống Credit Scoring / xếp hạng tín dụng.

## 1.3. Definitions, Acronyms and Abbreviations (Thuật Ngữ & Viết Tắt)

| Thuật ngữ | Viết tắt | Định nghĩa |
|-----------|----------|-------------|
| Electronic Know Your Customer | eKYC | Quy trình xác minh danh tính khách hàng bằng phương thức điện tử, thay thế KYC truyền thống tại quầy. |
| Optical Character Recognition | OCR | Công nghệ nhận dạng ký tự quang học, trích xuất văn bản từ ảnh chụp tài liệu. |
| Liveness Check | - | Kỹ thuật xác thực người dùng đang thực sự có mặt (người thật) trước camera, chống giả mạo bằng ảnh/video. |
| Face Matching | - | So khớp khuôn mặt selfie chụp trực tiếp với ảnh trên giấy tờ tùy thân (CCCD). |
| Căn Cước Công Dân | CCCD | Giấy tờ tùy thân do Bộ Công an Việt Nam cấp, có gắn chip điện tử. |
| Customer Information File | CIF | Hồ sơ thông tin khách hàng duy nhất trong hệ thống Core Banking. |
| Core Banking System | CBS | Hệ thống ngân hàng lõi, quản lý tài khoản, giao dịch, khách hàng. |
| Cơ Sở Dữ Liệu | CSDL | Database – Hệ thống lưu trữ dữ liệu. |
| One-Time Password | OTP | Mật khẩu dùng một lần, gửi qua SMS để xác thực. |
| Service Level Agreement | SLA | Cam kết mức độ dịch vụ (VD: uptime 99.9%). |
| Recovery Point Objective | RPO | Lượng dữ liệu tối đa chấp nhận mất khi xảy ra sự cố. |
| Recovery Time Objective | RTO | Thời gian tối đa để khôi phục hệ thống sau sự cố. |
| Personal Data Protection Decree | PDPD | Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân tại Việt Nam. |
| Ngân Hàng Nhà Nước | NHNN | Cơ quan quản lý nhà nước về hoạt động ngân hàng tại Việt Nam. |
| Application Programming Interface | API | Giao diện lập trình ứng dụng, cho phép các hệ thống giao tiếp với nhau. |
| Anti-Spoofing | - | Kỹ thuật chống giả mạo sinh trắc học (ảnh tĩnh, video playback, mặt nạ 3D). |
| Confidence Score | - | Tỷ lệ phần trăm (%) độ tin cậy khi so khớp khuôn mặt. |

---

# PHẦN 2: OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

## 2.1. Product Perspective (Góc Nhìn Sản Phẩm)

Hệ thống eKYC là **một module con** nằm trong hệ sinh thái ứng dụng di động ABC Bank, hoạt động như một gateway xác thực danh tính trước khi onboard khách hàng mới vào Core Banking.

**Kiến trúc tích hợp:**

```text
┌─────────────────────────────────────────────────────────────────┐
│                    ABC Bank Mobile App                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Đăng ký  │→ │ OCR CCCD │→ │ Liveness │→ │ Kích hoạt TK  │  │
│  │ + OTP    │  │          │  │ + Face   │  │               │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───────┬───────┘  │
│       │              │             │                │          │
└───────┼──────────────┼─────────────┼────────────────┼──────────┘
        │              │             │                │
   ┌────▼────┐   ┌─────▼─────┐  ┌───▼────┐    ┌─────▼──────┐
   │SMS Gate-│   │OCR Engine │  │Liveness│    │Core Banking│
   │  way    │   │(3rd Party)│  │  API   │    │  System    │
   └─────────┘   └─────┬─────┘  └────────┘    └────────────┘
                        │
                  ┌─────▼──────┐
                  │CSDL Quốc   │
                  │gia Dân cư  │
                  └────────────┘
```

**Mối quan hệ với các hệ thống khác:**
- **Phụ thuộc (Dependencies):** OCR Engine (bên thứ 3), CSDL Quốc gia (Bộ Công an), SMS Gateway.
- **Cung cấp dữ liệu cho:** Core Banking System (CIF, số tài khoản), Data Warehouse (báo cáo).
- **Nhận dữ liệu từ:** Mobile App (thông tin khách hàng, ảnh CCCD, Selfie).

## 2.2. User Classes and Characteristics (Đặc Điểm Người Dùng)

| # | User Class | Trình độ kỹ thuật | Tần suất sử dụng | Đặc điểm |
|---|-----------|-------------------|-------------------|----------|
| 1 | **Khách hàng cá nhân** | Thấp – Trung bình | Một lần (onboarding) | Người dùng phổ thông, quen thuộc smartphone. Cần giao diện đơn giản, hướng dẫn trực quan từng bước. Độ tuổi 18-65. |
| 2 | **Quản trị viên (Admin)** | Cao | Hàng ngày | Nhân viên ngân hàng, thành thạo hệ thống nội bộ. Cần dashboard hiệu suất cao, tìm kiếm/lọc nhanh. |
| 3 | **Hệ thống bên ngoài (System)** | N/A (Máy-Máy) | Liên tục (Real-time) | Giao tiếp qua API RESTful. Cần xác thực API Key/OAuth 2.0, rate limiting. |

## 2.3. Constraints (Các Giới Hạn)

### A. Giới hạn về Luật pháp & Tuân thủ (Regulatory Constraints)
- **Thông tư 16/2020/TT-NHNN:** Quy định về eKYC trong mở tài khoản thanh toán, yêu cầu xác thực sinh trắc học (Biometric) và đối chiếu CSDL Quốc gia.
- **Nghị định 13/2023/NĐ-CP (PDPD):** Phải thu thập sự đồng ý (Consent) của khách hàng trước khi xử lý dữ liệu cá nhân. Phải cho phép khách hàng yêu cầu xóa dữ liệu.
- **Luật An ninh mạng 2018:** Dữ liệu cá nhân công dân Việt Nam phải được lưu trữ tại Việt Nam (Data Localization).

### B. Giới hạn về Công nghệ (Technical Constraints)
- Backend API phải xây dựng bằng **Java/Spring Boot** (theo chuẩn công nghệ của ABC Bank).
- Database: **PostgreSQL** cho dữ liệu nghiệp vụ, **MinIO/S3** cho lưu trữ ảnh mã hóa.
- Deployment: **Kubernetes** trên hạ tầng private cloud của ABC Bank.
- Mobile App: Hỗ trợ **iOS 14+** và **Android 10+**.

### C. Giới hạn về Kinh doanh (Business Constraints)
- Toàn bộ quy trình eKYC phải hoàn tất trong **tối đa 5 phút** (theo khảo sát UX).
- Tỷ lệ chuyển đổi (Conversion Rate) mục tiêu: ≥ 70% khách hàng bắt đầu eKYC sẽ hoàn tất thành công.

---

# PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

## 3.1. Module: Đăng Ký Tài Khoản & Xác Thực OTP

### FR-001: Đăng ký thông tin cơ bản

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-001 |
| **Tên** | Đăng ký thông tin cơ bản |
| **Mô tả** | Hệ thống cho phép khách hàng nhập thông tin cá nhân cơ bản để bắt đầu quy trình eKYC. |
| **Input** | `fullName` (String, 2-100 ký tự, chỉ chữ cái và khoảng trắng), `phone` (String, 10 chữ số, đầu số VN: 03x/05x/07x/08x/09x), `email` (String, định dạng email hợp lệ RFC 5322) |
| **Output** | `registrationId` (UUID), `status` (PENDING_OTP), `otpSentTo` (masked phone: ****1234) |
| **Business Logic** | 1. Validate format tất cả trường đầu vào. 2. Kiểm tra trùng lặp phone và email trong CSDL. 3. Tạo bản ghi eKYC Registration với trạng thái PENDING_OTP. 4. Gọi SMS Gateway gửi OTP. |
| **Error Codes** | `E1001`: Thiếu trường bắt buộc. `E1002`: SĐT sai định dạng. `E1003`: Email sai định dạng. `E1004`: SĐT đã tồn tại. `E1005`: Email đã tồn tại. |

### FR-002: Xác thực OTP

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-002 |
| **Tên** | Xác thực mã OTP |
| **Input** | `registrationId` (UUID), `otpCode` (String, 6 chữ số) |
| **Output** | `status` (OTP_VERIFIED), `sessionToken` (JWT, hiệu lực 30 phút) |
| **Business Logic** | 1. Kiểm tra OTP khớp với mã đã gửi. 2. Kiểm tra thời hạn OTP (120 giây). 3. Kiểm tra số lần nhập sai (tối đa 3). 4. Nếu hợp lệ → Cập nhật trạng thái, sinh session token. |
| **Error Codes** | `E2001`: OTP không chính xác. `E2002`: OTP đã hết hạn. `E2003`: Vượt quá số lần thử, khóa 15 phút. |

---

## 3.2. Module: Upload & Đọc CCCD (OCR)

### FR-003: Upload ảnh CCCD

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-003 |
| **Tên** | Upload ảnh CCCD (Mặt trước & Mặt sau) |
| **Input** | `sessionToken` (JWT), `frontImage` (Base64/Multipart, JPEG/PNG, max 10MB), `backImage` (Base64/Multipart, JPEG/PNG, max 10MB) |
| **Output** | `imageId` (UUID), `qualityScore` (0-100), `status` (IMAGE_ACCEPTED / IMAGE_REJECTED) |
| **Business Logic** | 1. Xác thực session token. 2. Kiểm tra định dạng file (JPEG/PNG). 3. Kiểm tra kích thước (≤ 10MB). 4. Chạy thuật toán đánh giá chất lượng ảnh (độ nét, góc nghiêng, ánh sáng). QualityScore ≥ 70 → Accepted. 5. Mã hóa AES-256 và lưu vào Object Storage. |
| **Error Codes** | `E3001`: File không đúng định dạng. `E3002`: File vượt quá 10MB. `E3003`: Chất lượng ảnh kém (qualityScore < 70). `E3004`: Đã vượt quá số lần upload (tối đa 5 lần). |

### FR-004: OCR trích xuất thông tin CCCD

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-004 |
| **Tên** | OCR trích xuất thông tin từ ảnh CCCD |
| **Input** | `imageId` (UUID) của ảnh mặt trước và mặt sau |
| **Output** | Object `CitizenIdData`: `citizenId` (12 số), `fullName`, `dateOfBirth`, `gender`, `nationality`, `placeOfOrigin`, `placeOfResidence`, `issueDate`, `expiryDate`, `ocrConfidence` (0-100%) |
| **Business Logic** | 1. Gọi OCR Engine để trích xuất dữ liệu. 2. Cross-validate dữ liệu giữa mặt trước và mặt sau. 3. Nếu ocrConfidence < 85% → đánh dấu các trường cần khách hàng xác nhận. 4. Kiểm tra CCCD hết hạn (expiryDate > now). 5. Kiểm tra tuổi ≥ 18. |
| **Error Codes** | `E4001`: OCR không thể đọc được dữ liệu. `E4002`: CCCD đã hết hạn. `E4003`: Khách hàng chưa đủ 18 tuổi. `E4004`: Dữ liệu mặt trước/sau không nhất quán. |

### FR-005: Đối chiếu CSDL Quốc gia

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-005 |
| **Tên** | Đối chiếu thông tin với CSDL Quốc gia về Dân cư |
| **Input** | `citizenId` (12 số), `fullName`, `dateOfBirth` |
| **Output** | `verificationResult` (MATCHED / NOT_MATCHED / UNAVAILABLE), `verificationScore` (0-100%) |
| **Business Logic** | 1. Gọi API CSDL Quốc gia. 2. So khớp citizenId + fullName + dateOfBirth. 3. verificationScore ≥ 90% → MATCHED. 4. Timeout sau 30 giây → UNAVAILABLE, cho phép retry. |
| **Error Codes** | `E5001`: Thông tin không khớp CSDL Quốc gia. `E5002`: API CSDL Quốc gia không phản hồi (Timeout). `E5003`: Số CCCD không tồn tại trong CSDL. |

---

## 3.3. Module: Xác Thực Khuôn Mặt

### FR-006: Liveness Check

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-006 |
| **Tên** | Xác thực người thật (Liveness Check) |
| **Input** | `sessionToken` (JWT), `videoStream` hoặc `frameSequence` (chuỗi ảnh từ camera trước) |
| **Output** | `livenessResult` (REAL / FAKE / INCONCLUSIVE), `livenessScore` (0-100%), `selfieImage` (ảnh Selfie HD tự động chụp) |
| **Business Logic** | 1. Yêu cầu khách hàng thực hiện hành động ngẫu nhiên (chớp mắt / xoay đầu / mỉm cười). 2. Phân tích video/frame để phát hiện anti-spoofing. 3. livenessScore ≥ 90% → REAL. 4. 70-89% → INCONCLUSIVE → cho thử lại (tối đa 3 lần). 5. < 70% → FAKE → Từ chối + Fraud Alert. |
| **Error Codes** | `E6001`: Phát hiện ảnh giả/video playback. `E6002`: Không phát hiện khuôn mặt trong frame. `E6003`: Vượt quá số lần thử (3 lần). |

### FR-007: Face Matching

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-007 |
| **Tên** | So khớp khuôn mặt với ảnh CCCD |
| **Input** | `selfieImage` (từ Liveness Check), `cccdFaceImage` (crop từ ảnh CCCD mặt trước) |
| **Output** | `matchResult` (MATCHED / NOT_MATCHED / MANUAL_REVIEW), `confidenceScore` (0-100%) |
| **Business Logic** | 1. Trích xuất face embedding từ Selfie và ảnh CCCD. 2. Tính cosine similarity. 3. confidenceScore ≥ 80% → MATCHED. 4. 60-79% → MANUAL_REVIEW. 5. < 60% → NOT_MATCHED → Từ chối. |
| **Error Codes** | `E7001`: Không phát hiện khuôn mặt trên ảnh CCCD. `E7002`: Khuôn mặt không khớp (< 60%). |

---

## 3.4. Module: Kích Hoạt Tài Khoản

### FR-008: Cấp số tài khoản tự động

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-008 |
| **Tên** | Tạo tài khoản ngân hàng tự động |
| **Input** | `registrationId` (UUID) – hồ sơ eKYC đã qua tất cả bước xác thực |
| **Output** | `accountId` (UUID), `accountNumber` (13 chữ số), `cifNumber`, `status` (ACTIVE), `createdAt` (timestamp) |
| **Business Logic** | 1. Xác minh tất cả bước eKYC đã PASSED. 2. Gọi API Core Banking tạo CIF mới. 3. CBS sinh số tài khoản 13 chữ số (unique, theo quy tắc nhánh). 4. Cập nhật trạng thái: PENDING → ACTIVE. 5. Lưu audit trail. 6. Trigger notification (SMS + Email + Push). |
| **Error Codes** | `E8001`: Core Banking không phản hồi. `E8002`: Trùng lặp CIF (CCCD đã có tài khoản). |

### FR-009: Gửi thông báo kết quả

| Thuộc tính | Chi tiết |
|------------|----------|
| **ID** | FR-009 |
| **Tên** | Gửi thông báo kết quả eKYC |
| **Input** | `registrationId`, `result` (APPROVED / REJECTED), `accountNumber` (nếu approved) |
| **Output** | Notification status cho từng kênh (SMS_SENT, EMAIL_SENT, PUSH_SENT) |
| **Business Logic** | 1. Nếu APPROVED: gửi thông báo chứa số tài khoản + hướng dẫn sử dụng. 2. Nếu REJECTED: gửi thông báo kèm lý do + hướng dẫn liên hệ hotline. 3. Gửi song song qua 3 kênh: SMS, Email, Push Notification. 4. Nếu SMS lỗi → Fallback sang kênh khác. |
| **Error Codes** | `E9001`: Tất cả kênh thông báo đều lỗi. |

---

# PHẦN 4: NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

## 4.1. Security (Bảo Mật)

| Mã | Yêu cầu | Tiêu chuẩn cụ thể |
|----|---------|-------------------|
| **NFR-SEC-01** | Mã hóa truyền tải | Tất cả API endpoint phải sử dụng **HTTPS/TLS 1.3**. Không chấp nhận HTTP. |
| **NFR-SEC-02** | Mã hóa lưu trữ | Ảnh CCCD và Selfie phải được mã hóa **AES-256** trước khi lưu vào Object Storage (Encryption at Rest). |
| **NFR-SEC-03** | Xác thực API | Sử dụng **OAuth 2.0** cho xác thực giữa các hệ thống. JWT Token cho session management, hiệu lực tối đa 30 phút. |
| **NFR-SEC-04** | Chống tấn công | Triển khai Rate Limiting (100 requests/phút/IP), CAPTCHA sau 5 lần thất bại, Input Sanitization chống SQL Injection và XSS. |
| **NFR-SEC-05** | Bảo vệ dữ liệu cá nhân | Tuân thủ **NĐ 13/2023/NĐ-CP** (PDPD). Dữ liệu cá nhân phải được lưu tại Việt Nam. Phải có màn hình Consent trước khi thu thập dữ liệu. |
| **NFR-SEC-06** | Audit Trail | Ghi log đầy đủ mọi thao tác: IP client, User-Agent, timestamp, kết quả, lý do thất bại. Log phải được lưu trữ **tối thiểu 5 năm**. |

## 4.2. Performance (Hiệu Năng)

| Mã | Yêu cầu | Ngưỡng cụ thể |
|----|---------|---------------|
| **NFR-PERF-01** | API Response Time – Đăng ký | ≤ **2 giây** (p95) |
| **NFR-PERF-02** | API Response Time – OCR | ≤ **5 giây** (p95) |
| **NFR-PERF-03** | API Response Time – Liveness Check | ≤ **3 giây** (p95) |
| **NFR-PERF-04** | API Response Time – Face Matching | ≤ **3 giây** (p95) |
| **NFR-PERF-05** | End-to-End eKYC Flow | Toàn bộ luồng ≤ **5 phút** (bao gồm thời gian user interaction) |
| **NFR-PERF-06** | Throughput | Xử lý tối thiểu **1.000 yêu cầu eKYC đồng thời** (Concurrent) trong giờ cao điểm. |
| **NFR-PERF-07** | Database Query | Mọi query phải hoàn tất trong ≤ **500ms**. Index bắt buộc trên `citizenId`, `phone`, `email`. |

## 4.3. Availability (Tính Sẵn Sàng)

| Mã | Yêu cầu | Tiêu chuẩn cụ thể |
|----|---------|-------------------|
| **NFR-AVAIL-01** | Uptime SLA | **99.9%** (tối đa 8.76 giờ downtime/năm). |
| **NFR-AVAIL-02** | Disaster Recovery | RPO ≤ **1 giờ**, RTO ≤ **4 giờ**. |
| **NFR-AVAIL-03** | Redundancy | Triển khai **Active-Active** trên 2 Data Center tại Việt Nam. Database sử dụng **Primary-Replica** replication. |
| **NFR-AVAIL-04** | Auto-Scaling | Horizontal Pod Autoscaler (HPA) trên Kubernetes. Scale-up khi CPU > 70% hoặc Request Queue > 500. |
| **NFR-AVAIL-05** | Health Check | Endpoint `/health` kiểm tra trạng thái service, database connection, external API connectivity. Interval: 30 giây. |
| **NFR-AVAIL-06** | Graceful Degradation | Khi CSDL Quốc gia offline → Chuyển hồ sơ sang MANUAL_REVIEW thay vì từ chối hoàn toàn. |

---

# PHẦN 5: VISUAL DIAGRAM (SƠ ĐỒ TRỰC QUAN)

## 5.1. Use Case Diagram (Mã Mermaid)

```mermaid
flowchart TB
    subgraph Actors_Left["Actors (Người dùng)"]
        Customer["👤 Khách hàng<br/>(Customer)"]
        Admin["👨‍💼 Quản trị viên<br/>(Admin)"]
    end

    subgraph eKYC_System["🏦 Hệ thống eKYC - ABC Bank"]
        UC1["UC-001<br/>Đăng ký thông tin cơ bản"]
        UC2["UC-002<br/>Xác thực OTP"]
        UC3["UC-003<br/>Upload ảnh CCCD"]
        UC4["UC-004<br/>OCR trích xuất CCCD"]
        UC5["UC-005<br/>Đối chiếu CSDL Quốc gia"]
        UC6["UC-006<br/>Liveness Check"]
        UC7["UC-007<br/>Face Matching"]
        UC8["UC-008<br/>Cấp tài khoản tự động"]
        UC9["UC-009<br/>Gửi thông báo kết quả"]
        UC10["UC-010<br/>Xử lý Manual Review"]
    end

    subgraph Actors_Right["Actors (Hệ thống)"]
        SMS["📱 SMS Gateway"]
        OCR["🔍 OCR Engine"]
        CSDL["🏛️ CSDL Quốc gia<br/>Dân cư"]
        Liveness["📷 Liveness<br/>Detection API"]
        CBS["🏧 Core Banking<br/>System"]
    end

    Customer --> UC1
    Customer --> UC3
    Customer --> UC6

    UC1 -->|"«include»"| UC2
    UC2 -.->|"«include»"| SMS
    UC3 -->|"«include»"| UC4
    UC4 -->|"«include»"| UC5
    UC4 -.-> OCR
    UC5 -.-> CSDL
    UC6 -->|"«include»"| UC7
    UC6 -.-> Liveness
    UC7 -->|"«include»"| UC8
    UC8 -->|"«include»"| UC9
    UC8 -.-> CBS
    UC9 -.-> SMS

    UC4 -.->|"«extend»<br/>OCR thất bại"| UC10
    UC7 -.->|"«extend»<br/>Score 60-79%"| UC10

    Admin --> UC10
    UC10 -->|"Approve"| UC8

    style eKYC_System fill:#e8f4fd,stroke:#1a73e8,stroke-width:2px
    style Customer fill:#34a853,color:#fff
    style Admin fill:#ea4335,color:#fff
```

## 5.2. Sequence Diagram – Luồng eKYC Chính (Mã Mermaid)

```mermaid
sequenceDiagram
    participant C as 👤 Customer
    participant App as 📱 Mobile App
    participant API as 🖥️ eKYC API
    participant SMS as 📨 SMS Gateway
    participant OCR as 🔍 OCR Engine
    participant NDB as 🏛️ CSDL Quốc gia
    participant LV as 📷 Liveness API
    participant CBS as 🏧 Core Banking

    C->>App: 1. Mở app & chọn "Mở tài khoản"
    App->>API: 2. POST /api/v1/register (fullName, phone, email)
    API->>API: 3. Validate & Check trùng lặp
    API->>SMS: 4. Gửi OTP qua SMS
    SMS-->>C: 5. SMS chứa mã OTP
    C->>App: 6. Nhập mã OTP
    App->>API: 7. POST /api/v1/verify-otp
    API-->>App: 8. OTP verified ✅ + Session Token

    C->>App: 9. Chụp ảnh CCCD (trước + sau)
    App->>API: 10. POST /api/v1/upload-cccd
    API->>OCR: 11. Gọi OCR Engine trích xuất
    OCR-->>API: 12. Kết quả OCR (citizenId, fullName...)
    API->>NDB: 13. Đối chiếu CSDL Quốc gia
    NDB-->>API: 14. Kết quả: MATCHED ✅
    API-->>App: 15. Hiển thị thông tin để xác nhận

    C->>App: 16. Xác nhận thông tin & Bắt đầu Liveness
    App->>API: 17. POST /api/v1/liveness-check (video frames)
    API->>LV: 18. Gọi Liveness Detection API
    LV-->>API: 19. Kết quả: REAL ✅ + Selfie HD
    API->>API: 20. Face Matching (Selfie vs CCCD) → Score ≥ 80%

    API->>CBS: 21. POST /api/v1/create-account
    CBS-->>API: 22. accountNumber + CIF created ✅
    API->>SMS: 23. Gửi thông báo kết quả
    API-->>App: 24. Hiển thị: "Mở tài khoản thành công! 🎉"
    App-->>C: 25. Số tài khoản + Hướng dẫn sử dụng
```

---

**--- HẾT TÀI LIỆU SRS ---**
