# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Dương Thế Sơn — MSSV: `2451160821` — Vai trò: `BA / Dev (@duteso)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Phiên bản:** `1.0`

---

## 1. Danh mục sản phẩm bàn giao (Deliverables) và tiêu chí nghiệm thu (Acceptance Criteria)

| Mã bàn giao | Hạng mục | Sản phẩm bàn giao | Mô tả ngắn gọn | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :-: | :--- | :--- | :--- | :--- |
| **D01** | Nghiên cứu & thực nghiệm Agent-first IDE | Báo cáo tổng quan và quy trình áp dụng Agent-first IDE | Tổng hợp kiến trúc, cơ chế làm việc (agentic workflow, context, rules/skills) và quy trình chuẩn khi áp dụng Agent-first IDE vào phát triển phần mềm. | Trình bày rõ tối thiểu 03 giai đoạn áp dụng (Phân tích, Thiết kế/Lập trình, Kiểm thử), kèm bộ quy tắc/mẫu prompt dùng thực tế trong dự án và được GVHD thông qua. |
| **D02** | Nghiên cứu & thực nghiệm Agent-first IDE | Báo cáo đánh giá hiệu quả áp dụng Agent-first IDE | Ghi nhận số liệu thực nghiệm và so sánh hiệu quả khi sử dụng Agent-first IDE trong quá trình xây dựng hệ thống KTX. | Có bảng nhật ký thực nghiệm và tối thiểu 03 chỉ số định lượng (thời gian hoàn thành tác vụ, số lỗi phát sinh/được sửa, tỷ lệ mã nguồn/tài liệu sinh tự động đạt chuẩn sau kiểm duyệt). |
| **D03** | Tài liệu QLDA | Hồ sơ xác định phạm vi dự án (Task 01) | Bộ 04 tệp tài liệu phạm vi (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) và `danhsachnhom.md`. | Đầy đủ 100% tệp theo đúng cấu trúc thư mục quy định; nội dung nhất quán giữa WBS, RACI và phạm vi; 100% thành viên có commit hợp lệ trên nhánh `nhom11-66httt1`. |
| **D04** | Phân tích & Thiết kế hệ thống | Tài liệu đặc tả yêu cầu và thiết kế hệ thống (SRS & System Design) | Đặc tả yêu cầu chức năng/phi chức năng, sơ đồ Use Case, thiết kế CSDL (ERD) và kiến trúc hệ thống quản lý xếp ghép phòng KTX. | Bao phủ 100% chức năng trong mục In-Scope; sơ đồ ERD chuẩn hóa tối thiểu dạng 3NF; không mâu thuẫn giữa luồng nghiệp vụ và lược đồ dữ liệu. |
| **D05** | Sản phẩm phần mềm | Ứng dụng Web quản lý và xếp ghép phòng KTX (Prototype/MVP) | Hệ thống Web gồm Backend, Frontend, Database và mô-đun thuật toán xếp/ghép phòng tự động theo ràng buộc cứng và ràng buộc mềm. | Chạy ổn định trên môi trường demo; 100% trường hợp xếp phòng tự động không vi phạm ràng buộc cứng (giới tính, sức chứa giường, trạng thái sẵn sàng của phòng); thời gian xếp cho 200+ sinh viên dưới 5 giây. |
| **D06** | Dữ liệu & Kiểm thử | Bộ dữ liệu mẫu KTX ĐH Thủy Lợi và Báo cáo kiểm thử | Dữ liệu giả lập khu nhà, phòng, giường và hồ sơ sinh viên; bộ test case kiểm thử chức năng và thuật toán xếp ghép phòng. | Có tối thiểu 200 hồ sơ sinh viên giả lập và 30+ phòng thuộc tối thiểu 02 khu nhà; đạt tối thiểu 90% test case Pass ở mức độ nghiêm trọng cao/trung bình không còn lỗi chặn luồng chính. |
| **D07** | Tổng kết NCKH | Báo cáo tổng kết đề tài NCKH | Tài liệu báo cáo hoàn chỉnh tổng hợp cơ sở lý thuyết Agent-first IDE, quá trình phân tích — xây dựng ứng dụng KTX và kết quả thực nghiệm. | Đúng định dạng báo cáo NCKH sinh viên; đầy đủ các chương mục theo hướng dẫn của GVHD; không còn lỗi trình bày hoặc nội dung giữ chỗ. |
| **D08** | Báo cáo & Trình bày | Slide thuyết trình và kịch bản demo | Bộ slide bảo vệ/báo cáo kết quả đề tài kèm kịch bản trình diễn trực tiếp ứng dụng và quy trình làm việc với Agent-first IDE. | Trình bày súc tích trong thời lượng quy định (10–15 phút); kịch bản demo thực hiện trơn tru các luồng chính từ tiếp nhận hồ sơ đến xếp ghép phòng và xuất kết quả. |

---

## 2. Trong phạm vi (In-Scope)

### 2.1. Nghiên cứu và áp dụng Agent-first IDE
- Tìm hiểu khái niệm, nguyên lý hoạt động, quản lý ngữ cảnh (context), phân rã tác vụ và điều phối agent trong Agent-first IDE.
- Thiết lập bộ quy tắc dự án (project rules/prompts) hỗ trợ nhất quán cho các thành viên khi sinh tài liệu và mã nguồn.
- Áp dụng thực tế Agent-first IDE vào các khâu: phân tích yêu cầu nghiệp vụ KTX, thiết kế CSDL & API, lập trình giao diện/backend, viết test case và rà soát lỗi.
- Theo dõi, đo lường và đánh giá ưu điểm, hạn chế cũng như rủi ro (hallucination, sai lệch ngữ cảnh) khi dùng Agent-first IDE.

### 2.2. Ứng dụng quản lý xếp ghép phòng ký túc xá (ĐH Thủy Lợi)
- **Quản lý tài khoản và phân quyền:** Đăng nhập, phân quyền tối thiểu 02 vai trò chính gồm *Ban quản lý KTX (Admin/Staff)* và *Sinh viên*.
- **Quản lý cơ sở vật chất KTX:** Thêm/sửa/xem danh mục tòa nhà/khu KTX, tầng, phòng (loại phòng, giới tính quy định, sức chứa tối đa, số chỗ trống, trạng thái hoạt động) và giường ở.
- **Tiếp nhận hồ sơ và khảo sát nguyện vọng sinh viên:** Nhập/đăng ký thông tin sinh viên (MSSV, họ tên, giới tính, khóa/ngành, đối tượng ưu tiên, loại phòng mong muốn) và các tiêu chí thói quen sinh hoạt phục vụ ghép phòng (giờ giấc ngủ nghỉ, mức độ yên tĩnh, thói quen học tập/sinh hoạt chung).
- **Thuật toán xếp và ghép phòng tự động:**
  - Tuân thủ **100% ràng buộc cứng**: đúng giới tính theo phòng/khu, không vượt quá sức chứa phòng, đúng trạng thái phòng sẵn sàng sử dụng.
  - Tối ưu **ràng buộc mềm**: ưu tiên đối tượng chính sách, ghép bạn cùng phòng có mức độ tương đồng cao về thói quen sinh hoạt, khóa/ngành học hoặc nguyện vọng đăng ký.
- **Điều chỉnh và quản lý xếp phòng thủ công:** Cho phép cán bộ KTX xem kết quả đề xuất, phê duyệt, hoán đổi hoặc chuyển phòng thủ công có kiểm tra cảnh báo xung đột ràng buộc.
- **Tra cứu, thống kê và xuất dữ liệu:** Sinh viên tra cứu phòng được xếp và bạn cùng phòng; cán bộ KTX xem dashboard tỷ lệ lấp đầy theo khu/phòng và xuất danh sách phân phòng (CSV/Excel hoặc bảng in).

### 2.3. Tài liệu quản lý dự án và nghiệm thu NCKH
- Hoàn thiện đầy đủ hồ sơ quản lý dự án theo tiến độ học phần QLDACNTT (Phạm vi, WBS, RACI, kế hoạch tiến độ, quản lý rủi ro).
- Đóng gói mã nguồn trong kho lưu trữ nhóm kèm hướng dẫn cài đặt, khởi chạy và bộ dữ liệu mẫu mô phỏng.
- Biên soạn báo cáo tổng kết NCKH và slide thuyết trình bảo vệ đề tài.

---

### Phân biệt chức năng bắt buộc và mở rộng

Theo [WBS của nhóm](03_wbs_phan_ra_cong_viec.md), thuật toán xếp ghép 1.4.6 là chức năng bắt buộc. Tính năng AI gợi ý phòng 1.4.12 thuộc nhóm *Could Have* và chỉ triển khai khi đủ nguồn lực. Việc chưa triển khai gợi ý AI không làm thay đổi yêu cầu nghiệm thu thuật toán chính. Nhóm vẫn đánh giá quy trình sử dụng Agent-first IDE trong D01 và D02.

| Bằng chứng cần lưu | Gói phụ trách | Điều kiện nghiệm thu |
|---|---|---|
| Danh sách phòng, giường và hồ sơ giả lập | 1.5.1 · #21 | Ít nhất 200 hồ sơ, 30 phòng và 2 khu nhà |
| Kết quả phân phòng và danh sách chờ | 1.4.6 · #15 | Không trùng sinh viên, không vi phạm ràng buộc cứng. Nếu hết chỗ, hồ sơ còn lại phải có lý do chờ. |
| Nhật ký đo hiệu năng | 1.5.3 · #23 | Thời gian xếp phòng dưới 5 giây. Kết quả đúng 5 giây không đạt. |
| Báo cáo tích hợp và kiểm thử lại | 1.5.2 và 1.5.4 · #22, #24 | Tối thiểu 90% ca mức cao và trung bình đạt, không còn lỗi chặn luồng chính |

## 3. Ngoài phạm vi (Out-of-Scope)

Để đảm bảo tính khả thi trong khuôn khổ thời gian học phần và nguồn lực của nhóm, các nội dung sau **không thuộc phạm vi** của dự án:

- **OS1 — Tích hợp trực tiếp hệ thống chính thức của nhà trường:** Không kết nối trực tiếp tới CSDL đào tạo, cổng sinh viên hay hệ thống đăng nhập tập trung (SSO) của Trường Đại học Thủy Lợi; dự án sử dụng dữ liệu giả lập độc lập.
- **OS2 — Cổng thanh toán trực tuyến và kế toán tài chính thật:** Không tích hợp thanh toán qua ngân hàng/ví điện tử (VNPay, MoMo...) và không xây dựng phân hệ tính hóa đơn điện, nước, công nợ hàng tháng.
- **OS3 — Ứng dụng di động native:** Không phát triển app riêng cho iOS/Android; sản phẩm chỉ triển khai dưới dạng ứng dụng Web (hỗ trợ hiển thị responsive trên trình duyệt máy tính và điện thoại).
- **OS4 — Triển khai vận hành thực tế (Production):** Không triển khai lên hạ tầng máy chủ chính thức của KTX ĐH Thủy Lợi và không chịu trách nhiệm vận hành thực tế sau khi nghiệm thu học phần/NCKH.
- **OS5 — Các nghiệp vụ vận hành KTX mở rộng ngoài xếp ghép phòng:** Không bao gồm quản lý ra vào bằng thẻ từ/camera, quản lý bảo trì cơ sở vật chất, quản lý kỷ luật nội trú hay quản lý bãi gửi xe.
- **OS6 — Tự huấn luyện mô hình AI/LLM:** Không nghiên cứu hay tự huấn luyện (fine-tune/pre-train) mô hình ngôn ngữ lớn riêng; chỉ sử dụng và cấu hình Agent-first IDE có sẵn.

---

## 4. Giả định (Assumptions)

- **A1 — Nghiệp vụ và quy chế KTX:** Quy trình đăng ký nội trú và các tiêu chí ưu tiên/xếp phòng KTX ĐH Thủy Lợi được tham khảo từ quy chế công khai và mô phỏng sát thực tế, không thay đổi đột ngột trong thời gian thực hiện dự án.
- **A2 — Dữ liệu đầu vào giả lập:** Nhóm có thể tự xây dựng bộ dữ liệu giả lập đủ lớn và đa dạng (hồ sơ sinh viên, thói quen sinh hoạt, cơ cấu phòng KTX) để kiểm thử thuật toán xếp ghép phòng mà không cần trích xuất dữ liệu thật của sinh viên.
- **A3 — Tính sẵn sàng của Agent-first IDE:** Các thành viên có thể tiếp cận và sử dụng ổn định công cụ Agent-first IDE trong suốt giai đoạn phân tích, lập trình và kiểm thử.
- **A4 — Hạ tầng làm việc cá nhân:** Cả 04 thành viên đều có máy tính cá nhân kết nối Internet, cài đặt đầy đủ môi trường lập trình, Git và có tài khoản GitHub hoạt động bình thường.
- **A5 — Sự hỗ trợ của GVHD:** Giảng viên hướng dẫn sẵn sàng góp ý và phê duyệt các mốc sản phẩm (phạm vi, thiết kế, demo thuật toán) theo đúng lịch trình học phần.
- **A6 — Tiêu chí xếp ghép phòng:** Các trọng số ràng buộc mềm trong thuật toán ghép phòng được xác định và thống nhất nội bộ trước khi bước vào giai đoạn lập trình chi tiết.

---

## 5. Ràng buộc (Constraints)

- **Thời gian:** Dự án phải tuân thủ chặt chẽ các mốc thời gian giao bài và nghiệm thu của học phần *Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)* cũng như tiến độ đề tài NCKH sinh viên; mọi sản phẩm bàn giao phải được đẩy lên nhánh `nhom11-66httt1` đúng hạn quy định.
- **Nhân lực:** Nhóm thực hiện gồm đúng **04 thành viên** lớp `66HTTT1` (Vũ Thị Nga, Phạm Tiến Anh, Nguyễn Thạc Gia Huy, Dương Thế Sơn), làm việc bán thời gian song song với lịch học các môn chuyên ngành khác.
- **Công nghệ:**
  - Sử dụng Agent-first IDE ở gói miễn phí hoặc gói hỗ trợ sinh viên (chịu giới hạn về hạn mức yêu cầu/quota và bắt buộc con người rà soát, kiểm duyệt 100% đầu ra trước khi commit).
  - Quản lý phiên bản tài liệu và mã nguồn thống nhất trên Git & GitHub theo mô hình Fork/Branch (`nhom11-66httt1`).
  - Lựa chọn ngăn xếp công nghệ Web mã nguồn mở, phổ biến, dễ cài đặt cục bộ để phục vụ demo và đánh giá.
- **Chi phí và bảo mật dữ liệu:**
  - Ngân sách dự án là **0 đồng** (không phát sinh chi phí thuê máy chủ trả phí hay mua API/dữ liệu thương mại).
  - Tuyệt đối không thu thập, lưu trữ hoặc đưa lên kho lưu trữ công khai các thông tin định danh cá nhân nhạy cảm thật (CCCD, số điện thoại, mật khẩu, khóa API) theo đúng quy định bảo mật của học phần.
