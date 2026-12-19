# 03. Đánh Giá Và Cân Bằng Nguồn Lực Dự Án

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` — Vai trò: `Nhóm trưởng (PM)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Cơ cấu và năng lực nguồn lực (01_co_cau_va_nang_luc_nguon_luc.md)](./01_co_cau_va_nang_luc_nguon_luc.md)
  - [Bảng ước lượng PERT theo WBS (02_bang_uoc_luong_pert_wbs.md)](./02_bang_uoc_luong_pert_wbs.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
- **Phiên bản:** `1.0`

---

## 1. Cơ sở đối chiếu nhu cầu (Demand) và năng lực cung ứng (Capacity)

### 1.1. Tổng hợp nhu cầu công sức từ bảng PERT

Từ kết quả ước lượng Bottom-Up + PERT 3 điểm cho toàn bộ **31 gói công việc WBS Cấp 3** trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md):

- **Tổng công sức thực thi trực tiếp (`R`) — Full Scope (31 gói):** `343.17` giờ công (nếu loại trừ gói tùy chọn `1.4.12` *Could Have* là `330.17` giờ công).
- **Công sức quản trị, họp định kỳ hằng tuần & họp xử lý rủi ro (`16.00h`), điều phối PM, review PR và kiểm duyệt đầu ra Agent-first IDE (`18.32h`) (`A`/`C` Overhead, ~10% `E`):** `34.32` giờ công.
- **Tổng công sức dự kiến (`R + A/C Overhead`):** `343.17 + 34.32 = 377.49` giờ công.
- **Quỹ dự phòng rủi ro tham chiếu:**
  - Theo độ lệch chuẩn PERT (`95.45%` / `+2σ` ở File `02`): `+18.46` giờ công → `395.95` giờ công.
  - Theo dự phòng quản trị `15%` tổng `E` ở File `01` (`15% × 343.17 = +51.48` giờ công): `428.97` giờ công (nằm trong tổng quỹ `462.00` giờ khả dụng).

### 1.2. Quỹ năng lực khả dụng của nhóm (14 tuần — đồng bộ File `01`)

Theo bảng khấu trừ lịch học chính khóa, tự học/ôn thi và hệ số **`Focus Factor = 0.75`** tại Mục 3.1 và 3.2 của [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md), quỹ giờ khả dụng thực tế trong **14 tuần** (`M1`–`M6`) được tính theo công thức:

```text
Available Hours = (Số tuần thực hiện) × (Số giờ rảnh/tuần) × Focus_Factor (0.75)
Utilization (%) = (Tổng giờ ước lượng được giao / Available Hours) × 100%
```

| Thành viên | Vai trò chính | Giờ rảnh/tuần (đã trừ học/thi) | Focus Factor | Giờ khả dụng thực tế/tuần | Tổng quỹ giờ khả dụng (14 tuần) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Vũ Thị Nga** | Nhóm trưởng (PM) | `10.0` giờ | `0.75` | `7.5` giờ/tuần | **`105.0` giờ** |
| **Phạm Tiến Anh** | QA / Quản lý rủi ro | `10.0` giờ | `0.75` | `7.5` giờ/tuần | **`105.0` giờ** |
| **Nguyễn Thạc Gia Huy** | Thành viên (BA / Dev) | `12.0` giờ | `0.75` | `9.0` giờ/tuần | **`126.0` giờ** |
| **Dương Thế Sơn** | Thành viên (BA / Dev) | `12.0` giờ | `0.75` | `9.0` giờ/tuần | **`126.0` giờ** |
| **Tổng quỹ năng lực nhóm** | **04 thành viên** | `44.0` giờ/tuần | `0.75` | **`33.0` giờ/tuần** | **`462.0` giờ** |

> Ở cấp toàn đội, hệ số sử dụng trung bình đạt `377.49 / 462.0 = 81.71%` (`85.70%` nếu tính cả `+2σ` dự phòng), nằm trong ngưỡng an toàn; tuy nhiên phân bổ theo từng cá nhân và từng Milestone ban đầu lại mất cân đối nghiêm trọng.

### 1.3. Thang ngưỡng đánh giá trạng thái sử dụng nguồn lực

| Ngưỡng `Utilization (%)` | Trạng thái | Hành động kỹ thuật |
| :---: | :--- | :--- |
| `< 60%` | **Dư tải (`Under-utilized`)** | Phân bổ thêm công việc hỗ trợ thành viên quá tải hoặc ghép cặp `Pair Work`. |
| `60% – 85%` | **Tối ưu / An toàn (`Optimal`)** | Duy trì kế hoạch phân công hiện hành. |
| `86% – 100%` | **Cận biên (`High Risk`)** | Theo dõi sát theo tuần; không giao thêm việc phát sinh. |
| `> 100%` | **Quá tải (`Over-allocated`)** | **Bắt buộc điều chỉnh** bằng *Resource Leveling*, *Fast-Tracking* hoặc điều chuyển `RACI`. |

---

## 2. Đánh giá cân bằng tải và mức độ sử dụng nhân lực (Trước điều chỉnh)

### 2.1. Tổng hợp theo toàn dự án (phân công RACI gốc)

| Thành viên | Quỹ khả dụng (14 tuần) | Công sức `R` trực tiếp | Công sức `A`/`C` Overhead | Tổng công sức | `Utilization (R)` | `Utilization (Tổng)` | Trạng thái |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Vũ Thị Nga** | `105.0h` | `24.58h` | `14.32h` | `38.90h` | `23.41%` | **`37.05%`** | **Dư tải (`Under-utilized`)** |
| **Phạm Tiến Anh** | `105.0h` | `60.08h` | `10.00h` | `70.08h` | `57.22%` | **`66.74%`** | Dư tải `R` / Tối ưu tổng |
| **Nguyễn Thạc Gia Huy** | `126.0h` | `130.42h` | `5.00h` | `135.42h` | `103.51%` | **`107.48%`** | **Quá tải (`Over-allocated`)** |
| **Dương Thế Sơn** | `126.0h` | `128.08h` | `5.00h` | `133.08h` | `101.65%` | **`105.62%`** | **Quá tải (`Over-allocated`)** |
| **Tổng / Chênh lệch (`Max - Min`)** | **`462.0h`** | **`343.17h`** | **`34.32h`** | **`377.49h`** | **Lệch `80.10%`** | **Lệch `70.43%`** | **Không đạt chuẩn (`> 20%`)** |

> *(Ghi chú làm tròn: tổng các hàng hiển thị làm tròn 2 chữ số thập phân từ phân số gốc nên tổng `R` thực tế bằng `343.17` giờ.)*

### 2.2. Chi tiết theo 06 Milestone ban đầu trong File `01` (`[2, 2, 2, 4, 2, 2]` tuần)

| Milestone (Thời lượng ban đầu) | Vũ Thị Nga | Phạm Tiến Anh | Nguyễn Thạc Gia Huy | Dương Thế Sơn | Điểm nghẽn phát hiện |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **M1 — `1.1`** *(2 tuần — Cap: 15 / 15 / 18 / 18h)* | `54.5%` (`8.17h`) | `51.1%` (`7.67h`) | `96.3%` (`17.33h`) | `67.6%` (`12.17h`) | Huy sát trần cận biên (`96.3%`). |
| **M2 — `1.2`** *(2 tuần — Cap: 15 / 15 / 18 / 18h)* | `10.0%` (`1.50h`) | `48.9%` (`7.33h`) | `78.7%` (`14.17h`) | `71.3%` (`12.83h`) | PM dư tải lớn (`10.0%`). |
| **M3 — `1.3`** *(2 tuần — Cap: 15 / 15 / 18 / 18h)* | `13.3%` (`2.00h`) | `10.0%` (`1.50h`) | **`137.5%`** (`24.75h`) | `72.7%` (`13.08h`) | **Huy quá tải** (`1.3.1` + `1.3.3`), PM & QA rảnh. |
| **M4 — `1.4`** *(4 tuần — Cap: 30 / 30 / 36 / 36h)* | `15.0%` (`4.50h`) | `8.3%` (`2.50h`) | **`171.8%`** (`61.83h`) | **`190.3%`** (`68.50h`) | **Quá tải nghiêm trọng nhất dự án** cho Huy & Sơn; tổng nhu cầu `1.4` (`136.83h`) vượt cả trần đội (`132.0h`). |
| **M5 — `1.5`** *(2 tuần — Cap: 15 / 15 / 18 / 18h)* | `57.8%` (`8.67h`) | **`310.0%`** (`46.50h`) | `51.4%` (`9.25h`) | `51.4%` (`9.25h`) | **QA (Tiến Anh) vỡ tải `310.0%`** do ôm trọn `1.5.1`–`1.5.3` + `1.5.5`. |
| **M6 — `1.6`** *(2 tuần — Cap: 15 / 15 / 18 / 18h)* | `93.8%` (`14.07h`) | `30.5%` (`4.58h`) | `44.9%` (`8.08h`) | `95.8%` (`17.25h`) | Tiến Anh và Huy chưa khai thác hết tải cuối kỳ. |

**Kết luận hiện trạng trước điều chỉnh:** Có **04 ô Milestone quá tải nặng (`137.5%`–`310.0%`)**, chênh lệch tải toàn dự án lên tới **`70.43%`–`80.10%`** (vượt xa ngưỡng `<= 20%`). Đặc biệt, **M4** có tổng trần đội chỉ `132.0h` trong khi riêng công sức `R` của giai đoạn `1.4` đã là `127.33h` (+ `9.50h` overhead = `136.83h`), bắt buộc phải giãn thời lượng của M4.

---

## 3. Đánh giá khoảng trống kỹ năng (Skill Gap) & Điểm nghẽn đơn điểm (SPOF)

### 3.1. Đối chiếu Ma trận kỹ năng cốt lõi (từ File `01`, thang 1–5)

| STT | Kỹ năng cốt lõi (ánh xạ WBS) | Nga (PM) | Tiến Anh (QA) | Huy (BA/Dev) | Sơn (BA/Dev) | TB nhóm | Nhận diện rủi ro năng lực |
| :-: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | Quản lý dự án (`WBS`, `RACI`, tiến độ) & Git/GitHub (`1.1`) | 4 | 4 | 4 | 4 | **4.00** | Đồng đều, đạt chuẩn. |
| 2 | Vận hành & kiểm duyệt Agent-first IDE (`1.1.4`, toàn dự án) | 4 | 3 | 4 | 4 | **3.75** | Đạt; cần chuẩn hóa prompt/rules dùng chung. |
| 3 | Phân tích nghiệp vụ KTX, viết SRS & MoSCoW (`1.2`) | 4 | 3 | 4 | 4 | **3.75** | Thuận lợi, đủ năng lực chia sẻ giữa PM và BA. |
| 4 | Thiết kế kiến trúc hệ thống & CSDL (`ERD ≥ 3NF`) (`1.3.1`, `1.3.3`) | 3 | 3 | **4** | 3 | **3.25** | **Skill Gap nhẹ & SPOF ở Huy (`4`)**. |
| 5 | Phát triển ứng dụng Web (`Frontend` / `Backend` / `API`) (`1.4`) | 3 | 3 | **4** | **4** | **3.50** | Huy & Sơn chủ lực; Nga/Tiến Anh hỗ trợ được CRUD/UI (`3`). |
| 6 | Thuật toán xếp ghép phòng (`ràng buộc cứng – mềm`) (`1.4.6`) | 2 | 2 | 3 | **4** | **2.75** | **Thấp nhất dự án (`2.75`) — SPOF nghiêm trọng ở Sơn**. |
| 7 | Tạo dữ liệu giả lập, Kiểm thử (`QA`) & Quản lý rủi ro (`1.5`) | 3 | **4** | 3 | 3 | **3.25** | **SPOF kiểm thử ở Tiến Anh (`4`)**. |
| 8 | Biên soạn báo cáo NCKH & Thuyết trình demo (`1.6.2`, `1.6.3`) | 4 | 4 | 4 | 4 | **4.00** | Đều `4/5`, thuận lợi chia đều phần việc cuối kỳ. |
| | **Trung bình năng lực từng thành viên** | **3.38** | **3.25** | **3.75** | **3.75** | **3.53** | |

### 3.2. Các khoảng trống kỹ năng (Skill Gap) cần bù đắp

1. **SG01 — Thuật toán xếp ghép phòng đa ràng buộc đạt `< 5 giây` cho `200+` SV (`1.4.6`, TB `2.75`):** Đây là kỹ năng có điểm trung bình thấp nhất toàn nhóm (`2.75/5`) và gói `1.4.6` có phương sai rủi ro cao nhất (`σ² = 9.00`). Chỉ có Sơn đạt mức `4/5`, Nga và Tiến Anh mới ở mức `2/5`.
2. **SG02 — Thiết kế chuẩn hóa ERD ≥ 3NF cho quan hệ giường – phòng – lịch sử (`1.3.1`, TB `3.25`):** Chỉ Huy đạt `4/5`; nếu thiết kế khóa ngoại hoặc ràng buộc lịch sử chuyển phòng thiếu chuẩn, lỗi sẽ lan sang toàn bộ 12 gói của `1.4`.
3. **SG03 — Kiểm thử benchmark hiệu năng & phân quyền RBAC tự động (`1.5.2`, `1.5.3`, TB `3.25`):** Chỉ Tiến Anh đạt `4/5`; cần chuyển giao kịch bản test sớm để Dev và PM cùng tham gia chạy hồi quy và đo hiệu năng `< 5s`.
4. **SG04 — Kiểm soát hallucination và độ lệch ngữ cảnh khi dùng Agent-first IDE (`1.1.4`, `1.5.5`):** Mức `3–4/5` nhưng tiềm ẩn rủi ro sinh mã không khớp contract API hoặc thiếu validate nếu không chuẩn hóa bộ `rules/prompts` dùng chung ngay từ tuần 1–2.

### 3.3. Các điểm nghẽn đơn điểm (Single Point of Failure — SPOF) & Biện pháp khắc phục

| Mã SPOF | Gói WBS ảnh hưởng | Rủi ro khi chỉ có 01 người nắm giữ | Biện pháp khắc phục bắt buộc |
| :---: | :--- | :--- | :--- |
| **SPOF-01** | `1.4.6`, `1.4.7` *(Thuật toán xếp ghép & xử lý xung đột)* | Chỉ **Dương Thế Sơn** giữ `R` và đạt `4/5`; nếu Sơn kẹt lịch thi hoặc tắc bug tối ưu `< 5s`, toàn bộ lõi hệ thống bị đình trệ. | Ghép cặp **Pair Work (`Sơn + Huy`)** cho `1.4.6`; chốt giả mã & trọng số ràng buộc mềm (`A6`) trước khi code; Huy làm **Backup** trực tiếp. |
| **SPOF-02** | `1.3.1` *(Kiến trúc hệ thống & ERD ≥ 3NF)* | Chỉ **Nguyễn Thạc Gia Huy** giữ `R` và đạt `4/5`; sai lệch DB làm chậm toàn bộ `M4` và `1.5.1`. | Ghép cặp **Pair Design (`Huy + Nga`)** và tổ chức **Design Review bắt buộc** có đủ 4 thành viên thông qua trước khi sang `M4`. |
| **SPOF-03** | `1.5.1`, `1.5.2`, `1.5.3` *(Dữ liệu giả lập & kiểm thử toàn hệ thống)* | Chỉ **Phạm Tiến Anh** giữ `R` và đạt `4/5` (`38.33h` dồn vào 2 tuần M5 → `310%` tải). | Kéo sớm `1.5.1` về `M4`; ghép cặp **Nga hỗ trợ `1.5.2`** (test chức năng/UI) và **Sơn hỗ trợ `1.5.3`** (benchmark `< 5s`). |
| **SPOF-04** | `1.1.4`, `1.5.5` *(Quy trình & đánh giá định lượng Agent-first IDE)* | Dễ thiếu số liệu log thực nghiệm nếu dồn tổng hợp cuối kỳ. | Chuẩn hóa bảng log dùng chung từ tuần 2; giao **Nga + Huy** phối hợp tổng hợp số liệu theo từng Milestone. |

---

## 4. Đánh giá tính khả thi hạ tầng, dữ liệu và ngân sách

| Trụ cột đánh giá | Nhu cầu thực tế từ PERT & RBS | Năng lực & Điều kiện hiện có | Kết luận khả thi & Phương án dự phòng miễn phí |
| :--- | :--- | :--- | :--- |
| **1. Dữ liệu NCKH** | Bộ dữ liệu mẫu ≥ `200` hồ sơ SV, ≥ `30` phòng, ≥ `02` khu nhà (`D06`), tuyệt đối không chứa dữ liệu cá nhân nhạy cảm thật (`OS1`). | Sinh tự động bằng script Python (dữ liệu giả lập độc lập, ~5–20 MB) trong gói `1.5.1` (`11.33h`). Không phụ thuộc trích xuất dữ liệu từ trường. | **Khả thi 100%**, hợp pháp và bảo mật. *Dự phòng:* xuất sẵn file seed JSON/SQL tĩnh để nạp nhanh khi demo. |
| **2. Phần cứng & Cloud** | Chạy IDE, Web server (Frontend + Backend), CSDL cục bộ (`MySQL 8.0` / `PostgreSQL 15`) và thuật toán xếp ghép `< 5 giây` cho `200+` SV. | **04 laptop cá nhân** (`CPU Core i5/Ryzen 5+`, `RAM 8–16 GB`, `GPU tích hợp onboard / 0 GB VRAM rời`, `SSD 256–512 GB`, chạy Windows 11/macOS). Thuật toán xử lý `200–500` bản ghi trên CPU tốn `< 1 giây`, không cần Colab/Kaggle/VPS hay GPU rời (`OS4`, `OS6`). | **Khả thi 100%** trên thiết bị sẵn có. *Dự phòng:* dùng `SQLite` hoặc `Docker Compose` gọn nhẹ nếu máy thành viên mở nhiều dịch vụ cùng lúc. |
| **3. Công cụ, API & Ngân sách** | Agent-first IDE, Git/GitHub, GitHub Projects, Draw.io/Mermaid, Figma free, Markdown/Excel với trần tiền mặt **`0 VNĐ`**. | 04 tài khoản gói miễn phí / hỗ trợ sinh viên của Agent-first IDE (có giới hạn `request/ngày`, `token/lần gọi` & `rate limit` theo Bảng `1.2` File `01`), GitHub Fork `ngaciu136/project-qldacnttt`, ngăn xếp Web mã nguồn mở (`Node.js ≥ 18.x` / `Python ≥ 3.10`). | **Khả thi 100%** với tiền mặt `0 VNĐ` (đơn giá nhân công quy đổi trong File `01`/`02` chỉ dùng để thực hành dự toán). *Rủi ro:* chạm giới hạn quota gói miễn phí ở `M4`. *Dự phòng:* luân phiên 4 tài khoản SV, giữ context gọn theo từng module và code thủ công các CRUD nhỏ. |

---

## 5. Phương án tối ưu nguồn lực và so sánh Trước – Sau điều chỉnh

### 5.1. Các biện pháp cân bằng tải áp dụng (giữ nguyên tổng `14 tuần` = `462.0h`)

1. **Resource Leveling (Tái phân bổ thời lượng các Milestone trong 14 tuần):**
   - Chuyển cấu trúc thời lượng 6 Milestone từ `[2.0, 2.0, 2.0, 4.0, 2.0, 2.0]` sang **`[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]`** (tổng vẫn giữ đúng **14 tuần** và trần `462.0h` của File `01`): rút bớt `0.5` tuần từ `M2` và `0.5` tuần từ `M3` (nơi đang dư tải 50%) cùng `0.5` tuần từ `M6` để cộng **`+1.0` tuần cho `M4` (lên 5.0 tuần, trần đội `165.0h`)** và **`+0.5` tuần cho `M5` (lên 2.5 tuần, trần đội `82.5h`)**.
2. **Fast-Tracking (Kéo sớm gói `1.5.1` — `11.33h`):**
   - Ngay sau khi hoàn tất ERD (`1.3.1`), chuyển gói **`1.5.1` (*Xây dựng bộ dữ liệu mẫu giả lập KTX và kịch bản kiểm thử*)** cho **Phạm Tiến Anh** triển khai song song trong nửa sau của **`M4`**, xóa tình trạng `0%` tải trực tiếp của QA ở `M4` và có dữ liệu test sớm cho Dev.
3. **Resource Smoothing & Pair Work (Điều chuyển `R` theo năng lực `Skill Matrix >= 3/5`):**
   - **Vũ Thị Nga (PM)** nhận thêm vai trò `R` trực tiếp ở các gói phù hợp điểm kỹ năng (`3–4/5`): `1.1.2` (cùng Tiến Anh), `1.2.1` (cùng Huy), `1.2.4`, `1.3.1` (Pair Design cùng Huy), `1.4.2` (CRUD hồ sơ SV), `1.4.5` (xét duyệt hồ sơ cùng Tiến Anh), `1.4.11` (thống kê & xuất CSV/Excel), `1.4.12` (cùng Sơn), `1.5.2` (test chức năng/UI cùng Tiến Anh).
   - **Phạm Tiến Anh (QA)** nhận thêm `1.1.2` (cùng Nga), `1.3.3` (thiết kế quy trình & phân quyền RBAC), `1.4.5` (cùng Nga), `1.4.8` (tra cứu kết quả), `1.4.10` (thông báo kết quả), đồng thời bàn giao `1.5.5` cho `Nga + Huy`.
   - **Xóa SPOF kỹ thuật:** Ghép cặp **`Sơn + Huy`** ở `1.4.6` (`10.50h/người`), chuyển `1.4.9` cho `Huy`, ghép cặp **`Tiến Anh + Sơn`** ở `1.5.3` (benchmark `< 5s`), và chia đều **`1.6.2`** cho cả 4 thành viên (`4.58h/người`, tận dụng điểm `4/5` đồng đều ở `SK8`).
4. **Quản trị vùng đệm phạm vi (`1.4.12` — `Could Have`, `13.00h`):**
   - Ở phương án đầy đủ (*Full Scope*), không có thành viên nào bị quá tải ở bất kỳ Milestone nào. Nếu lịch thi cuối kỳ phát sinh bận đột xuất, kích hoạt Change Request tạm hoãn `1.4.12` (*Core Scope*: giảm `6.50h` cho Nga và `6.50h` cho Sơn → toàn bộ 4 thành viên đều rơi gọn vào vùng tối ưu `75%–81%`).

### 5.2. Danh mục điều chỉnh phân công `R` và dịch chuyển Milestone

| Mã WBS | Gói công việc | E (giờ) | R trước điều chỉnh | R sau điều chỉnh | Ghi chú điều chỉnh |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1.1.2** | Xác định đối tượng sử dụng & bên liên quan | `5.17` | Huy | **Nga, Tiến Anh** | Giảm tải `M1` cho Huy (`2.58h/người`). |
| **1.2.1** | Khảo sát quy trình quản lý KTX | `9.33` | Huy | **Nga, Huy** | Chia sẻ khối lượng phân tích (`4.67h/người`). |
| **1.2.4** | Xác định mức độ ưu tiên (MoSCoW) | `4.33` | Huy | **Nga** | PM chủ trì chốt thứ tự ưu tiên phạm vi. |
| **1.3.1** | Thiết kế kiến trúc & CSDL (ERD ≥ 3NF) | `14.67` | Huy | **Huy, Nga** | Pair Design, xóa **SPOF-02** (`7.33h/người`). |
| **1.3.3** | Thiết kế quy trình nghiệp vụ & phân quyền | `9.33` | Huy | **Tiến Anh** | QA thiết kế RBAC khớp kịch bản test quyền. |
| **1.4.2** | Xây dựng chức năng quản lý thông tin SV | `8.33` | Huy | **Nga** | PM thực hiện CRUD độc lập (`SK5 = 3/5`). |
| **1.4.5** | Tiếp nhận và xét duyệt hồ sơ | `9.33` | Huy | **Nga, Tiến Anh** | San tải `M4` cho Huy (`4.67h/người`). |
| **1.4.6** | Thuật toán xếp ghép SV vào phòng | `21.00` | Sơn | **Sơn, Huy** | Pair Work xóa **SPOF-01** (`10.50h/người`). |
| **1.4.8** | Tra cứu kết quả xếp phòng | `6.33` | Huy | **Tiến Anh** | QA phát triển màn hình tra cứu độc lập. |
| **1.4.9** | Lưu lịch sử và chuyển phòng | `9.33` | Sơn | **Huy** | Cân bằng tải giữa Huy và Sơn trong `M4`. |
| **1.4.10** | Thông báo kết quả | `6.17` | Huy | **Tiến Anh** | San tải từ Huy sang Tiến Anh. |
| **1.4.11** | Thống kê sử dụng phòng & xuất danh sách | `10.50` | Huy | **Nga** | PM phụ trách báo cáo thống kê & xuất CSV/Excel. |
| **1.4.12** | AI gợi ý phòng phù hợp *(Could Have)* | `13.00` | Sơn | **Nga, Sơn** | Chia đôi tải (`6.50h/người`), làm vùng đệm phạm vi. |
| **1.5.1** | Dữ liệu mẫu giả lập KTX & kịch bản test | `11.33` | Tiến Anh *(M5)* | **Tiến Anh *(chạy ở M4)*** | **Fast-Tracking** kéo sớm về nửa sau `M4`. |
| **1.5.2** | Kiểm thử chức năng & tích hợp hệ thống | `14.67` | Tiến Anh | **Tiến Anh, Nga** | Xóa **SPOF-03**, tránh dồn ứ tại `M5` (`7.33h/người`). |
| **1.5.3** | Kiểm thử phân quyền, ràng buộc & hiệu năng | `12.33` | Tiến Anh | **Tiến Anh, Sơn** | Sơn hỗ trợ benchmark `< 5s` (`6.17h/người`). |
| **1.5.5** | Đánh giá định lượng hiệu quả Agent-first IDE | `12.33` | Nga, Tiến Anh | **Nga, Huy** | Giảm tải `M5` cho Tiến Anh (`6.17h/người`). |
| **1.6.2** | Tài liệu HDSD và báo cáo tổng kết NCKH | `18.33` | Nga, Sơn | **Nga, Tiến Anh, Huy, Sơn** | Chia đều 4 chương/phần (`4.58h/người`). |

### 5.3. Bảng so sánh hiệu quả Trước – Sau điều chỉnh (Toàn dự án — 14 tuần)

| Thành viên | Quỹ khả dụng (14 tuần) | Trước ĐC: Tổng giờ (`R + A/C`) | Trước ĐC: `Utilization` | Sau ĐC: Giờ `R` | Sau ĐC: `A/C` Overhead | Sau ĐC: Tổng giờ (`R + A/C`) | Sau ĐC: `Utilization (R)` | Sau ĐC: `Utilization (Tổng)` | Trạng thái sau điều chỉnh |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Vũ Thị Nga** | `105.0h` | `38.90h` | `37.05%` *(Dư)* | `76.25h` | `14.32h` | **`90.57h`** | `72.62%` | **`86.26%`** *(80.07% Core)* | **An toàn / Tối ưu** |
| **Phạm Tiến Anh** | `105.0h` | `70.08h` | `66.74%` *(Tối ưu)* | `74.08h` | `10.00h` | **`84.08h`** | `70.56%` | **`80.08%`** | **Tối ưu (`Optimal`)** |
| **Nguyễn Thạc Gia Huy** | `126.0h` | `135.42h` | `107.48%` *(Quá tải)* | `89.50h` | `5.00h` | **`94.50h`** | `71.03%` | **`75.00%`** | **Tối ưu (`Optimal`)** |
| **Dương Thế Sơn** | `126.0h` | `133.08h` | `105.62%` *(Quá tải)* | `103.33h` | `5.00h` | **`108.33h`** | `82.01%` | **`85.98%`** *(80.82% Core)* | **An toàn / Tối ưu** |
| **Tổng / Chênh lệch (`Max - Min`)** | **`462.0h`** | **`377.49h`** | **Lệch `70.43%`** | **`343.17h`** | **`34.32h`** | **`377.49h`** | **Lệch `11.46%`** | **Lệch `11.26%`** | **Đạt chuẩn `<= 20%` (`0` quá tải)** |

### 5.4. Ma trận `Utilization (Tổng)` theo từng Milestone sau điều chỉnh (`[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần)

| Milestone sau cân bằng | Vũ Thị Nga | Phạm Tiến Anh | Nguyễn Thạc Gia Huy | Dương Thế Sơn | Nhận xét kiểm soát tải |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **M1 — `1.1`** *(2.0 tuần — Cap: 15.0 / 15.0 / 18.0 / 18.0h)* | `68.3%` (`10.25h`) | `68.3%` (`10.25h`) | `67.6%` (`12.17h`) | `67.6%` (`12.17h`) | Đều `67.6%–68.3%` (`Optimal`). |
| **M2 — `1.2`** *(1.5 tuần — Cap: 11.25 / 11.25 / 13.5 / 13.5h)* | `97.8%` (`11.00h`) | `69.6%` (`7.83h`) | `40.1%` (`5.42h`) | `96.9%` (`13.08h`) | Huy dùng giờ dư đọc trước tài liệu DB. |
| **M3 — `1.3`** *(1.5 tuần — Cap: 11.25 / 11.25 / 13.5 / 13.5h)* | `83.0%` (`9.33h`) | `96.3%` (`10.83h`) | `59.9%` (`8.08h`) | `96.9%` (`13.08h`) | Dưới `100%`, hoàn tất review ERD trước M4. |
| **M4 — `1.4 + 1.5.1`** *(5.0 tuần — Cap: 37.5 / 37.5 / 45.0 / 45.0h)* | `92.0%` (`34.50h`) | `82.7%` (`31.00h`) | `90.6%` (`40.75h`) | `93.1%` (`41.92h`) | Giảm từ `190.3%` xuống `82.7%–93.1%` (xuống `~76%` nếu hoãn `1.4.12`). |
| **M5 — `1.5` còn lại** *(2.5 tuần — Cap: 18.75 / 18.75 / 22.5 / 22.5h)* | `85.3%` (`16.00h`) | `80.0%` (`15.00h`) | `68.5%` (`15.42h`) | `68.5%` (`15.42h`) | QA giảm từ `310.0%` xuống `80.0%` (`Optimal`). |
| **M6 — `1.6`** *(1.5 tuần — Cap: 11.25 / 11.25 / 13.5 / 13.5h)* | `84.3%` (`9.49h`) | `81.5%` (`9.17h`) | `93.8%` (`12.67h`) | `93.8%` (`12.67h`) | Đảm bảo thời gian hoàn thiện báo cáo & tập duyệt demo. |

**Kết quả kiểm chứng:** Sau khi cân bằng tải, **0/24 ô Milestone vượt quá 100%**, toàn bộ 4 thành viên đều không bị quá tải ở cấp dự án, và chênh lệch `Utilization %` giảm từ **`70.43%` xuống còn `11.26%`** (đạt yêu cầu `<= 20%` của tiêu chí `C10`).

---

## 6. Kế hoạch đồng bộ lên GitHub Projects (Task 02) và hồ sơ nhóm

Để dữ liệu quản trị trên **GitHub Projects** khớp hoàn toàn với kết quả PERT và lịch trình sau cân bằng tải, nhóm thực hiện đồng bộ theo 3 bước sau:

1. **Cập nhật Milestones (`Start Date` / `Target Date`) theo cấu trúc 14 tuần sau cân bằng:**
   - `Milestone M1 (1.1)` *(Tuần 1.0 → 2.0)*: Khởi động, lập kế hoạch & quy trình Agent-first IDE (`E = 40.33h`).
   - `Milestone M2 (1.2)` *(Tuần 2.0 → 3.5)*: Khảo sát & phân tích yêu cầu (`E = 32.33h`).
   - `Milestone M3 (1.3)` *(Tuần 3.5 → 5.0)*: Thiết kế hệ thống & ERD 3NF (`E = 36.33h`).
   - `Milestone M4 (1.4 + #21 / 1.5.1)` *(Tuần 5.0 → 10.0)*: Phát triển ứng dụng + **kéo sớm Issue `#21` (`1.5.1`)** (`E = 127.33 + 11.33 = 138.66h`).
   - `Milestone M5 (1.5 còn lại)` *(Tuần 10.0 → 12.5)*: Kiểm thử tích hợp, hiệu năng, sửa lỗi & đánh giá Agent-first IDE (`E = 56.34h`).
   - `Milestone M6 (1.6)` *(Tuần 12.5 → 14.0)*: Triển khai demo, báo cáo tổng kết NCKH & slide bảo vệ (`E = 39.17h`).
2. **Cập nhật trường `Estimate` và `Assignees` cho 31 GitHub Issues:**
   - Gán `Estimate` (đơn vị giờ) bằng đúng cột `E` trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md).
   - Cập nhật `Assignees` theo cột **R sau điều chỉnh** tại Mục 5.2 (bổ sung đồng thực hiện cho các gói `Pair Work` `1.3.1`, `1.4.6`, `1.5.2`, `1.5.3` và 4 thành viên ở `1.6.2`, `1.6.3`).
   - Gắn nhãn cảnh báo rủi ro (`high-uncertainty` / `risk`) cho 02 gói `σ² = 9.00` (`1.4.6`, `1.5.4`) và 02 gói `σ² = 5.44` (`1.4.12`, `1.6.2`).
3. **Đồng bộ hồ sơ nội bộ:**
   - Cập nhật đồng bộ cột `R` tại [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và cập nhật thời lượng `[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` nếu nhóm chốt bảng Milestone cuối cùng.
   - Đánh dấu minh chứng đối chiếu vào [04_checklist_kiem_tra_uoc_luong.md](./04_checklist_kiem_tra_uoc_luong.md) cho các tiêu chí `C09`, `C10`, `C11`, `C12`, `C13`.
