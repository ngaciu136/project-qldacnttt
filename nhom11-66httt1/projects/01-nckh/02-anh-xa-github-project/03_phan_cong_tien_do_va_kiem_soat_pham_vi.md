# 03. Phân Công, Tiến Độ Và Kiểm Soát Phạm Vi Trên GitHub Projects

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` — Vai trò: `Nhóm trưởng (PM)` (`@ngaciu136`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Thiết lập GitHub Project và quy ước ánh xạ (01_thiet_lap_github_project_va_quy_uoc.md)](./01_thiet_lap_github_project_va_quy_uoc.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](./02_bang_anh_xa_wbs_issues.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.0`

---

## 1. Đối soát phân công trách nhiệm (Ma trận RACI ↔ GitHub Assignees)

Để bảo đảm nguyên tắc **"0 thẻ vô chủ (`0 Unassigned`)"** và tránh chồng chéo trách nhiệm khi làm việc song song trên nhánh `nhom11-66httt1`, toàn bộ 31 GitHub Issues được gán `Assignees` đối chiếu trực tiếp với ma trận RACI trong [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md).

### Bảng 1.1. Bảng đối soát phân công giữa RACI gốc và GitHub Assignees

| Thành viên | Tài khoản GitHub | Vai trò | Thống kê RACI gốc | Số Issues được gán | Danh sách mã Issues được gán | Tỷ lệ khớp vai trò `R` | Trọng tâm chuyên môn phụ trách |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: | :--- |
| **Vũ Thị Nga** | `@ngaciu136` | **Nhóm trưởng (PM)** | `28A · 4R · 3C` | **`26`** | `#2`–`#20`, `#24`, `#25`, `#28`–`#32` | **100%** (`4/4 R`) | Lập WBS, RACI, giám sát `A`, tổng kết NCKH và điều phối nghiệm thu. |
| **Phạm Tiến Anh** | `@tienanhpham60-jpg` | **QA / Quản lý rủi ro** | `3A · 7R · 24C` | **`7`** | `#5`, `#21`, `#22`, `#23`, `#25`, `#29`, `#32` | **100%** (`7/7 R`) | Yêu cầu phi chức năng, bộ dữ liệu mẫu `200+` SV, kiểm thử chức năng/hiệu năng, đánh giá IDE. |
| **Nguyễn Thạc Gia Huy** | `@rainlyyy` | **Thành viên (BA / Dev)** | `0A · 17R · 14C` | **`17`** | `#2`, `#3`, `#6`, `#7`, `#9`–`#11`, `#13`, `#14`, `#17`, `#19`, `#20`, `#24`, `#27`, `#29`–`#31` | **100%** (`17/17 R`) | Khảo sát quy trình, ERD ≥ 3NF, phân quyền, hồ sơ SV, đăng ký/xét duyệt, tra cứu & thống kê. |
| **Dương Thế Sơn** | `@duteso` | **Thành viên (BA / Dev)** | `0A · 13R · 18C` | **`13`** | `#1`, `#2`, `#4`, `#8`, `#12`, `#15`, `#16`, `#18`, `#24`, `#27`–`#30` | **100%** (`13/13 R`) | Tuyên bố phạm vi, SRS, giao diện UI, quản lý tòa/phòng, thuật toán `1.4.6`, chuyển phòng & `1.4.12`. |

### Kết luận đối soát kỹ thuật

1. **Khớp 100% (1:1) vai trò `R` chuyên môn:** Toàn bộ công việc thực thi trực tiếp (`R`) của Gia Huy (`17/17`), Thế Sơn (`13/13`), Tiến Anh (`7/7`) và Vũ Thị Nga (`4/4`) trùng khớp tuyệt đối giữa bảng RACI và trường `Assignees` trên GitHub.
2. **Độc lập tại cổng kiểm thử QA (`#21`–`#23`):** Ba gói kiểm thử (`1.5.1`–`1.5.3`) trao trọn quyền phê duyệt và thực hiện (`A / R`) cho `@tienanhpham60-jpg`, tách biệt người viết mã và người kiểm định chất lượng để bảo đảm tính khách quan.
3. **Giải trình 02 thẻ chưa gắn PM (`#1`, `#27`):** Trên tổng số 28 gói mà PM giữ vai trò `A`, `@ngaciu136` đã gắn trên `26` thẻ. Hai thẻ còn lại gồm [`#1`](https://github.com/ngaciu136/project-qldacnttt/issues/1) (`1.4.12` đang lưu ở `Backlog` cho `@duteso` theo dõi) và [`#27`](https://github.com/ngaciu136/project-qldacnttt/issues/27) (`1.6.1` hiện gắn 02 Dev `@duteso`, `@rainlyyy`); nhóm sẽ bổ sung `@ngaciu136` vào `#1` và `#27` trong đợt đồng bộ Task 03 để thống nhất hiển thị 100% vai trò `A`.
4. **Hiệu quả quản trị hằng tuần:** Khi lọc theo `Assignee` trên GitHub Issues hoặc bảng `nhom11-66httt1 QLDA`, mỗi thành viên nhìn thấy ngay hàng đợi cá nhân theo từng giai đoạn, loại bỏ hoàn toàn tình trạng đùn đẩy hoặc bỏ sót đầu việc.

---

## 2. Báo cáo tiến độ hiện trạng trên bảng Kanban (Snapshot TH2)

### Bảng 2.1. Phân bố 31 thẻ theo 5 cột trạng thái trên bảng `nhom11-66httt1 QLDA`

| Cột Kanban | Trạng thái Issue | Số lượng thẻ | Tỷ lệ (%) | Danh sách mã Issues | Ý nghĩa tiến độ tại thời điểm báo cáo |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`Backlog`** | `Open` | **`1`** | `3.23%` | `#1` (`1.4.12`) | Hạng mục mở rộng `could do` được tách khỏi lõi MVP để kiểm soát phình phạm vi. |
| **`Todo`** | `Open` | **`25`** | `80.65%` | `#4`–`#25`, `#27`–`#29` | Các gói `must do` / `should do` đã chốt phạm vi, sẵn sàng kéo vào làm theo lộ trình WBS (trong đó `#4` sẵn sàng kéo khi Live Demo). |
| **`In Progress`** | `Open` | **`2`** | `6.45%` | `#2` (`1.1.4`), `#3` (`1.2.1`) | Hai đầu việc trọng tâm mở đường cho `D01` (Agent-first IDE) và `D04` (Khảo sát KTX). |
| **`Testing`** | `Open` | **`0`** | `0.00%` | — | Cổng kiểm duyệt QA đang chờ đầu ra từ các thẻ `In Progress` (`#2`, `#3`). |
| **`Done`** | `Closed` | **`3`** | `9.68%` | `#30` (`1.1.1`), `#31` (`1.1.2`), `#32` (`1.1.3`) | Hoàn tất và nghiệm thu trọn vẹn sản phẩm bàn giao `D03` (Hồ sơ phạm vi Task 01). |
| **Tổng cộng** | **28 Open · 3 Closed** | **`31`** | **`100.00%`** | **`#1`–`#25`, `#27`–`#32`** | **100% gói công việc WBS được theo dõi đồng bộ trên bảng.** |

### Phân tích chi tiết các nhóm thẻ trọng tâm

1. **Nhóm đã nghiệm thu (`Done / Closed` — `3` thẻ):**
   - [`#30`](https://github.com/ngaciu136/project-qldacnttt/issues/30), [`#31`](https://github.com/ngaciu136/project-qldacnttt/issues/31) và [`#32`](https://github.com/ngaciu136/project-qldacnttt/issues/32) đã hoàn thành 100% tiêu chí đầu ra của sản phẩm bàn giao **`D03`**: bốn tệp trong `01-pham-vi-du-an/` (`01`–`04`), tệp `danhsachnhom.md` cập nhật thông tin thật của cả 4 thành viên, và 4/4 thành viên đều có commit hợp lệ trên nhánh `nhom11-66httt1`.
2. **Nhóm đang thực hiện (`In Progress` — `2` thẻ):**
   - [`#2`](https://github.com/ngaciu136/project-qldacnttt/issues/2) (`1.1.4`): Đã hoàn tất phần tổng hợp lý thuyết kiến trúc Agent-first IDE; đang hoàn thiện quy trình phối hợp Người – Agent ≥ 03 giai đoạn và bộ `project rules / prompt templates` để chuyển sang `Testing`.
   - [`#3`](https://github.com/ngaciu136/project-qldacnttt/issues/3) (`1.2.1`): Đã thu thập quy chế và luồng đăng ký nội trú tham chiếu; đang hoàn thiện sơ đồ quy trình hiện trạng và chốt thuật ngữ nghiệp vụ cho gói `1.2.2`.
3. **Thẻ chuẩn bị thao tác trực tiếp (`#4` — `1.2.2`):**
   - Thẻ [`#4`](https://github.com/ngaciu136/project-qldacnttt/issues/4) (`1.2.2 Thu thập và phân tích yêu cầu chức năng`) đã có sẵn Body 3 phần chi tiết, giữ tại cột `Todo` để thực hiện kéo trực tiếp sang `In Progress` trong buổi trình diễn TH2 (khi đó `Todo` còn `24` và `In Progress` tăng lên `3`).

---

## 3. Kiểm soát thay đổi phạm vi (Change Request) & Case Study chống Scope Creep

Mọi điều chỉnh liên quan đến danh mục WBS, tiêu chí nghiệm thu hoặc thứ tự ưu tiên trên GitHub Projects đều phải đi qua **Quy trình kiểm soát thay đổi phạm vi 3 bước** quy định tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md):

```text
[Bước 1: Đề xuất thay đổi] ──▶ [Bước 2: Đánh giá tác động] ──▶ [Bước 3: Phê duyệt & Cập nhật đồng bộ]
  (Ghi rõ WBS, D01–D08,         (PM + Dev + QA đo ảnh hưởng      (PM chốt / xin ý kiến GVHD nếu lớn;
   gửi PM @ngaciu136)            tiến độ, tải, CSDL, rủi ro)      sửa tài liệu 01–04 rồi mới đổi Board)
```

### Case Study thực tế: Kiểm soát Issue `#1` (`1.4.12 – Xây dựng chức năng AI gợi ý phòng phù hợp`)

- **Bối cảnh phát sinh:** Khi phân rã chức năng phát triển ứng dụng KTX, tính năng dùng AI gợi ý phòng phù hợp theo thói quen sinh hoạt là điểm nhấn hấp dẫn nhưng đòi hỏi thêm xử lý chấm điểm/gợi ý và kiểm thử độ ổn định.
- **Đánh giá tác động (Bước 2):**
  1. **Về mục tiêu lõi (MVP):** Thuật toán xếp ghép tự động theo ràng buộc cứng–mềm ([`#15` / `1.4.6`](https://github.com/ngaciu136/project-qldacnttt/issues/15)) cùng các chức năng `must do` (`1.4.1`–`1.4.6`, `1.4.8`) là điều kiện bắt buộc để nghiệm thu `D05` (`100%` không vi phạm ràng buộc cứng, `< 5 giây` cho `200+` sinh viên).
  2. **Về nguồn lực:** Nhóm gồm 04 sinh viên làm việc bán thời gian song song lịch học chuyên ngành; gói `1.4.12` ước lượng `E = 13.00` giờ với phương sai rủi ro cao (`σ² = 5.44`).
- **Quyết định kiểm soát trên GitHub Projects (Bước 3):**
  - Gắn nhãn **`could do`** cho [`#1`](https://github.com/ngaciu136/project-qldacnttt/issues/1) và **giữ cố định tại cột `Backlog`**.
  - **Điều kiện kích hoạt:** Chỉ được PM (`@ngaciu136`) phê duyệt kéo từ `Backlog → Todo` sau khi hoàn tất toàn bộ nhóm `must do` của giai đoạn `1.4`, vượt qua kiểm thử tích hợp (`#22`, `#23`) và vẫn còn quỹ giờ dự phòng an toàn.

### Chốt chặn các hạng mục Ngoài phạm vi (`Out-of-Scope`: `OS1`–`OS6`)

| Mã loại trừ | Hạng mục ngoài phạm vi (`02_tuyen_bo_pham_vi.md`) | Cách thể hiện trên GitHub Projects |
| :---: | :--- | :--- |
| **`OS1`–`OS2`** | Tích hợp SSO/CSDL thật ĐH Thủy Lợi; thanh toán trực tuyến & công nợ | Thuộc nhóm `won't do` (`0` Issue) — không mở thẻ, dùng bộ dữ liệu giả lập độc lập tại `#21`. |
| **`OS3`–`OS4`** | Ứng dụng di động native (iOS/Android); triển khai hạ tầng Production | Chỉ làm Web responsive (`#8`, `#27`), demo trên môi trường cục bộ/trình duyệt. |
| **`OS5`–`OS6`** | Thẻ từ, camera, bãi xe, kỷ luật; tự huấn luyện (fine-tune) LLM | Tách hẳn khỏi WBS; chỉ sử dụng và đánh giá hiệu quả Agent-first IDE có sẵn (`#2`, `#25`). |

---

## 4. Kế hoạch triển khai chặng tiếp theo và đồng bộ hóa sau Task 03

1. **Đóng Giai đoạn `1.1` và `1.2` (Hoàn tất `D01` & mở đường `D04`):**
   - Hoàn thiện bộ quy tắc/mẫu prompt chuẩn Agent-first IDE tại [`#2`](https://github.com/ngaciu136/project-qldacnttt/issues/2) và tài liệu khảo sát KTX tại [`#3`](https://github.com/ngaciu136/project-qldacnttt/issues/3), chuyển qua cột `Testing` để QA kiểm duyệt trước khi đóng sang `Done`.
   - Triển khai liên tiếp `#4` (`1.2.2`), `#5` (`1.2.3`) và `#6` (`1.2.4`) để chốt bảng đặc tả SRS và thứ tự ưu tiên MoSCoW.
2. **Chuyển sang Giai đoạn Thiết kế `1.3` (`#7`–`#9`):**
   - Kích hoạt `#7` (`1.3.1` Kiến trúc & ERD ≥ 3NF), `#8` (`1.3.2` Wireframe UI 2 vai trò) và `#9` (`1.3.3` Luồng nghiệp vụ, API & RBAC); áp dụng Design Review 4 thành viên trước khi lập trình `1.4`.
3. **Siết chặt cổng `Testing` và áp dụng phương án cân bằng tải Task 03:**
   - Mọi đầu việc hoàn thành phần thực thi đều phải đi qua cột `Testing` với kiểm chứng của QA (`@tienanhpham60-jpg`) dựa trên checklist trong thân Issue.
   - Cập nhật đồng bộ lịch trình 14 tuần sau cân bằng tải (`[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần), trường `Estimate` (PERT) và phương án `Pair Work` / `Fast-Tracking` `#21` (`1.5.1`) theo đúng Mục 6 của [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).
