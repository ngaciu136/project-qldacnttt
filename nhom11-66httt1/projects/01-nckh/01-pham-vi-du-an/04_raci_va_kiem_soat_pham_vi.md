# 04. Phân Công Trách Nhiệm (RACI) Và Kiểm Soát Phạm Vi

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Phạm Tiến Anh — MSSV: `2451160747` — Vai trò: `Thành viên (QA / Quản lý rủi ro)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Phiên bản:** `1.1` *(Đã đồng bộ sau cân bằng tải nguồn lực Task 03)*

---

## 1. Ma trận trách nhiệm RACI

Bảng phân công trách nhiệm dưới đây ánh xạ **1-1** với 31 gói công việc trong tài liệu [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md), đồng thời đã được cập nhật đồng bộ theo phương án **cân bằng tải nguồn lực và xử lý SPOF (`Pair Work` / `Resource Smoothing`)** tại Mục 5.2 của [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md). Mỗi gói công việc có đúng một người chịu trách nhiệm phê duyệt cuối cùng (**A**) và ít nhất một người trực tiếp thực hiện (**R**).

| Mã WBS | Gói công việc | Vũ Thị Nga | Phạm Tiến Anh | Nguyễn Thạc Gia Huy | Dương Thế Sơn |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1.1.1** | Xác định mục tiêu và phạm vi dự án | A | C | R | R |
| **1.1.2** | Xác định đối tượng sử dụng và các bên liên quan | A / R | R | C | C |
| **1.1.3** | Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi | A / R | R | C | C |
| **1.1.4** | Nghiên cứu tổng quan và thiết lập quy trình, quy tắc áp dụng Agent-first IDE | A | C | R | R |
| **1.2.1** | Khảo sát quy trình quản lý ký túc xá | A / R | C | R | C |
| **1.2.2** | Thu thập và phân tích yêu cầu chức năng | A | C | C | R |
| **1.2.3** | Phân tích yêu cầu phi chức năng | A | R | C | C |
| **1.2.4** | Xác định mức độ ưu tiên của các yêu cầu (MoSCoW) | A / R | C | C | C |
| **1.3.1** | Thiết kế kiến trúc hệ thống và cơ sở dữ liệu (ERD ≥ 3NF) | A / R | C | R | C |
| **1.3.2** | Thiết kế giao diện người dùng | A | C | C | R |
| **1.3.3** | Thiết kế quy trình nghiệp vụ và phân quyền | A | R | C | C |
| **1.4.1** | Xây dựng chức năng tài khoản và quản lý người dùng | A | C | R | C |
| **1.4.2** | Xây dựng chức năng quản lý thông tin sinh viên | A / R | C | C | C |
| **1.4.3** | Xây dựng chức năng quản lý tòa nhà, tầng và phòng | A | C | C | R |
| **1.4.4** | Xây dựng chức năng đăng ký ở ký túc xá và khảo sát nguyện vọng | A | C | R | C |
| **1.4.5** | Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ | A / R | R | C | C |
| **1.4.6** | Xây dựng thuật toán xếp ghép sinh viên vào phòng (ràng buộc cứng – mềm) | A | C | R | R |
| **1.4.7** | Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công | A | C | C | R |
| **1.4.8** | Xây dựng chức năng tra cứu kết quả xếp phòng | A | R | C | C |
| **1.4.9** | Xây dựng chức năng lưu lịch sử và chuyển phòng | A | C | R | C |
| **1.4.10** | Xây dựng chức năng thông báo kết quả | A | R | C | C |
| **1.4.11** | Xây dựng chức năng thống kê tình trạng sử dụng phòng và xuất danh sách | A / R | C | C | C |
| **1.4.12** | Xây dựng chức năng AI gợi ý phòng phù hợp | A / R | C | C | R |
| **1.5.1** | Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử *(Fast-Tracking M4)* | C | A / R | C | C |
| **1.5.2** | Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống | R | A / R | C | C |
| **1.5.3** | Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng (< 5 giây) | C | A / R | C | R |
| **1.5.4** | Sửa lỗi và hoàn thiện ứng dụng | A | C | R | R |
| **1.5.5** | Tổng hợp nhật ký và đánh giá định lượng hiệu quả Agent-first IDE | A / R | C | R | C |
| **1.6.1** | Chuẩn bị môi trường và triển khai bản demo ứng dụng | A | C | R | R |
| **1.6.2** | Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết NCKH | A / R | R | R | R |
| **1.6.3** | Thiết kế slide thuyết trình, kịch bản demo và nghiệm thu bàn giao | A / R | R | R | R |

> **Quy ước:** **R** (Responsible — Người trực tiếp thực hiện), **A** (Accountable — Người chịu trách nhiệm phê duyệt cuối cùng), **C** (Consulted — Người tham gia góp ý/phối hợp), **I** (Informed — Người được thông báo kết quả).

---

## 2. Quy trình kiểm soát thay đổi phạm vi (Change Request)

1. **Đề xuất thay đổi:** Thành viên hoặc bên liên quan ghi nhận yêu cầu thay đổi (nội dung cần đổi, lý do thay đổi, mức độ ưu tiên và mã WBS / sản phẩm bàn giao `D01`–`D08` liên quan) và gửi cho Nhóm trưởng (Vũ Thị Nga) trước khi tự ý chỉnh sửa mã nguồn hoặc tài liệu.
2. **Đánh giá tác động:** Nhóm trưởng phối hợp với thành viên phụ trách kỹ thuật (Nguyễn Thạc Gia Huy, Dương Thế Sơn) và QA (Phạm Tiến Anh) đánh giá mức độ ảnh hưởng của thay đổi tới phạm vi sản phẩm, tiến độ các giai đoạn, phân bổ công sức giữa các thành viên, thiết kế/dữ liệu hiện có và các rủi ro phát sinh.
3. **Phê duyệt và cập nhật:** Nhóm trưởng xem xét quyết định chấp thuận hoặc từ chối (xin ý kiến GVHD Đỗ Oanh Cường nếu ảnh hưởng lớn đến mục tiêu/mốc nộp bài). Nếu được duyệt, cập nhật đồng bộ các tài liệu phạm vi (`01`–`04`) trên nhánh `nhom11-66httt1` và thông báo cho toàn nhóm trước khi thực hiện.
