# 04. Checklist Kiểm Tra Chất Lượng Lịch Biểu Và Đường Găng (`S01`–`S14`)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Phạm Tiến Anh — MSSV: `2451160747` — Vai trò: `Thành viên (QA / Quản lý rủi ro)` (`@tienanhpham60-jpg`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Ngày bắt đầu dự án (Ngày 0):** `05/12/2026`
- **Hạn chót mục tiêu (`T_mục tiêu`):** `12/03/2027` (**Tổng số ngày lịch: `98` ngày — `14` tuần**)
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md)
  - [Bảng ước lượng PERT theo WBS (02_bang_uoc_luong_pert_wbs.md)](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
  - [Quan hệ phụ thuộc và quy đổi thời lượng (01_quan_he_phu_thuoc_va_thoi_luong.md)](./01_quan_he_phu_thuoc_va_thoi_luong.md)
  - [Mạng công việc và đường găng CPM (02_mang_cong_viec_va_duong_gang_cpm.md)](./02_mang_cong_viec_va_duong_gang_cpm.md)
  - [Biểu đồ Gantt, Schedule Baseline và đồng bộ GitHub Roadmap (03_bieu_do_gantt_va_toi_uu_tien_do.md)](./03_bieu_do_gantt_va_toi_uu_tien_do.md)
- **Phiên bản:** `1.1` *(Đã rà soát lại sau khi nhóm đồng bộ `File 02`, `File 03` và ảnh `roadmap_baseline.png`)*

---

## 1. Mục tiêu kiểm tra và quy ước đánh giá

Tài liệu này thực hiện kiểm tra chéo (QA Audit) toàn bộ hồ sơ **Nhiệm vụ 04 (Task 04)** gồm 3 tệp `01`–`03` nhằm xác minh tính chính xác của bài toán quy đổi thời lượng (`Effort → Duration`), mạng công việc PDM, thuật toán đường găng CPM, biểu đồ Gantt tối ưu tiến độ và tính đồng bộ với **Task 01 – Task 03** trên nhánh `nhom11-66httt1`:

- **`[x]` Đạt:** Đáp ứng đầy đủ tiêu chí và khớp số liệu `100%` giữa các tài liệu liên quan.
- **`[ ]` Cần bổ sung / Chờ đồng bộ:** Còn sai lệch số liệu giữa các tệp hoặc thiếu minh chứng thực tế, cần xử lý trước khi chốt Schedule Baseline cuối cùng của Task 04.

---

## 2. Bảng kiểm tra chất lượng lịch biểu và đường găng (`S01`–`S14`)

### 2.1. Nhóm A — Quy đổi thời lượng và mạng phụ thuộc PDM (`S01`–`S04`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Kết quả | Minh chứng & Nhận xét QA |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **S01** | Quy đổi `Effort → Duration` cho 31 gói WBS | `100%` gói WBS Cấp 3 quy đổi từ `E` sang số nguyên ngày lịch `D = ⌈(E / Σ(h/w)) × 7⌉` theo `Focus Factor = 0,75`, không chia cảm tính cho `8 giờ/ngày`. | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md) (Mục `1.2`, `1.3`) | `[x]` **Đạt** | Kiểm toán `31/31` dòng (`1.1.1`–`1.6.3`) khớp `100%` với `7,5 h/tuần` (Nga, Tiến Anh) và `9,0 h/tuần` (Huy, Sơn), ví dụ `1.4.6`: `E = 21,00h` → `D = 9` ngày. |
| **S02** | Khung lịch `14` tuần và tuần thi/bận | Khai báo rõ mốc ngày 0 (`05/12/2026`), hạn `98` ngày (`12/03/2027`) và đánh dấu tác động của các tuần cao điểm/tuần thi. | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md) (Mục `1.1`, `1.3`) | `[x]` **Đạt** | Phân định rõ 05 giai đoạn tuần (`M1`–`M6`) và cột `Trùng thi?` cho toàn bộ `31` gói (`M4`–`M6` có đánh dấu tuần thi). |
| **S03** | Bảng phụ thuộc PDM và tính hợp lệ DAG | Đủ `31` gói, giải trình lý do kỹ thuật từng dòng; đồ thị có hướng không chu trình (`DAG`), không có nút mồ côi. | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md) (Mục `2.2`, `2.3`) | `[x]` **Đạt** | Gồm `31` nút, `49` cung `FS` (`Lag = 0`); kiểm tra Topological Sort duyệt đủ `31/31` gói (`0` vòng lặp, `2` nút đầu `1.1.1`, `1.1.2` và `1` nút cuối `1.6.3`). |
| **S04** | Sơ đồ mạng PDM trực quan | Sơ đồ mạng khớp `100%` bảng tiền nhiệm và tô nổi bật đúng các gói nằm trên đường găng. | [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md) (Mục `2`) | `[x]` **Đạt** | 03 sơ đồ `mermaid flowchart TD` nối tiếp nhau thể hiện đủ `49/49` cạnh của File `01` và tô đỏ (`classDef gang`) đúng `17` gói đường găng. |

### 2.2. Nhóm B — Tính toán đường găng CPM cơ sở (`S05`–`S06`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Kết quả | Minh chứng & Nhận xét QA |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **S05** | Phép tính tiến/lùi CPM (`ES`, `EF`, `LS`, `LF`, `TF`) | Tính chính xác `100%` tất cả chỉ số cho `31/31` gói dựa trên `D` nguyên ngày và mạng PDM chuẩn. | [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md) (Mục `3`, `4`) | `[x]` **Đạt** | Kiểm toán độc lập `31/31` dòng trong Bảng `4` khớp tuyệt đối `0` sai số ở mọi cột `D`, `ES`, `EF`, `LS`, `LF`, `TF`. |
| **S06** | Xác định đường găng cơ sở, nhánh cận găng và `PERT–CPM` | Liệt kê đúng toàn bộ gói `TF = 0`, nhánh cận găng (`TF` nhỏ), mức vượt hạn và xác suất kịp hạn theo $Z$-score. | [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md) (Mục `5`, `6`, `7`) | `[x]` **Đạt** | Xác định chính xác `17` gói găng (`116` ngày, chậm `18` ngày so với `98` ngày), `02` nhánh cận găng (`1.1.2` `TF = 1`, `1.3.1` `TF = 2`) và tính chuẩn `PERT–CPM` ($\sigma_{CP} = 3,8794$ ngày, $Z = -4,6399$, $P \approx 0,0001743\%$). |

### 2.3. Nhóm C — Tối ưu tiến độ, biểu đồ Gantt và tính nhất quán (`S07`–`S10`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Kết quả | Minh chứng & Nhận xét QA |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **S07** | Giả lập trễ, so sánh `FT vs Crashing` và cân bằng lịch | Có kịch bản giả lập gói găng $\sigma$ lớn nhất trễ `7` ngày, bảng so sánh `Fast-Tracking vs Crashing` và xử lý trùng lịch cá nhân. | [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục `2.1`–`2.4`) | `[x]` **Đạt** | Đã phân tích `1.4.6` trễ 7 ngày (`105` ngày, $Z = -1,9705$, $P \approx 2,44\%$), chọn `Fast-Tracking` làm Baseline (`0 VNĐ`) kèm `Crashing` dự phòng và dời lịch trong vùng `TF` cho Nga, Sơn, Tiến Anh, Huy. |
| **S08** | Lịch cơ sở cuối cùng đạt `≤ 98` ngày trên `D` chuẩn | Sau khi áp dụng nén tiến độ trên đúng `D` nguyên ngày của File `01`–`02`, tổng thời lượng đạt **`≤ 98` ngày** (`≤ 12/03/2027`). | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md), [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md), [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục `2.3`, `2.5`) | `[x]` **Đạt** | Áp dụng đồng thời `FT-01` (`-6d`), `FT-02` (`-8d`) và bổ sung **`FT-03`** (`1.5.5 → 1.6.2` gối đầu `SS + 2`, `-4d`) đưa tổng thời lượng từ `116` ngày về đúng **`98` ngày** (`12/03/2027`, `16` gói găng, $Z = 0,0000$, kèm `Crashing` dự phòng). |
| **S09** | Biểu đồ Gantt đủ 31 gói và giữ `Could Have` ngoài đường găng | Gantt chia đủ 06 Milestone `M1`–`M6`, gắn `crit` cho gói `TF = 0`, giữ `1.4.12` (`Backlog`) không chạm đường găng. | [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục `1.2`, `3`) | `[x]` **Đạt** | Đủ `31/31` gói theo 06 section `M1`–`M6` ở cả Gantt cơ sở (`116` ngày) và Schedule Baseline (`98` ngày), gắn `crit` cho đường găng và giữ `1.4.12` (`#1`) ngoài đường găng. |
| **S10** | Tính nhất quán đơn vị `D` và đường găng giữa `01`–`03` | Cả 03 tệp `01`, `02`, `03` thống nhất hoàn toàn về giá trị `D` nguyên ngày, tổng ngày cơ sở và bảng ánh xạ Issue. | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md), [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md), [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) | `[x]` **Đạt** | Cả `03` tệp đã thống nhất 100% số nguyên ngày `D` (`116` ngày cơ sở); Bảng `4.1` của File `03` (`31/31` dòng) khớp tuyệt đối `Start → Target = D` ngày. *(Lưu ý: cần bổ sung quan hệ `SS + 2` của `FT-03` vào PDM ở File `01`/`02` nếu chốt dùng lâu dài.)* |

### 2.4. Nhóm D — Đồng bộ GitHub Projects Roadmap và kỷ luật Git (`S11`–`S14`)

| Mã | Hạng mục kiểm tra | Tiêu chí đạt chuẩn | Tài liệu & Mục đối chiếu | Kết quả | Minh chứng & Nhận xét QA |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **S11** | Đồng bộ `Start/Target Date`, `critical-path` lên GitHub Projects & Task 02 | Cập nhật `Start date`, `Target date`, nhãn `critical-path` (`#B60205`) cho `31/31` Issues và `Due Date` mới cho `06` Milestones trên `projects/10` và tài liệu Task 02. | [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục `4.1`, `4.2`); [Task 02 File 02](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) | `[ ]` **Chờ đồng bộ** | Bảng Roadmap trên web `projects/10` đã cập nhật (thể hiện qua ảnh `roadmap_baseline.png`), nhưng tệp [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) trong repo vẫn đang giữ cột ngày theo Milestone Task 03, cần đồng bộ theo Bảng `4.1`–`4.2` của File `03` (`ACT-02`). |
| **S12** | Ảnh chụp minh chứng GitHub Projects Roadmap | Lưu đầy đủ ảnh chụp toàn cảnh Roadmap (hiển thị thanh tiến độ, Milestones và nhãn `critical-path`) theo đúng đường dẫn quy định. | [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) (Mục `4.3`, `4.4`); [roadmap_baseline.png](./images/roadmap_baseline.png) | `[x]` **Đạt** | Đã lưu tệp ảnh tại `nhom11-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/images/roadmap_baseline.png` (`162ac41`) và nhúng minh chứng vào Mục `4.4` của File `03` (`b9fbaa2`). |
| **S13** | Đóng góp commit `[task04]` từ `4/4` thành viên | `100%` thành viên trong `danhsachnhom.md` tham gia thực hiện và có commit `[task04]` từ tài khoản GitHub cá nhân trên nhánh `nhom11-66httt1`. | Lịch sử `git log` nhánh `nhom11-66httt1` | `[x]` **Đạt** | Ghi nhận đủ `4/4` thành viên: Vũ Thị Nga (`db9d0b0`, `425cd04`, `968ac1a`, `162ac41`, `b9fbaa2`), Dương Thế Sơn (`af89cc0`, `8afb832`, `82e3a99`), Nguyễn Thạc Gia Huy (`e05ab29`) và Phạm Tiến Anh (`4099c22` và commit cập nhật `v1.1` này). |
| **S14** | Tuân thủ quy chuẩn nhánh và bảo vệ tệp gốc | Không commit vào `main`, không sửa tệp ngoài `nhom11-66httt1/`, không đưa tệp rác lên kho lưu trữ. | `git status`, `git diff main...HEAD` | `[x]` **Đạt** | `100%` tệp thay đổi nằm trong `nhom11-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`, không phát sinh tệp tạm hoặc xung đột nhánh `main`. |

> **Kết luận kiểm chứng tổng thể:** Đã đạt **`13/14` tiêu chí** (`S01`–`S10`, `S12`–`S14`), chỉ còn **`1/14` tiêu chí** (`S11`) chờ đồng bộ lại bảng ngày trong tệp văn bản Task 02 (`ACT-02`).

---

## 3. Đối chiếu thông số cốt lõi và hành động khắc phục

### 3.1. Bảng đối chiếu nhanh giữa `File 01`, `File 02` và `File 03`

| Thông số kiểm chứng | [File 01](./01_quan_he_phu_thuoc_va_thoi_luong.md) | [File 02](./02_mang_cong_viec_va_duong_gang_cpm.md) | [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) | Trạng thái khớp |
| :--- | :---: | :---: | :---: | :--- |
| Số gói WBS và số cung phụ thuộc (`FS`) | `31` gói / `49` cung | `31` gói / `49` cung | `31` gói *(thêm `FT-01..03` khi nén)* | **Khớp 100%** |
| Quy ước đơn vị thời lượng (`D`) | Số nguyên ngày `⌈7E/H⌉` | Số nguyên ngày `⌈7E/H⌉` | Số nguyên ngày `⌈7E/H⌉` | **Khớp 100%** |
| Tổng độ dài đường găng cơ sở (trước nén) | Đầu vào `D` nguyên ngày | **`116` ngày** (`17` gói găng) | **`116` ngày** (`17` gói găng) | **Khớp 100%** |
| Thời lượng sau nén (`FT-01 + FT-02 + FT-03`) | — | Phân tích `PERT–CPM` (`116d`) | **`98` ngày** (`16` gói găng, $Z = 0$) | **Đạt ≤ 98 ngày** |
| Ảnh minh chứng Roadmap và đồng bộ Issue | — | — | Đã nhúng `images/roadmap_baseline.png` | **Còn cập nhật file Task 02** (`ACT-02`) |

### 3.2. Danh sách hành động khắc phục (`ACT-01`–`ACT-03`)

| Mã hành động | Tiêu chí | Nội dung cần khắc phục / đồng bộ | Người phụ trách | Trạng thái |
| :---: | :---: | :--- | :--- | :---: |
| **ACT-01** | `S08`, `S10` | Cập nhật lại [File 03](./03_bieu_do_gantt_va_toi_uu_tien_do.md) theo đúng cột `D` số nguyên ngày (`116` ngày cơ sở) của File `01` và File `02`; bổ sung `FT-03` (`SS + 2`) đưa tổng thời lượng về **`98` ngày (`12/03/2027`)** kèm giả lập trễ 7 ngày và so sánh `FT vs Crashing`. | Vũ Thị Nga, Dương Thế Sơn | **Đã hoàn thành** |
| **ACT-02** | `S11` | Cập nhật lại cột `Thời gian (Start → Target)` và `Due Date` mới của `06` Milestones trong tệp [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) cho khớp 100% với Bảng `4.1`–`4.2` của File `03` (và cập nhật `SS + 2` vào PDM File `01`/`02` nếu chốt lâu dài). | Vũ Thị Nga, Nguyễn Thạc Gia Huy | Chờ đồng bộ văn bản |
| **ACT-03** | `S12` | Chụp ảnh toàn cảnh bảng **GitHub Projects Roadmap** (`projects/10`), lưu tại `nhom11-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/images/roadmap_baseline.png` và nhúng vào File `03`. | Vũ Thị Nga | **Đã hoàn thành** |

---

## 4. Kết luận rà soát QA và xác nhận bàn giao

1. **Phần đã hoàn thiện đạt chuẩn:** Bộ hồ sơ Task 04 (`01`–`03`) đã đồng bộ hoàn toàn về đơn vị **số nguyên ngày lịch** (`116` ngày cơ sở → **`98` ngày Schedule Baseline**), hoàn thiện phân tích `PERT–CPM` ($Z$-score), kịch bản giả lập trễ `7` ngày (`1.4.6`), so sánh `Fast-Tracking vs Crashing` và ảnh minh chứng [roadmap_baseline.png](./images/roadmap_baseline.png), đạt **`13/14` tiêu chí**.
2. **Việc nhỏ còn lại:** Đồng bộ lại cột ngày trong [02_bang_anh_xa_wbs_issues.md](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md) theo Bảng `4.1`–`4.2` của File `03` (`ACT-02`) để đạt `14/14` tiêu chí đồng bộ văn bản.

- **Người kiểm tra (QA):** Phạm Tiến Anh — MSSV: `2451160747`
- **Xác nhận điều phối (PM):** Vũ Thị Nga — MSSV: `2451160814`