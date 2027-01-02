# 02. Bảng Ước Lượng PERT Theo WBS

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Dương Thế Sơn — MSSV: `2451160821` — Vai trò: `Thành viên (BA / Dev)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](./01_co_cau_va_nang_luc_nguon_luc.md)
- **Phiên bản:** `1.2`

---

## 1. Cơ sở phương pháp và giả định ước lượng

### 1.1. Công thức ước lượng 3 điểm PERT

Để phản ánh mức độ bất định khi vừa nghiên cứu – thực nghiệm **Agent-first IDE** vừa phát triển **ứng dụng Web quản lý và xếp ghép phòng KTX Trường Đại học Thủy Lợi**, tài liệu áp dụng phương pháp ước lượng 3 điểm **PERT (Program Evaluation and Review Technique)** cho toàn bộ **31 gói công việc (Work Packages)** ở Cấp 3 của WBS (khớp 1-1 với 31 GitHub Issues `#1`–`#25`, `#27`–`#32`):

- **O (Optimistic — Lạc quan):** Thời lượng công sức tối thiểu trong điều kiện thuận lợi nhất (đủ ngữ cảnh, quy tắc prompt chuẩn, Agent-first IDE sinh mã/tài liệu khớp ngay, ít lỗi phát sinh).
- **M (Most Likely — Khả dĩ nhất):** Thời lượng công sức thực tế có xác suất xảy ra cao nhất trong điều kiện làm việc bình thường của nhóm sinh viên lớp `66HTTT1`, có tính đến khâu con người rà soát và hiệu chỉnh đầu ra của Agent.
- **P (Pessimistic — Bi quan):** Thời lượng công sức trong điều kiện bất lợi (Agent suy diễn sai ngữ cảnh/hallucination phải viết lại, xung đột ràng buộc thuật toán, phát sinh lỗi tích hợp hoặc giới hạn quota gói miễn phí).

Các chỉ số thống kê của từng gói công việc và toàn dự án được tính theo công thức:

- **Giá trị kỳ vọng (Expected Effort):** `E = (O + 4 × M + P) / 6`
- **Độ lệch chuẩn (Standard Deviation):** `σ = (P - O) / 6`
- **Phương sai (Variance):** `σ² = ((P - O) / 6)²`
- **Tổng hợp ở cấp giai đoạn và toàn dự án:** `E_tổng = Σ E_i`, `σ²_tổng = Σ σ_i²`, `σ_tổng = √(Σ σ_i²)`
- **Các mức khoảng tin cậy (theo phân phối chuẩn cho tổng dự án):**
  - Khoảng tin cậy `68.27%`: `E_tổng ± 1 × σ_tổng`
  - Khoảng tin cậy `95.45%`: `E_tổng ± 2 × σ_tổng` *(mốc phân tích rủi ro thống kê)*
  - Khoảng tin cậy `99.73%`: `E_tổng ± 3 × σ_tổng`

### 1.2. Đơn vị đo và giả định nền tảng

1. **Đơn vị ước lượng:** Toàn bộ bảng ước lượng sử dụng đơn vị **giờ công (person-hours)**. Quy đổi tham chiếu: `1 ngày công chuẩn = 8 giờ`, `1 buổi làm việc bán thời gian của sinh viên = 4 giờ`.
2. **Năng lực làm việc của đội dự án (đồng bộ File `01` và File `03`):** Nhóm gồm **04 thành viên** lớp `66HTTT1` thực hiện dự án trong khung **14 tuần** song song với lịch học chuyên ngành: **Vũ Thị Nga** và **Phạm Tiến Anh** có `10 giờ rảnh/tuần`, **Nguyễn Thạc Gia Huy** và **Dương Thế Sơn** có `12 giờ rảnh/tuần` (đã khấu trừ lịch học/thi trong `168h/tuần`). Áp dụng hệ số hiệu suất thực tế **`Focus Factor = 0.75`**, tổng quỹ giờ khả dụng thực tế (`Available Hours`) của toàn nhóm là **`462.00 giờ công`** (`105.0h` cho Nga, `105.0h` cho Tiến Anh, `126.0h` cho Huy và `126.0h` cho Sơn).
3. **Tác động của Agent-first IDE:** Thời lượng ước lượng đã bao gồm chi phí thiết lập ngữ cảnh (rules/prompts), tương tác với Agent và **100% khâu con người kiểm duyệt, sửa lỗi trước khi commit** theo ràng buộc tại [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md).
4. **Quy ước phân bổ công sức trực tiếp (`R`) và quản trị/kiểm duyệt (`A`/`C` Overhead):**
   - Bảng PERT chi tiết dưới đây phản ánh **công sức thực thi trực tiếp** của 31 gói công việc (gắn với vai trò `R` trong RACI; khi một gói có nhiều người cùng giữ `R`, phần thống kê sơ bộ ở Mục 4 chia đều theo số lượng `R` của gói đó).
   - Công sức **họp định kỳ hằng tuần & họp xử lý rủi ro (`16.00h`)**, điều phối tiến độ PM, review PR và kiểm duyệt 100% đầu ra Agent-first IDE (`18.32h`) được tách thành nhóm **`A`/`C` Overhead = `34.32 giờ công` (~10% tổng `E`)** để tránh làm méo tổng PERT kỹ thuật và làm đầu vào minh bạch cho [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md).
   - Đồng thời, **Quỹ dự phòng rủi ro quản trị (`Contingency Reserve = 15%` tổng `E` = `+51.48 giờ công`)** được tách thành dòng riêng theo [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md).
5. **Ngân sách tài chính:** Chi phí tiền mặt thực chi là **`0 VNĐ`** (tận dụng 04 máy tính cá nhân, Agent-first IDE gói miễn phí/hỗ trợ sinh viên, GitHub và ngăn xếp Web/CSDL mã nguồn mở). Chi phí nhân công quy đổi giả định (`VNĐ`) được lập riêng tại **Mục 4.3** để thực hành dự toán CNTT chuẩn.
6. **Quy ước làm tròn:** Mọi giá trị tổng theo giai đoạn (`1.1`–`1.6`) và tổng toàn dự án được cộng từ giá trị chính xác trước khi làm tròn 2 chữ số thập phân; do đó cộng thủ công các số hiển thị ở cột `E` hoặc `σ²` có thể chênh lệch `±0.01–0.05` do làm tròn.

---

## 2. Bảng ước lượng PERT chi tiết theo 31 gói công việc WBS

> Cột nhân lực dưới đây ghi nhận phương án ban đầu để phân tích quá tải. Khi triển khai, dùng [phân công sau cân bằng](03_danh_gia_va_can_bang_nguon_luc.md) và [RACI hiện hành](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md). Ví dụ, gói 1.4.6 ban đầu do Sơn đảm nhận 21 giờ. Sau cân bằng, Sơn và Huy mỗi người đảm nhận 10,5 giờ, tổng vẫn là 21 giờ.

### 2.1. Giai đoạn 1.1 — Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE (4 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.1.1** (`#30`) | Xác định mục tiêu và phạm vi dự án | `D03` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Markdown, Agent-first IDE, GitHub | 5 | 8 | 12 | 8.17 | 1.17 | 1.36 | Tổng hợp bối cảnh KTX ĐH Thủy Lợi, mục tiêu SMART, In/Out-of-Scope; rủi ro phải chỉnh lại ranh giới đề tài theo góp ý GVHD. |
| **1.1.2** (`#31`) | Xác định đối tượng sử dụng và các bên liên quan | `D03` | `Must` | **R:** Huy<br>**A:** Nga | Markdown, Google Docs/Meet | 3 | 5 | 8 | 5.17 | 0.83 | 0.69 | Phân tích 05 nhóm bên liên quan (`ST01`–`ST05`) và 02 vai trò người dùng; rủi ro sót kỳ vọng nghiệp vụ KTX. |
| **1.1.3** (`#32`) | Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi | `D03` | `Must` | **R:** Nga, Tiến Anh<br>**A:** Nga | Markdown, Excel, GitHub | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phân rã 31 gói WBS 3 cấp, ánh xạ 1-1 sang RACI và thiết kế quy trình Change Request; tốn thời gian rà soát chéo giữa 4 thành viên. |
| **1.1.4** (`#2`) | Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE | `D01` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Agent-first IDE, Markdown | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Nghiên cứu cơ chế agentic workflow, context, rules/skills và thử nghiệm bộ mẫu prompt qua 03 giai đoạn; rủi ro khác biệt phiên bản IDE/quota (`⚠️`). |
| **Cộng 1.1** | **Tổng giai đoạn 1.1 (4 gói)** | `D01, D03` | — | — | — | **26** | **39** | **60** | **40.33** | **2.97** | **8.83** | Độ lệch chuẩn giai đoạn `σ = √8.83 = 2.97` giờ. |

### 2.2. Giai đoạn 1.2 — Khảo sát và phân tích yêu cầu (4 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.2.1** (`#3`) | Khảo sát quy trình quản lý ký túc xá | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Tài liệu quy chế KTX, Draw.io/Mermaid | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Tham khảo quy trình đăng ký nội trú, xét duyệt và xếp phòng ĐH Thủy Lợi; rủi ro thiếu thông tin ngoại lệ chuyển/trả phòng. |
| **1.2.2** (`#4`) | Thu thập và phân tích yêu cầu chức năng | `D04` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Markdown, PlantUML/Mermaid | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Đặc tả SRS bao phủ 100% chức năng In-Scope và sơ đồ Use Case cho 02 vai trò; rủi ro Agent sinh đặc tả thiếu ràng buộc kiểm tra dữ liệu. |
| **1.2.3** (`#5`) | Phân tích yêu cầu phi chức năng | `D04` | `Must` | **R:** Tiến Anh<br>**A:** Nga | Markdown, Checklist QA | 4 | 6 | 10 | 6.33 | 1.00 | 1.00 | Xác định ngưỡng đo: 100% ràng buộc cứng, xếp 200+ SV < 5 giây, bảo mật dữ liệu giả lập, responsive UI; dễ phát sinh bổ sung tiêu chí đo. |
| **1.2.4** (`#6`) | Xác định mức độ ưu tiên của các yêu cầu (MoSCoW) | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Markdown, Excel | 3 | 4 | 7 | 4.33 | 0.67 | 0.44 | Phân loại Must/Should/Could/Won't Have khớp WBS; rủi ro tranh luận phạm vi giữa `Should` và `Could` (mục `1.4.12`). |
| **Cộng 1.2** | **Tổng giai đoạn 1.2 (4 gói)** | `D04` | — | — | — | **21** | **31** | **49** | **32.33** | **2.45** | **6.00** | Độ lệch chuẩn giai đoạn `σ = √6.00 = 2.45` giờ. |

### 2.3. Giai đoạn 1.3 — Thiết kế hệ thống (3 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.3.1** (`#7`) | Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF) | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, MySQL/PostgreSQL, Draw.io | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | Thiết kế kiến trúc Frontend–Backend–DB, ERD ≥ 3NF (khu, tầng, phòng, giường, sinh viên, hồ sơ, phân phòng, lịch sử); rủi ro chuẩn hóa sai quan hệ giường–hồ sơ (`⚠️`). |
| **1.3.2** (`#8`) | Thiết kế giao diện người dùng | `D04` | `Must` | **R:** Sơn<br>**A:** Nga | Figma (free), Agent-first IDE | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Thiết kế wireframe/mockup responsive cho cả Admin KTX và Sinh viên (đặc biệt màn hình xếp phòng & cảnh báo xung đột); rủi ro sửa bố cục nhiều lần. |
| **1.3.3** (`#9`) | Thiết kế quy trình nghiệp vụ và phân quyền | `D04` | `Must` | **R:** Huy<br>**A:** Nga | Mermaid/PlantUML, Markdown | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Xây dựng sequence/activity diagram, đặc tả API và ma trận phân quyền RBAC; rủi ro không đồng bộ contract API giữa Frontend và Backend. |
| **Cộng 1.3** | **Tổng giai đoạn 1.3 (3 gói)** | `D04` | — | — | — | **24** | **35** | **54** | **36.33** | **2.92** | **8.56** | Độ lệch chuẩn giai đoạn `σ = √8.56 = 2.92` giờ. |

### 2.4. Giai đoạn 1.4 — Phát triển ứng dụng (12 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.4.1** (`#10`) | Xây dựng chức năng tài khoản và quản lý người dùng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Node.js/Python, DB | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Đăng nhập, đăng xuất, phân quyền 02 vai trò (Ban quản lý KTX, Sinh viên), bảo mật phiên & ghép nối middleware xác thực; rủi ro lỗi phân quyền. |
| **1.4.2** (`#11`) | Xây dựng chức năng quản lý thông tin sinh viên | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 6 | 8 | 12 | 8.33 | 1.00 | 1.00 | CRUD hồ sơ sinh viên (MSSV, giới tính, khóa/ngành, ưu tiên, thói quen sinh hoạt) + tích hợp API–UI; Agent hỗ trợ tốt CRUD nên biên độ thấp. |
| **1.4.3** (`#12`) | Xây dựng chức năng quản lý tòa nhà, tầng và phòng | `D05` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 8 | 11 | 16 | 11.33 | 1.33 | 1.78 | Quản lý phân cấp tòa/khu – tầng – phòng – giường, sức chứa tối đa, giới tính quy định, trạng thái + tích hợp DB; rủi ro logic tính chỗ trống thực tế. |
| **1.4.4** (`#13`) | Xây dựng chức năng đăng ký ở ký túc xá và khảo sát nguyện vọng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Frontend/Backend | 7 | 10 | 15 | 10.33 | 1.33 | 1.78 | Biểu mẫu đăng ký nội trú và khảo sát thói quen (giờ ngủ, độ yên tĩnh, học tập) + ghép nối API hồ sơ; rủi ro validate đầu vào thiếu chặt chẽ. |
| **1.4.5** (`#14`) | Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Lọc danh sách, kiểm tra đối tượng ưu tiên, duyệt/từ chối hồ sơ theo trạng thái; rủi ro trùng hồ sơ đăng ký trong cùng kỳ. |
| **1.4.6** (`#15`) | Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm) ⚠️ | `D05` | `Must` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Python/Node.js | 14 | 20 | 32 | 21.00 | 3.00 | 9.00 | **Rủi ro cao (`σ = 3.00`, `σ² = 9.00`):** Mô-đun lõi bảo đảm 100% ràng buộc cứng, tối ưu điểm tương đồng thói quen/ưu tiên, đạt `< 5 giây` cho 200+ SV và **tích hợp dịch vụ thuật toán vào Backend/CSDL**. |
| **1.4.7** (`#16`) | Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công | `D05` | `Should` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phê duyệt, hoán đổi, chuyển phòng thủ công kèm cảnh báo xung đột giới tính/sức chứa và **tích hợp kiểm tra ràng buộc với lõi `1.4.6`**; rủi ro lỗi transaction khi hoán đổi 2 sinh viên. |
| **1.4.8** (`#17`) | Xây dựng chức năng tra cứu kết quả xếp phòng | `D05` | `Must` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 4 | 6 | 10 | 6.33 | 1.00 | 1.00 | Tra cứu phòng, vị trí giường, bạn cùng phòng theo quyền người dùng; rủi ro lộ thông tin sinh viên ngoài phòng nếu lọc sai quyền. |
| **1.4.9** (`#18`) | Xây dựng chức năng lưu lịch sử và chuyển phòng | `D05` | `Should` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Web Stack, DB | 6 | 9 | 14 | 9.33 | 1.33 | 1.78 | Ghi nhật ký thay đổi trạng thái hồ sơ và lịch sử chuyển/đổi phòng; rủi ro mất nhất quán giữa bảng phân phòng hiện hành và bảng lịch sử. |
| **1.4.10** (`#19`) | Xây dựng chức năng thông báo kết quả | `D05` | `Should` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Web Stack | 4 | 6 | 9 | 6.17 | 0.83 | 0.69 | Thông báo nội bộ trong ứng dụng khi xét duyệt hồ sơ hoặc xếp/chuyển phòng; phạm vi gọn, ít phụ thuộc ngoài. |
| **1.4.11** (`#20`) | Xây dựng chức năng thống kê tình trạng sử dụng phòng và xuất danh sách | `D05` | `Should` | **R:** Huy<br>**A:** Nga | Agent-first IDE, Chart/CSV Export | 7 | 10 | 16 | 10.50 | 1.50 | 2.25 | Dashboard tỷ lệ lấp đầy theo khu/tầng/phòng và xuất danh sách CSV/Excel; rủi ro sai lệch tổng hợp hoặc lỗi font UTF-8 khi xuất CSV/Excel. |
| **1.4.12** (`#1`) | Xây dựng chức năng AI gợi ý phòng phù hợp *(Could Have)* ⚠️ | `D05` | `Could` | **R:** Sơn<br>**A:** Nga | Agent-first IDE, Scoring/Heuristic API | 8 | 12 | 22 | 13.00 | 2.33 | 5.44 | **Rủi ro cao (`σ = 2.33`, `σ² = 5.44`):** Tính năng mở rộng dựa trên điểm tương đồng thói quen & phòng trống; phụ thuộc kết quả tích hợp `1.4.6` và quỹ thời gian còn lại (`Could Have`). |
| **Cộng 1.4** | **Tổng giai đoạn 1.4 (12 gói)** | `D05` | — | — | — | **84** | **122** | **192** | **127.33** | **5.57** | **31.06** | Đã tính sẵn ~1–2h/mô-đun cho công tích hợp API–UI–DB nội bộ (`~16h` trong `127.33h`) trước khi ghép toàn hệ thống tại `1.5.2`; `σ = √31.06 = 5.57` giờ. |

### 2.5. Giai đoạn 1.5 — Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm (5 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.5.1** (`#21`) | Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Python/Script sinh dữ liệu, Excel, Markdown | 8 | 11 | 16 | 11.33 | 1.33 | 1.78 | Thu thập quy chế KTX tham chiếu, sinh dữ liệu giả lập (≥ 200 SV, ≥ 30 phòng, ≥ 02 khu nhà), **làm sạch dữ liệu** (validate schema, loại trùng MSSV, chuẩn hóa giới tính), **gán nhãn đối tượng ưu tiên & cụm thói quen sinh hoạt** (không gán nhãn train LLM theo `OS6`) và lập bộ test case biên. |
| **1.5.2** (`#22`) | Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Test framework, Trình duyệt, Postman/API | 10 | 14 | 22 | 14.67 | 2.00 | 4.00 | **Tích hợp ghép nối đầy đủ các thành phần (`Frontend ↔ Backend ↔ CSDL ↔ Thuật toán 1.4.6`)**, kiểm thử đơn vị/chức năng và kiểm thử tích hợp End-to-End từ đăng ký đến xuất danh sách (`⚠️` rủi ro hồi quy nhiều vòng). |
| **1.5.3** (`#23`) | Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng (< 5 giây) | `D06` | `Must` | **R:** Tiến Anh<br>**A:** Tiến Anh | Script benchmark, Test RBAC | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Kiểm chứng 0% vi phạm ràng buộc cứng, kiểm tra phân quyền Admin/SV và đo thời gian xếp 200+ SV < 5 giây; rủi ro phát hiện nút thắt truy vấn DB. |
| **1.5.4** (`#24`) | Sửa lỗi và hoàn thiện ứng dụng ⚠️ | `D05, D06` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Agent-first IDE, Git/GitHub, Markdown | 10 | 16 | 28 | 17.00 | 3.00 | 9.00 | **Rủi ro cao (`σ = 3.00`, `σ² = 9.00`):** Khắc phục toàn bộ bug từ `1.5.2`–`1.5.3` (đạt ≥ 90% Pass mức High/Medium, 0 blocker) và **chỉnh sửa, cập nhật đồng bộ tài liệu kỹ thuật** (`SRS`, `ERD`, đặc tả API, tài liệu phạm vi) sau khi sửa lỗi. |
| **1.5.5** (`#25`) | Tổng hợp nhật ký và đánh giá định lượng hiệu quả Agent-first IDE | `D02` | `Must` | **R:** Nga, Tiến Anh<br>**A:** Nga | Excel, Markdown, Nhật ký thực nghiệm | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Phân tích ≥ 03 chỉ số định lượng (thời gian hoàn thành, số lỗi phát sinh/được sửa, tỷ lệ đầu ra đạt chuẩn sau kiểm duyệt) và hallucination; rủi ro thiếu log chi tiết nếu không ghi đều từ đầu. |
| **Cộng 1.5** | **Tổng giai đoạn 1.5 (5 gói)** | `D02, D05, D06` | — | — | — | **44** | **65** | **102** | **67.67** | **4.51** | **20.33** | Độ lệch chuẩn giai đoạn `σ = √20.33 = 4.51` giờ. |

### 2.6. Giai đoạn 1.6 — Triển khai, báo cáo tổng kết và nghiệm thu (3 gói)

| Mã WBS (`#Issue`) | Gói công việc | Bàn giao | Ưu tiên | R / A trước cân bằng | Công cụ chính | O (giờ) | M (giờ) | P (giờ) | E (giờ) | σ (giờ) | σ² | Căn cứ ước lượng & rủi ro chính |
| :---: | :--- | :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1.6.1** (`#27`) | Chuẩn bị môi trường và triển khai bản demo ứng dụng | `D05` | `Must` | **R:** Huy, Sơn<br>**A:** Nga | Windows 11, Git, Docker/Local env, Markdown | 5 | 8 | 14 | 8.50 | 1.50 | 2.25 | **Tích hợp đóng gói hoàn chỉnh môi trường demo cục bộ** trong `src/`, viết hướng dẫn `.env.example`, script seed dữ liệu sạch và kiểm tra chạy thử trên máy khác; rủi ro lệch phiên bản môi trường. |
| **1.6.2** (`#28`) | Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH ⚠️ | `D07` | `Must` | **R:** Nga, Sơn<br>**A:** Nga | Word/LaTeX, Markdown, Draw.io | 12 | 18 | 26 | 18.33 | 2.33 | 5.44 | **Rủi ro cao (`σ = 2.33`, `σ² = 5.44`):** Viết báo cáo tổng kết NCKH đúng quy định, tài liệu HDSD cho 02 vai trò và hoàn thiện hồ sơ QLDA; rủi ro phải chỉnh sửa hình thức và bổ sung số liệu theo phản hồi GVHD. |
| **1.6.3** (`#29`) | Thiết kế slide thuyết trình, kịch bản demo và nghiệm thu bàn giao | `D08` | `Must` | **R:** Nga, Tiến Anh, Huy, Sơn<br>**A:** Nga | PowerPoint/Canva, GitHub PR | 8 | 12 | 18 | 12.33 | 1.67 | 2.78 | Thiết kế slide bảo vệ (10–15 phút), tập duyệt kịch bản demo trực tiếp toàn luồng, rà soát checklist nhánh `nhom11-66httt1` và mở Pull Request nộp bài; rủi ro phát sinh lỗi demo khi chạy thử. |
| **Cộng 1.6** | **Tổng giai đoạn 1.6 (3 gói)** | `D05, D07, D08` | — | — | — | **25** | **38** | **58** | **39.17** | **3.24** | **10.47** | Độ lệch chuẩn giai đoạn `σ = √10.47 = 3.24` giờ. |

### 2.7. Bảng đối chiếu bao phủ 06 nhóm công việc ẩn thường bị bỏ quên (Checklist `C02`)

| STT | Công việc ẩn theo chuẩn Task 03 (`C02`) | Nơi đã dự trù trong hồ sơ PERT & WBS | Khối lượng công sức đã tính | Ghi chú kiểm chứng |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **Họp định kỳ và họp xử lý rủi ro** | Mục `3.3` (`A`/`C` Overhead — họp đồng bộ hằng tuần 14 tuần & họp xử lý rủi ro/Risk Review) | **`16.00 giờ`** *(trong `34.32h` Overhead)* | Tách rõ khỏi `E` kỹ thuật để giữ minh bạch giờ họp nhóm và rà soát sổ rủi ro. |
| **2** | **Thu thập, làm sạch và gắn nhãn dữ liệu** | Gói **`1.5.1`** (`#21`) | **`11.33 giờ`** | Thu thập quy chế tham chiếu, sinh ≥ 200 hồ sơ SV giả lập, làm sạch dữ liệu & gán nhãn đối tượng ưu tiên/thói quen sinh hoạt (không train LLM theo `OS6`). |
| **3** | **Tích hợp các thành phần (Integration)** | Giai đoạn **`1.4`** (`1.4.1`–`1.4.12`), **`1.5.2`** (`#22`) và **`1.6.1`** (`#27`) | **`~16h`** trong `1.4` + **`14.67h`** (`1.5.2`) + **`8.50h`** (`1.6.1`) | Bao gồm cả ghép nối Frontend – Backend – CSDL – Thuật toán theo từng module, tích hợp toàn hệ thống và đóng gói môi trường demo. |
| **4** | **Kiểm thử, sửa lỗi (Bug Fixing) và chỉnh sửa tài liệu** | Các gói **`1.5.2`** (`#22`), **`1.5.3`** (`#23`) và **`1.5.4`** (`#24`) | **`44.00 giờ`** (`14.67 + 12.33 + 17.00`) | Bao gồm test chức năng/tích hợp/hiệu năng, sửa lỗi và cập nhật đồng bộ tài liệu SRS/ERD/API sau kiểm thử. |
| **5** | **Viết báo cáo NCKH** | Gói **`1.6.2`** (`#28`, `D07`) và **`1.5.5`** (`#25`, `D02`) | **`30.67 giờ`** (`18.33 + 12.33`) | Bao gồm báo cáo tổng kết đề tài NCKH, HDSD và báo cáo đánh giá định lượng Agent-first IDE. |
| **6** | **Chuẩn bị slide và kịch bản bảo vệ** | Gói **`1.6.3`** (`#29`, `D08`) | **`12.33 giờ`** | Thiết kế slide 10–15 phút, tập duyệt kịch bản demo trực tiếp và nghiệm thu nhánh `nhom11-66httt1`. |

---

## 3. Tổng hợp ước lượng PERT theo giai đoạn, khoảng tin cậy và quỹ dự phòng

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

### 3.2. Khoảng tin cậy thống kê và quỹ dự phòng rủi ro (`Contingency Reserve`)

| Mức độ tin cậy / Dự phòng | Công thức | Khoảng công sức (giờ) | Mức dự phòng so với E (giờ) | Tỷ lệ dự phòng (%) | Ý nghĩa lập kế hoạch |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Giá trị kỳ vọng (`50%`)** | `E` | `343.17` | `0.00` | `0.00%` | Mốc cơ sở (baseline) để chia khối lượng công việc theo tuần. |
| **Khoảng tin cậy `68.27%`** | `E ± 1σ` | `333.93 – 352.40` | `+9.23` | `+2.69%` | Phù hợp khi theo dõi tiến độ từng giai đoạn trong điều kiện ổn định. |
| **Khoảng tin cậy `95.45%` (Thống kê PERT)** | `E ± 2σ` | `324.70 – 361.63` | `+18.46` | `+5.38%` | Biên dao động thống kê cho rủi ro hallucination và sửa lỗi tích hợp. |
| **Khoảng tin cậy `99.73%`** | `E ± 3σ` | `315.47 – 370.87` | `+27.70` | `+8.07%` | Biên thống kê cực trị (`99.73%`); kịch bản cốt lõi `E + 2σ` là `348.03` giờ. |
| **Quỹ dự phòng rủi ro quản trị (Tách dòng riêng — File `01`)** | **`15% × E`** | **`343.17 – 394.64`** | **`+51.48`** | **`+15.00%`** | **Mức dự phòng chuẩn (`10%–20%`) để hấp thụ rủi ro thi cuối kỳ, quota IDE và bug hồi quy.** |

### 3.3. Phụ lục công sức quản trị, họp nhóm (`A`/`C` Overhead) và tổng hợp ngân sách giờ công

Ngoài **343.17 giờ công** thực thi trực tiếp (`R`) của 31 gói công việc WBS, nhóm tách riêng phần **`A`/`C` Overhead = `34.32 giờ công` (~10% tổng `E`)** gồm:
- **Họp đồng bộ định kỳ hằng tuần (14 tuần) và họp rà soát, xử lý rủi ro (`Risk Review`):** `16.00 giờ công`.
- **Điều phối tiến độ PM (`28/31` gói `A`), review Pull Request và kiểm duyệt 100% đầu ra Agent-first IDE:** `18.32 giờ công`.

Tổng hợp giờ công từ dưới lên (**Bottom-Up**) toàn dự án so với trần quỹ khả dụng **`462.00 giờ công`** (`14 tuần`, `Focus Factor = 0.75` tại File `01`):

- **Tổng công sức dự kiến (`R + A/C Overhead`):** `343.17 + 34.32 = 377.49 giờ công` (`81.71%` quỹ khả dụng).
- **Tổng công sức dự kiến kèm dự phòng thống kê `2σ`:** `377.49 + 18.46 = 395.95 giờ công` (`85.70%` quỹ khả dụng).
- **Tổng công sức dự kiến kèm Quỹ dự phòng rủi ro `15%` (tách dòng riêng):** `377.49 + 51.48 = 428.97 giờ công` (`92.85%` quỹ khả dụng `462.00h` — vẫn còn dư an toàn `33.03h`).

---

### Đối chiếu số giờ giữa bảng Issue và dự toán

Tổng ba cột O, M, P lần lượt là 224, 330 và 515 giờ. Tính trên số gốc cho kết quả (224 + 4 × 330 + 515)/6 = 2.059/6 ≈ **343,17 giờ**. Cộng 31 giá trị đã làm tròn riêng trên bảng Issue cho **343,12 giờ**. Chênh lệch 0,05 giờ (3 phút) chỉ do làm tròn.

Khi lập dự toán cuối kỳ, làm tròn tổng lũy kế đến hai chữ số thập phân rồi lấy hiệu giữa hai dòng liên tiếp. Ví dụ, 1.1.1 dùng 8,17 giờ. Tổng đến hết 1.1.2 là 13,33 giờ nên dòng thứ hai phân bổ 5,16 giờ, dù ước lượng riêng là 5,17 giờ. Cách này giữ nguyên tổng 343,17 giờ mà không sửa dữ liệu O, M, P.

## 4. Tổng hợp nhu cầu nguồn lực sơ bộ và dự toán chi phí quy đổi

### 4.1. Phân bổ công sức thực thi trực tiếp (`R`) theo thành viên và giai đoạn

Bảng dưới đây tổng hợp trực tiếp từ cột `E` của 31 gói PERT theo phân công ban đầu tại mục 2. Với các gói có nhiều thành viên cùng giữ vai trò `R` (`1.1.1`, `1.1.3`, `1.1.4`, `1.5.4`, `1.5.5`, `1.6.1`, `1.6.2`, `1.6.3`), công sức `E` được **chia đều** làm cơ sở thô ban đầu trước khi cân bằng tải ở tệp [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md).

| Thành viên | Vai trò chính | Số gói giữ A / R / C | 1.1 (giờ) | 1.2 (giờ) | 1.3 (giờ) | 1.4 (giờ) | 1.5 (giờ) | 1.6 (giờ) | Tổng công sức R trực tiếp (giờ) | Tỷ trọng R (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Vũ Thị Nga** | Nhóm trưởng (PM) | `28A / 4R / 3C` | 6.17 | 0.00 | 0.00 | 0.00 | 6.17 | 12.25 | **24.58** | **7.16%** |
| **Phạm Tiến Anh** | QA / Quản lý rủi ro | `3A / 7R / 24C` | 6.17 | 6.33 | 0.00 | 0.00 | 44.50 | 3.08 | **60.08** | **17.51%** |
| **Nguyễn Thạc Gia Huy** | Thành viên (BA / Dev) | `0A / 17R / 14C` | 16.58 | 13.67 | 24.00 | 60.33 | 8.50 | 7.33 | **130.42** | **38.00%** |
| **Dương Thế Sơn** | Thành viên (BA / Dev) | `0A / 13R / 18C` | 11.42 | 12.33 | 12.33 | 67.00 | 8.50 | 16.50 | **128.08** | **37.32%** |
| **Tổng cộng** | **04 thành viên** | **31 gói WBS** | **40.33** | **32.33** | **36.33** | **127.33** | **67.67** | **39.17** | **343.17** | **100.00%** |

> **Lưu ý đọc bảng:** Tỷ trọng `7.16%` của **Vũ Thị Nga** và `17.51%` của **Phạm Tiến Anh** chỉ phản ánh giờ trực tiếp giữ vai trò `R` trong RACI gốc; phần công sức quản lý dự án (`28/31` gói `A` của PM) và kiểm duyệt chéo/góp ý (`24/31` gói `C` của QA) nằm trong khối `A`/`C` Overhead ở Mục 3.3 và được cân bằng lại ở [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) để bảo đảm đóng góp cân xứng `25%` mỗi thành viên theo [danhsachnhom.md](../../../danhsachnhom.md).

### 4.2. Nhu cầu hạ tầng, phần mềm, API, dữ liệu và phương án dự phòng tài nguyên miễn phí (`0 VNĐ`)

Bảng dưới đây bổ sung chi tiết **phạm vi phi nhân sự**, **giới hạn hạn mức (quota)** và **phương án thay thế** đối với toàn bộ tài nguyên `0 VNĐ` được dùng trong các gói công việc PERT (đồng bộ với RBS 4 nhóm tại [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) và đánh giá khả thi tại [File 03](./03_danh_gia_va_can_bang_nguon_luc.md)):

| Nhóm RBS | Thành phần cụ thể | Giai đoạn | Chi phí | Hạn mức / Giới hạn tài nguyên miễn phí | Phương án thay thế khi hết quota / quá tải |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1.2.1 Phần cứng cá nhân** | 04 laptop thành viên (`Windows 11`): CPU Core i5 / Ryzen 5+, RAM `8–16 GB`, SSD `256–512 GB`, **GPU/VRAM: card tích hợp (onboard), không yêu cầu GPU rời (`0 GB VRAM` chuyên dụng)** | `1.1` – `1.6` | `0 VNĐ` *(Sẵn có)* | Đủ chạy cục bộ Web server, CSDL và thuật toán `200–500` SV (`< 5 giây` trên CPU). | Tắt ứng dụng nền nặng; chuyển sang `SQLite` hoặc `Docker Compose` tối giản nếu máy `8 GB RAM` bị chậm. |
| **1.2.2 Cloud thử nghiệm** | Không thuê VPS, Cloud hosting hay GPU rời (tuân thủ `OS4`, `OS6`) | — | `0 VNĐ` | `0 giờ GPU` / `0 VNĐ` thuê ngoài. | Nếu cần chạy benchmark nặng ngoài máy cá nhân: dùng `Google Colab` / `Kaggle` gói Free (tuân thủ giới hạn phiên chạy miễn phí, không đưa dữ liệu thật). |
| **1.2.3 CSDL & Lưu trữ** | Hệ quản trị CSDL quan hệ mã nguồn mở `MySQL 8.0` / `PostgreSQL 15` cài đặt cục bộ; lưu trữ tài liệu & mã nguồn trên GitHub | `1.3` – `1.6` | `0 VNĐ` | Lưu trữ CSDL & file seed dự kiến `~5–20 MB` (trên SSD cá nhân `256–512 GB`); GitHub giới hạn tệp lẻ `< 100 MB` và khuyến nghị dung lượng repo nhỏ. | Xuất file seed JSON/SQL tĩnh gọn nhẹ; dùng `SQLite` cho bản demo máy yếu; tuyệt đối không đẩy `node_modules/`, file nén hoặc dump DB lớn lên repo. |
| **1.3.1 Agent-first IDE & API AI** | `Agent-first IDE` (gói miễn phí / hỗ trợ sinh viên) và API/scoring nội bộ của `1.4.12` (*Heuristic / Scoring*, không bắt buộc gọi LLM trả phí) | `1.1` – `1.6` | `0 VNĐ` | **Giới hạn request/token & tốc độ gọi (RPM/RPD):** phụ thuộc gói miễn phí của IDE nhóm chốt tại `1.1.4` (`#2`) — **cần điền con số quota thực tế** theo từng tài khoản khi bắt đầu `M1`. `1.4.12` ưu tiên thuật toán heuristic nội bộ (`0` chi phí token API). | Luân phiên 04 tài khoản sinh viên, chia nhỏ prompt và giữ context gọn theo từng module, viết mã thủ công cho các chức năng CRUD đơn giản; với `1.4.12` có thể kích hoạt Change Request tạm hoãn (*Could Have*). |
| **1.3.2 Quản trị dự án & Thiết kế** | Git, GitHub / GitHub Projects (`nhom11-66httt1`), Markdown, Excel, Draw.io/Mermaid, `Figma` (gói Free) | `1.1` – `1.6` | `0 VNĐ` | Repo công khai không giới hạn phút GitHub Actions tiêu chuẩn; `Figma Free` giới hạn số lượng file/project chỉnh sửa cộng tác trong Starter team. | Dùng `Draw.io` / `Mermaid` (mã nguồn mở, không giới hạn file) và wireframe Markdown/HTML trực tiếp khi chạm giới hạn `Figma Free`. |
| **1.3.3 Ngăn xếp Web & Thư viện** | Mã nguồn mở: `Node.js ≥ 18.x` hoặc `Python ≥ 3.10`, các thư viện/framework Web phổ biến *(chốt tên phiên bản cụ thể tại `1.3.1` / `#7`)* | `1.3` – `1.6` | `0 VNĐ` | Không giới hạn bản quyền thương mại (giấy phép mã nguồn mở như MIT/Apache/BSD). | Ưu tiên thư viện gọn, phổ biến và có tài liệu chính thức rõ ràng để dễ bảo trì khi hết quota AI. |
| **1.3.4 Bộ dữ liệu mẫu (Dataset)** | Dữ liệu giả lập KTX ĐH Thủy Lợi: `≥ 200` hồ sơ SV, `≥ 30` phòng, `≥ 02` khu nhà (`D06`, gói `1.5.1` / `#21`) | `1.5` – `1.6` | `0 VNĐ` | **Dung lượng:** `~5–20 MB`. **Giấy phép hợp pháp:** *Synthetic data* tự sinh độc lập bằng script Python phục vụ nội bộ đồ án NCKH, `0%` dữ liệu cá nhân thật (`CCCD`/`SĐT`/mật khẩu), không ràng buộc bản quyền bên thứ ba. | Lưu sẵn bản seed tĩnh (`JSON`/`SQL`) đã làm sạch để tái tạo nhanh dữ liệu chuẩn khi demo hoặc chạy benchmark lặp lại. |

### 4.3. Dự toán chi phí nhân công quy đổi giả định (`VNĐ`) và Quỹ dự phòng `15%`

Thực hiện quy đổi giả định từ giờ công (`E` + `A`/`C` Overhead) theo đúng đơn giá tham chiếu tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng 1.1 & Mục 4) để thực hành lập dự toán CNTT:

| Hạng mục chi phí | Vai trò / Định mức | Đơn giá giả định (`VNĐ/giờ`) | Khối lượng (`R + A/C`) | Thành tiền quy đổi (`VNĐ`) | Chi phí tiền mặt thực chi |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **1. Nhân công — Vũ Thị Nga** | `Nhóm trưởng (PM)` | `120.000` | `24.58h + 14.32h = 38.90h` | `4.668.000` | `0 VNĐ` |
| **2. Nhân công — Phạm Tiến Anh** | `QA / Quản lý rủi ro` | `90.000` | `60.08h + 10.00h = 70.08h` | `6.307.200` | `0 VNĐ` |
| **3. Nhân công — Nguyễn Thạc Gia Huy** | `Thành viên (BA / Dev)` | `100.000` | `130.42h + 5.00h = 135.42h` | `13.542.000` | `0 VNĐ` |
| **4. Nhân công — Dương Thế Sơn** | `Thành viên (BA / Dev)` | `100.000` | `128.08h + 5.00h = 133.08h` | `13.308.000` | `0 VNĐ` |
| **Tổng chi phí nhân công quy đổi (trước dự phòng)** | **04 thành viên** | — | **`377.49h`** *(tổng dòng làm tròn `377.48h`)* | **`37.825.200 VNĐ`** | **`0 VNĐ`** |
| **5. Hạ tầng, Phần mềm, IDE & Dữ liệu giả lập** | Máy cá nhân, gói SV, mã nguồn mở | `0` | Theo Bảng `4.2` | `0` | `0 VNĐ` |
| **6. Quỹ dự phòng rủi ro (`Contingency Reserve`)** | **`15%`** tách dòng riêng | — | **`+51.48 giờ công`** *(15% × `E`)* / *(`+56.62h` nếu tính 15% × `(E + A/C)`)* | **`5.673.780 VNĐ`** *(15% × `37.825.200`)* | **`0 VNĐ`** |
| **TỔNG DỰ TOÁN QUY ĐỔI GIẢ ĐỊNH (Gồm dự phòng `15%`)** | **Full Scope (`31` gói WBS)** | — | **`428.97 giờ công`** *(tính theo `15% × E`)* | **`43.498.980 VNĐ`** | **`0 VNĐ`** |

> **Ghi chú:**
> - **Giải trình cơ sở tính dòng dự phòng `15%`:** Về mặt **giờ công**, nhóm đồng bộ với File `01` và File `03` theo công thức `15% × tổng E (343.17h) = +51.48 giờ công` (tổng `428.97h`). Về mặt **tiền quy đổi giả định (`VNĐ`)**, con số `5.673.780 VNĐ` được tính theo `15% × tổng chi phí nhân công quy đổi trước dự phòng (37.825.200 VNĐ)` (tương ứng `+56.62 giờ công` nếu áp dụng `15%` lên cả `E + A/C Overhead = 377.49h`, tổng giờ `434.11h` — vẫn nằm trong quỹ khả dụng `462.00h`). Nếu quy đổi riêng `15% × chi phí nhân công trực tiếp E (34.206.800 VNĐ)` thì dự phòng là `5.131.020 VNĐ` và tổng dự toán giả định là `42.956.220 VNĐ`.
> - Theo phân công **sau cân bằng tải** ở Mục 5.3 của [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) (`Nga 90.57h`, `Tiến Anh 84.08h`, `Huy 94.50h`, `Sơn 108.33h`), chi phí nhân công quy đổi giả định tương ứng là **`38.718.600 VNĐ`** trước dự phòng và **`44.526.390 VNĐ`** nếu cộng đủ **`15%`** dự phòng (`15% × 38.718.600`).
> - Toàn bộ con số `VNĐ` trên là **chi phí quy đổi giả định phục vụ học thuật**; **tổng chi phí tiền mặt thực chi của nhóm sinh viên vẫn giữ đúng `0 VNĐ`** theo ràng buộc của đề tài.

---

## 5. Nhận diện gói công việc rủi ro cao và đầu vào cho cân bằng nguồn lực

### 5.1. Top gói công việc có độ bất định (phương sai `σ²`) cao nhất

| Thứ hạng | Mã WBS (`#Issue`) | Tên gói công việc | E (giờ) | Biên độ `P - O` (giờ) | Phương sai `σ²` | Nguyên nhân rủi ro & Biện pháp kiểm soát đề xuất |
| :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | **1.4.6** (`#15`) | Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm) | 21.00 | 18 | **9.00** | Xử lý đồng thời ràng buộc cứng (100% chính xác) và tối ưu ràng buộc mềm dưới ngưỡng `< 5 giây` cho 200+ SV. **Kiểm soát:** Thiết kế bộ test biên từ `1.5.1` sớm, chốt trọng số ràng buộc mềm trước khi code (`A6`). |
| **2** | **1.5.4** (`#24`) | Sửa lỗi, hoàn thiện ứng dụng và chỉnh sửa tài liệu | 17.00 | 18 | **9.00** | Khối lượng sửa lỗi và cập nhật tài liệu phụ thuộc số bug phát sinh trong kiểm thử tích hợp và hiệu năng. **Kiểm soát:** Chia milestone kiểm thử sớm theo từng cụm mô-đun thay vì dồn cuối giai đoạn `1.4`. |
| **3** | **1.4.12** (`#1`) | Xây dựng chức năng AI gợi ý phòng phù hợp *(Could Have)* | 13.00 | 14 | **5.44** | Phụ thuộc hoàn thiện thuật toán lõi `1.4.6` và dễ gặp hallucination/lệch logic khi tích hợp gợi ý. **Kiểm soát:** Xếp vào nhóm `Could Have`, dùng làm vùng đệm phạm vi nếu tiến độ căng. |
| **4** | **1.6.2** (`#28`) | Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH | 18.33 | 14 | **5.44** | Khối lượng viết và chuẩn hóa định dạng lớn vào cuối kỳ. **Kiểm soát:** Tích lũy nội dung theo từng mốc `1.1`–`1.5`, không chờ xong code mới bắt đầu viết. |
| **5** | **1.1.4** (`#2`) | Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE | 14.67 | 12 | **4.00** | Đòi hỏi thử nghiệm thực tế để bộ rules/prompts chạy ổn định trên ngữ cảnh dự án KTX. **Kiểm soát:** Thống nhất một chuẩn rules chung cho cả nhóm ngay trong giai đoạn `1.1`. |
| **6** | **1.3.1** (`#7`) | Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF) | 14.67 | 12 | **4.00** | Sai sót thiết kế bảng giường/phòng/hồ sơ sẽ lan truyền sang toàn bộ 12 gói của giai đoạn `1.4`. **Kiểm soát:** Bắt buộc PM, QA và cả 02 Dev cùng review ERD trước khi sang lập trình. |
| **7** | **1.5.2** (`#22`) | Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống | 14.67 | 12 | **4.00** | Dễ phát sinh nhiều vòng kiểm thử lại (regression) nếu các mô-đun ghép nối muộn. **Kiểm soát:** Chuẩn bị kịch bản test song song với giai đoạn `1.4`. |

### 5.2. Phát hiện sơ bộ bàn giao sang bước đánh giá và cân bằng nguồn lực

1. **Dồn tải cục bộ ở giai đoạn phát triển (`1.4`) cho 02 Dev:** **Nguyễn Thạc Gia Huy** (`60.33` giờ) và **Dương Thế Sơn** (`67.00` giờ) gánh toàn bộ `127.33` giờ (`100%` công sức trực tiếp giai đoạn `1.4`), dễ tạo điểm nghẽn nếu chạy tuần tự. Cần tách nhánh công việc Backend/Frontend song song và giãn thời lượng giai đoạn `1.4` ở [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md).
2. **Mất cân đối tải theo thời gian của QA (`Phạm Tiến Anh`):** Trong giai đoạn `1.3` và `1.4`, Tiến Anh chưa có gói `R` trực tiếp (`0.00` giờ) nhưng lại dồn tới `44.50` giờ trong giai đoạn `1.5` (`74.07%` tổng khối lượng `R` của bản thân). Có thể **kéo sớm gói `1.5.1` (`#21` — `11.33` giờ)** về thực hiện song song trong nửa sau giai đoạn `1.4` (ngay sau khi chốt ERD ở `1.3.1`) để san phẳng biểu đồ tải và kiểm thử cuốn chiếu từng mô-đun.
3. **Cân đối vai trò quản trị (`A`/`C`) và vùng đệm phạm vi (`1.4.12` / `#1`):** Khi đánh giá mức độ đóng góp `25%` mỗi thành viên, cần tính đầy đủ công sức điều phối/kiểm duyệt của **Vũ Thị Nga** (`28/31` gói `A`) và **Phạm Tiến Anh** (`24/31` gói `C`). Trong trường hợp lịch học cuối kỳ quá tải, giữ nguyên tùy chọn tạm hoãn hoặc thu gọn gói `1.4.12` (`Could Have`, `13.00` giờ) theo quy trình Change Request mà vẫn bảo đảm 100% mục tiêu cốt lõi (`330.17` giờ).
