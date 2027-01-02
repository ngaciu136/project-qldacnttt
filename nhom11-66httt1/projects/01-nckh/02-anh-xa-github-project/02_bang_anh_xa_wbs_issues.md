# 02. Bảng Ánh Xạ WBS Sang GitHub Issues

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Dương Thế Sơn — MSSV: `2451160821` — Vai trò: `Thành viên (BA / Dev)` (`@duteso`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Thiết lập GitHub Project và quy ước ánh xạ (01_thiet_lap_github_project_va_quy_uoc.md)](./01_thiet_lap_github_project_va_quy_uoc.md)
  - [Bảng ước lượng PERT theo WBS (02_bang_uoc_luong_pert_wbs.md)](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** 1.2 · Lịch kế hoạch theo [bảng 4.1 và 4.2 của Task 04](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md).

> Ngày bắt đầu và kết thúc là ngày kế hoạch, không phải lịch sử đóng Issue. Người được giao và trạng thái phản ánh lần ghi nhận ở Task 03. Bảng này chưa xác nhận các thay đổi trên GitHub Projects.

---

## 1. Nguyên tắc ánh xạ 1:1 giữa WBS Cấp 3 và GitHub Issues

Để bảo đảm 100% phạm vi công việc trong [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) được theo dõi, phân công và nghiệm thu minh bạch trên bảng **`nhom11-66httt1 QLDA`** (`https://github.com/users/ngaciu136/projects/10`), nhóm thực hiện cơ chế **ánh xạ 1:1 (One-to-One Mapping)** theo chuỗi liên kết khép kín:

```text
Gói WBS Cấp 3 (31 gói) ─▶ Sản phẩm bàn giao (D01–D08) ─▶ GitHub Issue (31 thẻ) ─▶ Milestone M1–M6 & Estimate (E) ─▶ RACI (R/A) ─▶ Assignees ─▶ Cột Kanban
```

### Quy ước đồng bộ kỹ thuật

1. **Độ phủ 100% (31 gói WBS = 31 GitHub Issues):** Toàn bộ **06 giai đoạn (`1.1`–`1.6`)** gồm **31 gói công việc Cấp 3** được khởi tạo thành đúng **31 Issues** trên kho `https://github.com/ngaciu136/project-qldacnttt/issues` và đồng bộ đầy đủ **06 Milestones (`M1`–`M6`)**, trường **`Estimate`**, **`Start date`** và **`Target date`** trên bảng `https://github.com/users/ngaciu136/projects/10`.
2. **Ghi chú về dải mã Issue (`#1`–`#25`, `#27`–`#32`):** Trong quá trình tạo và sắp xếp thẻ trên GitHub, số thứ tự `#26` không được gán cho bất kỳ gói công việc nào (do thao tác dọn/tạo lại thẻ lúc khởi tạo). Tổng số thẻ thực tế đang quản lý trên kho và bảng Kanban vẫn là **chính xác `31` Issues** (`28 Open` + `3 Closed`).
3. **Thứ tự tạo và ký hiệu ưu tiên:**
   - Issue `#1` (`1.4.12 – AI gợi ý phòng phù hợp`) được mở đầu tiên để thử nghiệm quy trình kiểm soát phạm vi (`could do`, đặt tại `Backlog`).
   - Các gói `1.1.4` → `1.5.5` được ánh xạ lần lượt vào `#2` → `#25`.
   - Các gói `1.6.1` → `1.6.3` mang mã `#27` → `#29`.
   - Ba gói đã hoàn thành của Task 01 (`1.1.1` → `1.1.3`) mang mã `#30` → `#32`, đã đóng (`Closed`) và đặt tại cột `Done`.

---

## 2. Bảng ánh xạ đầy đủ 31 gói công việc WBS sang 31 GitHub Issues

### 2.1. Giai đoạn 1.1 — Khởi động, lập kế hoạch và nghiên cứu Agent-first IDE (4 gói — Milestone `M1`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.1.1** | [`#30`](https://github.com/ngaciu136/project-qldacnttt/issues/30) | `1.1.1 Xác định mục tiêu và phạm vi dự án` | `D03` | `must do` | `M1` | `8.17h` | `2026-12-05 → 2026-12-08` | `@duteso`, `@rainlyyy`, `@ngaciu136` | `Closed` / `Done` |
| **1.1.2** | [`#31`](https://github.com/ngaciu136/project-qldacnttt/issues/31) | `1.1.2 Xác định đối tượng sử dụng và các bên liên quan` | `D03` | `must do` | `M1` | `5.17h` | `2026-12-05 → 2026-12-07` | `@ngaciu136`, `@tienanhpham60-jpg` | `Closed` / `Done` |
| **1.1.3** | [`#32`](https://github.com/ngaciu136/project-qldacnttt/issues/32) | `1.1.3 Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi` | `D03` | `must do` | `M1` | `12.33h` | `2026-12-13 → 2026-12-18` | `@ngaciu136`, `@tienanhpham60-jpg` | `Closed` / `Done` |
| **1.1.4** | [`#2`](https://github.com/ngaciu136/project-qldacnttt/issues/2) | `1.1.4 Nghiên cứu tổng quan và thiết lập quy trình áp dụng Agent-first IDE` | `D01` | `must do` | `M1` | `14.67h` | `2026-12-23 → 2026-12-28` | `@duteso`, `@rainlyyy`, `@ngaciu136` | `Open` / `In Progress` |

### 2.2. Giai đoạn 1.2 — Khảo sát và phân tích yêu cầu (4 gói — Milestone `M2`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.2.1** | [`#3`](https://github.com/ngaciu136/project-qldacnttt/issues/3) | `1.2.1 Khảo sát quy trình quản lý ký túc xá` | `D04` | `must do` | `M2` | `9.33h` | `2026-12-09 → 2026-12-12` | `@ngaciu136`, `@rainlyyy` | `Open` / `In Progress` |
| **1.2.2** | [`#4`](https://github.com/ngaciu136/project-qldacnttt/issues/4) | `1.2.2 Thu thập và phân tích yêu cầu chức năng` | `D04` | `must do` | `M2` | `12.33h` | `2026-12-13 → 2026-12-22` | `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.2.3** | [`#5`](https://github.com/ngaciu136/project-qldacnttt/issues/5) | `1.2.3 Phân tích yêu cầu phi chức năng` | `D04` | `must do` | `M2` | `6.33h` | `2026-12-17 → 2026-12-22` | `@tienanhpham60-jpg`, `@ngaciu136` | `Open` / `Todo` |
| **1.2.4** | [`#6`](https://github.com/ngaciu136/project-qldacnttt/issues/6) | `1.2.4 Xác định mức độ ưu tiên yêu cầu (MoSCoW)` | `D04` | `must do` | `M2` | `4.33h` | `2026-12-23 → 2026-12-27` | `@ngaciu136` | `Open` / `Todo` |

### 2.3. Giai đoạn 1.3 — Thiết kế hệ thống (3 gói — Milestone `M3`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.3.1** | [`#7`](https://github.com/ngaciu136/project-qldacnttt/issues/7) | `1.3.1 Thiết kế kiến trúc hệ thống và cơ sở dữ liệu` | `D04` | `must do` | `M3` | `14.67h` | `2026-12-29 → 2027-01-04` | `@rainlyyy`, `@ngaciu136` | `Open` / `Todo` |
| **1.3.2** | [`#8`](https://github.com/ngaciu136/project-qldacnttt/issues/8) | `1.3.2 Thiết kế giao diện người dùng` | `D04` | `must do` | `M3` | `12.33h` | `2026-12-28 → 2027-01-06` | `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.3.3** | [`#9`](https://github.com/ngaciu136/project-qldacnttt/issues/9) | `1.3.3 Thiết kế quy trình nghiệp vụ và phân quyền` | `D04` | `must do` | `M3` | `9.33h` | `2026-12-28 → 2027-01-05` | `@tienanhpham60-jpg`, `@ngaciu136` | `Open` / `Todo` |

### 2.4. Giai đoạn 1.4 — Phát triển ứng dụng (12 gói — Milestone `M4`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.4.1** | [`#10`](https://github.com/ngaciu136/project-qldacnttt/issues/10) | `1.4.1 Xây dựng chức năng tài khoản và quản lý người dùng` | `D05` | `must do` | `M4` | `9.33h` | `2027-01-06 → 2027-01-13` | `@rainlyyy`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.2** | [`#11`](https://github.com/ngaciu136/project-qldacnttt/issues/11) | `1.4.2 Xây dựng chức năng quản lý thông tin sinh viên` | `D05` | `must do` | `M4` | `8.33h` | `2027-01-14 → 2027-01-21` | `@ngaciu136` | `Open` / `Todo` |
| **1.4.3** | [`#12`](https://github.com/ngaciu136/project-qldacnttt/issues/12) | `1.4.3 Xây dựng chức năng quản lý tòa nhà, tầng và phòng` | `D05` | `must do` | `M4` | `11.33h` | `2027-01-14 → 2027-01-22` | `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.4** | [`#13`](https://github.com/ngaciu136/project-qldacnttt/issues/13) | `1.4.4 Xây dựng chức năng đăng ký ở KTX và khảo sát nguyện vọng` | `D05` | `must do` | `M4` | `10.33h` | `2027-01-14 → 2027-01-22` | `@rainlyyy`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.5** | [`#14`](https://github.com/ngaciu136/project-qldacnttt/issues/14) | `1.4.5 Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ` | `D05` | `must do` | `M4` | `9.33h` | `2027-01-23 → 2027-01-27` | `@ngaciu136`, `@tienanhpham60-jpg` | `Open` / `Todo` |
| **1.4.6** | [`#15`](https://github.com/ngaciu136/project-qldacnttt/issues/15) | `1.4.6 Xây dựng thuật toán xếp ghép sinh viên vào phòng` | `D05` | `must do` | `M4` | `21.00h` | `2027-01-28 → 2027-02-05` | `@duteso`, `@rainlyyy`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.7** | [`#16`](https://github.com/ngaciu136/project-qldacnttt/issues/16) | `1.4.7 Xây dựng chức năng kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công` | `D05` | `should do` | `M4` | `12.33h` | `2027-01-23 → 2027-02-01` | `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.8** | [`#17`](https://github.com/ngaciu136/project-qldacnttt/issues/17) | `1.4.8 Xây dựng chức năng tra cứu kết quả xếp phòng` | `D05` | `must do` | `M4` | `6.33h` | `2027-02-06 → 2027-02-11` | `@tienanhpham60-jpg`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.9** | [`#18`](https://github.com/ngaciu136/project-qldacnttt/issues/18) | `1.4.9 Xây dựng chức năng lưu lịch sử và chuyển phòng` | `D05` | `should do` | `M4` | `9.33h` | `2027-02-06 → 2027-02-13` | `@rainlyyy`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.10** | [`#19`](https://github.com/ngaciu136/project-qldacnttt/issues/19) | `1.4.10 Xây dựng chức năng thông báo kết quả` | `D05` | `should do` | `M4` | `6.17h` | `2027-02-12 → 2027-02-17` | `@tienanhpham60-jpg`, `@ngaciu136` | `Open` / `Todo` |
| **1.4.11** | [`#20`](https://github.com/ngaciu136/project-qldacnttt/issues/20) | `1.4.11 Xây dựng chức năng thống kê và xuất danh sách` | `D05` | `should do` | `M4` | `10.50h` | `2027-02-06 → 2027-02-15` | `@ngaciu136` | `Open` / `Todo` |
| **1.4.12** | [`#1`](https://github.com/ngaciu136/project-qldacnttt/issues/1) | `1.4.12 – Xây dựng chức năng AI gợi ý phòng phù hợp` | `D05` | `could do` | `M4` | `13.00h` | `2027-02-12 → 2027-02-17` | `@ngaciu136`, `@duteso` | `Open` / `Backlog` |

### 2.5. Giai đoạn 1.5 — Dữ liệu mẫu, kiểm thử và đánh giá thực nghiệm (5 gói — `#21` ở `M4`, `#22`–`#25` ở `M5`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.5.1** | [`#21`](https://github.com/ngaciu136/project-qldacnttt/issues/21) | `1.5.1 Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử` *(Fast-Tracking M4)* | `D06` | `must do` | `M4` | `11.33h` | `2027-01-06 → 2027-01-16` | `@tienanhpham60-jpg` | `Open` / `Todo` |
| **1.5.2** | [`#22`](https://github.com/ngaciu136/project-qldacnttt/issues/22) | `1.5.2 Kiểm thử từng chức năng và kiểm thử tích hợp toàn hệ thống` | `D06` | `must do` | `M5` | `14.67h` | `2027-02-18 → 2027-02-24` | `@tienanhpham60-jpg`, `@ngaciu136` | `Open` / `Todo` |
| **1.5.3** | [`#23`](https://github.com/ngaciu136/project-qldacnttt/issues/23) | `1.5.3 Kiểm thử phân quyền, ràng buộc cứng – mềm và hiệu năng` | `D06` | `must do` | `M5` | `12.33h` | `2027-02-18 → 2027-02-23` | `@tienanhpham60-jpg`, `@duteso` | `Open` / `Todo` |
| **1.5.4** | [`#24`](https://github.com/ngaciu136/project-qldacnttt/issues/24) | `1.5.4 Sửa lỗi và hoàn thiện ứng dụng` | `D05, D06` | `must do` | `M5` | `17.00h` | `2027-02-25 → 2027-03-03` | `@rainlyyy`, `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.5.5** | [`#25`](https://github.com/ngaciu136/project-qldacnttt/issues/25) | `1.5.5 Tổng hợp nhật ký và đánh giá hiệu quả Agent-first IDE` | `D02` | `must do` | `M5` | `12.33h` | `2027-03-04 → 2027-03-09` | `@ngaciu136`, `@rainlyyy` | `Open` / `Todo` |

### 2.6. Giai đoạn 1.6 — Triển khai, báo cáo tổng kết và nghiệm thu (3 gói — Milestone `M6`)

| Mã WBS | Mã Issue | Tiêu đề Issue trên GitHub | Bàn giao | Nhãn MoSCoW | Milestone | Estimate (`E`) | Thời gian (`Start → Target`) | Assignees sau cân bằng (`R` + `A`) | Trạng thái / Cột |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **1.6.1** | [`#27`](https://github.com/ngaciu136/project-qldacnttt/issues/27) | `1.6.1 Chuẩn bị môi trường và triển khai bản demo` | `D05` | `must do` | `M6` | `8.50h` | `2027-03-06 → 2027-03-09` | `@rainlyyy`, `@duteso`, `@ngaciu136` | `Open` / `Todo` |
| **1.6.2** | [`#28`](https://github.com/ngaciu136/project-qldacnttt/issues/28) | `1.6.2 Biên soạn tài liệu hướng dẫn sử dụng và báo cáo tổng kết` | `D07` | `must do` | `M6` | `18.33h` | `2027-03-06 → 2027-03-09` | `@ngaciu136`, `@tienanhpham60-jpg`, `@rainlyyy`, `@duteso` | `Open` / `Todo` |
| **1.6.3** | [`#29`](https://github.com/ngaciu136/project-qldacnttt/issues/29) | `1.6.3 Thiết kế slide, kịch bản demo và nghiệm thu bàn giao` | `D08` | `must do` | `M6` | `12.33h` | `2027-03-10 → 2027-03-12` | `@ngaciu136`, `@tienanhpham60-jpg`, `@rainlyyy`, `@duteso` | `Open` / `Todo` |

---

## 3. Bảng tổng hợp định lượng theo giai đoạn, nhãn MoSCoW và trạng thái cột

| Giai đoạn WBS | Tổng gói / Issues | `must do` | `should do` | `could do` | `Backlog` | `Todo` | `In Progress` | `Testing` | `Done` (`Closed`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1. Khởi động, lập kế hoạch & nghiên cứu Agent-first IDE** | 4 | 4 | 0 | 0 | 0 | 0 | 1 (`#2`) | 0 | 3 (`#30`–`#32`) |
| **1.2. Khảo sát và phân tích yêu cầu** | 4 | 4 | 0 | 0 | 0 | 3 (`#4`–`#6`) | 1 (`#3`) | 0 | 0 |
| **1.3. Thiết kế hệ thống** | 3 | 3 | 0 | 0 | 0 | 3 (`#7`–`#9`) | 0 | 0 | 0 |
| **1.4. Phát triển ứng dụng** | 12 | 7 | 4 | 1 | 1 (`#1`) | 11 (`#10`–`#20`) | 0 | 0 | 0 |
| **1.5. Dữ liệu mẫu, kiểm thử & đánh giá thực nghiệm** | 5 | 5 | 0 | 0 | 0 | 5 (`#21`–`#25`) | 0 | 0 | 0 |
| **1.6. Triển khai, báo cáo tổng kết & nghiệm thu** | 3 | 3 | 0 | 0 | 0 | 3 (`#27`–`#29`) | 0 | 0 | 0 |
| **TỔNG CỘNG TOÀN DỰ ÁN** | **31** | **26** | **4** | **1** | **1** | **25** | **2** | **0** | **3** |

> *(Lưu ý: Nhãn `won't do` có `0` thẻ trên bảng vì toàn bộ `OS1`–`OS6` bị loại từ giai đoạn phạm vi. Khi thực hiện kịch bản Live Demo kéo thẻ `#4` từ `Todo → In Progress`, tổng cột `Todo` giảm từ `25` xuống `24` và `In Progress` tăng từ `2` lên `3`.)*

---

## 4. Chi tiết mô tả và tiêu chí nghiệm thu của 08 Issues trọng tâm

Tại mốc hoàn thiện TH2, nhóm đã điền đầy đủ nội dung chuẩn 03 phần (WBS & RACI, Mô tả công việc, Checklist nghiệm thu) cho **08 Issues trọng tâm** đại diện cả 4 cột đang có thẻ (`Done`, `In Progress`, `Todo`, `Backlog`).

### 4.1. Nhóm đã hoàn thành (`Done` / `Closed`) — Sản phẩm bàn giao `D03`

1. **Issue `#30` — `1.1.1 Xác định mục tiêu và phạm vi dự án`** (`must do` | R: `@rainlyyy`, `@duteso` | A: `@ngaciu136`):
   - **Mô tả:** Xác định bối cảnh bài toán thực tiễn, mục tiêu SMART, danh mục sản phẩm bàn giao (`D01`–`D08`), phân định In-Scope và Out-of-Scope (`OS1`–`OS6`), giả định (`A1`–`A6`) và ràng buộc.
   - **Checklist nghiệm thu:** `[x]` Hoàn thiện `01_tong_quan_va_muc_tieu.md`; `[x]` Hoàn thiện `02_tuyen_bo_pham_vi.md`; `[x]` Đồng bộ lên nhánh `nhom11-66httt1`.
2. **Issue `#31` — `1.1.2 Xác định đối tượng sử dụng và các bên liên quan`** (`must do` | R: `@ngaciu136`, `@tienanhpham60-jpg` | A: `@ngaciu136`):
   - **Mô tả:** Xác định 02 nhóm người dùng mục tiêu (Ban quản lý KTX, Sinh viên) và 05 bên liên quan (`ST01`–`ST05`), làm rõ vai trò, mối quan tâm và kỳ vọng.
   - **Checklist nghiệm thu:** `[x]` Liệt kê đầy đủ nhóm người dùng và `ST01`–`ST05`; `[x]` Trình bày bảng phân tích trong `01_tong_quan_va_muc_tieu.md`; `[x]` Nhóm trưởng kiểm duyệt và hợp nhất trên nhánh nhóm.
3. **Issue `#32` — `1.1.3 Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi`** (`must do` | R: `@ngaciu136`, `@tienanhpham60-jpg` | A: `@ngaciu136`):
   - **Mô tả:** Phân rã công việc theo WBS 3 cấp (6 giai đoạn, 31 gói), xây dựng ma trận RACI ánh xạ 1–1, thiết lập quy trình Change Request 3 bước và cập nhật bảng phân công thành viên.
   - **Checklist nghiệm thu:** `[x]` Hoàn thiện `03_wbs_phan_ra_cong_viec.md`; `[x]` Hoàn thiện `04_raci_va_kiem_soat_pham_vi.md`; `[x]` Cập nhật `danhsachnhom.md` và 100% thành viên có commit hợp lệ trên `nhom11-66httt1`.

### 4.2. Nhóm đang thực hiện (`In Progress`)

4. **Issue `#2` — `1.1.4 Nghiên cứu tổng quan và thiết lập quy trình áp dụng Agent-first IDE`** (`must do` | R: `@rainlyyy`, `@duteso` | A: `@ngaciu136` | Bàn giao `D01`):
   - **Mô tả:** Nghiên cứu kiến trúc và cơ chế vận hành Agent-first IDE (agentic workflow, quản lý context, rules/skills); xây dựng quy trình phối hợp người – Agent qua tối thiểu 03 giai đoạn (Phân tích, Thiết kế/Lập trình, Kiểm thử) và bộ quy tắc/mẫu prompt chuẩn.
   - **Checklist nghiệm thu:** `[x]` Tổng hợp cơ sở lý thuyết, kiến trúc và cơ chế hoạt động; `[ ]` Hoàn thiện quy trình áp dụng ≥ 03 giai đoạn; `[ ]` Ban hành bộ quy tắc và mẫu prompt chuẩn được GVHD thông qua.
5. **Issue `#3` — `1.2.1 Khảo sát quy trình quản lý ký túc xá`** (`must do` | R: `@ngaciu136`, `@rainlyyy` | A: `@ngaciu136` | Bàn giao `D04`):
   - **Mô tả:** Tìm hiểu quy trình quản lý thông tin sinh viên, tiếp nhận hồ sơ đăng ký nội trú, xét duyệt đối tượng ưu tiên, xếp ghép phòng theo ràng buộc cứng–mềm, chuyển phòng và thống kê tại KTX ĐH Thủy Lợi.
   - **Checklist nghiệm thu:** `[x]` Thu thập quy chế và quy trình nghiệp vụ tham chiếu; `[ ]` Hoàn thiện tài liệu quy trình hiện trạng & điểm nghẽn; `[ ]` Rà soát đồng bộ thuật ngữ nghiệp vụ cho gói `1.2.2`.

### 4.3. Nhóm sẵn sàng thực hiện (`Todo`) & Dự phòng mở rộng (`Backlog`)

6. **Issue `#4` — `1.2.2 Thu thập và phân tích yêu cầu chức năng`** (`Todo` — kéo sang `In Progress` khi Demo | `must do` | R: `@duteso` | A: `@ngaciu136` | Bàn giao `D04`):
   - **Mô tả:** Thu thập, phân tích và đặc tả chi tiết SRS cho 02 vai trò (Ban quản lý KTX và Sinh viên), bao phủ 100% In-Scope kèm sơ đồ Use Case và luồng chính/ngoại lệ.
   - **Checklist nghiệm thu:** `[ ]` Danh sách yêu cầu chức năng bao phủ 100% In-Scope; `[ ]` Sơ đồ Use Case tổng quát và phân rã 02 tác nhân; `[ ]` Tài liệu SRS không mâu thuẫn với `02_tuyen_bo_pham_vi.md`.
7. **Issue `#15` — `1.4.6 Xây dựng thuật toán xếp ghép sinh viên vào phòng`** (`Todo` | `must do` | R: `@duteso`, `@rainlyyy` | A: `@ngaciu136` | Bàn giao `D05`):
   - **Mô tả:** Thiết kế và cài đặt mô-đun thuật toán phân bổ sinh viên vào phòng bảo đảm **100% ràng buộc cứng** (giới tính, sức chứa tối đa, trạng thái phòng sẵn sàng) và tối ưu **ràng buộc mềm** (đối tượng ưu tiên, tương đồng thói quen sinh hoạt, khóa/ngành học).
   - **Checklist nghiệm thu:** `[ ]` 100% trường hợp xếp phòng không vi phạm ràng buộc cứng; `[ ]` Điểm tương đồng ràng buộc mềm tính toán minh bạch; `[ ]` Thời gian chạy cho **200+ hồ sơ sinh viên** đạt **dưới 5 giây**.
8. **Issue `#1` — `1.4.12 – Xây dựng chức năng AI gợi ý phòng phù hợp`** (`Backlog` | `could do` | R: `@ngaciu136`, `@duteso` | A: `@ngaciu136` | Bàn giao `D05` mở rộng):
   - **Mô tả & Kiểm soát phạm vi:** Tính năng gợi ý phòng dựa trên thói quen sinh hoạt và phòng trống. Đánh giá tác động cho thấy nhóm gồm 04 thành viên làm bán thời gian cần bảo vệ lõi MVP (`#15 / 1.4.6`), do đó giữ tại `Backlog` (`could do`) để tránh phình phạm vi.
   - **Checklist dự kiến (khi kích hoạt):** `[ ]` Thiết kế luồng gợi ý phòng phù hợp; `[ ]` Cài đặt thử nghiệm không ảnh hưởng độ ổn định thuật toán chính.

---

## 5. Đối chiếu kế hoạch với GitHub Projects

Dùng các hạn dưới đây để rà soát [bảng dự án](https://github.com/users/ngaciu136/projects/10/views/3). Các mốc có thể chồng lấn. M2 kết thúc trước M1 một ngày vì gói nghiên cứu IDE còn tiếp tục đến 28/12. Gói dữ liệu mẫu 1.5.1 giữ nguyên mã WBS và được bố trí tại M4.

1. **Sáu mốc kế hoạch và 31 Issue tương ứng:**
   - `M1 (1.1) - Khởi động, lập kế hoạch & quy trình Agent-first IDE` (Due `2026-12-28`, 4 Issues: `#2`, `#30`–`#32`).
   - `M2 (1.2) - Khảo sát & phân tích yêu cầu` (Due `2026-12-27`, 4 Issues: `#3`–`#6`).
   - `M3 (1.3) - Thiết kế hệ thống & ERD 3NF` (Due `2027-01-06`, 3 Issues: `#7`–`#9`).
   - `M4 (1.4 + #21) - Phát triển ứng dụng & dữ liệu mẫu` (Due `2027-02-17`, 13 Issues gồm Fast-Tracking `#21 / 1.5.1`: `#1`, `#10`–`#21`).
   - `M5 (1.5) - Kiểm thử tích hợp, hiệu năng, sửa lỗi & đánh giá IDE` (Due `2027-03-09`, 4 Issues: `#22`–`#25`).
   - `M6 (1.6) - Triển khai demo, báo cáo NCKH & nghiệm thu` (Due `2027-03-12`, 3 Issues: `#27`–`#29`).
2. **Công sức và thời gian:** Đối chiếu ngày theo Task 04. Riêng `Estimate` tính bằng giờ và lấy từ [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md).
3. **Đã cập nhật `Assignees` cho `31/31` Issues:** Bổ sung `@ngaciu136` vào `#1` và `#27`, áp dụng đầy đủ `Pair Work` (`#7`, `#15`, `#22`, `#23`, `#28`, `#29`) và điều chỉnh `R` theo Mục 5.2 của [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).
4. **Đầu việc trước khi thực thi từng thẻ:** Điền đầy đủ mô tả 03 phần cho `23` Issues còn lại (`#5`–`#14`, `#16`–`#25`, `#27`–`#29`) trước khi kéo từ `Todo` sang `In Progress`.
