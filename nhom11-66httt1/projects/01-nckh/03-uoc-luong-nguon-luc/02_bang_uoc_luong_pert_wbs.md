# 02. Bảng Ước Lượng PERT Theo WBS

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Dương Thế Sơn — MSSV: `2451160821` — Vai trò: `Thành viên (BA / Dev)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](./01_co_cau_va_nang_luc_nguon_luc.md)
- **Phiên bản:** `1.0`

---

## 1. Cơ sở phương pháp và giả định ước lượng

### 1.1. Công thức ước lượng 3 điểm PERT

Để phản ánh mức độ bất định khi vừa nghiên cứu – thực nghiệm **Agent-first IDE** vừa phát triển **ứng dụng Web quản lý và xếp ghép phòng KTX Trường Đại học Thủy Lợi**, tài liệu áp dụng phương pháp ước lượng 3 điểm **PERT (Program Evaluation and Review Technique)** cho toàn bộ **31 gói công việc (Work Packages)** ở Cấp 3 của WBS:

- **O (Optimistic — Lạc quan):** Thời lượng công sức tối thiểu trong điều kiện thuận lợi nhất (đủ ngữ cảnh, quy tắc prompt chuẩn, Agent-first IDE sinh mã/tài liệu khớp ngay, ít lỗi phát sinh).
- **M (Most Likely — Khả dĩ nhất):** Thời lượng công sức thực tế có xác suất xảy ra cao nhất trong điều kiện làm việc bình thường của nhóm sinh viên năm học `66HTTT1`, có tính đến khâu con người rà soát và hiệu chỉnh đầu ra của Agent.
- **P (Pessimistic — Bi quan):** Thời lượng công sức trong điều kiện bất lợi (Agent suy diễn sai ngữ cảnh/hallucination phải viết lại, xung đột ràng buộc thuật toán, phát sinh lỗi tích hợp hoặc giới hạn quota gói miễn phí).

Các chỉ số thống kê của từng gói công việc và toàn dự án được tính theo công thức:

- **Giá trị kỳ vọng (Expected Effort):** `E = (O + 4 × M + P) / 6`
- **Độ lệch chuẩn (Standard Deviation):** `σ = (P - O) / 6`
- **Phương sai (Variance):** `σ² = ((P - O) / 6)²`
- **Tổng hợp ở cấp giai đoạn và toàn dự án:** `E_tổng = Σ E_i`, `σ²_tổng = Σ σ_i²`, `σ_tổng = √(Σ σ_i²)`
- **Các mức khoảng tin cậy (theo phân phối chuẩn cho tổng dự án):**
  - Khoảng tin cậy `68.27%`: `E_tổng ± 1 × σ_tổng`
  - Khoảng tin cậy `95.45%`: `E_tổng ± 2 × σ_tổng` *(mức khuyến nghị để xác định quỹ dự phòng)*
  - Khoảng tin cậy `99.73%`: `E_tổng ± 3 × σ_tổng`

### 1.2. Đơn vị đo và giả định nền tảng

1. **Đơn vị ước lượng:** Toàn bộ bảng ước lượng sử dụng đơn vị **giờ công (person-hours)**. Quy đổi tham chiếu: `1 ngày công chuẩn = 8 giờ`, `1 buổi làm việc bán thời gian của sinh viên = 4 giờ`.
2. **Năng lực làm việc của đội dự án:** Nhóm gồm **04 thành viên** lớp `66HTTT1` làm việc bán thời gian song song với lịch học chuyên ngành (~8–10 giờ/tuần/thành viên trong khung thời gian 10–12 tuần học phần/NCKH, tương đương quỹ năng lực tham chiếu khoảng **320–480 giờ công**).
3. **Tác động của Agent-first IDE:** Thời lượng ước lượng đã bao gồm chi phí thiết lập ngữ cảnh (rules/prompts), tương tác với Agent và **100% khâu con người kiểm duyệt, sửa lỗi trước khi commit** theo ràng buộc tại [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md).
4. **Quy ước phân bổ công sức trực tiếp (`R`) và quản trị/kiểm duyệt (`A`/`C`):**
   - Bảng PERT chi tiết dưới đây phản ánh **công sức thực thi trực tiếp** của 31 gói công việc (gắn với vai trò `R` trong RACI; khi một gói có nhiều người cùng giữ `R`, phần thống kê sơ bộ ở Mục 4 chia đều theo số lượng `R` của gói đó).
   - Công sức điều phối, họp nhóm, nghiệm thu chéo và kiểm duyệt chất lượng (`A`/`C` Overhead) được ước tính riêng ở mức **~10% tổng `E`** để tránh làm méo tổng PERT kỹ thuật và làm đầu vào minh bạch cho tệp [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md).
5. **Ngân sách tài chính:** **0 VNĐ** (tận dụng máy tính cá nhân, Agent-first IDE gói miễn phí/hỗ trợ sinh viên, GitHub và ngăn xếp Web/CSDL mã nguồn mở).
6. **Quy ước làm tròn:** Mọi giá trị tổng theo giai đoạn (`1.1`–`1.6`) và tổng toàn dự án được cộng từ giá trị chính xác trước khi làm tròn 2 chữ số thập phân; do đó cộng thủ công các số hiển thị ở cột `E` hoặc `σ²` có thể chênh lệch `±0.01–0.05` do làm tròn.

---

## 2. Bảng ước lượng PERT chi tiết theo 31 gói công việc WBS

### 2.1. Giai đoạn 1.1 — Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE (4 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** | Xác định mục tiêu và phạm vi dự án | `D03` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Markdown, Agent-first IDE, GitHub | 5 | 8 | 12 | 8.17 | 1.17 | 1.36 | Tổng hợp bối cảnh KTX ĐH Thủy Lợi, mục tiêu SMART, In/Out-of-Scope; rủi ro phải chỉnh lại ranh giới đề tài theo góp ý GVHD. |
| **1.1.2** | Xác định đối tượng sử dụng và các bên liên quan | `D03` | `Must` | **R:** Huy<br>**A:** Nga | Markdown, Google Docs/Meet | 3 | 5 | 8 | 5.17 | 0.83 | 0.69 | Phân tích 05 nhóm bên liên quan (`ST01`–`ST05`) và 02 vai trò người dùng; rủi ro sót kỳ vọng nghiệp vụ KTX. |
| **1.1.3** | Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi | `D03` | `Must` | **R:** Nga, Tiến Anh<br>**A:** Nga | Markdown, Excel, GitHub | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phân rã 31 gói WBS 3 cấp, ánh xạ 1-1 sang RACI và thiết kế quy trình Change Request; tốn thời gian rà soát chéo giữa 4 thành viên. |
| **1.1.4** | Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE | `D01` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Agent-first IDE, Markdown | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Nghiên cứu cơ chế agentic workflow, context, rules/skills và thử nghiệm bộ mẫu prompt qua 03 giai đoạn; rủi ro khác biệt phiên bản IDE/quota. |
| **Cộng 1.1** | **Tổng giai đoạn 1.1 (4 gói)** | `D01, D03` | — | — | — | **26** | **39** | **60** | **40.33** | **2.97** | **8.83** | Độ lệch chuẩn giai đoạn `σ = √8.83 = 2.97` giờ. |

### 2.2. Giai đoạn 1.2 — Khảo sát và phân tích yêu cầu (4 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.2.1** | Khảo sát quy trình quản lý ký túc xá | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Tài liệu quy chế KTX, Draw.io/Mermaid | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Tham khảo quy trình đăng ký nội trú, xét duyệt và xếp phòng ĐH Thủy Lợi; rủi ro thiếu thông tin ngoại lệ chuyển/trả phòng. |
| **1.2.2** | Thu thập và phân tích yêu cầu chức năng | `D04` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Markdown, PlantUML/Mermaid | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Đặc tả SRS bao phủ 100% chức năng In-Scope và sơ đồ Use Case cho 02 vai trò; rủi ro Agent sinh đặc tả thiếu ràng buộc kiểm tra dữ liệu. |
| **1.2.3** | Phân tích yêu cầu phi chức năng | `D04` | `Must` | **R:** Tiến Anh<br>**A:** Nga | Markdown, Checklist QA | 4 | 6 | 10 | 6.33 | 1.00 | 1.00 | Xác định ngưỡng đo: 100% ràng buộc cứng, xếp 200+ SV < 5 giây, bảo mật dữ liệu giả lập, responsive UI; dễ phát sinh bổ sung tiêu chí đo. |
| **1.2.4** | Xác định mức độ ưu tiên của các yêu cầu (MoSCoW) | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Markdown, Excel | 3 | 4 | 7 | 4.33 | 0.67 | 0.44 | Phân loại Must/Should/Could/Won't Have khớp WBS; rủi ro tranh luận phạm vi giữa `Should` và `Could` (mục `1.4.12`). |
| **Cộng 1.2** | **Tổng giai đoạn 1.2 (4 gói)** | `D04` | — | — | — | **21** | **31** | **49** | **32.33** | **2.45** | **6.00** | Độ lệch chuẩn giai đoạn `σ = √6.00 = 2.45` giờ. |

### 2.3. Giai đoạn 1.3 — Thiết kế hệ thống (3 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.3.1** | Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF) | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, MySQL/PostgreSQL, Draw.io | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Thiết kế kiến trúc Frontend–Backend–DB, ERD ≥ 3NF (khu, tầng, phòng, giường, sinh viên, hồ sơ, phân phòng, lịch sử); rủi ro chuẩn hóa sai quan hệ giường–hồ sơ. |
| **1.3.2** | Thiết kế giao diện người dùng | `D04` | `Must` | **R:** Sơn<br>**A:** Nga | Figma (free), Agent-first IDE | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Thiết kế wireframe/mockup responsive cho cả Admin KTX và Sinh viên (đặc biệt màn hình xếp phòng & cảnh báo xung đột); rủi ro sửa bố cục nhiều lần. |
| **1.3.3** | Thiết kế quy trình nghiệp vụ và phân quyền | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Mermaid/PlantUML, Markdown | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Xây dựng sequence/activity diagram, đặc tả API và ma trận phân quyền RBAC; rủi ro không đồng bộ contract API giữa Frontend và Backend. |
| **Cộng 1.3** | **Tổng giai đoạn 1.3 (3 gói)** | `D04` | — | — | — | **24** | **35** | **54** | **36.33** | **2.92** | **8.56** | Độ lệch chuẩn giai đoạn `σ = √8.56 = 2.92` giờ. |

### 2.4. Giai đoạn 1.4 — Phát triển ứng dụng (12 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.4.1** | Xây dựng chức năng tài khoản và quản lý người dùng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Node.js/Python, DB | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Đăng nhập, đăng xuất, phân quyền 02 vai trò (Ban quản lý KTX, Sinh viên), bảo mật phiên; rủi ro lỗi middleware phân quyền. |
| **1.4.2** | Xây dựng chức năng quản lý thông tin sinh viên | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | CRUD hồ sơ sinh viên (MSSV, giới tính, khóa/ngành, ưu tiên, thói quen sinh hoạt); Agent hỗ trợ tốt CRUD nên biên độ thấp. |
| **1.4.3** | Xây dựng chức năng quản lý tòa nhà, tầng và phòng | `D05` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 8 | 11 | 16 | 11.33 | 1.33 | 1.78 | Quản lý phân cấp tòa/khu – tầng – phòng – giường, sức chứa tối đa, giới tính quy định, trạng thái; rủi ro logic tính chỗ trống thực tế. |
| **1.4.4** | Xây dựng chức năng đăng ký ở ký túc xá và khảo sát nguyện vọng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Frontend/Backend | 7 | 10 | 15 | 10.33 | 1.33 | 1.78 | Biểu mẫu đăng ký nội trú và khảo sát thói quen (giờ ngủ, độ yên tĩnh, học tập); rủi ro validate đầu vào thiếu chặt chẽ. |
| **1.4.5** | Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Lọc danh sách, kiểm tra đối tượng ưu tiên, duyệt/từ chối hồ sơ theo trạng thái; rủi ro trùng hồ sơ đăng ký trong cùng kỳ. |
| **1.4.6** | Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm) | `D05` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Python/Node.js | 14 | 20 | 32 | 21.00 | 3.00 | 9.00 | Mô-đun lõi phức tạp nhất: bảo đảm 100% ràng buộc cứng, tối ưu điểm tương đồng thói quen/ưu tiên và đạt < 5 giây với 200+ SV; phương sai cao nhất (`9.00`). |
| **1.4.7** | Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công | `D05` | `Should` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phê duyệt, hoán đổi, chuyển phòng thủ công kèm cảnh báo xung đột giới tính/sức chứa; rủi ro lỗi transaction khi hoán đổi 2 sinh viên. |
| **1.4.8** | Xây dựng chức năng tra cứu kết quả xếp phòng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 4 | 6 | 10 | 6.33 | 1.00 | 1.00 | Tra cứu phòng, vị trí giường, bạn cùng phòng theo quyền người dùng; rủi ro lộ thông tin sinh viên ngoài phòng nếu lọc sai quyền. |
| **1.4.9** | Xây dựng chức năng lưu lịch sử và chuyển phòng | `D05` | `Should` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Ghi nhật ký thay đổi trạng thái hồ sơ và lịch sử chuyển/đổi phòng; rủi ro mất nhất quán giữa bảng phân phòng hiện hành và bảng lịch sử. |
| **1.4.10** | Xây dựng chức năng thông báo kết quả | `D05` | `Should` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 4 | 6 | 9 | 6.17 | 0.83 | 0.69 | Thông báo nội bộ trong ứng dụng khi xét duyệt hồ sơ hoặc xếp/chuyển phòng; phạm vi gọn, ít phụ thuộc ngoài. |
| **1.4.11** | Xây dựng chức năng thống kê tình trạng sử dụng phòng và xuất danh sách | `D05` | `Should` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Chart/CSV Export | 7 | 10 | 16 | 10.50 | 1.50 | 2.25 | Dashboard tỷ lệ lấp đầy theo khu/tầng/phòng và xuất danh sách CSV/Excel; rủi ro sai lệch tổng hợp hoặc lỗi font UTF-8 khi xuất CSV/Excel. |
| **1.4.12** | Xây dựng chức năng AI gợi ý phòng phù hợp *(Could Have)* | `D05` | `Could` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Scoring/Heuristic API | 8 | 12 | 22 | 13.00 | 2.33 | 5.44 | Tính năng mở rộng dựa trên điểm tương đồng thói quen & phòng trống; phụ thuộc kết quả `1.4.6` và quỹ thời gian còn lại (`Could Have`). |
| **Cộng 1.4** | **Tổng giai đoạn 1.4 (12 gói)** | `D05` | — | — | — | **84** | **122** | **192** | **127.33** | **5.57** | **31.06** | Độ lệch chuẩn giai đoạn `σ = √31.06 = 5.57` giờ (chiếm tỷ trọng công sức lớn nhất dự án). |

### 2.5. Giai đoạn 1.5 — Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm (5 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.5.1** | Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Python/Script sinh dữ liệu, Excel, Markdown | 8 | 11 | 16 | 11.33 | 1.33 | 1.78 | Sinh ≥ 200 hồ sơ sinh viên giả lập, ≥ 30 phòng, ≥ 02 khu nhà và bộ test case chức năng/biên; rủi ro thiếu các ca biên ràng buộc giới tính/đối tượng ưu tiên. |
| **1.5.2** | Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Test framework, Trình duyệt, Postman/API | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Thực thi kiểm thử đơn vị/chức năng và end-to-end từ đăng ký đến xuất danh sách; rủi ro phải chạy hồi quy nhiều vòng sau khi dev sửa lỗi. |
| **1.5.3** | Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng (< 5 giây) | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Script benchmark, Test RBAC | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Kiểm chứng 0% vi phạm ràng buộc cứng, kiểm tra phân quyền Admin/SV và đo thời gian xếp 200+ SV < 5 giây; rủi ro phát hiện nút thắt truy vấn DB. |
| **1.5.4** | Sửa lỗi và hoàn thiện ứng dụng | `D05, D06` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Agent-first IDE, Git/GitHub | 10 | 16 | 28 | 17.00 | 3.00 | 9.00 | Khắc phục các bug phát hiện ở `1.5.2`–`1.5.3` để đạt ≥ 90% test case Pass (High/Medium) và 0 blocker; độ bất định cao (`σ² = 9.00`) do phụ thuộc số lỗi thực tế. |
| **1.5.5** | Tổng hợp nhật ký và đánh giá định lượng hiệu quả Agent-first IDE | `D02` | `Must` | **R:** Nga, Tiến Anh<br>**A:** Nga | Excel, Markdown, Nhật ký thực nghiệm | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phân tích ≥ 03 chỉ số định lượng (thời gian hoàn thành, số lỗi phát sinh/được sửa, tỷ lệ đầu ra đạt chuẩn sau kiểm duyệt) và hallucination; rủi ro thiếu log chi tiết nếu không ghi đều từ đầu. |
| **Cộng 1.5** | **Tổng giai đoạn 1.5 (5 gói)** | `D02, D05, D06` | — | — | — | **44** | **65** | **102** | **67.67** | **4.51** | **20.33** | Độ lệch chuẩn giai đoạn `σ = √20.33 = 4.51` giờ. |

### 2.6. Giai đoạn 1.6 — Triển khai, báo cáo tổng kết và nghiệm thu (3 gói)

| Mã WBS | Gói công việc | Bàn giao | Ưu tiên | Nhân lực chính (R / A) | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.6.1** | Chuẩn bị môi trường và triển khai bản demo ứng dụng | `D05` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Windows 11, Git, Docker/Local env, Markdown | 5 | 8 | 14 | 8.50 | 1.50 | 2.25 | Đóng gói mã nguồn trong `src/`, viết hướng dẫn `.env.example`, script seed dữ liệu và kiểm tra chạy sạch trên máy khác; rủi ro lệch phiên bản môi trường giữa các máy. |
| **1.6.2** | Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH | `D07` | `Must` | **R:** Nga, Sơn<br>**A:** Nga | Word/LaTeX, Markdown, Draw.io | 12 | 18 | 26 | 18.33 | 2.33 | 5.44 | Hoàn thiện báo cáo tổng kết NCKH đúng chuẩn quy định, tài liệu HDSD cho 02 vai trò và hồ sơ QLDA; rủi ro phải chỉnh sửa hình thức và bổ sung số liệu theo phản hồi GVHD. |
| **1.6.3** | Thiết kế slide thuyết trình, kịch bản demo và nghiệm thu bàn giao | `D08` | `Must` | **R:** Nga, Tiến Anh, Huy, Sơn<br>**A:** Nga | PowerPoint/Canva, GitHub PR | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Thiết kế slide bảo vệ (10–15 phút), tập duyệt kịch bản demo trực tiếp, rà soát checklist nhánh `nhom11-66httt1` và mở Pull Request; rủi ro phát sinh lỗi demo khi chạy thử toàn luồng. |
| **Cộng 1.6** | **Tổng giai đoạn 1.6 (3 gói)** | `D05, D07, D08` | — | — | — | **25** | **38** | **58** | **39.17** | **3.24** | **10.47** | Độ lệch chuẩn giai đoạn `σ = √10.47 = 3.24` giờ. |

---

## 3. Tổng hợp ước lượng PERT theo giai đoạn và khoảng tin cậy

### 3.1. Bảng tổng hợp 6 giai đoạn toàn dự án

| Giai đoạn WBS | Số gói | Sản phẩm bàn giao | O (giờ) | M (giờ) | P (giờ) | E (giờ) | Tỷ trọng E (%) | Quy đổi ngày công (8h) | σ² | σ (giờ) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1. Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE** | 4 | `D01, D03` | 26 | 39 | 60 | 40.33 | 11.75% | 5.04 | 8.83 | 2.97 |
| **1.2. Khảo sát và phân tích yêu cầu** | 4 | `D04` | 21 | 31 | 49 | 32.33 | 9.42% | 4.04 | 6.00 | 2.45 |
| **1.3. Thiết kế hệ thống** | 3 | `D04` | 24 | 35 | 54 | 36.33 | 10.59% | 4.54 | 8.56 | 2.92 |
| **1.4. Phát triển ứng dụng** | 12 | `D05` | 84 | 122 | 192 | 127.33 | 37.11% | 15.92 | 31.06 | 5.57 |
| **1.5. Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm** | 5 | `D02, D05, D06` | 44 | 65 | 102 | 67.67 | 19.72% | 8.46 | 20.33 | 4.51 |
| **1.6. Triển khai, báo cáo tổng kết và nghiệm thu** | 3 | `D05, D07, D08` | 25 | 38 | 58 | 39.17 | 11.41% | 4.90 | 10.47 | 3.24 |
| **TỔNG CỘNG TOÀN DỰ ÁN (Full Scope — 31 gói)** | **31** | **`D01`–`D08`** | **224** | **330** | **515** | **343.17** | **100.00%** | **42.90** | **85.25** | **9.23** |
| *Phạm vi cốt lõi (không gồm `1.4.12` Could Have — 30 gói)* | *30* | *`D01`–`D08`* | *216* | *318* | *493* | *330.17* | *96.21%* | *41.27* | *79.81* | *8.93* |

> **Quy đổi bổ sung:** Với tổng công sức thực thi kỳ vọng `E = 343.17` giờ công, dự án tương đương **42.90 ngày công chuẩn (8 giờ/ngày)** hoặc **85.79 buổi công sinh viên (4 giờ/buổi)**.

### 3.2. Khoảng tin cậy thống kê và quỹ dự phòng khuyến nghị

| Mức độ tin cậy | Công thức | Khoảng công sức (giờ) | Mức dự phòng so với E (giờ) | Tỷ lệ dự phòng (%) | Ý nghĩa lập kế hoạch |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Giá trị kỳ vọng (`50%`)** | `E` | `343.17` | `0.00` | `0.00%` | Mốc cơ sở (baseline) để chia khối lượng công việc theo tuần. |
| **Khoảng tin cậy `68.27%`** | `E ± 1σ` | `333.93 – 352.40` | `+9.23` | `+2.69%` | Phù hợp khi theo dõi tiến độ từng giai đoạn trong điều kiện ổn định. |
| **Khoảng tin cậy `95.45%` (Khuyến nghị)** | `E ± 2σ` | `324.70 – 361.63` | `+18.46` | `+5.38%` | Mức dự phòng chuẩn để hấp thụ rủi ro hallucination và sửa lỗi tích hợp. |
| **Khoảng tin cậy `99.73%`** | `E ± 3σ` | `315.47 – 370.87` | `+27.70` | `+8.07%` | Biên an toàn tối đa; tương ứng kịch bản phạm vi cốt lõi `E + 2σ` là `348.03` giờ. |

### 3.3. Phụ lục công sức quản trị, họp nhóm và kiểm duyệt (`A`/`C` Overhead)

Ngoài **343.17 giờ công** thực thi trực tiếp (`R`) của 31 gói công việc WBS, dự án có các hoạt động điều phối tiến độ, họp đồng bộ nhóm hằng tuần, review Pull Request, kiểm duyệt đầu ra Agent-first IDE và phối hợp với GVHD (`A`/`C` Overhead). Mức này được ước tính bổ sung khoảng **10% tổng `E`**, tương đương **~34.32 giờ công** (tập trung chủ yếu ở Nhóm trưởng Vũ Thị Nga với vai trò `A` tại 28/31 gói và các thành viên giữ vai trò `C`).

- **Tổng công sức dự kiến bao gồm quản trị/review:** `343.17 + 34.32 = 377.49` giờ công.
- **Tổng công sức dự kiến kèm quỹ dự phòng `2σ`:** `377.49 + 18.46 = 395.95` giờ công (nằm gọn trong quỹ năng lực tham chiếu `320–480` giờ của nhóm 04 thành viên trong 10–12 tuần).

---

## 4. Tổng hợp nhu cầu nguồn lực sơ bộ

### 4.1. Phân bổ công sức thực thi trực tiếp (`R`) theo thành viên và giai đoạn

Bảng dưới đây tổng hợp trực tiếp từ cột `E` của 31 gói PERT theo ma trận trách nhiệm tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md). Với các gói có nhiều thành viên cùng giữ vai trò `R` (`1.1.1`, `1.1.3`, `1.1.4`, `1.5.4`, `1.5.5`, `1.6.1`, `1.6.2`, `1.6.3`), công sức `E` được **chia đều** làm cơ sở thô ban đầu trước khi cân bằng tải ở tệp `03_danh_gia_va_can_bang_nguon_luc.md`.

| Thành viên | Vai trò chính | Số gói giữ A / R / C | 1.1 (giờ) | 1.2 (giờ) | 1.3 (giờ) | 1.4 (giờ) | 1.5 (giờ) | 1.6 (giờ) | Tổng công sức R trực tiếp (giờ) | Tỷ trọng R (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Vũ Thị Nga** | Nhóm trưởng (PM) | `28A / 4R / 3C` | 6.17 | 0.00 | 0.00 | 0.00 | 6.17 | 12.25 | **24.58** | **7.16%** |
| **Phạm Tiến Anh** | QA / Quản lý rủi ro | `3A / 7R / 24C` | 6.17 | 6.33 | 0.00 | 0.00 | 44.50 | 3.08 | **60.08** | **17.51%** |
| **Nguyễn Thạc Gia Huy** | Thành viên (BA / Dev) | `0A / 17R / 14C` | 16.58 | 13.67 | 24.00 | 60.33 | 8.50 | 7.33 | **130.42** | **38.00%** |
| **Dương Thế Sơn** | Thành viên (BA / Dev) | `0A / 13R / 18C` | 11.42 | 12.33 | 12.33 | 67.00 | 8.50 | 16.50 | **128.08** | **37.32%** |
| **Tổng cộng** | **04 thành viên** | **31 gói WBS** | **40.33** | **32.33** | **36.33** | **127.33** | **67.67** | **39.17** | **343.17** | **100.00%** |

> **Lưu ý đọc bảng:** Tỷ trọng `7.16%` của **Vũ Thị Nga** và `17.51%` của **Phạm Tiến Anh** chỉ phản ánh giờ trực tiếp giữ vai trò `R` trong bảng WBS; phần công sức quản lý dự án (`28/31` gói `A` của PM) và kiểm duyệt chéo/góp ý (`24/31` gói `C` của QA) nằm trong khối `A`/`C` Overhead ở Mục 3.3 và sẽ được cộng gộp khi cân bằng tải thực tế để bảo đảm đóng góp cân xứng `25%` mỗi thành viên theo [danhsachnhom.md](../../../danhsachnhom.md).

### 4.2. Nhu cầu công cụ, phần mềm và hạ tầng kỹ thuật

| Nhóm nguồn lực | Thành phần cụ thể | Giai đoạn sử dụng chính | Hình thức cấp phép / Chi phí | Ghi chú sử dụng |
| :--- | :--- | :---: | :---: | :--- |
| **Môi trường AI & Soạn thảo** | Agent-first IDE (gói miễn phí / hỗ trợ sinh viên) | `1.1` – `1.6` | `0 VNĐ` | Tuân thủ bộ rules/prompts ở `1.1.4`; 100% đầu ra phải được kiểm duyệt trước khi commit. |
| **Quản lý phiên bản & Tài liệu** | Git, GitHub (nhánh `nhom11-66httt1`), Markdown, Excel, Draw.io/Mermaid, Figma (free) | `1.1` – `1.6` | `0 VNĐ` | Chỉ commit trong thư mục `nhom11-66httt1/`; lưu trữ báo cáo, sơ đồ ERD/Use Case/UI. |
| **Nền tảng phần mềm & CSDL** | Ngăn xếp Web mã nguồn mở (`Node.js ≥ 18.x` hoặc `Python ≥ 3.10`), `MySQL` / `PostgreSQL` | `1.3` – `1.6` | `0 VNĐ` | Cài đặt cục bộ trên Windows 11 phục vụ phát triển, kiểm thử hiệu năng và demo. |
| **Phần cứng & Kết nối** | 04 máy tính cá nhân của thành viên nhóm `66HTTT1`, mạng Internet ổn định | `1.1` – `1.6` | `0 VNĐ` (Sẵn có) | Đáp ứng chạy đồng thời IDE, CSDL cục bộ và trình duyệt kiểm thử responsive. |

---

## 5. Nhận diện gói công việc rủi ro cao và đầu vào cho cân bằng nguồn lực

### 5.1. Top gói công việc có độ bất định (phương sai `σ²`) cao nhất

| Thứ hạng | Mã WBS | Tên gói công việc | E (giờ) | Biên độ `P - O` (giờ) | Phương sai `σ²` | Nguyên nhân rủi ro & Biện pháp kiểm soát đề xuất |
| :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | **1.4.6** | Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm) | 21.00 | 18 | **9.00** | Xử lý đồng thời ràng buộc cứng (100% chính xác) và tối ưu ràng buộc mềm dưới ngưỡng `< 5 giây` cho 200+ SV. **Kiểm soát:** Thiết kế bộ test biên từ `1.5.1` sớm, chốt trọng số ràng buộc mềm trước khi code (`A6`). |
| **2** | **1.5.4** | Sửa lỗi và hoàn thiện ứng dụng | 17.00 | 18 | **9.00** | Khối lượng sửa lỗi phụ thuộc số bug phát sinh trong kiểm thử tích hợp và hiệu năng. **Kiểm soát:** Chia milestone kiểm thử sớm theo từng cụm mô-đun thay vì dồn cuối giai đoạn `1.4`. |
| **3** | **1.4.12** | Xây dựng chức năng AI gợi ý phòng phù hợp *(Could Have)* | 13.00 | 14 | **5.44** | Phụ thuộc hoàn thiện thuật toán lõi `1.4.6` và dễ gặp hallucination/lệch logic khi tích hợp gợi ý. **Kiểm soát:** Xếp vào nhóm `Could Have`, dùng làm vùng đệm phạm vi nếu tiến độ căng. |
| **4** | **1.6.2** | Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH | 18.33 | 14 | **5.44** | Khối lượng viết và chuẩn hóa định dạng lớn vào cuối kỳ. **Kiểm soát:** Tích lũy nội dung theo từng mốc `1.1`–`1.5`, không chờ xong code mới bắt đầu viết. |
| **5** | **1.1.4** | Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE | 14.67 | 12 | **4.00** | Đòi hỏi thử nghiệm thực tế để bộ rules/prompts chạy ổn định trên ngữ cảnh dự án KTX. **Kiểm soát:** Thống nhất một chuẩn rules chung cho cả nhóm ngay trong giai đoạn `1.1`. |
| **6** | **1.3.1** | Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF) | 14.67 | 12 | **4.00** | Sai sót thiết kế bảng giường/phòng/hồ sơ sẽ lan truyền sang toàn bộ 12 gói của giai đoạn `1.4`. **Kiểm soát:** Bắt buộc PM, QA và cả 02 Dev cùng review ERD trước khi sang lập trình. |
| **7** | **1.5.2** | Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống | 14.67 | 12 | **4.00** | Dễ phát sinh nhiều vòng kiểm thử lại (regression) nếu các mô-đun ghép nối muộn. **Kiểm soát:** Chuẩn bị kịch bản test song song với giai đoạn `1.4`. |

### 5.2. Phát hiện sơ bộ bàn giao sang bước đánh giá và cân bằng nguồn lực

1. **Dồn tải cục bộ ở giai đoạn phát triển (`1.4`) cho 02 Dev:** **Nguyễn Thạc Gia Huy** (`60.33` giờ) và **Dương Thế Sơn** (`67.00` giờ) gánh toàn bộ `127.33` giờ (`100%` công sức trực tiếp giai đoạn `1.4`), dễ tạo điểm nghẽn nếu chạy tuần tự trong 2–3 tuần. Cần rà soát lịch tuần và tách nhánh công việc Backend/Frontend song song ở [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md).
2. **Mất cân đối tải theo thời gian của QA (`Phạm Tiến Anh`):** Trong giai đoạn `1.3` và `1.4`, Tiến Anh chưa có gói `R` trực tiếp (`0.00` giờ) nhưng lại dồn tới `44.50` giờ trong giai đoạn `1.5` (`74.07%` tổng khối lượng `R` của bản thân). Có thể **kéo sớm gói `1.5.1` (`11.33` giờ)** về thực hiện song song trong nửa sau giai đoạn `1.4` (ngay sau khi chốt ERD ở `1.3.1`) để san phẳng biểu đồ tải và kiểm thử cuốn chiếu từng mô-đun.
3. **Cân đối vai trò quản trị (`A`/`C`) và vùng đệm phạm vi (`1.4.12`):** Khi đánh giá mức độ đóng góp `25%` mỗi thành viên, cần tính đầy đủ công sức điều phối/kiểm duyệt của **Vũ Thị Nga** (`28/31` gói `A`) và **Phạm Tiến Anh** (`24/31` gói `C`). Trong trường hợp lịch học cuối kỳ quá tải, giữ nguyên tùy chọn tạm hoãn hoặc thu gọn gói `1.4.12` (`Could Have`, `13.00` giờ) theo quy trình Change Request mà vẫn bảo đảm 100% mục tiêu cốt lõi (`330.17` giờ).
