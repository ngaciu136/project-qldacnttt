# 04. Checklist Kiểm Tra Chất Lượng Ước Lượng Nguồn Lực (`C01`–`C15`)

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
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [Bảng ước lượng PERT theo WBS (02_bang_uoc_luong_pert_wbs.md)](./02_bang_uoc_luong_pert_wbs.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](./03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.1`

---

## 1. Mục tiêu kiểm tra và quy ước đánh giá

Tài liệu này thực hiện tự kiểm tra (**Self-Audit**) đủ **15 tiêu chí (`C01`–`C15`)** theo quy chuẩn **Nhiệm vụ 03 (Task 03)** trên toàn bộ hồ sơ `01`–`03`, bộ hồ sơ phạm vi Task 01, bảng ánh xạ GitHub Issues Task 02 và lịch sử Git nhánh `nhom11-66httt1`:

- `[x]` **Đạt:** Đáp ứng đầy đủ yêu cầu của tiêu chí và khớp số liệu `100%` giữa các tài liệu liên quan, kèm minh chứng đối chiếu cụ thể.
- `[ ]` **Chờ hoàn tất / Đang đồng bộ:** Tài liệu hoặc dữ liệu thiết kế đã sẵn sàng, đang chờ hoàn tất thao tác cập nhật trên giao diện web ngoài Git trước khi chốt cuối cùng.

---

## 2. Checklist tự kiểm tra 15 tiêu chí (`C01`–`C15`)

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng (`C01`–`C04`)

- [x] **C01.** *100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).*
  - **Minh chứng / Vị trí đối chiếu:** Đủ **31/31** gói WBS Cấp 3 (`1.1.1`–`1.6.3`) trong [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) khớp **1-1** với 31 GitHub Issues (`#1`–`#25`, `#27`–`#32`) trong [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) và bảng PERT tại [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `2.1`–`2.6`, cột `Mã WBS (#Issue)`).
- [x] **C02.** *Đã tính đủ các công việc ẩn thường bị bỏ quên: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.*
  - **Minh chứng / Vị trí đối chiếu:** Đã đối chiếu chi tiết cả **06 hạng mục ẩn** tại **Mục `2.7`** của [File 02](./02_bang_uoc_luong_pert_wbs.md):
    1. *Họp định kỳ & họp xử lý rủi ro:* `16.00h` trong `A/C Overhead` (`34.32h`) ở [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `3.3`) và [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `1.1`).
    2. *Thu thập, làm sạch & gán nhãn dữ liệu:* gói `1.5.1` (`#21`, `11.33h`) — thu thập quy chế tham chiếu, sinh ≥ 200 SV giả lập, làm sạch dữ liệu & gán nhãn đối tượng ưu tiên/thói quen sinh hoạt (không train LLM theo `OS6`).
    3. *Tích hợp các thành phần (Integration):* ~`16h` ghép nối API–UI–DB nội bộ trong `1.4`, `14.67h` tích hợp toàn hệ thống ở `1.5.2` (`#22`) và `8.50h` tích hợp môi trường demo ở `1.6.1` (`#27`).
    4. *Kiểm thử, sửa lỗi (Bug Fixing) & chỉnh sửa tài liệu:* gói `1.5.2` (`14.67h`), `1.5.3` (`12.33h`) và `1.5.4` (`#24`, `17.00h`, bao gồm cả cập nhật đồng bộ tài liệu SRS/ERD/API).
    5. *Viết báo cáo NCKH:* gói `1.6.2` (`#28`, `18.33h`, `D07`) và `1.5.5` (`#25`, `12.33h`, `D02`).
    6. *Chuẩn bị slide & kịch bản bảo vệ:* gói `1.6.3` (`#29`, `12.33h`, `D08`).
- [x] **C03.** *Tuyệt đối không đưa hạng mục thuộc danh sách Out-of-Scope (Task 01) vào bảng ước lượng.*
  - **Minh chứng / Vị trí đối chiếu:** Đã rà soát toàn bộ 31 gói ở [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `2`) đối chiếu với `OS1`–`OS6` trong [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) (Mục `3`): `0` hạng mục Out-of-Scope; gói tùy chọn `1.4.12` (*Could Have*, `#1`) được tách riêng trạng thái `Backlog` và tách dòng thống kê `30` gói cốt lõi (`330.17h`) vs `31` gói Full Scope (`343.17h`).
- [x] **C04.** *Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.*
  - **Minh chứng / Vị trí đối chiếu:** [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục `1`, Bảng `1.1`) phân rã đủ 04 nhóm RBS (`1.1` Nhân lực `person-hours`, `1.2` 04 laptop cá nhân / `0` Cloud GPU, `1.3` Agent-first IDE gói miễn phí/SV + stack mở + bộ dữ liệu giả lập `5–20 MB`, `1.4` Ngân sách thực chi `0 VNĐ` + dự phòng `15%`) và tổng hợp chi phí quy đổi giả định (`VNĐ`) tại [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `4.2` & `4.3`).

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu (`C05`–`C08`)

- [x] **C05.** *Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.*
  - **Minh chứng / Vị trí đối chiếu:** Kiểm toán `31/31` dòng trong [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `2.1`–`2.6` và Mục `3.1`) đều thỏa `O <= M <= P`, tổng cộng `O = 224h`, `M = 330h`, `P = 515h`, `E_tổng = 343.17h` (`42.90` ngày công `8h`), `Σσ² = 85.25`, `σ_tổng = √85.25 = 9.23h`.
- [x] **C06.** *Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.*
  - **Minh chứng / Vị trí đối chiếu:** Đã gắn ký hiệu cảnh báo `⚠️` trực tiếp tại bảng PERT ([File 02](./02_bang_uoc_luong_pert_wbs.md), Mục `2`) và xếp hạng Top 7 gói có phương sai `σ²` cao nhất tại Mục `5.1` (`1.4.6` `#15` `σ²=9.00`; `1.5.4` `#24` `σ²=9.00`; `1.4.12` `#1` `σ²=5.44`; `1.6.2` `#28` `σ²=5.44`; `1.1.4` `#2`, `1.3.1` `#7`, `1.5.2` `#22` `σ²=4.00`) kèm biện pháp kiểm soát.
- [x] **C07.** *Có cột hoặc mục giải trình Cơ sở ước lượng (Basis of Estimates) rõ ràng (không điền số tròn cảm tính thiếu căn cứ).*
  - **Minh chứng / Vị trí đối chiếu:** 100% các dòng `1.1.1`–`1.6.3` trong [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `2`) có cột **`Căn cứ ước lượng & rủi ro chính`** nêu rõ đầu ra (số vai trò, số khu/phòng/hồ sơ SV, tiêu chí `< 5s`, số test case, quy chuẩn báo cáo/slide) và rủi ro kỹ thuật đi kèm.
- [x] **C08.** *Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản dự phòng rủi ro (10%–20%) được tách thành dòng riêng, không giấu đệm tùy tiện.*
  - **Minh chứng / Vị trí đối chiếu:** Áp dụng đồng nhất `Focus Factor = 0.75` tại [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục `3.1`–`3.2`), [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `1.2`) và [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `1.2`). Khoản **Quỹ dự phòng rủi ro `15%` tổng `E`** (`+51.48 giờ công` / `5.673.780 VNĐ` quy đổi giả định) được tách thành dòng riêng tại Mục `3.2`, `3.3` và `4.3` của [File 02](./02_bang_uoc_luong_pert_wbs.md) và Mục `1.1` của [File 03](./03_danh_gia_va_can_bang_nguon_luc.md).

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực (`C09`–`C12`)

- [x] **C09.** *Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.*
  - **Minh chứng / Vị trí đối chiếu:** [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Bảng `3.1`, `3.2`) khấu trừ từ `168h/tuần` xuống `10h/tuần` (Nga, Tiến Anh) và `12h/tuần` (Huy, Sơn), thống nhất khung **14 tuần (`462.0h`)** xuyên suốt cả [File 01](./01_co_cau_va_nang_luc_nguon_luc.md), [File 02](./02_bang_uoc_luong_pert_wbs.md) (Mục `1.2`, `3.3`) và [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `1.2`).
- [x] **C10.** *Sau khi cân bằng tải, không có thành viên nào bị quá tải (`Utilization > 100%`) và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).*
  - **Minh chứng / Vị trí đối chiếu:** [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `5.1`–`5.4`) sau khi tái cấu trúc 6 Milestone thành `[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần, kéo sớm `#21` (`1.5.1`) sang `M4` và điều chỉnh 18 gói WBS: `0/24` ô Milestone `> 100%`, `0/4` thành viên quá tải (`75.00%`–`86.26%`), chênh lệch tải toàn đội giảm từ `70.43%` xuống **`11.26%`** (`≤ 20%`). *(Lưu ý giám sát tuần với các ô cận biên `86%–97.8%` bằng phương án dự phòng Change Request `1.4.12`.)*
- [x] **C11.** *Đã hoàn thành Skill Matrix, chỉ rõ các Skill Gap và Single Point of Failure, kèm phương án đào tạo/dự phòng cụ thể.*
  - **Minh chứng / Vị trí đối chiếu:** Ma trận kỹ năng 8 nhóm kỹ năng cốt lõi (thang 1–5, TB `3.53/5`) tại [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) (Mục `2.2`); phân tích `SG01`–`SG04` và `SPOF-01`–`SPOF-04` kèm giải pháp `Pair Work` (`Sơn + Huy` ở `1.4.6`, `Huy + Nga` ở `1.3.1`, `Tiến Anh + Nga/Sơn` ở `1.5.2`–`1.5.3`) tại [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `3.1`–`3.3`).
- [x] **C12.** *Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.*
  - **Minh chứng / Vị trí đối chiếu:** [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `4`) đánh giá đầy đủ 3 trụ cột (dữ liệu giả lập tự sinh `0%` PII thật + file seed dự phòng; 04 laptop `8–16 GB RAM` + phương án `SQLite/Docker` nhẹ; ngân sách tiền mặt `0 VNĐ` + phương án luân phiên 04 tài khoản IDE sinh viên và giữ context gọn khi chạm quota).

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git (`C13`–`C15`)

- [ ] **C13.** *Trường `Estimate` và `Start Date`/`Target Date` trên GitHub Projects (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.*
  - **Minh chứng / Vị trí đối chiếu:** Đã lập đầy đủ kế hoạch đối chiếu 31 Issues (`#1`–`#25`, `#27`–`#32`), 06 Milestones (`[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần), kéo sớm `#21` (`1.5.1`) sang `M4` và danh sách `Assignees` `Pair Work` tại [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) (Mục `6`) và [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) (Mục `5`). **Cần thực hiện trên web (`ACT-03`):** Nhóm trưởng và QA nhập trực tiếp trường `Estimate`, `Start Date`/`Target Date` và `Assignees` sau cân bằng lên bảng `https://github.com/users/ngaciu136/projects/10` (và đồng bộ cột `R` trong [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)) trước khi đánh dấu `[x]`.
- [x] **C14.** *100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất 01 commit mang mã `[task03]` từ tài khoản GitHub cá nhân.*
  - **Minh chứng / Vị trí đối chiếu:** Kiểm chứng `git log` trên nhánh `nhom11-66httt1` ghi nhận đủ **4/4 thành viên** đều có commit `[task03]` từ tài khoản cá nhân: Vũ Thị Nga (`cb166fc`, `21669ec`), Dương Thế Sơn (`c9581f0`), Nguyễn Thạc Gia Huy (`31e8e32`, `15cf4c1`) và Phạm Tiến Anh (`32fde72`).
- [x] **C15.** *Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).*
  - **Minh chứng / Vị trí đối chiếu:** Kiểm chứng `git diff --name-status main...HEAD` xác nhận 100% tệp thay đổi nằm trong `nhom11-66httt1/`, nhánh `main` giữ nguyên tại `c295a41`, không có tệp tạm/tệp nén/thư viện rác trong lịch sử commit.

---

## 3. Đối chiếu thông số cốt lõi và Hành động khắc phục (`Action Items`)

### 3.1. Bảng đối chiếu thống nhất số liệu giữa các tệp (`01`–`03`)

| Thông số đối chiếu | [File 01](./01_co_cau_va_nang_luc_nguon_luc.md) | [File 02](./02_bang_uoc_luong_pert_wbs.md) | [File 03](./03_danh_gia_va_can_bang_nguon_luc.md) | Trạng thái khớp |
| :--- | :---: | :---: | :---: | :--- |
| Số gói công việc WBS Cấp 3 & Issues | `31` gói | `31` gói (`#1`–`#25`, `#27`–`#32`) | `31` gói (`30` cốt lõi) | **Khớp 100%** |
| Bao phủ 06 nhóm công việc ẩn (`C02`) | Nền tảng `14 tuần` & rủi ro | Đủ `6/6` mục (Mục `2.7`, `3.3`) | `A/C Overhead` họp & rủi ro (`16.00h`) | **Khớp 100%** |
| Khung thời gian & Quỹ khả dụng (`Focus Factor = 0.75`) | `14` tuần (`462.0h`) | `14` tuần (`462.0h`) | `14` tuần (`462.0h`) | **Khớp 100%** |
| Tổng công sức trực tiếp (`E`) & `A/C Overhead` | Tham chiếu File 02 | `343.17h` + `34.32h` (`377.49h`) | `343.17h` + `34.32h` (`377.49h`) | **Khớp 100%** |
| Quỹ dự phòng rủi ro (`Contingency Reserve`) | `15%` tổng `E` | `+2σ = +18.46h` & **`15% = +51.48h`** | `+18.46h` (`2σ`) & **`+51.48h` (`15%`)** | **Khớp 100%** |
| Chi phí thực chi / Dự toán quy đổi giả định (`VNĐ`) | `0 VNĐ` / `120k–100k–90k` | `0 VNĐ` / **`43.498.980 VNĐ`** *(Mục `4.3`)* | `0 VNĐ` / Tham chiếu `01`–`02` | **Khớp 100%** |
| Chênh lệch `Utilization` sau cân bằng tải | Đầu vào `105h`/`126h` | Đầu vào `R` gốc & Overhead | `11.26%` (`75.00%–86.26%`, `0` quá tải) | **Khớp 100%** |

### 3.2. Trạng thái các hành động khắc phục (`ACT-01`–`ACT-04`)

| Mã hành động | Tiêu chí | Nội dung chỉnh sửa / đồng bộ | Phụ trách | Trạng thái |
| :---: | :---: | :--- | :--- | :---: |
| **ACT-01** | `C07`, `C08` | Bổ sung bảng dự toán chi phí nhân công quy đổi giả định (`VNĐ`), tách riêng dòng dự phòng `15%` (`+51.48h` / `5.673.780 VNĐ`) và làm rõ 06 công việc ẩn (`C02`) trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md). | Dương Thế Sơn / Nhóm 11 | **Đã hoàn thành** |
| **ACT-02** | `C09` | Cập nhật giả định tại Mục 1.2 & 3.3 của [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) từ `10–12 tuần (320–480h)` thành **`14 tuần (462.00h)`** đồng bộ với File `01` và File `03`. | Dương Thế Sơn / Nhóm 11 | **Đã hoàn thành** |
| **ACT-03** | `C13` | Cập nhật trực tiếp `Estimate`, `Start Date`/`Target Date`, `06 Milestones` và `Assignees` (`Pair Work` + kéo sớm `#21`) lên web GitHub Projects (`projects/10`), đồng thời đồng bộ cột `R` tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md). | Vũ Thị Nga, Phạm Tiến Anh | **Chờ thao tác web GitHub** |
| **ACT-04** | `C10` | Theo dõi sát theo tuần các ô Milestone cận biên (`86%–97.8%`) ở `M2`, `M3`, `M4`, `M6`; giữ phương án Change Request tạm hoãn `#1` (`1.4.12` — `13.00h`) nếu lịch thi cuối kỳ căng thẳng. | Vũ Thị Nga, Phạm Tiến Anh | **Theo dõi định kỳ** |

---

## 4. Kết luận rà soát và xác nhận bàn giao

1. **Đánh giá tổng thể:** Sau đợt hiệu chỉnh đồng bộ, toàn bộ hồ sơ Task 03 đạt **`14/15` tiêu chí Đạt** (`C01`–`C12`, `C14`–`C15`); còn duy nhất **`C13`** (`ACT-03`) đang ở trạng thái chờ cập nhật trường `Estimate`/`Dates`/`Milestones` trên giao diện web **GitHub Projects** (`projects/10`) để tích `[x]` hoàn tất `15/15`.
2. **Sự nhất quán giữa 03 giai đoạn:** Cây WBS 31 gói (`Task 01`), 31 GitHub Issues (`Task 02`) và 31 dòng PERT + đánh giá cân bằng tải 14 tuần (`Task 03`) đã khớp 100% về mã gói, mã `#Issue`, tổng giờ công (`343.17h` + `34.32h` Overhead + `51.48h` dự phòng `15%`) và trần quỹ khả dụng (`462.00h`).

- **Người kiểm tra (QA):** Phạm Tiến Anh — MSSV: `2451160747`
- **Xác nhận điều phối (PM):** Vũ Thị Nga — MSSV: `2451160814`
