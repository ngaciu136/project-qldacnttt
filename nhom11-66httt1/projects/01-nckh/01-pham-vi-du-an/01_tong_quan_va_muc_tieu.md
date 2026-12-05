# 01. Tổng Quan Và Mục Tiêu Dự Án

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thuỷ Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Nguyễn Thạc Gia Huy — MSSV: `2451160791` — Vai trò: `Thành viên (BA / Dev)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Phiên bản:** `1.0`

---

## 1. Tên đề tài NCKH

- **Tên đề tài tiếng Việt:** _Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thuỷ Lợi_
- **Loại hình dự án:** Đề tài Nghiên cứu Khoa học (NCKH) sinh viên gắn với học phần _Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)_.
- **Định hướng triển khai:** Kết hợp nghiên cứu – thực nghiệm quy trình phát triển phần mềm bằng **Agent-first IDE** với việc phân tích, thiết kế và xây dựng **Ứng dụng Web quản lý và xếp ghép phòng KTX (Prototype/MVP)** cho bài toán thực tế tại Trường Đại học Thuỷ Lợi.

---

## 2. Bối cảnh và bài toán thực tiễn

### 2.1. Bối cảnh nghiệp vụ tại Ký túc xá Trường Đại học Thuỷ Lợi

Mỗi năm học và học kỳ, Ban Quản lý Ký túc xá (KTX) Trường Đại học Thuỷ Lợi tiếp nhận lượng lớn hồ sơ đăng ký nội trú, gia hạn, chuyển phòng và trả phòng của sinh viên trên nhiều khu nhà, tầng và loại phòng khác nhau. Khi triển khai chủ yếu bằng quy trình thủ công hoặc bảng tính rời rạc, công tác xếp ghép phòng đối mặt với các vấn đề thực tiễn sau:

- **P1 — Khó đảm bảo đồng thời ràng buộc cứng và ràng buộc mềm:** Việc xếp phòng vừa phải tuyệt đối chính xác về giới tính, sức chứa phòng và trạng thái giường sẵn sàng (ràng buộc cứng), vừa cần xét đến đối tượng chính sách ưu tiên, khóa/ngành học và mức độ tương đồng thói quen sinh hoạt (giờ giấc ngủ nghỉ, mức độ yên tĩnh, thói quen học tập/sinh hoạt chung).
- **P2 — Tốn thời gian xử lý và dễ sai sót dữ liệu:** Khối lượng hồ sơ dồn vào đầu kỳ lớn khiến thao tác đối chiếu phòng trống, giường trống và điều chỉnh/hoán đổi thủ công mất nhiều công sức, dễ phát sinh nhầm lẫn hoặc xung đột sức chứa.
- **P3 — Thiếu công cụ hỗ trợ ra quyết định và báo cáo trực quan:** Cán bộ KTX khó theo dõi nhanh tỷ lệ lấp đầy theo khu/phòng và tổng hợp danh sách phân phòng; sinh viên chưa thuận tiện trong việc khai báo nguyện vọng ghép phòng và tra cứu kết quả xếp phòng.

### 2.2. Bối cảnh công nghệ và vai trò của Agent-first IDE

Cùng với sự phát triển của AI tạo sinh trong kỹ nghệ phần mềm, các môi trường phát triển theo hướng **Agent-first IDE** đang thay đổi cách thức xây dựng hệ thống: thay vì chỉ gợi ý hoàn thiện từng dòng mã, AI Agent có thể hiểu ngữ cảnh dự án (context), tuân thủ bộ quy tắc dự án (rules/skills), lập kế hoạch, phân rã tác vụ, sinh tài liệu phân tích – thiết kế, viết mã nguồn đa tệp và hỗ trợ kiểm thử dưới sự kiểm soát của con người.

- **P4 — Nhu cầu đánh giá bài bản quy trình áp dụng Agent-first IDE:** Mặc dù giúp tăng tốc phát triển phần mềm, việc sử dụng Agent-first IDE vẫn tiềm ẩn rủi ro như suy diễn sai ngữ cảnh (hallucination) hoặc thiếu nhất quán giữa tài liệu và mã nguồn. Do đó, cần áp dụng thực nghiệm vào một bài toán cụ thể (quản lý xếp ghép phòng KTX) để xây dựng quy trình phối hợp người – Agent chuẩn hóa và đo lường hiệu quả bằng các chỉ số định lượng.

---

## 3. Mục tiêu dự án (SMART)

- **Specific (Cụ thể):**
  - Nghiên cứu tổng quan kiến trúc, cơ chế làm việc (agentic workflow, quản lý context, rules/skills) và thiết lập quy trình áp dụng Agent-first IDE xuyên suốt tối thiểu **03 giai đoạn**: _Phân tích_, _Thiết kế/Lập trình_ và _Kiểm thử_.
  - Áp dụng trực tiếp Agent-first IDE để phân tích, thiết kế và xây dựng **Ứng dụng Web quản lý và xếp ghép phòng KTX Trường Đại học Thuỷ Lợi (Prototype/MVP)** với 02 vai trò chính (_Ban quản lý KTX_ và _Sinh viên_), bao gồm quản lý cơ sở vật chất KTX, tiếp nhận hồ sơ & khảo sát nguyện vọng sinh viên, thuật toán xếp/ghép phòng tự động, điều chỉnh thủ công có cảnh báo xung đột, tra cứu và thống kê/xuất danh sách.

- **Measurable (Đo lường được):**
  - **Hồ sơ QLDA & Phân tích thiết kế:** Hoàn thiện 100% bộ tài liệu phạm vi (`01`–`04`), `danhsachnhom.md` và bộ tài liệu SRS/System Design (bao phủ 100% chức năng In-Scope, sơ đồ ERD chuẩn hóa tối thiểu 3NF).
  - **Hiệu năng và độ chính xác của ứng dụng KTX:** **100%** trường hợp xếp phòng tự động không vi phạm ràng buộc cứng (giới tính, sức chứa, trạng thái phòng); thời gian xử lý xếp ghép cho **200+ sinh viên** dưới **5 giây** trên bộ dữ liệu mẫu gồm tối thiểu **200 hồ sơ sinh viên giả lập** và **30+ phòng** thuộc tối thiểu **02 khu nhà**.
  - **Chất lượng kiểm thử:** Đạt tối thiểu **90% test case Pass** ở mức độ nghiêm trọng cao/trung bình và không còn lỗi chặn luồng nghiệp vụ chính.
  - **Đánh giá thực nghiệm Agent-first IDE:** Ghi nhận nhật ký thực nghiệm với tối thiểu **03 chỉ số định lượng** (thời gian hoàn thành tác vụ, số lỗi phát sinh/được sửa, tỷ lệ mã nguồn/tài liệu sinh tự động đạt chuẩn sau kiểm duyệt).

- **Achievable (Khả thi):**
  - Phù hợp với năng lực chuyên môn của nhóm **04 sinh viên lớp `66HTTT1`** (có nền tảng về phân tích thiết kế HTTT, CSDL và phát triển Web mã nguồn mở), tận dụng hiệu quả Agent-first IDE ở gói miễn phí/hỗ trợ sinh viên với ngân sách **0 đồng**, sử dụng dữ liệu giả lập độc lập và có sự hướng dẫn, rà soát trực tiếp từ GVHD Đỗ Oanh Cường.

- **Relevant (Liên quan):**
  - Giải quyết trực tiếp bài toán chuyển đổi số nghiệp vụ xếp ghép phòng KTX tại Trường Đại học Thuỷ Lợi, đồng thời bám sát xu hướng công nghệ phần mềm hiện đại (Agent-first Software Engineering) và đáp ứng đầy đủ yêu cầu của học phần _QLDACNTT_ cũng như hoạt động NCKH sinh viên.

- **Time-bound (Giới hạn thời gian):**
  - Toàn bộ các giai đoạn từ xác định phạm vi, phân tích thiết kế, phát triển prototype, kiểm thử thực nghiệm đến hoàn thiện báo cáo tổng kết và slide bảo vệ (10–15 phút) được triển khai và nghiệm thu đúng theo các mốc tiến độ của học phần _QLDACNTT_ và lịch trình đề tài NCKH sinh viên; mọi sản phẩm bàn giao được cập nhật đúng hạn trên nhánh `nhom11-66httt1`.

---

## 4. Sản phẩm cốt lõi dự kiến

Các sản phẩm cốt lõi của dự án được phân nhóm rõ ràng và ánh xạ trực tiếp sang danh mục sản phẩm bàn giao (`D01`–`D08`) trong tài liệu _Tuyên Bố Phạm Vi Dự Án (`02_tuyen_bo_pham_vi.md`)_:

| Nhóm sản phẩm                                 | Mã bàn giao liên kết | Sản phẩm cốt lõi dự kiến                                                                                                                                                            | Giá trị mang lại                                                                                                                 |
| :-------------------------------------------- | :------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| **Nghiên cứu & Thực nghiệm Agent-first IDE**  |     `D01`, `D02`     | Báo cáo tổng quan, bộ quy tắc/mẫu prompt, quy trình áp dụng Agent-first IDE và báo cáo đánh giá hiệu quả thực nghiệm có chỉ số định lượng.                                          | Chuẩn hóa cách thức phối hợp người – Agent, làm cơ sở khoa học đánh giá ưu điểm, hạn chế và rủi ro khi ứng dụng Agent-first IDE. |
| **Hồ sơ QLDA & Phân tích thiết kế hệ thống**  |     `D03`, `D04`     | Hồ sơ xác định phạm vi (Tổng quan, Phạm vi, WBS, RACI), tài liệu đặc tả yêu cầu (SRS), sơ đồ Use Case, thiết kế CSDL (ERD ≥ 3NF) và kiến trúc hệ thống.                             | Đảm bảo dự án được quản lý bài bản theo chuẩn QLDACNTT, thống nhất phạm vi và kiến trúc trước khi lập trình.                     |
| **Ứng dụng Web quản lý & xếp ghép phòng KTX** |        `D05`         | Mã nguồn ứng dụng Web (Frontend, Backend, Database) cùng mô-đun thuật toán xếp/ghép phòng tự động theo ràng buộc cứng – mềm, hỗ trợ điều chỉnh thủ công, tra cứu và xuất danh sách. | Chứng minh tính khả thi của giải pháp qua sản phẩm thực tế, hỗ trợ tối ưu hóa bài toán phân phòng KTX ĐH Thủy Lợi.               |
| **Dữ liệu mẫu, Kiểm thử & Tổng kết NCKH**     | `D06`, `D07`, `D08`  | Bộ dữ liệu giả lập KTX (200+ sinh viên, 30+ phòng, 02+ khu nhà), báo cáo kiểm thử, báo cáo tổng kết NCKH, slide thuyết trình và kịch bản demo.                                      | Xác thực chất lượng sản phẩm một cách khách quan và đảm bảo đầy đủ hồ sơ nghiệm thu học phần / bảo vệ NCKH.                      |

---

## 5. Danh sách các bên liên quan chính (Stakeholders)

|    Mã    | Bên liên quan                                                           |                 Phân loại                  | Vai trò trong dự án                                                                                                                      | Mối quan tâm & Kỳ vọng chính                                                                                                                                                               |
| :------: | :---------------------------------------------------------------------- | :----------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ST01** | **GV. Đỗ Oanh Cường**                                                   | Bên ngoài (Tài trợ học thuật / Nghiệm thu) | Giảng viên hướng dẫn, góp ý chuyên môn và đánh giá nghiệm thu                                                                            | Dự án đúng trọng tâm nghiên cứu Agent-first IDE, tuân thủ chặt chẽ quy chuẩn quản lý dự án CNTT, đảm bảo tính khoa học, tiến độ và đóng góp thực chất của từng thành viên.                 |
| **ST02** | **Ban Quản lý KTX Trường ĐH Thuỷ Lợi** _(đối tượng nghiệp vụ mô phỏng)_ |      Bên ngoài (Người dùng quản trị)       | Đại diện nghiệp vụ quản trị (Admin/Staff)                                                                                                | Quản lý chính xác khu/phòng/giường; thuật toán xếp ghép phòng nhanh, công bằng, không vi phạm ràng buộc cứng; dễ điều chỉnh thủ công, theo dõi tỷ lệ lấp đầy và xuất danh sách phân phòng. |
| **ST03** | **Sinh viên nội trú / đăng ký ở KTX** _(đối tượng người dùng mô phỏng)_ |        Bên ngoài (Người dùng cuối)         | Người dùng cuối (End-user)                                                                                                               | Đăng ký nội trú, khai báo tiêu chí thói quen sinh hoạt/nguyện vọng ghép phòng thuận tiện và tra cứu kết quả xếp phòng, bạn cùng phòng minh bạch.                                           |
| **ST04** | **Nhóm thực hiện dự án `nhom11-66httt1`**                               |             Nội bộ (Đội dự án)             | Trực tiếp nghiên cứu, phân tích, lập trình, kiểm thử và lập báo cáo (Vũ Thị Nga – PM, Phạm Tiến Anh, Nguyễn Thạc Gia Huy, Dương Thế Sơn) | Phân công rõ ràng theo WBS/RACI, hoàn thành đúng phạm vi và hạn nộp trên nhánh `nhom11-66httt1`, làm chủ quy trình dùng Agent-first IDE và đạt kết quả đánh giá cao.                       |
| **ST05** | **Khoa CNTT & Hội đồng đánh giá NCKH Trường ĐH Thuỷ Lợi**               |      Bên ngoài (Quản lý & Thẩm định)       | Đơn vị tổ chức, thẩm định và nghiệm thu đề tài NCKH sinh viên                                                                            | Đề tài có tính mới về công nghệ, giá trị ứng dụng thực tiễn tại nhà trường và hồ sơ báo cáo đầy đủ đúng chuẩn quy định.                                                                    |
