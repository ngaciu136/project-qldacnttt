# 03. Cấu Trúc Phân Rã Công Việc (WBS)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` — Vai trò: `Nhóm trưởng (PM)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Phiên bản:** `1.0`

---

## 1. Sơ đồ phân rã công việc (3 cấp)

- **Cấp 1:** Dự án nghiên cứu, áp dụng Agent-first IDE và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá Trường Đại học Thủy Lợi.
- **Cấp 2:** Các giai đoạn chính của dự án (`1.1` – `1.6`).
- **Cấp 3:** 31 gói công việc (Work Packages) bao phủ toàn bộ sản phẩm bàn giao (`D01` – `D08`) và phạm vi In-Scope.

```text
1.0. DỰ ÁN NGHIÊN CỨU AGENT-FIRST IDE VÀ XÂY DỰNG ỨNG DỤNG QUẢN LÝ XẾP GHÉP PHÒNG KÝ TÚC XÁ
│
├── 1.1. Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE
│   ├── 1.1.1. Xác định mục tiêu và phạm vi dự án
│   ├── 1.1.2. Xác định đối tượng sử dụng và các bên liên quan
│   ├── 1.1.3. Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi
│   └── 1.1.4. Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE
│
├── 1.2. Khảo sát và phân tích yêu cầu
│   ├── 1.2.1. Khảo sát quy trình quản lý ký túc xá
│   ├── 1.2.2. Thu thập và phân tích yêu cầu chức năng
│   ├── 1.2.3. Phân tích yêu cầu phi chức năng
│   └── 1.2.4. Xác định mức độ ưu tiên của các yêu cầu (MoSCoW)
│
├── 1.3. Thiết kế hệ thống
│   ├── 1.3.1. Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF)
│   ├── 1.3.2. Thiết kế giao diện người dùng
│   └── 1.3.3. Thiết kế quy trình nghiệp vụ và phân quyền
│
├── 1.4. Phát triển ứng dụng
│   ├── 1.4.1. Xây dựng chức năng tài khoản và quản lý người dùng
│   ├── 1.4.2. Xây dựng chức năng quản lý thông tin sinh viên
│   ├── 1.4.3. Xây dựng chức năng quản lý tòa nhà, tầng và phòng
│   ├── 1.4.4. Xây dựng chức năng đăng ký ở ký túc xá và khảo sát nguyện vọng
│   ├── 1.4.5. Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ
│   ├── 1.4.6. Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm)
│   ├── 1.4.7. Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công
│   ├── 1.4.8. Xây dựng chức năng tra cứu kết quả xếp phòng
│   ├── 1.4.9. Xây dựng chức năng lưu lịch sử và chuyển phòng
│   ├── 1.4.10. Xây dựng chức năng thông báo kết quả
│   ├── 1.4.11. Xây dựng chức năng thống kê tình trạng sử dụng phòng và xuất danh sách
│   └── 1.4.12. Xây dựng chức năng AI gợi ý phòng phù hợp
│
├── 1.5. Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm
│   ├── 1.5.1. Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử
│   ├── 1.5.2. Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống
│   ├── 1.5.3. Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng (< 5 giây)
│   ├── 1.5.4. Sửa lỗi và hoàn thiện ứng dụng
│   └── 1.5.5. Tổng hợp nhật ký và đánh giá định lượng hiệu quả Agent-first IDE
│
└── 1.6. Triển khai, báo cáo tổng kết và nghiệm thu
    ├── 1.6.1. Chuẩn bị môi trường và triển khai bản demo ứng dụng
    ├── 1.6.2. Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH
    └── 1.6.3. Thiết kế slide thuyết trình, kịch bản demo và nghiệm thu bàn giao
```

---

## 2. Từ điển WBS

Để dễ theo dõi và đối chiếu với ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`) cũng như danh mục sản phẩm bàn giao (`D01`–`D08` trong `02_tuyen_bo_pham_vi.md`), mỗi gói công việc được trình bày chi tiết dưới đây.

### 1.1. Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE

#### 1.1.1. Xác định mục tiêu và phạm vi dự án
- **Mô tả công việc:** Xác định bối cảnh bài toán thực tiễn, mục tiêu SMART, danh mục sản phẩm bàn giao (`D01`–`D08`), phạm vi In-Scope, Out-of-Scope, giả định và ràng buộc của dự án.
- **Đầu ra dự kiến:** Tài liệu `01_tong_quan_va_muc_tieu.md` và `02_tuyen_bo_pham_vi.md` (liên kết bàn giao `D03`).

#### 1.1.2. Xác định đối tượng sử dụng và các bên liên quan
- **Mô tả công việc:** Xác định các nhóm người dùng mục tiêu (Ban quản lý KTX, Sinh viên) và các bên liên quan (`ST01`–`ST05`); làm rõ vai trò, mối quan tâm và kỳ vọng của từng nhóm.
- **Đầu ra dự kiến:** Bảng phân tích các bên liên quan (`ST01`–`ST05`) và mô tả vai trò người dùng trong `01_tong_quan_va_muc_tieu.md` (liên kết bàn giao `D03`).

#### 1.1.3. Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi
- **Mô tả công việc:** Phân rã công việc theo WBS 3 cấp, phân công trách nhiệm theo ma trận RACI, thiết lập quy trình kiểm soát thay đổi phạm vi (Change Request), lập kế hoạch tiến độ và cập nhật phân công thành viên.
- **Đầu ra dự kiến:** Tài liệu `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `danhsachnhom.md` và kế hoạch tiến độ trong `docs/02_ke_hoach/` (liên kết bàn giao `D03`).

#### 1.1.4. Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE
- **Mô tả công việc:** Nghiên cứu kiến trúc và cơ chế vận hành của Agent-first IDE (agentic workflow, quản lý context, rules/skills); xây dựng quy trình phối hợp người – Agent xuyên suốt tối thiểu 03 giai đoạn (Phân tích, Thiết kế/Lập trình, Kiểm thử) và bộ quy tắc/mẫu prompt chuẩn cho nhóm.
- **Đầu ra dự kiến:** Báo cáo tổng quan, quy trình áp dụng Agent-first IDE (≥ 03 giai đoạn) và bộ quy tắc/mẫu prompt thực tế (liên kết bàn giao `D01`).

### 1.2. Khảo sát và phân tích yêu cầu

#### 1.2.1. Khảo sát quy trình quản lý ký túc xá
- **Mô tả công việc:** Tìm hiểu quy trình quản lý thông tin sinh viên, tiếp nhận hồ sơ đăng ký nội trú, xét duyệt, xếp ghép phòng theo ràng buộc cứng–mềm, chuyển phòng và thống kê tại KTX Trường Đại học Thủy Lợi.
- **Đầu ra dự kiến:** Tài liệu khảo sát và mô tả quy trình nghiệp vụ KTX (liên kết bàn giao `D04`).

#### 1.2.2. Thu thập và phân tích yêu cầu chức năng
- **Mô tả công việc:** Thu thập, phân tích và đặc tả chi tiết các yêu cầu chức năng (SRS) bao phủ 100% phạm vi In-Scope, kèm sơ đồ Use Case và đặc tả luồng xử lý.
- **Đầu ra dự kiến:** Danh sách yêu cầu chức năng, sơ đồ Use Case và tài liệu đặc tả SRS (liên kết bàn giao `D04`).

#### 1.2.3. Phân tích yêu cầu phi chức năng
- **Mô tả công việc:** Xác định các yêu cầu về bảo mật dữ liệu (không lưu dữ liệu nhạy cảm thật), hiệu năng (xếp ghép 200+ sinh viên < 5 giây), độ chính xác ràng buộc cứng (100%), tính dễ sử dụng và khả năng hiển thị responsive.
- **Đầu ra dự kiến:** Danh mục yêu cầu phi chức năng và tiêu chí đo lường trong tài liệu SRS (liên kết bàn giao `D04`).

#### 1.2.4. Xác định mức độ ưu tiên của các yêu cầu (MoSCoW)
- **Mô tả công việc:** Đánh giá mức độ cần thiết và phân loại toàn bộ yêu cầu chức năng theo phương pháp MoSCoW (`Must Have`, `Should Have`, `Could Have`, `Won't Have`) làm cơ sở lập kế hoạch phát triển.
- **Đầu ra dự kiến:** Bảng phân loại và thứ tự ưu tiên yêu cầu theo MoSCoW (liên kết bàn giao `D04`).

### 1.3. Thiết kế hệ thống

#### 1.3.1. Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF)
- **Mô tả công việc:** Thiết kế kiến trúc tổng thể (Frontend, Backend, Database), mô hình thực thể liên kết (ERD) chuẩn hóa tối thiểu dạng chuẩn 3 (3NF) và lược đồ các bảng dữ liệu (khu nhà, phòng, giường, sinh viên, hồ sơ, phân phòng, lịch sử).
- **Đầu ra dự kiến:** Tài liệu kiến trúc hệ thống, sơ đồ ERD (≥ 3NF) và lược đồ cơ sở dữ liệu (liên kết bàn giao `D04`).

#### 1.3.2. Thiết kế giao diện người dùng
- **Mô tả công việc:** Thiết kế wireframe/mockup giao diện cho 02 vai trò chính (Ban quản lý KTX và Sinh viên): đăng nhập, quản lý cơ sở vật chất, đăng ký & khảo sát thói quen sinh hoạt, xếp phòng/điều chỉnh thủ công, tra cứu và dashboard thống kê.
- **Đầu ra dự kiến:** Bộ bản thiết kế giao diện (UI mockup/wireframe) đáp ứng hiển thị responsive (liên kết bàn giao `D04`).

#### 1.3.3. Thiết kế quy trình nghiệp vụ và phân quyền
- **Mô tả công việc:** Xây dựng sơ đồ luồng xử lý nghiệp vụ chính (activity/sequence diagram), đặc tả API và bảng ma trận phân quyền chi tiết giữa Ban quản lý KTX và Sinh viên.
- **Đầu ra dự kiến:** Sơ đồ quy trình nghiệp vụ, đặc tả API và bảng phân quyền hệ thống (liên kết bàn giao `D04`).

### 1.4. Phát triển ứng dụng

#### 1.4.1. Xây dựng chức năng tài khoản và quản lý người dùng
- **Mô tả công việc:** Phát triển chức năng đăng nhập, đăng xuất, quản lý tài khoản và phân quyền truy cập giữa Ban quản lý KTX (Admin/Staff) và Sinh viên.
- **Đầu ra dự kiến:** Mô-đun xác thực và phân quyền hoạt động ổn định trong `src/` (liên kết bàn giao `D05`).

#### 1.4.2. Xây dựng chức năng quản lý thông tin sinh viên
- **Mô tả công việc:** Phát triển chức năng thêm, xem, cập nhật và quản lý hồ sơ sinh viên (MSSV, họ tên, giới tính, khóa/ngành, đối tượng ưu tiên, tiêu chí thói quen sinh hoạt).
- **Đầu ra dự kiến:** Mô-đun quản lý hồ sơ sinh viên (liên kết bàn giao `D05`).

#### 1.4.3. Xây dựng chức năng quản lý tòa nhà, tầng và phòng
- **Mô tả công việc:** Phát triển chức năng thêm, sửa, xem danh mục tòa nhà/khu KTX, tầng, phòng (loại phòng, giới tính quy định, sức chứa tối đa, chỗ trống, trạng thái hoạt động) và giường ở.
- **Đầu ra dự kiến:** Mô-đun quản lý cơ sở vật chất ký túc xá (liên kết bàn giao `D05`).

#### 1.4.4. Xây dựng chức năng đăng ký ở ký túc xá và khảo sát nguyện vọng
- **Mô tả công việc:** Phát triển biểu mẫu để sinh viên gửi đơn đăng ký nội trú, loại phòng mong muốn và khảo sát thói quen sinh hoạt phục vụ ghép phòng (giờ ngủ nghỉ, mức độ yên tĩnh, thói quen học tập/sinh hoạt chung).
- **Đầu ra dự kiến:** Mô-đun đăng ký ở ký túc xá và khảo sát nguyện vọng sinh viên (liên kết bàn giao `D05`).

#### 1.4.5. Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ
- **Mô tả công việc:** Phát triển chức năng cho phép cán bộ quản lý KTX tiếp nhận, lọc, kiểm tra thông tin ưu tiên và phê duyệt hoặc từ chối hồ sơ đăng ký.
- **Đầu ra dự kiến:** Mô-đun tiếp nhận và xét duyệt hồ sơ đăng ký (liên kết bàn giao `D05`).

#### 1.4.6. Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm)
- **Mô tả công việc:** Thiết kế và cài đặt mô-đun thuật toán phân bổ sinh viên vào phòng bảo đảm 100% ràng buộc cứng (giới tính, sức chứa, trạng thái phòng sẵn sàng) và tối ưu ràng buộc mềm (đối tượng ưu tiên, tương đồng thói quen sinh hoạt, khóa/ngành).
- **Đầu ra dự kiến:** Mô-đun thuật toán xếp ghép phòng tự động đạt chuẩn ràng buộc cứng và hiệu năng < 5 giây cho 200+ sinh viên (liên kết bàn giao `D05`).

#### 1.4.7. Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công
- **Mô tả công việc:** Kiểm tra số chỗ trống, sức chứa tối đa, trạng thái phòng theo thời gian thực và cho phép cán bộ KTX phê duyệt, hoán đổi hoặc chuyển phòng thủ công kèm cảnh báo xung đột ràng buộc.
- **Đầu ra dự kiến:** Mô-đun kiểm tra ràng buộc và điều chỉnh xếp phòng thủ công (liên kết bàn giao `D05`).

#### 1.4.8. Xây dựng chức năng tra cứu kết quả xếp phòng
- **Mô tả công việc:** Phát triển chức năng cho phép sinh viên và cán bộ KTX tra cứu nhanh phòng được phân bổ, vị trí giường và danh sách bạn cùng phòng.
- **Đầu ra dự kiến:** Mô-đun tra cứu kết quả xếp phòng (liên kết bàn giao `D05`).

#### 1.4.9. Xây dựng chức năng lưu lịch sử và chuyển phòng
- **Mô tả công việc:** Lưu vết lịch sử đăng ký, kết quả phân phòng, các lần chuyển/đổi phòng của sinh viên để phục vụ tra soát nghiệp vụ.
- **Đầu ra dự kiến:** Mô-đun quản lý lịch sử và chuyển phòng (liên kết bàn giao `D05`).

#### 1.4.10. Xây dựng chức năng thông báo kết quả
- **Mô tả công việc:** Phát triển chức năng thông báo trạng thái xét duyệt hồ sơ và kết quả xếp/chuyển phòng đến người dùng trong hệ thống.
- **Đầu ra dự kiến:** Mô-đun thông báo kết quả (liên kết bàn giao `D05`).

#### 1.4.11. Xây dựng chức năng thống kê tình trạng sử dụng phòng và xuất danh sách
- **Mô tả công việc:** Xây dựng dashboard tổng hợp tỷ lệ lấp đầy theo khu/tầng/phòng, số chỗ trống và hỗ trợ xuất danh sách phân phòng (CSV/Excel hoặc bảng in).
- **Đầu ra dự kiến:** Màn hình thống kê và chức năng xuất danh sách phân phòng (liên kết bàn giao `D05`).

#### 1.4.12. Xây dựng chức năng AI gợi ý phòng phù hợp
- **Mô tả công việc:** Nghiên cứu và phát triển tính năng gợi ý phòng phù hợp dựa trên tiêu chí thói quen sinh hoạt và trạng thái phòng trống; triển khai khi đáp ứng điều kiện thời gian và nguồn lực (`Could Have`).
- **Đầu ra dự kiến:** Mô-đun gợi ý phòng phù hợp hoặc bản thử nghiệm tính năng (liên kết bàn giao `D05`).

### 1.5. Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm

#### 1.5.1. Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử
- **Mô tả công việc:** Tạo bộ dữ liệu giả lập độc lập không chứa thông tin nhạy cảm thật (tối thiểu 200 hồ sơ sinh viên, 30+ phòng thuộc ≥ 02 khu nhà) và bộ test case bao phủ chức năng, phân quyền, ràng buộc thuật toán.
- **Đầu ra dự kiến:** Bộ dữ liệu mẫu KTX giả lập và bộ test case kiểm thử (liên kết bàn giao `D06`).

#### 1.5.2. Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống
- **Mô tả công việc:** Thực hiện kiểm thử đơn vị/chức năng và kiểm thử tích hợp luồng nghiệp vụ xuyên suốt từ đăng ký, xét duyệt, xếp phòng đến tra cứu và xuất danh sách.
- **Đầu ra dự kiến:** Kết quả kiểm thử chức năng và báo cáo kiểm thử tích hợp (liên kết bàn giao `D06`).

#### 1.5.3. Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng (< 5 giây)
- **Mô tả công việc:** Kiểm tra phân quyền truy cập giữa Ban quản lý KTX và Sinh viên, xác minh 100% không vi phạm ràng buộc cứng và đo thời gian chạy thuật toán xếp ghép cho 200+ sinh viên (< 5 giây).
- **Đầu ra dự kiến:** Báo cáo kiểm thử phân quyền, tính chính xác dữ liệu và hiệu năng thuật toán (liên kết bàn giao `D06`).

#### 1.5.4. Sửa lỗi và hoàn thiện ứng dụng
- **Mô tả công việc:** Khắc phục các lỗi phát hiện trong quá trình kiểm thử, đảm bảo tối thiểu 90% test case Pass ở mức độ nghiêm trọng cao/trung bình và không còn lỗi chặn luồng nghiệp vụ chính.
- **Đầu ra dự kiến:** Phiên bản ứng dụng hoàn thiện và báo cáo kiểm thử cập nhật (liên kết bàn giao `D05`, `D06`).

#### 1.5.5. Tổng hợp nhật ký và đánh giá định lượng hiệu quả Agent-first IDE
- **Mô tả công việc:** Ghi nhận nhật ký thực nghiệm quá trình sử dụng Agent-first IDE qua các giai đoạn và phân tích tối thiểu 03 chỉ số định lượng (thời gian hoàn thành tác vụ, số lỗi phát sinh/được sửa, tỷ lệ tài liệu/mã nguồn đạt chuẩn sau kiểm duyệt), kèm đánh giá rủi ro/hallucination.
- **Đầu ra dự kiến:** Báo cáo đánh giá hiệu quả thực nghiệm Agent-first IDE kèm bảng số liệu định lượng (liên kết bàn giao `D02`).

### 1.6. Triển khai, báo cáo tổng kết và nghiệm thu

#### 1.6.1. Chuẩn bị môi trường và triển khai bản demo ứng dụng
- **Mô tả công việc:** Đóng gói mã nguồn trong `src/`, chuẩn bị kịch bản cài đặt môi trường cục bộ, nạp dữ liệu mẫu và chạy thử bản demo ổn định.
- **Đầu ra dự kiến:** Mã nguồn đóng gói hoàn chỉnh và hướng dẫn cài đặt, khởi chạy trong `README.md` / `danhsachnhom.md` (liên kết bàn giao `D05`).

#### 1.6.2. Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH
- **Mô tả công việc:** Soạn tài liệu hướng dẫn sử dụng hệ thống cho cán bộ KTX và sinh viên; hoàn thiện báo cáo tổng kết đề tài NCKH và hồ sơ quản lý dự án học phần QLDACNTT.
- **Đầu ra dự kiến:** Tài liệu hướng dẫn sử dụng và báo cáo tổng kết đề tài NCKH hoàn chỉnh (liên kết bàn giao `D07`).

#### 1.6.3. Thiết kế slide thuyết trình, kịch bản demo và nghiệm thu bàn giao
- **Mô tả công việc:** Thiết kế slide bảo vệ (10–15 phút), chuẩn bị kịch bản demo trực tiếp từ tiếp nhận hồ sơ đến xếp ghép phòng/xuất danh sách và quy trình làm việc với Agent-first IDE; rà soát checklist nhánh `nhom11-66httt1` để nghiệm thu và mở Pull Request nộp bài.
- **Đầu ra dự kiến:** Slide thuyết trình, kịch bản demo và hồ sơ bàn giao nghiệm thu (liên kết bàn giao `D08`).

---

## 3. Lưu ý về phạm vi dự án

- **Must Have:** Các chức năng thiết yếu để hệ thống vận hành quy trình đăng ký, xét duyệt, kiểm tra sức chứa/giới tính và xếp ghép phòng theo ràng buộc cứng – mềm.
- **Should Have:** Các chức năng quan trọng nâng cao hiệu quả quản lý như điều chỉnh thủ công có cảnh báo, lưu lịch sử chuyển phòng, thông báo kết quả, thống kê và xuất danh sách.
- **Could Have:** Chức năng bổ sung như AI gợi ý phòng phù hợp (`1.4.12`), thực hiện khi đảm bảo thời gian và nguồn lực.
- **Won't Have:** Các nội dung nằm trong mục Out-of-Scope (`OS1`–`OS6` trong `02_tuyen_bo_pham_vi.md`) như tích hợp SSO thật, thanh toán trực tuyến, app mobile native, triển khai production hoặc tự huấn luyện LLM.

## 4. Kết luận

Cấu trúc phân rã công việc WBS 3 cấp giúp chia dự án thành 06 giai đoạn và 31 gói công việc cụ thể, bao phủ đồng bộ cả nhánh nghiên cứu – thực nghiệm **Agent-first IDE** lẫn phát triển **ứng dụng quản lý xếp ghép phòng KTX** và hoàn thiện **hồ sơ NCKH/QLDACNTT**. Đây là căn cứ trực tiếp để lập ma trận phân công trách nhiệm RACI (`04_raci_va_kiem_soat_pham_vi.md`), lập tiến độ và kiểm soát phạm vi trong suốt quá trình thực hiện.
