# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## HỆ THỐNG ĐỊNH DANH ĐIỆN TỬ (eKYC SYSTEM) - ABC BANK

---

**Thông tin dự án:**
*   **Tên dự án:** Số hóa quy trình mở tài khoản và phát hành thẻ trực tuyến (eKYC Project)
*   **Khách hàng:** Ngân hàng TMCP Á Châu (ABC Bank)
*   **Tài liệu:** Software Requirements Specification (SRS) - Đặc tả yêu cầu phần mềm
*   **Phiên bản:** v1.0
*   **Ngày ban hành:** 02/07/2026
*   **Tác giả:** Đội ngũ Phân tích Nghiệp vụ (Business Analyst Team) & Khối Ngân hàng Số ABC Bank

---

## MỤC LỤC (TABLE OF CONTENTS)
*   [1. INTRODUCTION (GIỚI THIỆU)](#1-introduction-gioi-thieu)
    *   [1.1 Purpose (Mục đích tài liệu)](#11-purpose-muc-dich-tai-lieu)
    *   [1.2 Scope (Phạm vi hệ thống)](#12-scope-pham-vi-he-thong)
    *   [1.3 Definitions, Acronyms and Abbreviations (Thuật ngữ và viết tắt)](#13-definitions-acronyms-and-abbreviations-thuat-ngu-va-chu-viet-tat)
    *   [1.4 References (Tài liệu tham chiếu)](#14-references-tai-lieu-tham-chieu)
*   [2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)](#2-overall-description-mo-ta-tong-quan-he-thong)
    *   [2.1 Product Perspective (Góc nhìn sản phẩm)](#21-product-perspective-goc-nhin-san-pham)
    *   [2.2 User Classes and Characteristics (Đặc điểm người dùng)](#22-user-classes-and-characteristics-dac-diem-nguoi-dung)
    *   [2.3 Constraints (Các giới hạn hệ thống)](#23-constraints-cac-gioi-han-he-thong)
*   [3. SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)](#3-specific-functional-requirements-yeu-cau-chuc-nang-chi-tiet)
    *   [3.1 Module 3.1: Đăng ký tài khoản (Account Registration)](#31-module-31--dang-ky-tai-khoan-account-registration)
    *   [3.2 Module 3.2: Upload & Đọc CCCD (OCR Module)](#32-module-32--upload--doc-cccd-ocr-module)
    *   [3.3 Module 3.3: Xác thực khuôn mặt (Biometrics Module)](#33-module-33--xac-thuc-khuon-mat-biometrics--face-auth)
    *   [3.4 Module 3.4: Đối soát & Phòng chống gian lận (Fraud & Compliance Module)](#34-module-34--doi-soat--phong-chong-gian-lan-fraud--compliance-module)
    *   [3.5 Module 3.5: Ký hợp đồng & Kích hoạt tài khoản (Account Activation & E-contract)](#35-module-35--ky-hop-dong--kich-hoat-tai-khoan-account-activation--e-contract)
*   [4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)](#4-non-functional-requirements-yeu-cau-phi-chuc-nang)
    *   [4.1 Security (Bảo mật dữ liệu cá nhân)](#nfr-id--nhom--tieu-chi--chi-tieu-cu-the--phuong-phap-kiem-chung)
    *   [4.2 Performance (Hiệu năng và tốc độ xử lý)](#nfr-id--nhom--tieu-chi--chi-tieu-cu-the--phuong-phap-kiem-chung)
    *   [4.3 Availability (Tính sẵn sàng và độ dự phòng)](#nfr-id--nhom--tieu-chi--chi-tieu-cu-the--phuong-phap-kiem-chung)
    *   [4.4 Usability (Trải nghiệm người dùng)](#nfr-id--nhom--tieu-chi--chi-tieu-cu-the--phuong-phap-kiem-chung)
    *   [4.5 Maintainability (Khả năng bảo trì và nâng cấp)](#nfr-id--nhom--tieu-chi--chi-tieu-cu-the--phuong-phap-kiem-chung)
*   [5. VISUAL DIAGRAM (SƠ ĐỒ TRỰC QUAN HỆ THỐNG)](#5-visual-diagram-so-do-truc-quan-he-thong)
*   [6. APPENDIX: DANH SÁCH TỪ VIẾT TẮT BỔ SUNG (PHỤ LỤC THUẬT NGỮ)](#6-appendix-danh-sach-tu-viet-tat-bo-sung-phu-luc-thuat-ngu)

---

## 1. INTRODUCTION (GIỚI THIỆU)

### 1.1 PURPOSE (Mục đích tài liệu)
Tài liệu Software Requirements Specification (SRS) này mô tả chi tiết các yêu cầu chức năng (Functional Requirements) và phi chức năng (Non-functional Requirements) cho **Hệ thống Định danh điện tử (eKYC System)** của ABC Bank. 

Mục đích của tài liệu bao gồm:
*   Định hình kiến trúc và các đặc tả kỹ thuật chi tiết làm cơ sở triển khai xây dựng hệ thống.
*   Cung cấp thông tin thống nhất về mặt nghiệp vụ và kỹ thuật giữa các bên liên quan để hạn chế tối đa rủi ro hiểu sai lệch yêu cầu.
*   Thiết lập tiêu chuẩn kiểm thử đầu ra cho hệ thống nhằm đảm bảo mục tiêu tự động hóa tối đa (*Zero manual operation*), an toàn bảo mật và tuân thủ đầy đủ pháp lý.

**Đối tượng độc giả của tài liệu:**

| Nhóm Đối Tượng | Vai Trò & Mục Đích Đọc Tài Liệu |
| :--- | :--- |
| **Đội ngũ Phát triển (Development Team)** | Sử dụng tài liệu để thiết kế cơ sở dữ liệu, xây dựng kiến trúc hệ thống (Microservices), phát triển API và lập trình các mô-đun chức năng. |
| **Đội ngũ Kiểm thử (QA/QC Team)** | Sử dụng làm căn cứ thiết kế kịch bản kiểm thử (Test Cases), xây dựng kế hoạch kiểm thử (Test Plan) và tiến hành nghiệm thu chất lượng phần mềm (UAT). |
| **Quản trị dự án (Project Manager)** | Sử dụng để lên kế hoạch phân bổ nguồn lực, theo dõi tiến độ công việc và quản lý rủi ro dự án. |
| **Ban Giám Đốc ABC Bank (Board of Directors)** | Xem xét phê duyệt giải pháp từ góc độ tuân thủ pháp lý, tối ưu chi phí vận hành và tính khả thi trong kinh doanh số. |

---

### 1.2 SCOPE (Phạm vi hệ thống)
*   **Tên hệ thống:** Hệ thống Định danh điện tử (eKYC System) – ABC Bank.
*   **Mô tả tổng quan:** eKYC System là hệ thống xử lý trung tâm hỗ trợ quy trình onboarding trực tuyến cho khách hàng cá nhân của ABC Bank trên ứng dụng di động ABC Bank Mobile. Hệ thống tích hợp các công nghệ sinh trắc học và OCR tiên tiến nhằm xác minh danh tính khách hàng tức thời, tự động hóa quy trình hậu kiểm mà không cần sự can thiệp thủ công từ nhân viên ngân hàng đối với các hồ sơ hợp lệ.

#### 1.2.1 Các chức năng nằm trong phạm vi (In-scope)
Hệ thống eKYC bao gồm các chức năng cốt lõi sau:
1.  **Đăng ký & Xác thực ban đầu (Onboarding & OTP):** Tiếp nhận thông tin số điện thoại/email và xác thực bằng mã SMS OTP tự động.
2.  **Nhận diện giấy tờ tùy thân (OCR Module):** Nhận diện ảnh chụp CCCD, trích xuất dữ liệu chữ/số và kiểm tra tính toàn vẹn của giấy tờ tùy thân (chống giả mạo, photocopy, hết hạn).
3.  **Xác thực sinh trắc học khuôn mặt (Biometrics Module):** Thực hiện Liveness Check (chống ảnh giả, video giả, mặt nạ) và Face Matching 1:1 giữa khuôn mặt thực và ảnh chụp trên CCCD.
4.  **Đối soát & Phòng chống gian lận (Fraud & Compliance Module):** Gọi API đối soát thông tin thuê bao chính chủ với nhà mạng viễn thông; đối soát danh sách đen (Blacklist), danh sách phòng chống rửa tiền (AML) và danh sách chính trị gia (PEP).
5.  **Ký hợp đồng điện tử (E-contract):** Hiển thị hợp đồng mở tài khoản và ký kết xác nhận bằng mã OTP.
6.  **Khởi tạo dịch vụ tự động (Core Banking Integration):** Tích hợp thời gian thực với hệ thống Core Banking để cấp CIF, tạo tài khoản và kích hoạt tài khoản E-Banking cho khách hàng.

#### 1.2.2 Các chức năng nằm ngoài phạm vi (Out-of-scope)
Các chức năng sau đây thuộc về các hệ thống khác của ngân hàng và không được mô tả/xử lý trong hệ thống eKYC này:
1.  **Hệ thống Quản lý và Phát hành Thẻ (Card Management System):** Xử lý quy trình in ấn thẻ vật lý, phát hành thẻ tín dụng, ghi nợ sau khi tài khoản đã được kích hoạt.
2.  **Hệ thống Cho vay Tiêu dùng (Lending/Loan System):** Thẩm định tín dụng và phê duyệt các khoản vay trực tuyến.
3.  **Hệ thống Thanh toán & Dịch vụ Giá trị gia tăng:** Các tính năng nộp thuế điện tử, thanh toán hóa đơn, mua vé máy bay, v.v.
4.  **Video KYC & Định danh tại Quầy:** Các quy trình định danh nâng cao gặp mặt trực tiếp để nâng hạn mức giao dịch (vượt 100 triệu VND/tháng).

---

### 1.3 DEFINITIONS, ACRONYMS AND ABBREVIATIONS (Thuật ngữ và chữ viết tắt)

Dưới đây là định nghĩa của các thuật ngữ chuyên ngành và từ viết tắt được sử dụng xuyên suốt tài liệu:

| Thuật Ngữ / Viết Tắt | Cụm Từ Đầy Đủ (Tiếng Anh / Tiếng Việt) | Định Nghĩa Chi Tiết |
| :--- | :--- | :--- |
| **eKYC** | Electronic Know Your Customer | Quy trình định danh khách hàng bằng phương thức điện tử tự động hóa. |
| **OCR** | Optical Character Recognition | Công nghệ nhận dạng ký tự quang học, chuyển đổi hình ảnh chữ viết sang dạng văn bản số. |
| **OTP** | One-Time Password | Mật khẩu sử dụng một lần, có thời hạn hiệu lực ngắn (thường là 2 phút). |
| **CCCD** | Căn cước công dân | Giấy tờ tùy thân chính thức của công dân Việt Nam do Bộ Công an cấp. |
| **Liveness Check** | Sinh trắc học thực thể sống | Công nghệ kiểm tra để đảm bảo hình ảnh khuôn mặt thu thập được là của một người thật đang thao tác trực tiếp, không phải giả mạo. |
| **Face Matching** | Đối khớp khuôn mặt | Thuật toán so khớp các vector đặc trưng khuôn mặt giữa ảnh chân dung động và ảnh tĩnh trên giấy tờ để xác định độ trùng khớp (%). |
| **AML** | Anti-Money Laundering | Quy định và quy trình phòng chống rửa tiền trong lĩnh vực tài chính - ngân hàng. |
| **PEP** | Politically Exposed Person | Nhóm cá nhân có ảnh hưởng chính trị (thuộc diện cần giám sát giao dịch đặc biệt). |
| **CIF** | Customer Information File | Mã hồ sơ thông tin khách hàng duy nhất trên hệ thống Core Banking. |
| **NFC** | Near-Field Communication | Công nghệ giao tiếp trường gần, dùng để đọc dữ liệu mã hóa lưu trong chip của thẻ CCCD. |
| **BRD** | Business Requirement Document | Tài liệu yêu cầu nghiệp vụ do bộ phận Phân tích nghiệp vụ lập. |
| **SRS** | Software Requirements Specification | Tài liệu đặc tả yêu cầu phần mềm chi tiết cho đội ngũ phát triển và kiểm thử. |
| **PII** | Personally Identifiable Information | Thông tin nhận dạng cá nhân nhạy cảm cần được bảo mật tối đa (như số CCCD, ảnh sinh trắc học). |
| **TLS** | Transport Layer Security | Giao thức bảo mật truyền tải dữ liệu mã hóa trên môi trường mạng Internet. |
| **API** | Application Programming Interface | Giao diện lập trình ứng dụng, phương thức kết nối giữa các hệ thống phần mềm độc lập. |
| **Telco** | Telecommunications Company | Nhà cung cấp dịch vụ viễn thông di động. |
| **Core Banking** | Hệ thống Nghiệp vụ Ngân hàng lõi | Hệ thống xử lý trung tâm ghi nhận toàn bộ số dư, tài khoản và giao dịch tài chính của ngân hàng. |
| **TPS** | Transactions Per Second | Số lượng giao dịch xử lý đồng thời thành công trên mỗi giây của hệ thống. |

---

### 1.4 REFERENCES (Tài liệu tham chiếu)

Tài liệu này được biên soạn dựa trên các văn bản pháp lý hiện hành của nước Cộng hòa Xã hội Chủ nghĩa Việt Nam và các tài liệu nghiệp vụ nội bộ của ABC Bank:

1.  **Thông tư số 16/2020/TT-NHNN** ban hành ngày 04/12/2020 của Ngân hàng Nhà nước Việt Nam sửa đổi, bổ sung một số điều của Thông tư số 23/2014/TT-NHNN hướng dẫn việc mở và sử dụng tài khoản thanh toán tại tổ chức cung ứng dịch vụ thanh toán.
2.  **Nghị định số 13/2023/NĐ-CP** ban hành ngày 17/04/2023 của Chính phủ về Bảo vệ dữ liệu cá nhân (đặc biệt đối với xử lý dữ liệu sinh trắc học và thông tin định danh nhạy cảm).
3.  **Luật Giao dịch điện tử số 20/2023/QH15** ban hành ngày 22/06/2023 của Quốc hội Việt Nam về giao kết hợp đồng và ký số điện tử.
4.  **Tiêu chuẩn bảo mật dữ liệu PCI-DSS v4.0** (Payment Card Industry Data Security Standard) về bảo vệ dữ liệu chủ thẻ và dữ liệu tài khoản tài chính.
5.  **Tài liệu Yêu cầu Nghiệp vụ eKYC ABC Bank (BRD eKYC v1.0)** do Khối Ngân hàng Số ABC Bank phát hành ngày 15/06/2026.

---

## 2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN HỆ THỐNG)

### 2.1 PRODUCT PERSPECTIVE (Góc nhìn sản phẩm)
Hệ thống eKYC (eKYC System) được thiết kế như một phân hệ (module) nghiệp vụ cốt lõi, tích hợp trực tiếp vào hệ sinh thái Ngân hàng số (Digital Banking Ecosystem) hiện tại của ABC Bank. Hệ thống đóng vai trò "cổng kiểm soát đầu vào" tự động, tương tác chặt chẽ với ứng dụng di động phía người dùng (Client-side App) và các dịch vụ back-end nội bộ cũng như các đối tác cung cấp dịch vụ công/tư nhân bên ngoài để hoàn thành quy trình onboarding tự động (*Zero manual operation*).

#### 2.1.1 Sơ đồ kiến trúc tổng thể (Context Diagram)
Dưới đây là sơ đồ ngữ cảnh thể hiện các mối liên kết và luồng trao đổi thông tin giữa hệ thống eKYC Engine trung tâm với các tác nhân bên trong và bên ngoài:

```mermaid
graph TD
    subgraph Client [Phân hệ Người dùng]
        App[ABC Bank Mobile App]
    end

    subgraph CoreEngine [Bộ xử lý trung tâm eKYC]
        Engine[eKYC Engine]
    end

    subgraph Internal [Hệ thống nội bộ ABC Bank]
        Core[Core Banking System]
        AML[AML/PEP/Blacklist DB]
    end

    subgraph External [Hệ thống kết nối bên ngoài]
        Telcos[Telco APIs]
        C06[CSDL Quốc gia C06/RAR]
        SMS[SMS/Email Gateway]
    end

    %% Luồng tương tác
    App -- "1. Gửi ảnh CCCD, Video quét mặt, OTP" --> Engine
    Engine -- "2. Gửi mã OTP / SMS thông báo" --> SMS
    Engine -- "3. Xác thực SĐT chính chủ" --> Telcos
    Engine -- "4. Kiểm tra danh sách đen & AML/PEP" --> AML
    Engine -- "5. Đối soát NFC/CSDL Dân cư" --> C06
    Engine -- "6. Khởi tạo thông tin CIF & Tài khoản" --> Core
```

#### 2.1.2 Giao diện hệ thống (System Interfaces)

*   **Giao diện người dùng (User Interface):** 
    *   Ứng dụng di động ABC Bank Mobile (chạy trên hệ điều hành Android/iOS).
    *   Giao diện cung cấp luồng onboarding trực quan: khung hướng dẫn chụp ảnh CCCD (mặt trước/mặt sau), kiểm tra độ sáng, góc chụp của ảnh; giao diện quét khuôn mặt động với các hướng dẫn trực tiếp (quay trái, quay phải, nháy mắt, mỉm cười); giao diện ký hợp đồng điện tử và nhập OTP.
*   **Giao diện phần cứng (Hardware Interface):**
    *   **Camera:** Sử dụng camera của thiết bị di động (độ phân giải tối thiểu 5MP) để thu giữ hình ảnh CCCD và thực hiện quét sinh trắc học khuôn mặt phục vụ kiểm tra thực thể sống (*Liveness Check*).
    *   **Đầu đọc NFC (Near-field Communication):** Sử dụng cảm biến NFC tích hợp trên các thiết bị di động tương thích để thực hiện đọc thông tin đã được ký số lưu trữ bên trong chip của thẻ CCCD gắn chip.
*   **Giao diện phần mềm (Software Interface):**
    *   **Core Banking API (RESTful):** Kết nối thời gian thực để thực hiện kiểm tra sự tồn tại của khách hàng, tạo lập mã CIF mới, mở tài khoản thanh toán và đăng ký dịch vụ ngân hàng điện tử.
    *   **Telco API:** Giao thức kết nối an toàn tới các nhà mạng viễn thông tại Việt Nam (Viettel, VinaPhone, MobiFone) để đối chiếu thông tin chủ thuê bao di động.
    *   **AML/PEP/Blacklist API:** Giao diện tra cứu cơ sở dữ liệu phòng chống rửa tiền, danh sách cấm vận và danh sách đen nội bộ.
    *   **C06 / National Citizen Database API:** Cổng kết nối được Bộ Công an cấp phép để đối soát dữ liệu CCCD gắn chip.
    *   **SMS/Email Gateway API:** Giao diện gọi dịch vụ gửi mã OTP và thư xác nhận đăng ký tài khoản thành công.
*   **Giao diện truyền thông (Communication Interface):**
    *   Toàn bộ kết nối giữa ứng dụng Client và máy chủ eKYC Engine bắt buộc truyền tải qua giao thức bảo mật nâng cao **HTTPS** kết hợp **TLS 1.3**.
    *   Áp dụng kỹ thuật **SSL Pinning** trên Client để ngăn chặn các cuộc tấn công nghe lén (Man-in-the-Middle). Dữ liệu PII của người dùng khi truyền đi bắt buộc phải được mã hóa.

---

### 2.2 USER CLASSES AND CHARACTERISTICS (Đặc điểm người dùng)

Hệ thống eKYC phục vụ và tương tác với các nhóm người dùng khác nhau được phân loại chi tiết theo bảng dưới đây:

| Nhóm Người Dùng | Đặc Điểm Đặc Trưng | Kỹ Năng Kỹ Thuật | Quyền Truy Cập Hệ Thống | Mức Độ Ưu Tiên |
| :--- | :--- | :--- | :--- | :--- |
| **Khách hàng cá nhân** *(Customer)* | Khách hàng mới có nhu cầu mở tài khoản thanh toán trực tuyến của ABC Bank. Đa dạng về độ tuổi (từ 15 tuổi trở lên), trình độ văn hóa và vị trí địa lý. | Sử dụng smartphone ở mức cơ bản (biết tải app, chụp ảnh, thao tác nhập liệu và nhận SMS). | Truy cập luồng đăng ký onboarding cá nhân; gửi ảnh chụp giấy tờ và quét mặt. Không có quyền truy cập vào bất kỳ trang quản trị nào. | **Mức 1 (Cao nhất)** - Hệ thống được thiết kế tối ưu hóa trải nghiệm cho đối tượng này. |
| **Giao dịch viên hậu kiểm** *(Fraud Analyst / Back-office)* | Nhân viên thuộc phòng Quản trị Rủi ro hoặc Vận hành Hậu kiểm của ABC Bank. Thực hiện kiểm tra định kỳ hoặc xử lý các trường hợp hệ thống eKYC cảnh báo rủi ro sinh trắc học/OCR. | Sử dụng thành thạo máy tính văn phòng, hệ thống web nội bộ của ngân hàng và hiểu rõ các quy tắc nghiệp vụ phòng chống gian lận. | Truy cập hệ thống Portal Hậu kiểm; xem log eKYC (ảnh chụp CCCD, kết quả so khớp khuôn mặt, điểm số gian lận). Phê duyệt hoặc từ chối các hồ sơ bị treo/Pending. | **Mức 2 (Trung bình)** - Chỉ can thiệp khi hệ thống tự động phát hiện nghi vấn hoặc kiểm định ngẫu nhiên. |
| **Quản trị viên hệ thống** *(System Admin)* | Nhân sự vận hành CNTT chịu trách nhiệm giám sát hệ thống eKYC Engine, cấu hình tham số bảo mật và vận hành hệ thống. | Kỹ năng kỹ thuật chuyên sâu về quản trị hệ thống, an ninh mạng, cơ sở dữ liệu và hạ tầng microservices (Kubernetes, Docker). | Toàn quyền cấu hình tham số hệ thống (ngưỡng so khớp Face Matching, số lần thử OTP tối đa, thiết lập blacklist IP/thiết bị). Xem báo cáo hoạt động hệ thống. | **Mức 3 (Cao)** - Đảm bảo tính liên tục, an toàn và sẵn sàng hoạt động của hệ thống. |
| **Đội ngũ tích hợp / phát triển** *(Developer / Integration Team)* | Đội ngũ lập trình viên nội bộ hoặc đối tác phát triển/bảo trì hệ thống eKYC Engine. | Chuyên sâu về lập trình phần mềm (NodeJS/Go/Java), thuật toán xử lý ảnh/AI (OCR, Liveness) và tích hợp API hệ thống ngân hàng. | Truy cập vào môi trường phát triển (Development) và môi trường thử nghiệm (Staging). Không được phép truy cập dữ liệu thật của khách hàng trên môi trường Production. | **Mức 4 (Trung bình)** - Hỗ trợ kỹ thuật, sửa lỗi hệ thống và tích hợp các phiên bản nâng cấp. |

---

### 2.3 CONSTRAINTS (Các giới hạn hệ thống)

Để đảm bảo hệ thống vận hành an toàn và hợp pháp trong môi trường Tài chính - Ngân hàng, hệ thống eKYC ABC Bank phải tuân thủ nghiêm ngặt các giới hạn sau:

#### 2.3.1 Giới hạn Pháp lý (Legal Constraints)
1.  **Thông tư 16/2020/TT-NHNN:** Tổng hạn mức giao dịch qua các tài khoản mở hoàn toàn bằng hình thức eKYC tự động không được vượt quá **100.000.000 VND (Một trăm triệu đồng) / tháng / khách hàng**. Để nâng hạn mức giao dịch lên không giới hạn, khách hàng bắt buộc phải thực hiện thêm bước xác thực NFC chip CCCD đối soát trực tiếp với dữ liệu dân cư của Bộ Công an hoặc thực hiện xác thực trực tiếp tại quầy giao dịch.
2.  **Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân:** 
    *   Hệ thống eKYC phải hiển thị rõ ràng điều khoản sử dụng dữ liệu sinh trắc học và thông tin cá nhân. Bắt buộc phải có hành động bấm chọn **"Tôi đồng ý" (Consent)** của khách hàng trước khi thu thập hình ảnh và dữ liệu quét khuôn mặt.
    *   Hệ thống phải hỗ trợ cơ chế cho phép khách hàng thu hồi quyền đồng ý sử dụng dữ liệu (khi có yêu cầu hợp lệ) và phải lưu trữ nhật ký xử lý dữ liệu (*Audit Logs*) để phục vụ thanh tra pháp lý.

#### 2.3.2 Giới hạn Kỹ thuật (Technical Constraints)
1.  **Hệ điều hành thiết bị cuối:** Ứng dụng ABC Bank Mobile chỉ hỗ trợ chạy trên các thiết bị di động sử dụng hệ điều hành Android từ phiên bản 8.0 trở lên và iOS từ phiên bản 14.0 trở lên.
2.  **Yêu cầu phần cứng camera:** Camera trước của thiết bị di động phải đạt độ phân giải tối thiểu là 5 Megapixels, hoạt động bình thường trong môi trường đủ ánh sáng để đảm bảo chất lượng hình ảnh sinh trắc học phục vụ OCR và đối khớp.
3.  **Tiêu chuẩn mã hóa và bảo mật dữ liệu:** 
    *   Tất cả các kết nối trao đổi dữ liệu định danh bắt buộc sử dụng giao thức HTTPS kết hợp TLS 1.3.
    *   Dữ liệu nhận dạng cá nhân nhạy cảm (PII) như: ảnh CCCD, vector đặc trưng khuôn mặt, họ tên và số CCCD khi lưu trữ vào Cơ sở dữ liệu phải được mã hóa bằng thuật toán **AES-256** ở mức cơ sở dữ liệu.

#### 2.3.3 Giới hạn Nghiệp vụ (Business Constraints)
1.  **Đối tượng phục vụ:** Hệ thống chỉ phục vụ khách hàng cá nhân mang quốc tịch Việt Nam, sở hữu thẻ Căn cước công dân (CCCD 9 số, 12 số hoặc CCCD gắn chip) hoặc Hộ chiếu gốc còn hạn sử dụng hợp pháp.
2.  **Tính hợp lệ của tài liệu:** Không chấp nhận ảnh chụp bản photocopy, hình ảnh bị chỉnh sửa kỹ thuật số, ảnh chụp lại từ màn hình thiết bị khác hoặc giấy tờ tùy thân đã bị cắt góc/hết hạn sử dụng.
3.  **Mức độ tự động:** Luồng đi Happy Path phải tự động hóa 100%. Bất kỳ hồ sơ nào bị nghi ngờ gian lận (Liveness Check thất bại hoặc điểm đối khớp dưới 80%) phải ngay lập tức bị từ chối tự động hoặc chuyển sang trạng thái chờ hậu kiểm bởi Giao dịch viên kiểm soát (đối với các lỗi kỹ thuật).

---

## 3. SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

### 3.1 MODULE 3.1 – ĐĂNG KÝ TÀI KHOẢN (Account Registration)
Mô-đun này đảm nhiệm các bước đăng ký ban đầu, xác thực thông tin liên hệ và kiểm tra tính hợp lệ của Số điện thoại trên hệ thống Core Banking của ABC Bank.

| FR-ID | Tên Chức Năng | Mô Tả Chi Tiết | Input | Output | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-1.1** | Nhập Số điện thoại & Email | Cho phép khách hàng nhập SĐT và địa chỉ Email trên giao diện đăng ký. Hệ thống tự động kiểm tra định dạng dữ liệu (SĐT Việt Nam có 10 chữ số với đầu số hợp lý; Email đúng cấu trúc quy chuẩn RFC 5322). | SĐT (chuỗi số), Email (chuỗi ký tự) nhập từ bàn phím người dùng. | Hợp lệ -> Cho phép chuyển bước tiếp theo.<br>Không hợp lệ -> Báo lỗi nhập liệu. | **Must Have** |
| **FR-1.2** | Tạo & gửi mã SMS OTP | Tự động sinh mã xác thực OTP ngẫu nhiên gồm 6 chữ số với thời gian hiệu lực là 120 giây (2 phút). Lưu trữ tạm thời vào cache hệ thống (Redis) và gọi cổng SMS Gateway gửi mã OTP đến số điện thoại đăng ký. | SĐT của khách hàng đã qua xác thực định dạng ở FR-1.1. | Mã OTP lưu cache hệ thống kèm TTL 120s.<br>Tin nhắn SMS chứa mã OTP gửi thành công. | **Must Have** |
| **FR-1.3** | Xác thực OTP & Khóa brute-force | Tiếp nhận mã OTP từ khách hàng và so sánh với mã trong cache. Nếu khớp, xác nhận hoàn thành bước đăng ký số điện thoại. Hệ thống đếm số lần nhập sai liên tiếp; nếu nhập sai vượt quá 3 lần liên tiếp, khóa SĐT đăng ký trong 24 giờ. | SĐT khách hàng, mã OTP do khách hàng nhập từ màn hình. | Xác thực thành công -> Trả về Token tạm thời để tiếp tục luồng.<br>Xác thực thất bại -> Báo lỗi; khóa SĐT trong 24h nếu sai quá 3 lần. | **Must Have** |
| **FR-1.4** | Kiểm tra SĐT tồn tại trên Core Banking | Gọi API kết nối với Core Banking của ABC Bank để truy vấn số điện thoại đăng ký. Nếu số điện thoại này đã liên kết với một CIF khách hàng đang hoạt động, chặn luồng đăng ký mới và điều hướng người dùng. | SĐT của khách hàng đã xác thực OTP thành công. | Số điện thoại chưa có -> Tiếp tục quy trình eKYC.<br>Số điện thoại đã tồn tại -> Hiển thị màn hình chặn, hướng dẫn đăng nhập/khôi phục mật khẩu. | **Must Have** |

---

### 3.2 MODULE 3.2 – UPLOAD & ĐỌC CCCD (OCR Module)
Mô-đun này xử lý việc chụp/tải ảnh giấy tờ tùy thân, phân loại, kiểm tra chất lượng ảnh, trích xuất thông tin tự động bằng OCR và phát hiện gian lận giấy tờ.

| FR-ID | Tên Chức Năng | Mô Tả Chi Tiết | Input | Output | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-2.1** | Phân biệt loại giấy tờ tùy thân | Phân tích ảnh chụp giấy tờ tải lên từ thiết bị để tự động nhận dạng và phân loại loại giấy tờ (CCCD 9 số cũ, CCCD 12 số không gắn chip, CCCD gắn chip mới, Hộ chiếu). | Ảnh chụp mặt trước và mặt sau (hoặc trang thông tin Hộ chiếu) của khách hàng. | Mã loại giấy tờ (ví dụ: CCCD_CHIP, CCCD_NO_CHIP, PASSPORT) hoặc Báo lỗi không nhận diện được. | **Must Have** |
| **FR-2.2** | Trích xuất thông tin bằng OCR | Trích xuất tự động các thông tin chữ viết/chữ số trên giấy tờ tùy thân thành dữ liệu text có cấu trúc (Họ và tên, Số định danh, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Ngày hết hạn). | Ảnh chụp mặt trước và mặt sau của giấy tờ tùy thân đã được phân loại ở FR-2.1. | Đối tượng dữ liệu JSON chứa thông tin trích xuất với độ chính xác ký tự đạt tối thiểu 98%. | **Must Have** |
| **FR-2.3** | Kiểm tra thời hạn hiệu lực giấy tờ | So sánh trường thông tin "Ngày hết hạn" trích xuất từ OCR với ngày hiện tại của hệ thống. Nếu giấy tờ tùy thân đã hết hạn tại thời điểm thực hiện eKYC, hệ thống tự động dừng luồng và báo lỗi. | Dữ liệu ngày hết hạn từ OCR và ngày giờ hiện tại của hệ thống. | Giấy tờ còn hạn -> Chuyển bước tiếp theo.<br>Giấy tờ hết hạn -> Từ chối tự động và hiển thị thông báo lỗi. | **Must Have** |
| **FR-2.4** | Kiểm tra chất lượng ảnh chụp | Đánh giá các chỉ số chất lượng ảnh chụp (độ sáng, độ sắc nét, phát hiện lóe sáng từ flash, mất góc giấy tờ). Kiểm tra sơ bộ ở client trước khi upload và kiểm tra sâu ở server. | File ảnh chụp giấy tờ tùy thân (mặt trước/mặt sau). | Ảnh đạt chuẩn -> Upload lên server.<br>Ảnh không đạt chuẩn -> Báo lỗi cụ thể (ví dụ: mất góc, ảnh mờ) và yêu cầu chụp lại. | **Must Have** |
| **FR-2.5** | Chống giả mạo giấy tờ tùy thân | Sử dụng mô hình AI phân tích ảnh chụp để phát hiện dấu hiệu giả mạo giấy tờ (chụp lại từ màn hình khác, giấy tờ photo màu/đen trắng, dấu hiệu cắt ghép ảnh, thay đổi nội dung chữ số kỹ thuật số). | Ảnh chụp giấy tờ tải lên từ camera thiết bị di động. | Hợp lệ -> Tiếp tục luồng eKYC.<br>Phát hiện giả mạo -> Từ chối mở tài khoản, gắn cờ nghi vấn gian lận cho hồ sơ và khóa thiết bị. | **Must Have** |

---

### 3.3 MODULE 3.3 – XÁC THỰC KHUÔN MẶT (Biometrics / Face Auth)
Mô-đun này chịu trách nhiệm xác thực thực thể sống của người dùng và đối khớp khuôn mặt của họ với ảnh chân dung trên giấy tờ tùy thân đã trích xuất ở bước OCR.

| FR-ID | Tên Chức Năng | Mô Tả Chi Tiết | Input | Output | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-3.1** | Kiểm tra thực thể sống (Liveness Detection) | Kết hợp **Passive Liveness** (phân tích chiều sâu, độ tương phản để phát hiện ảnh tĩnh, video tái tạo, mặt nạ) và **Active Liveness** (yêu cầu người dùng thực hiện hành động ngẫu nhiên: quay đầu, nháy mắt, mỉm cười) để xác thực người thật. | Video stream thời gian thực / chuỗi ảnh chụp chuyển động từ camera trước của thiết bị. | Kết quả xác thực: Đạt (người thật đang thao tác) hoặc Không đạt (phát hiện giả mạo sinh trắc). | **Must Have** |
| **FR-3.2** | So khớp khuôn mặt 1:1 (Face Matching) | Phân tích và trích xuất vector đặc trưng khuôn mặt của ảnh chụp Liveness (FR-3.1) và ảnh chân dung cắt ra từ giấy tờ tùy thân (FR-2.2). Thực hiện tính toán độ tương đồng giữa hai khuôn mặt. | Ảnh chân dung động (Liveness) và ảnh chân dung tĩnh trích xuất từ CCCD/Hộ chiếu. | Điểm số tương đồng tương quan (Confidence Score) từ 0% đến 100%. | **Must Have** |
| **FR-3.3** | Đối chiếu ngưỡng chấp nhận Face Match | So sánh điểm số Confidence Score ở FR-3.2 với ngưỡng cấu hình cứng mặc định là >= 80%. Nếu vượt ngưỡng, tự động phê duyệt sinh trắc. Nếu dưới ngưỡng, từ chối mở tài khoản tự động hoặc chuyển sang diện chờ hậu kiểm thủ công / Video KYC. | Confidence Score (FR-3.2) và ngưỡng cấu hình hệ thống (mặc định 80%). | Điểm >= 80% -> Đạt sinh trắc.<br>Điểm từ 70% - 79% -> Chuyển luồng hậu kiểm/Video KYC.<br>Điểm < 70% -> Từ chối tự động. | **Must Have** |

---

### 3.4 MODULE 3.4 – ĐỐI SOÁT & PHÒNG CHỐNG GIAN LẬN (Fraud & Compliance Module)
Mô-đun này thực hiện các cuộc gọi API đối soát dữ liệu chéo để giảm thiểu rủi ro gian lận, rửa tiền và giả mạo thông tin.

| FR-ID | Tên Chức Năng | Mô Tả Chi Tiết | Input | Output | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-4.1** | Đối chiếu thông tin thuê bao (Telco API) | Kết nối API với nhà mạng viễn thông dựa trên Số điện thoại đăng ký để đối soát xem Họ tên và Số CCCD của chủ thuê bao có trùng khớp hoàn toàn với thông tin trích xuất từ OCR của khách hàng hay không. | SĐT đăng ký, Họ tên, Số CCCD của khách hàng sau bước OCR. | Trùng khớp -> Trả về trạng thái chính chủ.<br>Không trùng khớp -> Cảnh báo rủi ro số điện thoại không chính chủ, chuyển sang hậu kiểm. | **Should Have** |
| **FR-4.2** | Đối soát danh sách AML/PEP/Blacklist | Gọi API tra cứu cơ sở dữ liệu quốc tế và nội bộ để rà soát xem khách hàng có thuộc danh sách phòng chống rửa tiền (AML), danh sách chính trị gia có ảnh hưởng (PEP), hoặc Blacklist nội bộ của ABC Bank. | Họ tên, Số CCCD, Ngày sinh của khách hàng. | Clear (Sạch) -> Tiếp tục luồng.<br>Trùng khớp (Matched) -> Từ chối mở tài khoản tự động, lưu log cảnh báo rủi ro AML gửi cho Compliance. | **Must Have** |
| **FR-4.3** | Chấm điểm gian lận thiết bị & mạng kết nối | Thu thập cấu hình phần cứng thiết bị (Device Fingerprint) và địa chỉ IP kết nối để phân tích điểm số rủi ro gian lận (phát hiện hành vi mở nhiều tài khoản trên cùng thiết bị, dải IP proxy/VPN bất thường). | Device ID, IP Address, OS, Browser, Geolocation. | Điểm số rủi ro gian lận (Fraud Score).<br>Điểm vượt ngưỡng an toàn -> Từ chối tự động mở tài khoản, tạm khóa thiết bị/IP. | **Should Have** |

---

### 3.5 MODULE 3.5 – KÝ HỢP ĐỒNG & KÍCH HOẠT TÀI KHOẢN (Account Activation & E-contract)
Mô-đun này quản lý quy trình ký hợp đồng điện tử và tự động tích hợp với Core Banking để hoàn thành mở CIF, cấp tài khoản thanh toán và thông báo tới khách hàng.

| FR-ID | Tên Chức Năng | Mô Tả Chi Tiết | Input | Output | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-5.1** | Khởi tạo mẫu hợp đồng điện tử | Hệ thống tự động tổng hợp thông tin định danh cá nhân của khách hàng đã qua xác thực để điền vào biểu mẫu hợp đồng mở tài khoản và sử dụng dịch vụ ngân hàng số của ABC Bank. | Thông tin khách hàng đã xác minh (Họ tên, Số CCCD, Ngày sinh, Địa chỉ), Biểu mẫu hợp đồng. | File PDF hợp đồng điện tử được khởi tạo và hiển thị trực tiếp cho khách hàng trên ứng dụng. | **Must Have** |
| **FR-5.2** | Ký hợp đồng bằng xác thực OTP | Sau khi khách hàng xem và đồng ý, hệ thống gửi mã OTP ký số. Khi khách hàng nhập OTP chính xác, hệ thống thực hiện ký số điện tử đóng dấu thời gian (Timestamp) vào hợp đồng PDF để lưu trữ pháp lý. | Lệnh đồng ý từ khách hàng, mã OTP ký số do khách hàng nhập từ màn hình Client. | Hợp đồng PDF có chữ ký số được lưu trữ vào hệ thống DMS.<br>Ghi nhận log ký kết thành công. | **Must Have** |
| **FR-5.3** | Tích hợp Core Banking khởi tạo dịch vụ | Tự động gọi API đồng bộ sang hệ thống Core Banking để thực hiện: Tạo hồ sơ khách hàng mới (CIF), cấp số tài khoản thanh toán và kích hoạt ứng dụng Ngân hàng số trực tuyến trong thời gian thực. | Thông tin khách hàng đã xác thực, ảnh chụp CCCD, ảnh sinh trắc học và hợp đồng đã ký số. | Mã CIF khách hàng, Số tài khoản thanh toán hoạt động bình thường, tài khoản E-Banking được kích hoạt. | **Must Have** |
| **FR-5.4** | SMS/Email thông báo kích hoạt | Tự động gửi SMS chúc mừng kèm số tài khoản thanh toán, và gửi Email đính kèm file hợp đồng mở tài khoản đã ký số kèm liên kết hướng dẫn kích hoạt đăng nhập E-Banking lần đầu. | Số điện thoại, Email, Số tài khoản của khách hàng. | Tin nhắn SMS và Email thông tin tài khoản được gửi thành công tới thông tin liên hệ của khách hàng. | **Must Have** |

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Dưới đây là các yêu cầu phi chức năng (Non-Functional Requirements) chi tiết nhằm đảm bảo tính bảo mật, hiệu năng ổn định, tính sẵn sàng cao và khả năng bảo trì tối ưu cho hệ thống eKYC của ABC Bank:

| NFR-ID | Nhóm | Tiêu Chí | Chỉ Tiêu Cụ Thể | Phương Pháp Kiểm Chứng |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-1.1** | **Security** (Bảo mật) | Mã hóa dữ liệu truyền tải (*In-transit Encryption*) | Toàn bộ các kết nối API giữa ứng dụng ABC Bank Mobile và máy chủ eKYC Engine bắt buộc chạy trên giao thức HTTPS kết hợp chuẩn bảo mật mã hóa **TLS 1.3**. Thực hiện cơ chế **SSL Pinning** trên Client để loại bỏ nguy cơ nghe lén dữ liệu. | Rà soát lỗ hổng kết nối SSL/TLS qua công cụ chuyên dụng (như Qualys SSL Labs). Kiểm tra bắt gói tin dữ liệu bằng Wireshark/Charles Proxy để chứng minh dữ liệu bị mã hóa hoàn toàn và kết nối bị chặn nếu bị giả mạo chứng thư số. |
| **NFR-1.2** | **Security** (Bảo mật) | Mã hóa dữ liệu lưu trữ (*At-rest Encryption*) | Toàn bộ dữ liệu định danh cá nhân nhạy cảm (PII) bao gồm ảnh chụp CCCD hai mặt, hình ảnh sinh trắc học khuôn mặt và dữ liệu khuôn mặt dạng vector phải được mã hóa bằng thuật toán **AES-256** ở mức cơ sở dữ liệu trước khi ghi xuống đĩa cứng vật lý. | Thực hiện Audit cơ sở dữ liệu (Database Encryption Audit). Thực hiện truy vấn dữ liệu thô trực tiếp từ bảng cơ sở dữ liệu để xác nhận các trường dữ liệu nhạy cảm hiển thị ở dạng chuỗi mã hóa bất khả đọc. |
| **NFR-1.3** | **Security** (Bảo mật) | An toàn ứng dụng di động (*Mobile App Hardening*) | Ứng dụng ABC Bank Mobile tích hợp công nghệ chống dịch ngược mã nguồn (Obfuscation), tự động chặn chức năng chụp ảnh màn hình và quay video màn hình trong suốt luồng eKYC. Hệ thống tự động phát hiện và khóa quyền sử dụng nếu chạy trên thiết bị đã bị Root (Android) hoặc Jailbreak (iOS). | Thực hiện kiểm thử xâm nhập (Penetration Testing) ứng dụng Client. Thử nghiệm dịch ngược gói cài đặt (.apk, .ipa), giả lập hành vi chụp màn hình và cài đặt chạy thử ứng dụng trên thiết bị đã root/jailbreak. |
| **NFR-1.4** | **Security** (Bảo mật) | Tiêu chuẩn bảo mật tuân thủ (*Compliance Standards*) | Hệ thống đạt tiêu chuẩn bảo mật dữ liệu thẻ thanh toán quốc tế **PCI-DSS v4.0** và đạt tiêu chuẩn an toàn thông tin cấp độ 3 theo quy định của nhà nước Việt Nam (Nghị định 85/2016/NĐ-CP và Thông tư 06/2023/TT-BTTTT). | Đánh giá, kiểm định và cấp chứng nhận định kỳ hàng năm bởi Đơn vị đánh giá độc lập (QSA - Qualified Security Assessor). |
| **NFR-2.1** | **Performance** (Hiệu năng) | Thời gian xử lý OCR | Thời gian phản hồi của API xử lý nhận dạng và trích xuất OCR từ lúc server nhận ảnh CCCD đến khi trả về kết quả JSON cho Client phải nhỏ hơn **1.5 giây** (trong điều kiện chất lượng mạng đạt tối thiểu 3G/4G). | Thực hiện kiểm thử hiệu năng tải cao (Load Testing), đo lường thời gian phản hồi (Response Time) ở mức tải 200 TPS bình thường. |
| **NFR-2.2** | **Performance** (Hiệu năng) | Thời gian xác thực sinh trắc học | Thời gian xử lý so khớp khuôn mặt 1:1 (Face Matching) kết hợp kiểm tra thực thể sống (Liveness Check) phải nhỏ hơn **2.0 giây** cho một yêu cầu giao dịch. | Đo lường thời gian xử lý API trên Log server tập trung và thực hiện kiểm thử hiệu năng API sinh trắc học dưới dạng độc lập. |
| **NFR-2.3** | **Performance** (Hiệu năng) | Tổng thời gian thực hiện toàn luồng | Tổng thời gian xử lý của toàn bộ hệ thống eKYC từ bước nhập mã OTP xác thực, trích xuất OCR, sinh trắc học, đối soát dữ liệu đến kích hoạt tài khoản trên Core Banking phải nhỏ hơn **10 giây** (không tính thời gian khách hàng tự thao tác trên thiết bị). | Thực hiện kiểm thử tích hợp đầu cuối (End-to-End Automated Testing), ghi nhận thời gian chạy của luồng Happy Path qua các log giao dịch. |
| **NFR-2.4** | **Performance** (Hiệu năng) | Khả năng chịu tải (*Throughput*) | Hệ thống eKYC Engine đáp ứng xử lý tối thiểu **200 TPS** trong điều kiện hoạt động bình thường và tự động mở rộng hạ tầng đáp ứng tối đa **1,000 TPS** tại giờ cao điểm mà không bị sập hay trễ dịch vụ quá 10%. | Thực hiện Stress Testing (Kiểm thử áp lực) tăng tải từ 200 TPS lên 1,000 TPS bằng công cụ JMeter hoặc Locust trong 30 phút liên tục. |
| **NFR-3.1** | **Availability** (Sẵn sàng) | Cam kết dịch vụ (*SLA Uptime*) | Độ sẵn sàng hoạt động của toàn bộ hệ thống eKYC phải đạt tối thiểu **99.9%** (Uptime 24/7/365), tương ứng tổng thời gian ngừng hoạt động (downtime) không mong muốn tối đa là **8.76 giờ / năm**. | Thống kê thời gian hoạt động hệ thống hàng tháng bằng các công cụ giám sát dịch vụ (như UptimeRobot hoặc Prometheus). |
| **NFR-3.2** | **Availability** (Sẵn sàng) | Kiến trúc dự phòng thảm họa (*Redundancy*) | Hệ thống được triển khai theo mô hình **Active-Active** đồng thời tại hai trung tâm dữ liệu độc lập vật lý: Trung tâm dữ liệu chính (DC) và Trung tâm dữ liệu dự phòng thảm họa (DR). Dữ liệu được đồng bộ hóa thời gian thực giữa hai DC. | Thực hiện diễn tập diễn kịch bản thảm họa (Disaster Recovery Simulation Drill), giả lập ngắt hoàn toàn kết nối của DC chính để đo lường khả năng tự động chuyển mạch giao dịch sang DR mà không gián đoạn dịch vụ. |
| **NFR-3.3** | **Availability** (Sẵn sàng) | Kiến trúc hệ thống & Tự động co giãn | Hệ thống được xây dựng trên kiến trúc Microservices và triển khai trên nền tảng Kubernetes (K8s). Cấu hình cơ chế tự động co giãn Pod (Horizontal Pod Autoscaler - HPA) dựa trên các chỉ số tài nguyên CPU/Memory và số lượng TPS thực tế. | Thiết lập kịch bản Load test tăng TPS đột biến để quan sát hành vi tự động nhân bản (Scale-up) và thu hẹp (Scale-down) các container của dịch vụ trên cụm K8s. |
| **NFR-3.4** | **Availability** (Sẵn sàng) | Không điểm lỗi đơn lẻ (*No SPOF*) | Thiết kế kiến trúc loại bỏ hoàn toàn các Điểm lỗi đơn lẻ (Single Point of Failure) ở tất cả các lớp: Load Balancer dự phòng High Availability, DB Cluster có Replication, API Nodes chạy song song. | Thực hiện kiểm thử phá hủy (Chaos Engineering) bằng cách ngắt ngẫu nhiên một Node cơ sở dữ liệu hoặc một service container đang hoạt động để kiểm tra khả năng tự phục hồi của cụm hệ thống. |
| **NFR-4.1** | **Usability** (Khả dụng) | Thời gian hoàn thành giao dịch | Thiết kế quy trình định danh eKYC tối ưu để đảm bảo một khách hàng thông thường hoàn thành toàn bộ luồng đăng ký trực tuyến (bao gồm cả thao tác thủ công) trong thời gian dưới **5 phút**. | Thực hiện kiểm thử trải nghiệm thực tế (Usability Testing) với nhóm người dùng thử nghiệm mẫu, đo lường thời gian thao tác trung bình của họ trên ứng dụng. |
| **NFR-4.2** | **Usability** (Khả dụng) | Giao diện hướng dẫn trực quan | Giao diện ứng dụng di động phải có hình ảnh hướng dẫn tĩnh và ảnh động (Animation/GIF) mô phỏng thao tác chụp ảnh CCCD đúng khoảng cách, góc độ và các thao tác sinh trắc khuôn mặt (nháy mắt, quay đầu) để tránh người dùng thao tác sai. | Đo lường tỷ lệ lỗi thao tác của người dùng trên hệ thống Analytics (như Firebase Analytics). Nếu tỷ lệ lỗi chụp lại giấy tờ/quét lại khuôn mặt giảm dưới 5% thì chỉ tiêu đạt yêu cầu. |
| **NFR-5.1** | **Maintainability** (Bảo trì) | Quản lý nhật ký hệ thống tập trung | Toàn bộ logs hệ thống (System logs, Access logs, Audit logs) được thu thập, xử lý và lưu trữ tập trung về cụm hệ thống ELK Stack (Elasticsearch, Logstash, Kibana) hoặc tương đương để dễ dàng rà soát lỗi và truy vấn bảo mật. | Kiểm tra việc tìm kiếm log theo mã định danh giao dịch (Request ID) trên Dashboard Kibana, xác nhận log được đẩy lên đầy đủ từ các microservices khác nhau trong thời gian thực. |
| **NFR-5.2** | **Maintainability** (Bảo trì) | Quản lý cấu hình tham số động | Các tham số vận hành cốt lõi của hệ thống (ngưỡng so khớp khuôn mặt, số lần giới hạn thử lại OTP, thời gian khóa tài khoản) phải được lưu trữ dạng cấu hình động trên Database và quản lý qua Admin Portal. Thay đổi tham số phải có hiệu lực ngay lập tức mà không cần biên dịch lại mã nguồn hay khởi động lại dịch vụ. | Thực hiện thay đổi ngưỡng so khớp khuôn mặt trên Portal Admin từ 80% thành 85%, sau đó gọi API kiểm tra để xác nhận hệ thống áp dụng ngay ngưỡng mới mà không cần re-deploy. |

---

## 5. VISUAL DIAGRAM (SƠ ĐỒ TRỰC QUAN HỆ THỐNG)

Dưới đây là sơ đồ Use Case của hệ thống eKYC mô tả tương tác giữa Khách hàng (Tác nhân chính) với các chức năng nghiệp vụ cốt lõi trong hệ thống và cách thức hệ thống kết nối với các đối tác liên kết bên ngoài để tự động hóa quy trình:

```mermaid
graph LR
    %% Primary Actor
    Customer((Khách hàng <br> Customer))

    %% Supporting / External Systems
    Core[Core Banking System]
    Telco[Telco APIs]
    C06_AML[CSDL Dân cư & AML/PEP]
    SMS_Email[SMS/Email Gateway]

    %% System Boundary
    subgraph Boundary [Hệ thống eKYC ABC Bank]
        UC1((UC1: Đăng ký & <br> Xác thực OTP))
        UC2((UC2: Chụp và <br> tải lên ảnh CCCD))
        UC3((UC3: OCR trích xuất <br> thông tin CCCD))
        UC4((UC4: Thực hiện <br> Liveness Check))
        UC5((UC5: Thực hiện <br> Face Matching))
        UC6((UC6: Đối soát <br> AML/PEP/Telco))
        UC7((UC7: Ký hợp đồng <br> điện tử))
        UC8((UC8: Kích hoạt <br> tài khoản & Thông báo))
    end

    %% Customer Relationships
    Customer --> UC1
    Customer --> UC2
    Customer --> UC4
    Customer --> UC7

    %% Dependencies and System Flows
    UC1 -.-> SMS_Email
    UC2 -.-> UC3
    UC3 -.-> C06_AML
    UC4 -.-> UC5
    UC5 -.-> C06_AML
    UC6 -.-> Telco
    UC6 -.-> C06_AML
    UC7 -.-> UC8
    UC8 -.-> Core
    UC8 -.-> SMS_Email
```

### Mô tả sơ đồ Use Case:
Sơ đồ Use Case thể hiện hành trình của tác nhân **Khách hàng** từ bước khởi đầu (UC1: Đăng ký & Xác thực OTP) thông qua các tương tác vật lý trực tiếp với thiết bị như tải ảnh giấy tờ (UC2) và quét sinh trắc khuôn mặt (UC4), cho đến bước xác nhận pháp lý (UC7: Ký hợp đồng điện tử). Hệ thống eKYC đóng vai trò điều phối trung gian, tự động gọi các dịch vụ nền để thực hiện OCR (UC3), đối khớp sinh trắc (UC5) và rà soát phòng chống gian lận (UC6) thông qua các kết nối API tới **Cơ sở dữ liệu dân cư quốc gia**, **cổng tra cứu AML/PEP**, và các **nhà mạng Telcos**. Khi tất cả các bước xác minh thành công, hệ thống tự động kích hoạt tài khoản trực tiếp trên **Core Banking** (UC8) và gửi thông tin xác nhận qua SMS/Email Gateway mà không cần bất kỳ sự can thiệp thủ công nào của con người.

---

## 6. APPENDIX: DANH SÁCH TỪ VIẾT TẮT BỔ SUNG (PHỤ LỤC THUẬT NGỮ)

Bảng dưới đây bổ sung các thuật ngữ kỹ thuật, hạ tầng và tiêu chuẩn an toàn thông tin xuất hiện trong các phần sau của tài liệu SRS:

| Thuật Ngữ / Viết Tắt | Cụm Từ Đầy Đủ (Tiếng Anh) | Giải Nghĩa Tiếng Việt |
| :--- | :--- | :--- |
| **AES-256** | Advanced Encryption Standard 256-bit | Tiêu chuẩn mã hóa nâng cao sử dụng độ dài khóa 256 bit để bảo vệ dữ liệu lưu trữ tĩnh nhạy cảm. |
| **HPA** | Horizontal Pod Autoscaler | Cơ chế tự động co giãn số lượng Pods theo chiều ngang dựa trên tải hệ thống trong cụm Kubernetes. |
| **DC / DR** | Data Center / Disaster Recovery | Trung tâm dữ liệu vận hành chính (DC) và Trung tâm dữ liệu phục hồi sau thảm họa (DR). |
| **SSL Pinning** | Secure Sockets Layer Pinning | Kỹ thuật bảo mật cứng chứng thư số ở Client giúp chống lại các cuộc tấn công thay thế proxy hay giả danh máy chủ (MitM). |
| **SPOF** | Single Point of Failure | Điểm lỗi đơn lẻ - Một vị trí trong hệ thống mà nếu xảy ra sự cố tại đó sẽ làm ngưng hoạt động toàn bộ hệ thống. |
| **UAT** | User Acceptance Testing | Giai đoạn kiểm thử chấp nhận sản phẩm bởi người dùng hoặc khách hàng nghiệp vụ trước khi Golive. |
| **MitM** | Man-in-the-Middle | Phương thức tấn công xen giữa (nghe lén, đánh tráo gói tin giữa máy khách và máy chủ). |
| **ELK Stack** | Elasticsearch - Logstash - Kibana | Bộ giải pháp quản lý logs tập trung (thu thập, lưu trữ, chỉ mục hóa và trực quan hóa dữ liệu logs). |
| **REST** | Representational State Transfer | Phong cách kiến trúc mạng phổ biến dùng để xây dựng các API truyền nhận dữ liệu nhẹ qua HTTP/JSON. |
