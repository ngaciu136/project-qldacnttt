# 01. Tổng Hợp Dự Án Và Khóa 3 Baseline (Project Charter & Baseline Lock)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (`CSE392`) — **Đồ án cuối kỳ (BTL 60%)**
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Nguyễn Thạc Gia Huy — MSSV: `2451160791` — Vai trò: `Thành viên (BA / Dev)` (`@rainlyyy`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Kho Fork / Nhánh:** `https://github.com/ngaciu136/project-qldacnttt` — nhánh `nhom11-66httt1`
- **GitHub Project:** `https://github.com/users/ngaciu136/projects/10` (`nhom11-66httt1 QLDA`)
- **Ngày khởi động Đồ án cuối kỳ:** `28/12/2026` — **Ngày bảo vệ chính thức:** `15/01/2027` — **Hạn khóa kho (24h trước):** `14/01/2027`
- **Tài liệu kế thừa (Task 01–04):**
  - [Danh sách nhóm và phân công (danhsachnhom.md)](../../../danhsachnhom.md)
  - Task 01: [01_tong_quan_va_muc_tieu.md](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md) · [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) · [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) · [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - Task 02: [01_thiet_lap_github_project_va_quy_uoc.md](../02-anh-xa-github-project/01_thiet_lap_github_project_va_quy_uoc.md) · [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - Task 03: [01_co_cau_va_nang_luc_nguon_luc.md](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md) · [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) · [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) · [04_checklist_kiem_tra_uoc_luong.md](../03-uoc-luong-nguon-luc/04_checklist_kiem_tra_uoc_luong.md)
  - Task 04: [01_quan_he_phu_thuoc_va_thoi_luong.md](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md) · [02_mang_cong_viec_va_duong_gang_cpm.md](../04-lich-bieu-va-duong-gang/02_mang_cong_viec_va_duong_gang_cpm.md) · [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) · [04_checklist_kiem_tra_lich_bieu.md](../04-lich-bieu-va-duong-gang/04_checklist_kiem_tra_lich_bieu.md)
- **Phiên bản:** `1.0`

---

## 1. Project Charter rút gọn (1 trang)

| Hạng mục | Nội dung chốt |
| :--- | :--- |
| **Tên dự án / Đề tài** | Tìm hiểu và áp dụng **Agent-first IDE** cho nhiệm vụ phân tích và xây dựng **ứng dụng Web quản lý xếp ghép phòng Ký túc xá Trường Đại học Thủy Lợi** (Prototype/MVP). |
| **Bài toán thực tiễn** | Quy trình xếp phòng KTX thủ công bằng bảng tính gặp khó khăn khi cân bằng đồng thời **ràng buộc cứng** (giới tính, sức chứa, trạng thái phòng) và **ràng buộc mềm** (ưu tiên, thói quen sinh hoạt), tốn thời gian xử lý đầu kỳ và thiếu công cụ tra cứu/thống kê trực quan. Song song đó, nhóm cần đánh giá định lượng hiệu quả và rủi ro (*hallucination*) khi áp dụng **Agent-first IDE** xuyên suốt vòng đời phát triển phần mềm. |
| **Nhà tài trợ / GVHD** | **GV. Đỗ Oanh Cường** — Giảng viên hướng dẫn học phần `CSE392` & đề tài NCKH sinh viên. |
| **Khung thời gian dự án** | **Kế hoạch NCKH chuẩn (Baseline Task 04):** `14` tuần (`98` ngày lịch), từ **`05/12/2026`** (Ngày 0) đến **`12/03/2027`**. **Đồ án cuối kỳ `CSE392`:** triển khai từ **`28/12/2026`**, khóa kho **`14/01/2027`**, bảo vệ chính thức **`15/01/2027`**. |

### 1.1. Ba mục tiêu SMART cốt lõi

1. **Mục tiêu 1 — Quy trình & thực nghiệm Agent-first IDE:** Thiết lập và áp dụng chuẩn hóa quy trình phối hợp người – Agent qua tối thiểu **`03` giai đoạn** (*Phân tích*, *Thiết kế/Lập trình*, *Kiểm thử*), có bộ `rules/prompt` dùng chung và báo cáo đánh giá định lượng **`≥ 03` chỉ số** (thời gian hoàn thành, số lỗi phát sinh/được sửa, tỷ lệ đầu ra đạt chuẩn sau kiểm duyệt 100% bởi con người).
2. **Mục tiêu 2 — Chất lượng & hiệu năng ứng dụng KTX (Prototype/MVP):** Xây dựng ứng dụng Web 02 vai trò (*Ban quản lý KTX* và *Sinh viên*) bao phủ `100%` phạm vi In-Scope (`ERD ≥ 3NF`), đạt **`100%` không vi phạm ràng buộc cứng**, xử lý xếp ghép **`200+` hồ sơ SV giả lập** (`30+` phòng, `≥ 02` khu nhà) dưới **`5` giây**, và **`≥ 90%` test case Pass** ở mức High/Medium (0 lỗi chặn luồng chính).
3. **Mục tiêu 3 — Kỷ luật quản lý dự án & nghiệm thu đúng hạn:** Hoàn tất `100%` hồ sơ `Task 01`–`Task 04` và `05` tệp Đồ án cuối kỳ (`05‐do‐an‐cuoi‐ky/` + `slide_bao_ve_cuoi_ky.pdf` `12–15` slide + ảnh minh chứng `board_final.png`, `roadmap_final.png`), vận hành minh bạch trên GitHub Projects với `100%` thành viên có đóng góp thực chất (`25%`/người) trước hạn khóa kho.

### 1.2. Đội ngũ thực hiện & vai trò

| STT | Họ và Tên | MSSV | Vai trò | Tài khoản GitHub | Trách nhiệm chính | Tỷ lệ |
| :-: | :--- | :---: | :--- | :---: | :--- | :---: |
| 1 | **Vũ Thị Nga** | `2451160814` | **PM (Nhóm trưởng)** | `@ngaciu136` | Chủ sở hữu Fork/Project, điều phối tiến độ, duyệt CR, Schedule Baseline & tổng hợp đồ án | `25%` |
| 2 | **Phạm Tiến Anh** | `2451160747` | **QA / Risk** | `@tienanhpham60-jpg` | RACI, QA/QC, dữ liệu mẫu, kiểm thử, quản lý rủi ro (`Risk Register`) & checklist | `25%` |
| 3 | **Nguyễn Thạc Gia Huy** | `2451160791` | **BA / Dev** | `@rainlyyy` | SMART/Project Charter, RBS, ERD 3NF, Backend/Frontend, PDM & khóa Baseline | `25%` |
| 4 | **Dương Thế Sơn** | `2451160821` | **BA / Dev** | `@duteso` | Tuyên bố phạm vi, SRS/UI, PERT, CPM, thuật toán xếp ghép phòng `1.4.6` | `25%` |

### 1.3. Ràng buộc chính

- **Phạm vi loại trừ (`OS1`–`OS6`):** Không tích hợp SSO/CSDL thật của trường; không thanh toán online; không làm app mobile native; không triển khai production; không quản lý thẻ từ/bãi xe/kỷ luật; không tự huấn luyện (fine-tune) LLM.
- **Nhân lực & thời gian:** `04` sinh viên lớp `66HTTT1` làm bán thời gian (`Focus Factor = 0.75`, quỹ khả dụng `462.0h` / `14` tuần).
- **Công nghệ & chi phí:** **Chi phí tiền mặt thực chi = `0 VNĐ`** (04 laptop cá nhân GPU tích hợp, Agent-first IDE gói Free/SV có kiểm soát quota tại Bảng `1.2` Task 03, GitHub Free, mã nguồn mở MIT/Apache/BSD).
- **Bảo mật dữ liệu:** **`0%` dữ liệu cá nhân thật** (không đưa CCCD, SĐT, mật khẩu, API key lên kho công khai); mọi thay đổi phạm vi phải đi qua quy trình *Change Request* 3 bước.

---

## 2. Tóm tắt 3 Baseline kế thừa từ Task 01–04

### 2.1. Scope Baseline (Kế thừa Task 01 & Task 02)

| Chỉ tiêu | Giá trị khóa Baseline | Nguồn đối chiếu |
| :--- | :--- | :--- |
| **Cấu trúc WBS 3 cấp** | `06` giai đoạn (`1.1`–`1.6`) — **`31` gói công việc Cấp 3 In-Scope** | [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) |
| **Phân loại ưu tiên MoSCoW** | `26` `must do` · `4` `should do` · `1` `could do` (`#1 / 1.4.12` tại `Backlog`) · `0` Issue `won't do` | [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) |
| **Ngoài phạm vi (`Out-of-Scope`)** | **`06` hạng mục** (`OS1`–`OS6`) — loại trừ hoàn toàn khỏi WBS, Issues, PERT & CPM | [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) |
| **Sản phẩm bàn giao** | **`08` nhóm Deliverables** (`D01`–`D08`) kèm tiêu chí nghiệm thu đo lường được | [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) |
| **Ánh xạ GitHub Issues** | **`31` Issues** khớp 1:1 (`#1`–`#25`, `#27`–`#32`; bỏ trống số `#26`) trên `projects/10` | [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) |
| **Cơ cấu phân bổ `R`/`A`** | Mỗi gói có đúng `01` `A`, có `Pair Work` xử lý SPOF ở `1.3.1`, `1.4.6`, `1.5.2`, `1.5.3`, `1.6.2`–`1.6.3` | [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) |

### 2.2. Resource Baseline (Kế thừa Task 03)

| Chỉ tiêu | Trước cân bằng tải | Sau cân bằng tải (Khóa Baseline) | Ghi chú |
| :--- | :---: | :---: | :--- |
| **Tổng nỗ lực kỳ vọng (`E` — 31 gói)** | `343.17h` | **`343.17h`** *(cộng làm tròn `343.12h`)* | `30` gói cốt lõi = `330.17h`; `σ_tổng = 9.23h` |
| **Quản trị / Họp định kỳ (`A/C` Overhead)** | `34.32h` | **`34.32h`** | Gồm `16.00h` họp định kỳ/rủi ro + `18.32h` PM/review |
| **Quỹ dự phòng rủi ro (`Contingency 15%`)** | `+51.48h` | **`+51.48h`** *(tách dòng riêng)* | Tổng kế hoạch = **`428.97h`** / trần **`462.00h`** (dư **`33.03h`**) |
| **Vũ Thị Nga (PM — `105.0h` / `7.5h/w`)** | `37.05%` *(Dư)* | **`86.26%`** (`90.57h`) | Core Scope (`-1.4.12`): `80.07%` |
| **Phạm Tiến Anh (QA — `105.0h` / `7.5h/w`)** | `66.74%` *(Tối ưu)* | **`80.08%`** (`84.08h`) | Đã kéo sớm `1.5.1` (`#21`) sang `M4` |
| **Nguyễn Thạc Gia Huy (BA/Dev — `126.0h` / `9.0h/w`)** | `107.48%` *(Quá tải)* | **`75.00%`** (`94.50h`) | Đã san tải sang Nga/Tiến Anh |
| **Dương Thế Sơn (BA/Dev — `126.0h` / `9.0h/w`)** | `105.62%` *(Quá tải)* | **`85.98%`** (`108.33h`) | Core Scope (`-1.4.12`): `80.82%` |
| **Chênh lệch tải (`Max − Min`) & Quá tải** | `70.43%` (có `> 100%`) | **`11.26%` (`≤ 20%`, `0` quá tải)** | `0/24` ô Milestone vượt `100%` |
| **Cơ cấu RBS 4 nhóm & chi phí thực chi** | Đủ `4/4` nhóm | **Thực chi `0 VNĐ`** | Đã ghi rõ GPU tích hợp, giấy phép dataset & hạn mức `0 VNĐ` (Bảng `1.2`) |

> **Lưu ý quan trọng khi lập `BAC` tại [02_chi_phi_evm_va_rui_ro.md](./02_chi_phi_evm_va_rui_ro.md):** Trong Task 03 nhóm sử dụng đơn giá quy đổi học thuật `90k–120k VNĐ/h` + dự phòng `15%` (`43.498.980 VNĐ` trước cân bằng; `44.526.390 VNĐ` sau cân bằng). Theo đề bài **Đồ án cuối kỳ CSE392**, Tệp `02` sẽ quy đổi lại **tổng giờ PERT (`E`)** theo **đơn giá Junior/Fresher IT VN (`150.000–250.000 VNĐ/h`) + hạ tầng/Cloud + dự phòng `10%`** để tính `BAC`, `PV` và 6 chỉ số `EVM`. Giá trị **`BAC` ở Tệp 02** sẽ là cơ sở **giá gói thầu** của Tệp `04`.

### 2.3. Schedule Baseline (Kế thừa Task 04)

| Chỉ tiêu | Lịch cơ sở CPM (Trước nén) | Schedule Baseline (Sau `FT-01..03`) | Nguồn đối chiếu |
| :--- | :---: | :---: | :--- |
| **Quy ước ngày & thời lượng `D`** | Số nguyên ngày `⌈7E / H⌉` | Số nguyên ngày `⌈7E / H⌉` | [01_quan_he_phu_thuoc_va_thoi_luong.md](../04-lich-bieu-va-duong-gang/01_quan_he_phu_thuoc_va_thoi_luong.md) |
| **Ngày bắt đầu (`Ngày 0`)** | `05/12/2026` | **`05/12/2026`** | [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) |
| **Ngày kết thúc (`T_mục tiêu = 98` ngày)** | `30/03/2027` *(trễ `18` ngày)* | **`12/03/2027`** *(đúng `14` tuần)* | [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) |
| **Tổng độ dài đường găng (`D_CP`)** | `116` ngày (`17` gói găng) | **`98` ngày (`16` gói găng)** | File `02` & File `03` Task 04 |
| **Độ lệch chuẩn (`σ_CP`) & `Z-score`** | `3.8794` ngày · `Z = -4.6399` | **`3.5524` ngày · `Z = 0.0000`** | File `02` (Mục `6.2`) & File `03` (Mục `2.5`) |
| **Xác suất kịp hạn `P(X ≤ 98)`** | `0.0001743%` | **`50.00%`** *(Crashing `1.2.2` `-5d` → `Z = +1.41`, `P ≈ 92%`)* | File `03` (Mục `2.5`) |
| **Minh chứng GitHub Roadmap** | — | Đã lưu [roadmap_baseline.png](../04-lich-bieu-va-duong-gang/images/roadmap_baseline.png) | File `03` (Mục `4.4`) |

- **Chuỗi `16` gói Đường găng (`TF = 0`) của Schedule Baseline (`98` ngày):**
  `1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.8 → 1.4.10 → 1.5.2 → 1.5.4 → 1.5.5 → (SS+2) 1.6.2 → 1.6.3`
- **Các biện pháp nén tiến độ đã khóa (`0 VNĐ`):**
  - `FT-01` (`-6d`): Tách `1.4.11` (*Thống kê*) phụ thuộc `1.4.6, 1.4.7` (thay vì chờ `1.4.9`); đưa `1.4.9` vào đầu vào của `1.5.2`.
  - `FT-02` (`-8d`): Chạy song song `1.4.4` (*Đăng ký KTX*) với `1.4.2` (*Hồ sơ SV*) ngay sau `1.3.2, 1.4.1`; hội tụ tại `1.4.5`.
  - `FT-03` (`-4d`): Gối đầu `1.5.5 → 1.6.2` theo `SS + 2` (viết báo cáo cuốn chiếu khi tổng hợp log IDE).
- **Khung `06` Milestone Schedule Baseline:** `M1` (`Due 2026-12-28`) · `M2` (`Due 2026-12-27`) · `M3` (`Due 2027-01-06`) · `M4` (`Due 2027-02-17`) · `M5` (`Due 2027-03-09`) · `M6` (`Due 2027-03-12`).

---

## 3. Nhật ký sửa lỗi và rà soát đồng bộ Task 01–04

### 3.1. Các lỗi tồn đọng đã khắc phục (kèm Commit SHA xác minh)

| STT | Giai đoạn | Lỗi / Thiếu sót được phát hiện | Cách khắc phục thực tế | Commit SHA | Trạng thái |
| :-: | :---: | :--- | :--- | :---: | :---: |
| 1 | **Task 01** | WBS/RACI/phạm vi chưa đồng bộ hoàn chỉnh với `README.md` và `danhsachnhom.md`. | Chuẩn hóa cây WBS 3 cấp (`31` gói), từ điển WBS, ma trận RACI 1:1 và tài liệu nhóm. | `210b7b1` | **Đã sửa** |
| 2 | **Task 02** | Hoàn thiện ánh xạ 1:1 WBS → Issues và cập nhật tài liệu vận hành GitHub Projects. | Bổ sung đủ `31` Issues (`#1`–`#25`, `#27`–`#32`), bảng Kanban 5 cột & nhãn MoSCoW. | `3fcc74c` | **Đã sửa** |
| 3 | **Task 03** | Thiếu 06 nhóm công việc ẩn (`C02`), thiếu dự toán `VNĐ` tách riêng dự phòng `15%`, lệch giả định `14` tuần (`462.0h`). | Bổ sung Mục `2.7` (`C02`), Mục `4.3` dự toán `VNĐ` + dòng dự phòng `15%`, đồng bộ `14` tuần ở cả `01`–`03`. | `86d6087` | **Đã sửa** |
| 4 | **Task 03** | Thiếu `Estimate`, `Start/Target Date`, `06` Milestones & `Assignees` sau cân bằng tải trên web GitHub Projects (`C13`). | Tạo `06` Milestones (`#7`–`#12`), trường `Estimate` & cập nhật `31/31` Issues + RACI `v1.1`. | `a68829f` | **Đã sửa** |
| 5 | **Task 03** | RBS thiếu thông tin **GPU/VRAM**, vị trí **CSDL & lưu trữ**, **giấy phép Dataset** và **hạn mức/dự phòng tài nguyên `0 VNĐ`**. | Bổ sung chi tiết RBS 4 nhóm, Bảng `1.2` hạn mức `0 VNĐ` ở File `01`, đồng bộ File `02` & File `03`. | `627aba6`, `78cdb28` | **Đã sửa** |
| 6 | **Task 04** | Khác biệt quy tắc làm tròn `D` (`0,1` ngày ở bản nháp File `02` vs số nguyên ngày `⌈7E/H⌉` theo đề bài). | Chốt File `01` chuẩn `⌈7E/H⌉` (`DAG = True`, `31` nút / `49` cung), đồng bộ File `02` & File `03` về **`116` ngày cơ sở → `98` ngày Baseline**. | `e05ab29`, `8afb832`, `82e3a99` | **Đã sửa** |
| 7 | **Task 04** | Thiếu kịch bản giả lập trễ `7` ngày (`1.4.6`), bảng so sánh `FT vs Crashing` và ảnh `roadmap_baseline.png`. | Bổ sung giả lập trễ `7` ngày, `FT-01..03`, cân bằng lịch cá nhân, lưu & nhúng `roadmap_baseline.png`, cập nhật checklist `S01`–`S14`. | `162ac41`, `b9fbaa2`, `eee169f` | **Đã sửa** |

### 3.2. Các điểm lệch nhỏ còn mở cần xử lý tiếp trước khi khóa kho cuối kỳ (`F01`, `F02`, `F12`)

| Mã | Mức độ | Điểm tồn đọng phát hiện qua kiểm toán chéo `01`–`05` | Hành động khắc phục đề xuất | Phụ trách |
| :-: | :---: | :--- | :--- | :--- |
| **GAP-01** | Trung bình | Cột `Thời gian (Start → Target)` và `Due Date` trong [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) vẫn giữ lịch Task 03 (`M1: 18/12`, `M2: 29/12`, `M3: 08/01`, `M4: 12/02`, `M5: 02/03`, `M6: 12/03`), chưa cập nhật theo Bảng `4.1`–`4.2` Task 04 File `03` (`ACT-02` / `S11`). | Cập nhật đồng bộ cột ngày & `Due Date` trong file Task 02 khớp 100% Task 04 File `03`. | Nga, Huy |
| **GAP-02** | Thấp | Bảng PDM ở File `01` và File `02` (Task 04) đang lưu mạng cơ sở `49` cung `FS` (`116` ngày), chưa ghi chú bổ sung `FT-01`, `FT-02`, `FT-03 (SS+2)` của Schedule Baseline `98` ngày ở File `03`. | Bổ sung bảng/chú thích liên kết Fast-Tracking Baseline vào cuối File `01` và File `02` Task 04. | Huy, Sơn |
| **GAP-03** | Thấp | Có `23` Issues (`#5`–`#14`, `#16`–`#25`, `#27`–`#29`) cần điền đủ mô tả 03 phần trước khi chuyển `In Progress`. | Hoàn thiện dần mô tả 03 phần khi vận hành bảng Kanban cuối kỳ. | Cả nhóm |
| **GAP-04** | Thấp | Tên thư mục `05‐do‐an‐cuoi‐ky/` hiện dùng dấu gạch ngang Unicode `U+2010` (`‐`) thay vì `-` ASCII; Mục 3 `danhsachnhom.md` mới liệt kê đến `01-pham-vi-du-an/`. | Thống nhất cả nhóm có đổi về `05-do-an-cuoi-ky` hay giữ nguyên để tránh lỗi đường dẫn script/link; cập nhật cây thư mục trong `danhsachnhom.md`. | Cả nhóm |
| **GAP-05** | **Đang theo dõi** | **Đã hoàn tất thiết lập nền GitHub Projects cuối kỳ trên web:** Milestone **`M_FINAL - Đồ án Cuối kỳ CSE392`** (`#13`, Due **`2027-01-14`**, bảo vệ `15/01/2027`), 4 nhãn (`final-project` `#1D76DB`, `risk:high` `#B60205`, `quality-gate` `#0E8A16`, `critical-path` `#B60205`), và **`9` Issues `#33`–`#41`** (đủ Assignee, Milestone, Start/Target Date trên Project `#10`). **Còn lại:** vận hành Kanban theo tiến độ và chụp ảnh mới `board_final.png`, `roadmap_final.png` trước `14/01/2027`. | Chuyển trạng thái thẻ gắn `Refs/Closes #id` và chụp ảnh cuối kỳ (`F09`, `F10`). | Nga (`Admin`), Huy, Tiến Anh, Sơn |
| **GAP-06** | **Trung bình** | **Sai lệch nhỏ còn lại trên web GitHub so với Task 04 File `03`:** (1) Đã tạo nhãn `critical-path` (`#B60205`), cần gắn vào `16` Issues găng; (2) Due Date `M1`–`M5` trên web (`18/12`, `29/12`, `08/01`, `12/02`, `02/03`) vẫn theo Task 03 (chưa khớp Bảng `4.2` Task 04 File `03`); (3) Tên bảng đang là `nhom11-httt1 QLDA` (thiếu `66`). | Gắn nhãn `critical-path` cho `16` Issues găng, đồng bộ Due Date `M1`–`M6` (cả web lẫn `02_bang_anh_xa_wbs_issues.md`) và sửa tên Project thành `nhom11-66httt1 QLDA`. | Nga (`Admin`), Huy |

### 3.3. Danh sách Milestone `M_FINAL` và Issues cuối kỳ đã khởi tạo trên GitHub (`#33`–`#41`)

- **Milestone `#13`:** [`M_FINAL - Đồ án Cuối kỳ CSE392`](https://github.com/ngaciu136/project-qldacnttt/milestone/13) — **Due Date: `2027-01-14`** *(24h trước buổi bảo vệ `15/01/2027`)*.
- **Nhãn mới:** `final-project` (`#1D76DB`), `risk:high` (`#B60205`), `quality-gate` (`#0E8A16`), `critical-path` (`#B60205`).

| Issue # | Tiêu đề | Assignees | Nhãn | `Start → Target` | Trạng thái |
| :---: | :--- | :--- | :--- | :---: | :---: |
| [`#33`](https://github.com/ngaciu136/project-qldacnttt/issues/33) | `[FINAL-01]` Khóa Project Charter, 3 Baseline và sửa lỗi Task 01–04 | `@rainlyyy` | `final-project` | `2026-12-28 → 2027-01-01` | `In Progress` |
| [`#34`](https://github.com/ngaciu136/project-qldacnttt/issues/34) | `[FINAL-02]` Dự toán BAC, phân bổ PV, tính 6 chỉ số EVM và Risk Register | `@duteso` | `final-project` | `2026-12-29 → 2027-01-04` | `Todo` |
| [`#35`](https://github.com/ngaciu136/project-qldacnttt/issues/35) | `[FINAL-03]` Kế hoạch QA/QC (ISO/IEC 25010, DoD), Truyền thông & 2 biên bản họp | `@tienanhpham60-jpg` | `final-project`, `quality-gate` | `2027-01-02 → 2027-01-07` | `Todo` |
| [`#36`](https://github.com/ngaciu136/project-qldacnttt/issues/36) | `[FINAL-04]` Hồ sơ gói thầu rút gọn (HSMT) và chấm thầu 3 nhà thầu | `@ngaciu136` | `final-project` | `2027-01-05 → 2027-01-09` | `Todo` |
| [`#37`](https://github.com/ngaciu136/project-qldacnttt/issues/37) | `[FINAL-05]` Đánh giá Plan vs Actual, Lessons Learned và Checklist F01–F12 | `@ngaciu136`, `@tienanhpham60-jpg` | `final-project`, `quality-gate` | `2027-01-10 → 2027-01-13` | `Todo` |
| [`#38`](https://github.com/ngaciu136/project-qldacnttt/issues/38) | `[FINAL-06]` Slide bảo vệ cuối kỳ (12–15 trang), ảnh minh chứng và khóa kho | Cả 4 thành viên | `final-project`, `quality-gate` | `2027-01-11 → 2027-01-14` | `Todo` |
| [`#39`](https://github.com/ngaciu136/project-qldacnttt/issues/39) | `[RISK-01]` Thuật toán xếp ghép phòng (`1.4.6`) trễ tiến độ hoặc vượt ngưỡng 5 giây | `@duteso`, `@rainlyyy` | `final-project`, `risk:high` | `2026-12-28 → 2027-01-14` | `Todo` |
| [`#40`](https://github.com/ngaciu136/project-qldacnttt/issues/40) | `[RISK-02]` Lỗi tích hợp hệ thống và hồi quy (`1.5.2 & 1.5.4`) kéo dài đường găng | `@ngaciu136`, `@tienanhpham60-jpg` | `final-project`, `risk:high` | `2026-12-28 → 2027-01-14` | `Todo` |
| [`#41`](https://github.com/ngaciu136/project-qldacnttt/issues/41) | `[RISK-03]` Chạm hạn mức miễn phí Agent-first IDE và suy diễn sai ngữ cảnh (`hallucination`) | `@rainlyyy`, `@tienanhpham60-jpg` | `final-project`, `risk:high` | `2026-12-28 → 2027-01-14` | `Todo` |

> **Ghi chú đối chiếu số học `E`:** Trong [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), tổng chính xác chưa làm tròn là `343.17h`; cộng 31 con số đã làm tròn 2 chữ số thập phân ở Task 04 ra `343.12h` (chênh lệch `0.05h` do làm tròn hiển thị, không ảnh hưởng tới `D` hay `CPM`).

---

## 4. Đầu vào bàn giao cho các tệp tiếp theo trong `05‐do‐an‐cuoi‐ky/`

1. **Cho Tệp `02_chi_phi_evm_va_rui_ro.md`:** Dùng `E = 343.17h` (31 gói) nhân đơn giá Junior/Fresher IT VN (`150k–250k VNĐ/h`) + hạ tầng/Cloud + **dự phòng `10%`** → `BAC`, phân bổ `PV` theo `M1`–`M6`, tính 6 chỉ số `EVM` tại mốc 50% và lập `Risk Register` (`≥ 08–10` rủi ro, gắn Issue `#` cho 3 rủi ro `risk:high`).
2. **Cho Tệp `03_chat_luong_va_truyen_thong.md`:** Kế thừa `ST01`–`ST05` (mục `1.1`) và tiêu chí hiệu năng/chính xác (`100%` ràng buộc cứng, `< 5s`, `≥ 90%` test pass) để lập 5 chỉ tiêu `ISO/IEC 25010`, `DoD`, `≥ 05` dòng log review/test, $K = n(n-1)/2 = 4(4-1)/2 = 6$ kênh giao tiếp và 02 biên bản họp từ `28/12/2026`.
3. **Cho Tệp `04_ho_so_goi_thau_rut_gon.md`:** Dùng đúng **`BAC` từ Tệp `02`** làm giá gói thầu, tiến độ **`98` ngày** khớp Baseline Task 04, TOR từ WBS (`31` gói) và SLA từ Tệp `03`.
4. **Cho Tệp `05_danh_gia_dong_du_an_va_checklist.md`:** Dùng nhật ký commit `[task01]`–`[task04]` ở Mục `3.1` kết hợp commit `[final]`, ảnh `board_final.png`, `roadmap_final.png` và kết quả kiểm chứng `F01`–`F12`.
