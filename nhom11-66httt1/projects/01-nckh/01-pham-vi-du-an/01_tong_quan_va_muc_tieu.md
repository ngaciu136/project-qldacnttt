# 01. Tổng Quan Và Mục Tiêu Dự Án

## 1. Tên đề tài NCKH

**Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thuỷ Lợi**

## 2. Bối cảnh và bài toán thực tiễn

- **Bài toán thực tiễn tại Ký túc xá (KTX) Trường Đại học Thuỷ Lợi:**
  Mỗi năm học/học kỳ, Ban Quản lý KTX phải tiếp nhận và xử lý số lượng lớn hồ sơ đăng ký nội trú, gia hạn, chuyển phòng và trả phòng của sinh viên. Việc xếp ghép phòng cần đảm bảo đồng thời nhiều tiêu chí như giới tính, sức chứa/loại phòng, khóa/ngành học, đối tượng chính sách ưu tiên và nguyện vọng ở ghép của sinh viên. Khi thực hiện chủ yếu bằng phương pháp thủ công hoặc bảng tính rời rạc, quá trình này tốn nhiều thời gian, dễ sai sót số liệu giường trống, khó tối ưu tỷ lệ lấp đầy phòng và thiếu công cụ tra cứu trực quan cho cả cán bộ quản lý lẫn sinh viên.
- **Bối cảnh công nghệ (Agent-first IDE):**
  Cùng với sự phát triển của AI tạo sinh, các môi trường phát triển theo hướng **Agent-first IDE** (như Google Antigravity, Cursor, Windsurf...) đang thay đổi cách thức xây dựng phần mềm: thay vì chỉ gợi ý từng dòng mã, AI Agent có thể lập kế hoạch, phân tích yêu cầu, tạo/chỉnh sửa đa tệp, chạy kiểm thử và gỡ lỗi dưới sự giám sát của lập trình viên. Việc nghiên cứu bài bản và áp dụng thử nghiệm Agent-first IDE vào một bài toán quản lý thực tế tại nhà trường giúp đánh giá rõ hiệu quả, quy trình phối hợp người – Agent cũng như các hạn chế cần kiểm soát.

## 3. Mục tiêu dự án (SMART)

- **Specific (Cụ thể):**
  1. Tìm hiểu tổng quan, kiến trúc và quy trình làm việc hiệu quả với Agent-first IDE trong các giai đoạn phân tích yêu cầu, thiết kế hệ thống và lập trình.
  2. Áp dụng Agent-first IDE để phân tích, thiết kế và xây dựng ứng dụng web quản lý xếp ghép phòng KTX Trường Đại học Thuỷ Lợi với các chức năng cốt lõi: quản lý tòa nhà/phòng/giường, quản lý hồ sơ sinh viên, tiếp nhận & xét duyệt đơn đăng ký, xếp ghép phòng theo tiêu chí, quản lý chuyển/trả phòng và thống kê báo cáo.
- **Measurable (Đo lường được):**
  - Hoàn thiện 100% bộ hồ sơ quản lý dự án & phân tích thiết kế (Tuyên bố phạm vi, WBS, RACI, đặc tả yêu cầu SRS, sơ đồ Use Case, ERD, thiết kế giao diện).
  - Xây dựng hoàn chỉnh ứng dụng demo/prototype chạy ổn định cho đầy đủ các nhóm chức năng chính, vượt qua bộ kịch bản kiểm thử chức năng cốt lõi (tỷ lệ pass ≥ 90% ca kiểm thử mức độ cao).
  - Có báo cáo đánh giá định lượng và định tính hiệu quả áp dụng Agent-first IDE (thời gian hoàn thành từng giai đoạn, mức độ hỗ trợ sinh mã/tài liệu, lỗi thường gặp và cách kiểm soát).
- **Achievable (Khả thi):**
  Phù hợp với năng lực của nhóm 4 sinh viên lớp 66HTTT1 có nền tảng về phân tích thiết kế hệ thống thông tin, cơ sở dữ liệu và phát triển ứng dụng web, kết hợp sự tăng tốc từ Agent-first IDE và sự hướng dẫn trực tiếp của giảng viên Đỗ Oanh Cường.
- **Relevant (Liên quan):**
  Giải quyết trực tiếp bài toán quản lý nội trú thực tế tại Trường Đại học Thuỷ Lợi, gắn liền với xu hướng công nghệ phần mềm hiện đại (AI-assisted / Agent-first software engineering) và đáp ứng mục tiêu học phần Quản lý dự án CNTT cũng như hoạt động NCKH sinh viên.
- **Time-bound (Giới hạn thời gian):**
  Triển khai và hoàn thành đầy đủ tài liệu, ứng dụng và báo cáo tổng kết trong khoảng thời gian học kỳ / đợt NCKH theo kế hoạch của học phần _(cập nhật mốc ngày bắt đầu – kết thúc cụ thể của nhóm, ví dụ: từ .../2026 đến .../2026)_.

## 4. Sản phẩm cốt lõi dự kiến

1. **Báo cáo nghiên cứu về Agent-first IDE:** Tổng quan công nghệ, so sánh với IDE truyền thống, quy trình áp dụng (prompting, lập kế hoạch, review mã nguồn, kiểm soát chất lượng) và đánh giá thực nghiệm trên dự án.
2. **Bộ hồ sơ quản lý dự án và phân tích thiết kế hệ thống:** Hồ sơ phạm vi dự án, WBS, ma trận RACI, kế hoạch tiến độ, quản lý rủi ro, tài liệu đặc tả yêu cầu (SRS) và thiết kế cơ sở dữ liệu/kiến trúc.
3. **Ứng dụng quản lý xếp ghép phòng KTX Trường ĐH Thuỷ Lợi:** Mã nguồn (Frontend, Backend, Database) triển khai các chức năng quản lý phòng – giường, đăng ký nội trú, gợi ý/xếp ghép phòng tự động hoặc bán tự động theo tiêu chí, xử lý chuyển/trả phòng và dashboard thống kê.
4. **Tài liệu kiểm thử, hướng dẫn cài đặt – sử dụng và báo cáo tổng kết NCKH/đồ án** kèm slide thuyết trình.

## 5. Danh sách các bên liên quan chính (Stakeholders)

| STT | Bên liên quan                                                  | Vai trò trong dự án                                                                               | Mối quan tâm / Kỳ vọng chính                                                                                                          |
| :-: | :------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------ |
|  1  | **TS./GV. Đỗ Oanh Cường**                                      | Giảng viên hướng dẫn & nghiệm thu                                                                 | Dự án đúng định hướng nghiên cứu về Agent-first IDE, tuân thủ chuẩn quản lý dự án CNTT, đảm bảo chất lượng học thuật và tiến độ.      |
|  2  | **Ban Quản lý KTX Trường ĐH Thuỷ Lợi** _(đối tượng nghiệp vụ)_ | Đại diện người dùng quản trị (Admin/Cán bộ KTX)                                                   | Quản lý chính xác trạng thái phòng/giường, xếp ghép phòng nhanh, công bằng, đúng tiêu chí, giảm thao tác thủ công và dễ xuất báo cáo. |
|  3  | **Sinh viên nội trú / đăng ký ở KTX**                          | Người dùng cuối (End-user)                                                                        | Đăng ký ở KTX, chọn nguyện vọng ghép phòng và theo dõi kết quả xếp phòng minh bạch, thuận tiện.                                       |
|  4  | **Nhóm thực hiện dự án (`nhom11-66httt1`)**                    | Nhóm phát triển & nghiên cứu (Vũ Thị Nga – PM, Phạm Tiến Anh, Nguyễn Thạc Gia Huy, Dương Thế Sơn) | Hoàn thành đúng phạm vi, tiến độ, làm chủ quy trình dùng Agent-first IDE, phân công rõ ràng và đạt kết quả đánh giá cao.              |
|  5  | **Khoa CNTT / Hội đồng đánh giá NCKH Trường ĐH Thuỷ Lợi**      | Đơn vị tổ chức, thẩm định & đánh giá                                                              | Sản phẩm có tính ứng dụng thực tiễn, tính mới về công nghệ và hồ sơ bàn giao đầy đủ theo quy định.                                    |
