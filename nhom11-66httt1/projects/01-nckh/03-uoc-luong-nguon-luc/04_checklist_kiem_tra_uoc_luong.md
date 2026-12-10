# 04. Checklist Kiểm Tra Chất Lượng Ước Lượng Nguồn Lực

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Phạm Tiến Anh — MSSV: `2451160747` — Vai trò: `Thành viên (QA / Quản lý rủi ro)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Tổng quan và mục tiêu dự án (01_tong_quan_va_muc_tieu.md)](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md)
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [Bảng ước lượng PERT theo WBS (02_bang_uoc_luong_pert_wbs.md)](./02_bang_uoc_luong_pert_wbs.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](./03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.0`

---

## 1. Mục tiêu kiểm tra và quy ước đánh giá

Tài liệu này thực hiện kiểm tra chéo toàn bộ hồ sơ **Task 03** (`01`–`03`) nhằm xác minh tính đầy đủ theo WBS/RACI của **Task 01**, độ chính xác của các phép tính PERT và cân bằng tải, tính nhất quán giữa các tệp tài liệu, cũng như mức độ sẵn sàng trước khi đồng bộ lên **GitHub Projects (Task 02)**.

- **Đạt:** Đáp ứng đầy đủ tiêu chí và khớp số liệu `100%` giữa các tài liệu liên quan.
- **Đạt có lưu ý:** Đáp ứng yêu cầu cốt lõi nhưng có điểm sai lệch nhỏ về giả định văn bản hoặc có hạng mục cận biên cần theo dõi định kỳ.
- **Cần bổ sung / Chờ đồng bộ:** Còn thiếu thành phần đã cam kết ở tài liệu trước hoặc chưa cập nhật đồng bộ sang tài liệu/công cụ quản lý liên quan.

---

## 2. Bảng kiểm tra chất lượng ước lượng nguồn lực (`C01`–`C13`)

### 2.1. Nhóm 1 — Bao phủ phạm vi, WBS và RACI (`C01`–`C03`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Trạng thái | Minh chứng & Nhận xét chi tiết |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **C01** | Độ bao phủ gói công việc WBS | 100% gói công việc Cấp 3 trong WBS được đưa vào bảng ước lượng, không bỏ sót hoặc phát sinh gói ngoài WBS. | [03_wbs](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (Mục 1–2); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 2) | **Đạt** | Đầy đủ **31/31** gói WBS Cấp 3 (`1.1.1`–`1.6.3`) chia đúng theo 06 giai đoạn (`4 + 4 + 3 + 12 + 5 + 3`). |
| **C02** | Ánh xạ 1-1 giữa WBS, RACI và PERT | Nhân lực thực thi (`R`) và phê duyệt (`A`) ở bảng PERT khớp 1-1 với ma trận RACI; mỗi gói có đúng 1 `A` và ít nhất 1 `R`. | [04_raci](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) (Mục 1); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 2, 4.1) | **Đạt** | Đối chiếu khớp **100%** phân công gốc: Nga `28A/4R/3C` (`24.58h`), Tiến Anh `3A/7R/24C` (`60.08h`), Huy `0A/17R/14C` (`130.42h`), Sơn `0A/13R/18C` (`128.08h`). |
| **C03** | Bám sát sản phẩm bàn giao và MoSCoW | Mọi gói gắn đúng mã bàn giao `D01`–`D08`, tách bạch `Could Have` (`1.4.12`) và không chứa hạng mục `OS1`–`OS6`. | [02_pham_vi](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) (Mục 1–3); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 2, 3.1) | **Đạt** | Bao phủ đủ `D01`–`D08`; tách rõ **Full Scope** (`31` gói, `343.17h`) và **Phạm vi cốt lõi** không gồm `1.4.12` (`30` gói, `330.17h` = `96.21%`). |

### 2.2. Nhóm 2 — Cơ cấu RBS và Phương pháp ước lượng PERT (`C04`–`C07`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Trạng thái | Minh chứng & Nhận xét chi tiết |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **C04** | Phân rã cơ cấu nguồn lực (RBS) | Nhận diện đủ 04 nhóm nguồn lực (Nhân lực, Hạ tầng, Phần mềm/Dữ liệu, Ngân sách/Dự phòng) và định lượng rõ ràng. | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 1, Bảng 1.1) | **Đạt** | Phân rã chuẩn 4 nhóm (`1.1`–`1.4`), định lượng cụ thể 04 thành viên, 04 laptop cá nhân, 04 tài khoản IDE miễn phí, bộ dữ liệu `≥ 200` SV và trần tiền mặt `0 VNĐ`. |
| **C05** | Độ chính xác công thức PERT 3 điểm | Tính chính xác `E = (O + 4M + P)/6`, `σ = (P - O)/6`, `σ²` cho 31 gói và `σ_tổng = √(Σσ²)` theo giai đoạn/dự án. | [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.1, 2, 3.1) | **Đạt** | Kiểm toán 31/31 gói khớp chính xác từ giá trị gốc: `O = 224h`, `M = 330h`, `P = 515h`, `E = 343.17h` (`42.90` ngày công `8h`), `Σσ² = 85.25`, `σ_tổng = 9.23h`. |
| **C06** | Tách chi phí quản trị (`A/C`) và khoảng tin cậy | Tách công sức thực thi trực tiếp (`R`) khỏi chi phí điều phối/kiểm duyệt (`A/C Overhead`) và xác định khoảng tin cậy `E ± 2σ`. | [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.2, 3.2, 3.3); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 1.1) | **Đạt** | `A/C Overhead` ước tính riêng `~10% E` (`34.32h`), tổng dự kiến `377.49h`; khoảng tin cậy `95.45%` (`E ± 2σ`) là `324.70 – 361.63h` (dự phòng `+18.46h` = `+5.38%`). |
| **C07** | Chi phí quy đổi giả định (`VNĐ`) & Quỹ dự phòng `15%` | Có bảng dự toán chi phí nhân công quy đổi giả định theo đơn giá vai trò (`120k/100k/90k VNĐ/h`) và tách riêng dòng quỹ dự phòng `15%` tổng `E`. | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng 1.1, Mục 4); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.2, 3.2); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 1.1) | **Cần bổ sung** | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 4) yêu cầu [File 02](./02_bang_uoc_luong_pert_wbs.md) tổng hợp chi phí quy đổi giả định (`VNĐ`) và tách dòng dự phòng `15%` (`+51.48h`). Hiện [File 02](./02_bang_uoc_luong_pert_wbs.md) mới nêu tiền mặt `0 VNĐ` và dự phòng `+2σ = +18.46h`; [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 1.1) đã bổ sung mức `+51.48h` nhưng toàn bộ chưa có bảng quy đổi `VNĐ`. |

### 2.3. Nhóm 3 — Năng lực, Khả dụng và Cân bằng nguồn lực (`C08`–`C10`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Trạng thái | Minh chứng & Nhận xét chi tiết |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **C08** | Ma trận kỹ năng, `Skill Gap` & `SPOF` | Đánh giá năng lực đội theo nhóm kỹ năng WBS, nhận diện khoảng trống kỹ năng và điểm nghẽn đơn điểm kèm biện pháp giảm thiểu. | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục 2, Bảng 2.2); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 3.1–3.3) | **Đạt** | Đánh giá 8 kỹ năng (TB nhóm `3.53/5`, thấp nhất là `1.4.6` đạt `2.75/5`), chỉ rõ `SG01`–`SG04` và `SPOF-01`–`SPOF-04` kèm giải pháp `Pair Work` (`Sơn + Huy`, `Huy + Nga`, `Tiến Anh + Nga/Sơn`). |
| **C09** | Quỹ giờ khả dụng thực tế (`Available Hours`) | Giải trình minh bạch khấu trừ lịch học/thi trong `168h/tuần`, áp dụng `Focus Factor = 0.75` và thống nhất khung tuần giữa các tệp. | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng 3.1, 3.2); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.2); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 1.2) | **Đạt có lưu ý** | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) và [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) thống nhất khung **14 tuần** với `Focus Factor = 0.75` (`105.0h` cho Nga/Tiến Anh; `126.0h` cho Huy/Sơn; tổng `462.0h`). **Lưu ý:** [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.2, dòng 40) vẫn ghi khung tham chiếu cũ `10–12 tuần (320–480 giờ công)`, cần chỉnh lại thành `14 tuần (462.0 giờ công)`. |
| **C10** | Hiệu quả cân bằng tải nguồn lực | Sau điều chỉnh, `0` thành viên vượt `100%` ở từng Milestone hoặc toàn dự án; chênh lệch `Utilization` giữa các thành viên `≤ 20%`. | [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 1.3, 2, 5.1–5.4) | **Đạt có lưu ý** | Điều chỉnh thời lượng 6 Milestone sang `[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần, kéo sớm `1.5.1` về `M4` và điều chuyển 18 gói giúp xóa toàn bộ quá tải (`171.8%–310.0%` → `0/24` ô > `100%`); `Utilization (Tổng)` đạt `75.00%–86.26%`, chênh lệch giảm từ `70.43%` xuống **`11.26%`** (`≤ 20%`). **Lưu ý:** Vẫn có các ô cận biên `86%–100%` (`M2` Nga `97.8%`/Sơn `96.9%`, `M3` Tiến Anh `96.3%`/Sơn `96.9%`, `M4` `90.6%–93.1%`, `M6` Huy/Sơn `93.8%`) cần giám sát theo tuần đúng quy ước Mục 1.3. |

### 2.4. Nhóm 4 — Khả thi kỹ thuật, Ngân sách và Đồng bộ quản trị (`C11`–`C13`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Trạng thái | Minh chứng & Nhận xét chi tiết |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **C11** | Tính khả thi hạ tầng & dữ liệu NCKH | Phần cứng sẵn có đáp ứng demo cục bộ và thuật toán `< 5 giây` cho `200+` SV; dữ liệu giả lập độc lập `0%` PII thật (`OS1`). | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng 1.1: `1.2`, `1.3.4`); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 4) | **Đạt** | Đáp ứng trên 04 laptop cá nhân (`RAM 8–16 GB`), không thuê Cloud/GPU (`OS4`, `OS6`); bộ dữ liệu `1.5.1` tự sinh bằng script (`≥ 200` SV, `≥ 30` phòng, `≥ 2` khu), an toàn bảo mật dữ liệu. |
| **C12** | Tuân thủ ngân sách `0 VNĐ` & hạn mức công cụ | Chi phí tiền mặt thực chi `= 0 VNĐ`; có phương án dự phòng khi chạm quota Agent-first IDE miễn phí. | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng 1.1: `1.3.1`, `1.4.1`); [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục 1.2, 4.2); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 4) | **Đạt** | Tiền mặt thực chi `0 VNĐ`; có phương án luân phiên 04 tài khoản sinh viên, giữ ngữ cảnh gọn theo từng mô-đun và tự lập trình các CRUD nhỏ khi chạm hạn mức. |
| **C13** | Đồng bộ RACI, GitHub Projects & Change Request | Phân công `R` sau cân bằng và cấu trúc Milestone mới được cập nhật đồng bộ sang ma trận RACI và GitHub Projects (Task 02). | [04_raci](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) (Mục 1–2); [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục 5.2, 6) | **Chờ đồng bộ** | [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) thay đổi `R` tại 18 gói WBS (và dời `1.5.1` sang `M4`), nhưng [04_raci](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) hiện vẫn giữ phân công gốc và cần đồng bộ lên 06 Milestones / 31 Issues trên GitHub Projects. |

---

## 3. Đối chiếu thông số cốt lõi và Danh sách hành động khắc phục

### 3.1. Bảng đối chiếu nhanh thông số thống nhất giữa các tệp (`01`–`03`)

| Thông số đối chiếu | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) | [File 02](./02_bang_uoc_luong_pert_wbs.md) | [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) | Trạng thái khớp |
| :--- | :---: | :---: | :---: | :--- |
| Số gói công việc WBS Cấp 3 | `31` gói | `31` gói (`30` cốt lõi) | `31` gói (`30` cốt lõi) | **Khớp 100%** |
| Khung thời gian & Quỹ khả dụng (`Focus Factor = 0.75`) | `14` tuần (`462.0h`) | `10–12` tuần (`320–480h`) | `14` tuần (`462.0h`) | **Cần sửa dòng 40 File 02** (`ACT-02`) |
| Tổng công sức trực tiếp (`E`) & `A/C Overhead` | Tham chiếu File 02 | `343.17h` + `34.32h` (`377.49h`) | `343.17h` + `34.32h` (`377.49h`) | **Khớp 100%** |
| Quỹ dự phòng rủi ro tham chiếu | `15%` tổng `E` | `+2σ = +18.46h` (`5.38%`) | `+18.46h` (`2σ`) & `+51.48h` (`15%`) | **Cần đồng bộ thêm ở File 02** (`ACT-01`) |
| Chi phí thực chi / Chi phí quy đổi giả định (`VNĐ`) | `0 VNĐ` / Đơn giá `120k–100k–90k` | `0 VNĐ` / Chưa có bảng `VNĐ` | `0 VNĐ` / Tham chiếu File 01–02 | **Cần bổ sung bảng `VNĐ`** (`ACT-01`) |
| Chênh lệch `Utilization` sau cân bằng tải | Đầu vào `105h`/`126h` | Đầu vào `R` theo RACI gốc | `11.26%` (`75.00%–86.26%`) | **Khớp 100%** |

### 3.2. Thống kê kết quả và Hành động khắc phục (`Action Items`)

- **Kết quả kiểm tra 13 tiêu chí:** **9/13 Đạt** (`C01`, `C02`, `C03`, `C04`, `C05`, `C06`, `C08`, `C11`, `C12`) | **2/13 Đạt có lưu ý** (`C09`, `C10`) | **2/13 Cần bổ sung / Chờ đồng bộ** (`C07`, `C13`).

| Mã hành động | Tiêu chí | Nội dung cần chỉnh sửa / đồng bộ | Phụ trách | Trạng thái |
| :---: | :---: | :--- | :--- | :---: |
| **ACT-01** | `C07` | Bổ sung bảng chi phí nhân công quy đổi giả định (`VNĐ` theo đơn giá `120k`/`100k`/`90k`) và tách riêng dòng quỹ dự phòng `15%` tổng `E` (`+51.48h`) vào [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md). | Dương Thế Sơn | Chờ thực hiện |
| **ACT-02** | `C09` | Cập nhật giả định tại Mục 1.2 (dòng 40) của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) từ `10–12 tuần (320–480 giờ công)` thành `14 tuần (462.0 giờ công)` để đồng nhất với File `01` và File `03`. | Dương Thế Sơn | Chờ thực hiện |
| **ACT-03** | `C13` | Cập nhật cột `R` của 18 gói WBS điều chỉnh (Mục 5.2 [File 03](./03_danh_gia_va_can_bang_nguon_luc.md)) vào [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và đồng bộ `Estimate` / `Assignees` / `Milestones` lên GitHub Projects (Task 02). | Vũ Thị Nga, Phạm Tiến Anh | Chờ thực hiện |
| **ACT-04** | `C10` | Theo dõi sát theo tuần các ô Milestone cận biên (`86%–97.8%`) ở `M2`, `M3`, `M4`, `M6`; giữ phương án dự phòng kích hoạt Change Request tạm hoãn gói `1.4.12` (`Could Have`, `13.00h`) khi lịch thi cuối kỳ căng thẳng. | Vũ Thị Nga, Phạm Tiến Anh | Theo dõi định kỳ |

---

## 4. Kết luận rà soát và xác nhận bàn giao

1. **Đánh giá tổng thể:** Bộ tài liệu Task 03 (`01`–`03`) bảo đảm tính đầy đủ theo 31 gói WBS, các phép tính PERT (`E = 343.17h`, `σ = 9.23h`) và bài toán cân bằng tải (`0/24` ô Milestone quá tải, chênh lệch `Utilization` giảm từ `70.43%` xuống `11.26%`) chính xác và khớp hoàn toàn giữa các bảng số liệu.
2. **Điều kiện hoàn tất Task 03:** Sau khi hoàn thành 03 hành động đồng bộ (`ACT-01`, `ACT-02`, `ACT-03`), toàn bộ **13/13 tiêu chí** đạt trạng thái **Đạt** để chốt hồ sơ trên nhánh `nhom11-66httt1` và chuyển sang giai đoạn thực thi chi tiết.

- **Người kiểm tra (QA):** Phạm Tiến Anh — MSSV: `2451160747`
- **Xác nhận điều phối (PM):** Vũ Thị Nga — MSSV: `2451160814`
