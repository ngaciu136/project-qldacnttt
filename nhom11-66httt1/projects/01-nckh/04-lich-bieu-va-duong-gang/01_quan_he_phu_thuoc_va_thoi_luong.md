# 01. Quan Hệ Phụ Thuộc Và Quy Đổi Thời Lượng (Effort → Duration & PDM)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Nguyễn Thạc Gia Huy — MSSV: `2451160791` — Vai trò: `Thành viên (BA / Dev)`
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
  - [Mạng công việc và đường găng CPM (02_mang_cong_viec_va_duong_gang_cpm.md)](./02_mang_cong_viec_va_duong_gang_cpm.md)
- **Phiên bản:** `1.0`

---

## 1. Bước 1 — Thiết lập quy ước lịch và quy đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận

Dự án triển khai trong **14 tuần (`98` ngày lịch)** từ `05/12/2026` (Ngày 0) đến `12/03/2027`, đồng bộ với cấu trúc 06 Milestone sau cân bằng tải `[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần tại [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md).

Theo [01_co_cau_va_nang_luc_nguon_luc.md](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), quỹ giờ rảnh đã khấu trừ lịch học chính khóa và tự học/ôn thi (`Focus Factor = 0.75`):
- **Vũ Thị Nga (PM) & Phạm Tiến Anh (QA / Risk):** `10 giờ rảnh/tuần × 0.75 = 7.5 giờ khả dụng thực tế/tuần`
- **Nguyễn Thạc Gia Huy (BA / Dev) & Dương Thế Sơn (BA / Dev):** `12 giờ rảnh/tuần × 0.75 = 9.0 giờ khả dụng thực tế/tuần`
- **Trung bình toàn nhóm:** `33.0 / 4 = 8.25 giờ khả dụng thực tế/tuần/thành viên`

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái lịch | Quỹ giờ khả dụng TB/tuần/TV | Ghi chú tác động |
| :--- | :---: | :---: | :---: | :--- |
| **Tuần 1 – Tuần 2** (`M1`) | `05/12/2026` – `18/12/2026` | Bình thường | `8.25 h/tuần` | Khởi động, lập kế hoạch, chốt quy tắc Agent-first IDE |
| **Tuần 3 – Tuần 5** (`M2`–`M3`) | `19/12/2026` – `08/01/2027` | Bình thường *(sát lịch thi giữa kỳ)* | `8.25 h/tuần` | Hoàn tất SRS, MoSCoW, ERD 3NF & RBAC; giữ biên an toàn |
| **Tuần 6 – Tuần 10** (`M4`) | `09/01/2027` – `12/02/2027` | Tuần cao điểm / Nghỉ lễ xen kẽ | `8.25 h/tuần` *(có thể giảm tạm ~`4–6 h/w` tuần bận)* | Phát triển lõi `1.4` + kéo sớm dữ liệu mẫu `1.5.1`; dùng dự phòng `15%` nếu trùng lịch thi |
| **Tuần 11 – Tuần 12** (`M5`) | `13/02/2027` – `02/03/2027` | Bình thường / Ôn thi cuối kỳ | `8.25 h/tuần` | Kiểm thử tích hợp, hiệu năng, sửa lỗi & đánh giá IDE |
| **Tuần 13 – Tuần 14** (`M6`) | `03/03/2027` – `12/03/2027` | Tuần thi / Bảo vệ | `8.25 h/tuần` | Đóng gói demo, báo cáo NCKH, slide & nghiệm thu |

> **Lưu ý quy ước ngày lịch:** Sử dụng thống nhất đơn vị **ngày lịch**, mốc khởi đầu `Ngày 0 = 05/12/2026`. Không chia `Effort (E)` cho `8 giờ/ngày` như nhân sự toàn thời gian.

### 1.2. Công thức quy đổi chuẩn và ví dụ mẫu

Theo đúng quy định **Bài thực hành 04**:

$$\text{D\_tuần} = \frac{E_{\text{gói}}}{\sum (\text{Giờ khả dụng/tuần của các TV trực tiếp làm gói})}$$

$$D = \lceil \text{D\_tuần} \times 7 \rceil \quad (\text{làm tròn lên số nguyên ngày lịch})$$

**Ví dụ mẫu kiểm chứng — Gói `1.4.6` (`#15`, Thuật toán xếp ghép sinh viên vào phòng):**
- Effort kỳ vọng (`E`) từ TH3: **`21.00 giờ công`**
- Thành viên trực tiếp (`R` sau cân bằng tải): **Huy (`9.0 h/tuần`) + Sơn (`9.0 h/tuần`)** → `Σ(h/w) = 18.0 h/tuần`
- Thời lượng theo tuần: `D_tuần = 21.00 / 18.0 = 1.17 tuần`
- Thời lượng ngày lịch: `D = ⌈ 1.17 × 7 ⌉ = ⌈ 8.17 ⌉ = 9 ngày lịch` *(KHÔNG lấy `21 / 8 = 3 ngày`)*

**Ghi chú đối chiếu với phương pháp đề xuất tại [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md):**
- Trong bản đề xuất trước khi File `01` có nội dung, File `02` tạm dùng `D_đề_xuất = ceil_0.1(7 × E / (n × min_h/w))` (làm tròn lên `0,1` ngày và tính theo người ít giờ nhất).
- Bảng `1.3` dưới đây ghi **chính thức** theo công thức chuẩn của đề bài PDF (`D_tuần = E / Σ(h/w)`, `D = ⌈D_tuần × 7⌉` — số nguyên ngày lịch), đồng thời đính kèm cột `D File 02` để cả nhóm dễ đối chiếu và đồng bộ lại CPM ở bước tiếp theo.

### 1.3. Phiếu quy đổi Effort → Duration cho 100% gói WBS Cấp 3 (31 gói In-Scope)

*(Toàn bộ 31 gói khớp 1-1 với [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), [02_bang_uoc_luong_pert_wbs.md](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md) và cột `R` sau cân bằng tải tại [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md). Tổng `E` cộng từ 31 giá trị đã làm tròn 2 chữ số thập phân = `343.12h`; tổng chính xác chưa làm tròn tại File `02` = `343.17h`.)*

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | `Σ(h/w)` | `D_tuần` | Trùng thi? | `D` (ngày lịch) | `D` File `02` *(đối chiếu)* |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | `#30` | Xác định mục tiêu và phạm vi dự án | Huy, Sơn | `8.17` | `18.0` | `0.45` | Không | **`4`** | `3.2` |
| **1.1.2** | `#31` | Xác định đối tượng sử dụng và các bên liên quan | Nga, Tiến Anh | `5.17` | `15.0` | `0.34` | Không | **`3`** | `2.5` |
| **1.1.3** | `#32` | Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi | Nga, Tiến Anh | `12.33` | `15.0` | `0.82` | Không | **`6`** | `5.8` |
| **1.1.4** | `#2` | Nghiên cứu tổng quan và quy tắc áp dụng Agent-first IDE | Huy, Sơn | `14.67` | `18.0` | `0.81` | Không | **`6`** | `5.8` |
| **1.2.1** | `#3` | Khảo sát quy trình quản lý ký túc xá | Nga, Huy | `9.33` | `16.5` | `0.57` | Không | **`4`** | `4.4` |
| **1.2.2** | `#4` | Thu thập và phân tích yêu cầu chức năng | Sơn | `12.33` | `9.0` | `1.37` | Không | **`10`** | `9.6` |
| **1.2.3** | `#5` | Phân tích yêu cầu phi chức năng | Tiến Anh | `6.33` | `7.5` | `0.84` | Không | **`6`** | `6.0` |
| **1.2.4** | `#6` | Xác định mức độ ưu tiên của các yêu cầu (MoSCoW) | Nga | `4.33` | `7.5` | `0.58` | Không | **`5`** | `4.1` |
| **1.3.1** | `#7` | Thiết kế kiến trúc hệ thống và CSDL (ERD ≥ 3NF) | Nga, Huy | `14.67` | `16.5` | `0.89` | Không | **`7`** | `6.9` |
| **1.3.2** | `#8` | Thiết kế giao diện người dùng | Sơn | `12.33` | `9.0` | `1.37` | Không | **`10`** | `9.6` |
| **1.3.3** | `#9` | Thiết kế quy trình nghiệp vụ và phân quyền | Tiến Anh | `9.33` | `7.5` | `1.24` | Không | **`9`** | `8.8` |
| **1.4.1** | `#10` | Xây dựng chức năng tài khoản và quản lý người dùng | Huy | `9.33` | `9.0` | `1.04` | Có thể | **`8`** | `7.3` |
| **1.4.2** | `#11` | Xây dựng chức năng quản lý thông tin sinh viên | Nga | `8.33` | `7.5` | `1.11` | Có thể | **`8`** | `7.8` |
| **1.4.3** | `#12` | Xây dựng chức năng quản lý tòa nhà, tầng và phòng | Sơn | `11.33` | `9.0` | `1.26` | Có thể | **`9`** | `8.9` |
| **1.4.4** | `#13` | Xây dựng chức năng đăng ký ở KTX và khảo sát nguyện vọng | Huy | `10.33` | `9.0` | `1.15` | Có thể | **`9`** | `8.1` |
| **1.4.5** | `#14` | Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ | Nga, Tiến Anh | `9.33` | `15.0` | `0.62` | Có thể | **`5`** | `4.4` |
| **1.4.6** | `#15` | Xây dựng thuật toán xếp ghép sinh viên vào phòng | Huy, Sơn | `21.00` | `18.0` | `1.17` | Có thể | **`9`** | `8.2` |
| **1.4.7** | `#16` | Kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công | Sơn | `12.33` | `9.0` | `1.37` | Có thể | **`10`** | `9.6` |
| **1.4.8** | `#17` | Xây dựng chức năng tra cứu kết quả xếp phòng | Tiến Anh | `6.33` | `7.5` | `0.84` | Có thể | **`6`** | `6.0` |
| **1.4.9** | `#18` | Xây dựng chức năng lưu lịch sử và chuyển phòng | Huy | `9.33` | `9.0` | `1.04` | Có thể | **`8`** | `7.3` |
| **1.4.10** | `#19` | Xây dựng chức năng thông báo kết quả | Tiến Anh | `6.17` | `7.5` | `0.82` | Có thể | **`6`** | `5.8` |
| **1.4.11** | `#20` | Thống kê tình trạng sử dụng phòng và xuất danh sách | Nga | `10.50` | `7.5` | `1.40` | Có thể | **`10`** | `9.8` |
| **1.4.12** | `#1` | AI gợi ý phòng phù hợp *(Could Have)* | Nga, Sơn | `13.00` | `16.5` | `0.79` | Có thể | **`6`** | `6.1` |
| **1.5.1** | `#21` | Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử | Tiến Anh | `11.33` | `7.5` | `1.51` | Có thể | **`11`** | `10.6` |
| **1.5.2** | `#22` | Kiểm thử từng chức năng và tích hợp toàn hệ thống | Nga, Tiến Anh | `14.67` | `15.0` | `0.98` | Có thể | **`7`** | `6.9` |
| **1.5.3** | `#23` | Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng | Tiến Anh, Sơn | `12.33` | `16.5` | `0.75` | Có thể | **`6`** | `5.8` |
| **1.5.4** | `#24` | Sửa lỗi và hoàn thiện ứng dụng | Huy, Sơn | `17.00` | `18.0` | `0.94` | Có thể | **`7`** | `6.7` |
| **1.5.5** | `#25` | Tổng hợp nhật ký và đánh giá định lượng Agent-first IDE | Nga, Huy | `12.33` | `16.5` | `0.75` | Có thể | **`6`** | `5.8` |
| **1.6.1** | `#27` | Chuẩn bị môi trường và triển khai bản demo ứng dụng | Huy, Sơn | `8.50` | `18.0` | `0.47` | Có | **`4`** | `3.4` |
| **1.6.2** | `#28` | Biên soạn tài liệu HDSD và báo cáo tổng kết NCKH | Nga, Tiến Anh, Huy, Sơn | `18.33` | `33.0` | `0.56` | Có | **`4`** | `4.3` |
| **1.6.3** | `#29` | Thiết kế slide, kịch bản demo và nghiệm thu bàn giao | Nga, Tiến Anh, Huy, Sơn | `12.33` | `33.0` | `0.37` | Có | **`3`** | `2.9` |

**Điểm kiểm tra Bước 1:** Đã rà soát ngẫu nhiên 3 gói kỹ thuật lõi: `1.4.6` (`E = 21.00h → D = 9 ngày`), `1.5.4` (`E = 17.00h → D = 7 ngày`), `1.3.1` (`E = 14.67h → D = 7 ngày`) — không gói nào bị lỗi chia cho `8 giờ/ngày`.

---

## 2. Bước 2 — Thiết lập quan hệ phụ thuộc PDM và kiểm tra DAG

### 2.1. Tham chiếu nhanh 4 loại quan hệ PDM và Lead/Lag

| Ký hiệu | Tên gọi | Ý nghĩa logic | Ví dụ thực tế trong dự án KTX |
| :---: | :--- | :--- | :--- |
| **FS** | Finish-to-Start | Gói B bắt đầu sau khi gói A kết thúc | Chốt ERD (`1.3.1`) → Code xác thực & CSDL (`1.4.1`) |
| **SS** | Start-to-Start | Gói B bắt đầu sau khi gói A đã bắt đầu | Có thể song song thiết kế API/Mockup khi SRS đang chạy |
| **FF** | Finish-to-Finish | Gói B kết thúc sau khi gói A kết thúc | Sửa lỗi tích hợp (`1.5.4`) gắn chặt chốt kiểm thử |
| **SF** | Start-to-Finish | Gói B kết thúc khi gói A bắt đầu *(hiếm)* | Không sử dụng trong dự án này |
| **Lead / Lag** | Sớm (`-`) / Trễ (`+`) | `FS - 2d` (chạy sớm 2 ngày) / `FS + 2d` (chờ 2 ngày) | Trong bản cơ sở (baseline) giữ `Lag = 0` để tránh giả định sớm rủi ro |

### 2.2. Phiếu lập bảng phụ thuộc kỹ thuật PDM (100% — 31 gói WBS Cấp 3)

Quan hệ dưới đây đồng bộ hoàn toàn với mạng công việc tại [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md) (`FS`, `Lag = 0` cho toàn bộ liên kết cơ sở).

| Mã WBS | Tên gói công việc | Tiền nhiệm (`Predecessors`) | Loại | `Lead / Lag` | Lý do phụ thuộc kỹ thuật |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1.1.1** | Xác định mục tiêu và phạm vi dự án | `—` *(Khởi đầu)* | `—` | `0` | Gói mở đầu dự án (`ES = 0`). |
| **1.1.2** | Xác định đối tượng sử dụng và các bên liên quan | `—` *(Khởi đầu)* | `—` | `0` | Gói mở đầu song song với `1.1.1` (`ES = 0`). |
| **1.1.3** | Lập kế hoạch tiến độ, WBS, RACI và kiểm soát phạm vi | `1.1.1`, `1.1.2` | `FS` | `0` | Cần chốt mục tiêu, phạm vi và bên liên quan trước khi phân rã WBS/RACI. |
| **1.1.4** | Nghiên cứu tổng quan và quy tắc áp dụng Agent-first IDE | `1.1.3` | `FS` | `0` | Dựa trên kế hoạch & phạm vi đã chốt để thiết lập quy tắc/mẫu prompt phù hợp. |
| **1.2.1** | Khảo sát quy trình quản lý ký túc xá | `1.1.1`, `1.1.2` | `FS` | `0` | Có thể khảo sát ngay sau khi rõ phạm vi & các bên liên quan, song song với `1.1.3`. |
| **1.2.2** | Thu thập và phân tích yêu cầu chức năng | `1.2.1` | `FS` | `0` | Đặc tả chức năng SRS phải dựa trên quy trình nghiệp vụ KTX đã khảo sát. |
| **1.2.3** | Phân tích yêu cầu phi chức năng | `1.2.1` | `FS` | `0` | Ngưỡng hiệu năng `< 5s`, bảo mật dữ liệu giả lập bám theo nghiệp vụ thực tế. |
| **1.2.4** | Xác định mức độ ưu tiên của các yêu cầu (MoSCoW) | `1.2.2`, `1.2.3` | `FS` | `0` | Cần đủ yêu cầu chức năng và phi chức năng mới xếp hạng Must/Should/Could/Won't. |
| **1.3.1** | Thiết kế kiến trúc hệ thống và CSDL (ERD ≥ 3NF) | `1.1.4`, `1.2.4` | `FS` | `0` | Phải chốt cả danh sách yêu cầu ưu tiên và quy tắc dùng Agent-first IDE. |
| **1.3.2** | Thiết kế giao diện người dùng | `1.2.4` | `FS` | `0` | Thiết kế wireframe/mockup theo các chức năng đã ưu tiên trong MoSCoW. |
| **1.3.3** | Thiết kế quy trình nghiệp vụ và phân quyền | `1.2.4` | `FS` | `0` | Cần bộ yêu cầu ưu tiên để chốt sơ đồ luồng nghiệp vụ và ma trận RBAC. |
| **1.4.1** | Xây dựng chức năng tài khoản và quản lý người dùng | `1.3.1`, `1.3.3` | `FS` | `0` | Cần lược đồ CSDL và ma trận phân quyền RBAC trước khi cài đặt xác thực. |
| **1.4.2** | Xây dựng chức năng quản lý thông tin sinh viên | `1.3.2`, `1.4.1` | `FS` | `0` | Cần mockup UI và middleware xác thực/phân quyền người dùng hoạt động. |
| **1.4.3** | Xây dựng chức năng quản lý tòa nhà, tầng và phòng | `1.3.1`, `1.4.1` | `FS` | `0` | Dựa trên thiết kế bảng tòa/tầng/phòng/giường và cơ chế phân quyền Admin. |
| **1.4.4** | Xây dựng chức năng đăng ký ở KTX và khảo sát nguyện vọng | `1.4.2` | `FS` | `0` | Đơn đăng ký gắn khóa ngoại trực tiếp với hồ sơ thông tin sinh viên. |
| **1.4.5** | Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ | `1.4.4` | `FS` | `0` | Phải có biểu mẫu và luồng nộp hồ sơ đăng ký mới thực hiện duyệt/từ chối. |
| **1.4.6** | Xây dựng thuật toán xếp ghép sinh viên vào phòng | `1.4.3`, `1.4.5` | `FS` | `0` | Cần cả danh sách phòng/giường trống và tập hồ sơ sinh viên đã xét duyệt. |
| **1.4.7** | Kiểm tra sức chứa, tình trạng phòng và điều chỉnh thủ công | `1.4.3` | `FS` | `0` | Phát triển màn hình/logic sức chứa & hoán đổi dựa trên dữ liệu tòa–phòng. |
| **1.4.8** | Xây dựng chức năng tra cứu kết quả xếp phòng | `1.4.6`, `1.4.7` | `FS` | `0` | Tra cứu kết quả cuối sau khi có cả xếp phòng tự động và điều chỉnh thủ công. |
| **1.4.9** | Xây dựng chức năng lưu lịch sử và chuyển phòng | `1.4.6`, `1.4.7` | `FS` | `0` | Cần trạng thái phân phòng hiện hành và quy tắc kiểm tra sức chứa khi chuyển. |
| **1.4.10** | Xây dựng chức năng thông báo kết quả | `1.4.8` | `FS` | `0` | Thông báo nội bộ dẫn chiếu tới dữ liệu kết quả tra cứu xếp phòng. |
| **1.4.11** | Thống kê tình trạng sử dụng phòng và xuất danh sách | `1.4.9` | `FS` | `0` | Số liệu lấp đầy & xuất CSV/Excel phản ánh cả biến động chuyển/đổi phòng. |
| **1.4.12** | AI gợi ý phòng phù hợp *(Could Have)* | `1.4.3`, `1.4.4` | `FS` | `0` | Dùng dữ liệu đặc trưng phòng và thói quen sinh hoạt từ phiếu khảo sát. |
| **1.5.1** | Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử | `1.3.1`, `1.3.3` | `FS` | `0` | Chuẩn bị sớm ngay sau khi chốt ERD và RBAC (Fast-Tracking trong `M4`). |
| **1.5.2** | Kiểm thử từng chức năng và tích hợp toàn hệ thống | `1.4.10`, `1.4.11`, `1.4.12`, `1.5.1` | `FS` | `0` | Kiểm thử tích hợp End-to-End cần đầy đủ các mô-đun và bộ dữ liệu mẫu. |
| **1.5.3** | Kiểm thử phân quyền, ràng buộc cứng–mềm và hiệu năng | `1.4.1`, `1.4.6`, `1.4.7`, `1.5.1` | `FS` | `0` | Đo `< 5s` và kiểm tra RBAC cần lõi phân quyền, xếp phòng, sức chứa & data mẫu. |
| **1.5.4** | Sửa lỗi và hoàn thiện ứng dụng | `1.5.2`, `1.5.3` | `FS` | `0` | Tổng hợp toàn bộ bug từ kiểm thử tích hợp và kiểm thử hiệu năng để xử lý. |
| **1.5.5** | Tổng hợp nhật ký và đánh giá định lượng Agent-first IDE | `1.5.4` | `FS` | `0` | Cần số liệu lỗi phát sinh/được sửa hoàn chỉnh sau khi fix bug xong. |
| **1.6.1** | Chuẩn bị môi trường và triển khai bản demo ứng dụng | `1.5.4` | `FS` | `0` | Đóng gói môi trường demo trên phiên bản mã nguồn đã sửa lỗi ổn định. |
| **1.6.2** | Biên soạn tài liệu HDSD và báo cáo tổng kết NCKH | `1.5.5` | `FS` | `0` | Báo cáo NCKH tổng hợp kết quả đánh giá định lượng Agent-first IDE. |
| **1.6.3** | Thiết kế slide, kịch bản demo và nghiệm thu bàn giao | `1.6.1`, `1.6.2` | `FS` | `0` | Nút kết thúc duy nhất — cần cả bản demo chạy ổn định và báo cáo hoàn chỉnh. |

### 2.3. Kiểm tra tính hợp lệ của mạng công việc (DAG)

Đã kiểm chứng bằng thuật toán sắp xếp tô-pô (*Topological Sort*) trên toàn bộ **31 nút** và **49 cung phụ thuộc**:

- [x] **Không tồn tại vòng lặp (Cycle):** Sắp xếp tô-pô duyệt đủ **`31/31` gói** — xác nhận mạng là đồ thị có hướng không chu trình (`DAG = True`).
- [x] **Không tồn tại nút mồ côi (Orphan Node):**
  - Chỉ **02 nút khởi đầu** không có tiền nhiệm: `1.1.1`, `1.1.2` (`ES = 0`).
  - Chỉ **01 nút kết thúc** không có kế tiếp: `1.6.3`.
  - 100% các nút còn lại đều có ≥ `1` `Predecessor` và ≥ `1` `Successor`.
- [x] **Ràng buộc `Lead/Lag` và quan hệ đặc biệt:** Bản cơ sở sử dụng thuần `FS` với `Lag = 0` và giải trình lý do kỹ thuật đầy đủ cho từng dòng (`31/31`).

---

## 3. Đầu vào bàn giao & khuyến nghị đồng bộ sang File `02` và `03`

1. **Cho [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md):** Thống nhất bộ **31 quan hệ phụ thuộc PDM** và xem xét cập nhật lại bảng CPM theo cột **`D` số nguyên (`⌈D_tuần × 7⌉`)** ở Mục `1.3` (hoặc ghi rõ lý do giữ `0,1 ngày` nếu nhóm chọn theo phương án đề xuất của File `02`).
2. **Cho [03_bieu_do_gantt_va_toi_uu_tien_do.md](./03_bieu_do_gantt_va_toi_uu_tien_do.md):** Rà soát kỹ phương án rút ngắn đường găng về **≤ `98` ngày (`14 tuần`)** — ví dụ kiểm tra lại quan hệ `1.4.9 → 1.4.11` (có thể tách sang `1.4.6, 1.4.7 → 1.4.11`), cân bằng xung đột lịch của Nga (`1.1.3` vs `1.2.1`) và Tiến Anh (`1.4.8` vs `1.5.3`).
3. **Cho [04_checklist_kiem_tra_lich_bieu.md](./04_checklist_kiem_tra_lich_bieu.md):** Tệp này cung cấp minh chứng trực tiếp cho các tiêu chí `S01`, `S02`, `S03`, `S04`.
