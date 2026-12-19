# 01. Cơ Cấu Và Năng Lực Nguồn Lực (RBS, Skill Matrix & Available Hours)

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Nguyễn Thạc Gia Huy — MSSV: `2451160791` — Vai trò: `Thành viên (BA / Dev)`
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Tổng quan và mục tiêu dự án (01_tong_quan_va_muc_tieu.md)](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md)
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
- **Phiên bản:** `1.0`

---

## 1. Cấu trúc phân rã nguồn lực (RBS — Resource Breakdown Structure)

Dựa trên phạm vi dự án, danh mục sản phẩm bàn giao (`D01`–`D08`) và 31 gói công việc WBS Cấp 3 tại [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), nhóm nhận diện và phân rã toàn bộ nguồn lực dự án theo **4 nhóm RBS chuẩn**:

```text
RBS 1.0. NGUỒN LỰC DỰ ÁN NHÓM 11 (nhom11-66httt1)
│
├── 1.1. Nhân lực (Human Resources)
│   ├── 1.1.1. Nhóm trưởng / Quản lý dự án (PM) — Vũ Thị Nga
│   ├── 1.1.2. Đảm bảo chất lượng & Quản lý rủi ro (QA / Risk) — Phạm Tiến Anh
│   ├── 1.1.3. Phân tích nghiệp vụ & Lập trình viên (BA / Dev) — Nguyễn Thạc Gia Huy
│   └── 1.1.4. Phân tích nghiệp vụ & Lập trình viên (BA / Dev) — Dương Thế Sơn
│
├── 1.2. Hạ tầng tính toán & Thiết bị (Hardware / Compute)
│   ├── 1.2.1. Máy tính cá nhân của 04 thành viên (CPU, RAM, GPU/VRAM tích hợp, SSD — Windows 11, localhost demo)
│   ├── 1.2.2. Cloud thử nghiệm (Colab, Kaggle, VPS / GPU mở rộng — không sử dụng do thuộc Out-of-Scope OS4, OS6)
│   └── 1.2.3. Hệ quản trị cơ sở dữ liệu & lưu trữ cục bộ (MySQL 8.0 / PostgreSQL 15, dự phòng SQLite; SSD cục bộ)
│
├── 1.3. Phần mềm, Công cụ & Dữ liệu (Software, APIs & Data)
│   ├── 1.3.1. Agent-first IDE & API hỗ trợ (gói miễn phí / hỗ trợ sinh viên, ghi rõ hạn mức & tốc độ gọi)
│   ├── 1.3.2. Công cụ quản trị mã nguồn & dự án (Git, GitHub, GitHub Projects, Excel, Markdown)
│   ├── 1.3.3. Ngăn xếp công nghệ Web mã nguồn mở (Frontend, Backend, thư viện & framework)
│   └── 1.3.4. Bộ dữ liệu mẫu giả lập KTX ĐH Thủy Lợi (dung lượng, giấy phép hợp pháp — ≥ 200 hồ sơ SV, 30+ phòng, ≥ 2 khu nhà)
│
└── 1.4. Ngân sách & Dự phòng (Budget & Contingency)
    ├── 1.4.1. Chi phí trực tiếp thực chi (0 VNĐ theo ràng buộc dự án)
    ├── 1.4.2. Chi phí nhân công quy đổi giả định (tham chiếu thực hành lập dự toán CNTT)
    └── 1.4.3. Quỹ dự phòng rủi ro ước lượng (Contingency Reserve: 15%)
```

### Bảng 1.1. Định lượng chi tiết 4 nhóm nguồn lực theo RBS

| Mã RBS  | Nhóm & Thành phần nguồn lực           | Mô tả chi tiết & Cấu hình dự kiến                                                                 |                 Số lượng / Hạn mức                 |       Đơn vị đo        | Ghi chú & Ràng buộc                                          |
| :------ | :------------------------------------ | :------------------------------------------------------------------------------------------------ | :------------------------------------------------: | :--------------------: | :----------------------------------------------------------- |
| **1.1** | **Nhân lực (Human Resources)**        |                                                                                                   |                                                    |                        |                                                              |
| 1.1.1   | Vũ Thị Nga — `Nhóm trưởng (PM)`       | Điều phối nhóm, WBS, lập kế hoạch, báo cáo NCKH, theo dõi tiến độ & rủi ro                        | 10 giờ rảnh/tuần × 14 tuần (`Focus Factor = 0.75`) |     `person-hours`     | Đơn giá quy đổi giả định: `120.000 VNĐ/giờ`                  |
| 1.1.2   | Phạm Tiến Anh — `QA / Quản lý rủi ro` | RACI, kiểm soát thay đổi, kiểm thử chức năng/tích hợp/phân quyền, quản lý rủi ro                  | 10 giờ rảnh/tuần × 14 tuần (`Focus Factor = 0.75`) |     `person-hours`     | Đơn giá quy đổi giả định: `90.000 VNĐ/giờ`                   |
| 1.1.3   | Nguyễn Thạc Gia Huy — `BA / Dev`      | Tổng quan & mục tiêu, khảo sát, MoSCoW, kiến trúc & ERD (3NF), code Backend/Frontend              | 12 giờ rảnh/tuần × 14 tuần (`Focus Factor = 0.75`) |     `person-hours`     | Đơn giá quy đổi giả định: `100.000 VNĐ/giờ`                  |
| 1.1.4   | Dương Thế Sơn — `BA / Dev`            | Tuyên bố phạm vi, SRS, UI mockup, thuật toán xếp ghép phòng, lịch sử & chuyển phòng               | 12 giờ rảnh/tuần × 14 tuần (`Focus Factor = 0.75`) |     `person-hours`     | Đơn giá quy đổi giả định: `100.000 VNĐ/giờ`                  |
| **1.2** | **Hạ tầng tính toán & Thiết bị**      |                                                                                                   |                                                    |                        |                                                              |
| 1.2.1   | Máy tính cá nhân (04 Laptop)          | Windows 11, CPU Core i5 / Ryzen 5 trở lên, RAM 8–16 GB, GPU tích hợp (onboard, `0 GB VRAM rời`), SSD 256–512 GB |             4 máy (`8–16 GB RAM/máy`)              |  Máy / GB RAM / VRAM   | Đủ chạy Web server, CSDL cục bộ & test 200+ SV < 5 giây      |
| 1.2.2   | Cloud thử nghiệm (Colab, Kaggle, VPS) | Không sử dụng Google Colab, Kaggle GPU, VPS hay Cloud hosting thuê ngoài                          |                 0 giờ GPU / 0 VNĐ                  |    Giờ GPU / Tháng     | Tuân thủ `OS4` (chạy demo cục bộ) và `OS6` (không train LLM) |
| 1.2.3   | Hệ quản trị CSDL & lưu trữ cục bộ     | `MySQL 8.0` / `PostgreSQL 15` (dự phòng `SQLite` nhẹ); lưu trữ mã nguồn & dữ liệu trực tiếp trên SSD laptop |      1 bộ cài/máy (`~0.5–2 GB` DB & dữ liệu)       |   Bộ cài đặt / GB      | Miễn phí bản quyền, chạy `localhost`, không thuê Cloud DB    |
| **1.3** | **Phần mềm, API & Dữ liệu**           |                                                                                                   |                                                    |                        |                                                              |
| 1.3.1   | Agent-first IDE & API AI (Free Tier)  | Công cụ IDE tích hợp AI Agent hỗ trợ phân tích, sinh mã & kiểm thử (gói miễn phí / hỗ trợ sinh viên) |           4 tài khoản gói miễn phí / SV            | Request / Token / Ngày | Ghi rõ hạn mức & phương án dự phòng tại **Bảng 1.2**; duyệt 100% đầu ra |
| 1.3.2   | Quản trị dự án & Tài liệu             | Git, GitHub (Fork/Branch `nhom11-66httt1`, GitHub Projects), Markdown, Excel, Draw.io/Mermaid     |             4 tài khoản GitHub cá nhân             |       Tài khoản        | Lưu vết lịch sử commit & bảng công việc minh bạch            |
| 1.3.3   | Thư viện, Framework & Runtime Web     | Mã nguồn mở: `Node.js ≥ 18.x` hoặc `Python ≥ 3.10`, Framework Web/thư viện phổ biến (CSDL xem `1.2.3`) |           1 bộ môi trường chuẩn hóa/máy            |       Bộ cài đặt       | Miễn phí bản quyền (MIT/Apache/BSD), dễ cài đặt cục bộ       |
| 1.3.4   | Bộ dữ liệu mẫu giả lập KTX            | Tự sinh dữ liệu giả lập độc lập: ≥ 200 hồ sơ SV, 30+ phòng, ≥ 2 khu nhà, 0% dữ liệu cá nhân thật  |          ~5 – 20 MB (`≥ 200` bản ghi SV)           |      MB / Bản ghi      | **Giấy phép:** Tự sinh nội bộ (không vướng bản quyền bên thứ ba, 0% PII thật) |
| **1.4** | **Ngân sách & Dự phòng**              |                                                                                                   |                                                    |                        |                                                              |
| 1.4.1   | Chi phí tiền mặt thực chi             | Không phát sinh chi phí thuê server, mua API hay mua dữ liệu thương mại                           |                        `0`                         |         `VNĐ`          | Bắt buộc theo mục Ràng buộc trong `02_tuyen_bo_pham_vi.md`   |
| 1.4.2   | Chi phí nhân công quy đổi giả định    | Tính theo công thức `Tổng giờ công kỳ vọng (E) × Đơn giá vai trò giả định`                        |          Tổng hợp chi tiết tại File `02`           |         `VNĐ`          | Phục vụ thực hành lập dự toán dự án CNTT chuẩn               |
| 1.4.3   | Quỹ dự phòng rủi ro (`Contingency`)   | Dự phòng cho phát sinh sửa lỗi, cân bằng tải và làm quen công cụ                                  |               `15%` tổng nỗ lực `E`                |      `%` / `VNĐ`       | Nằm trong ngưỡng chuẩn `10% – 20%`, tách thành dòng riêng    |

### Bảng 1.2. Giới hạn hạn mức & phương án dự phòng cho tài nguyên `0 VNĐ`

> Theo quy định quản trị nguồn lực, mọi tài nguyên miễn phí (`0 VNĐ`) đều phải ghi rõ giới hạn hạn mức và phương án dự phòng khi chạm ngưỡng.

| Tài nguyên `0 VNĐ` | Chi phí | Giới hạn hạn mức & tốc độ gọi (Free Tier) | Phương án dự phòng khi chạm hạn mức |
| :--- | :---: | :--- | :--- |
| **Agent-first IDE & API AI (gói Free / SV)** | `0 VNĐ` | Giới hạn theo chính sách từng tài khoản/nhà cung cấp: số lượt yêu cầu (`request`/ngày hoặc credit/tháng), giới hạn ngữ cảnh (`token`/lần gọi) và tốc độ gọi (`rate limit` — bị tạm khóa/giảm tốc khi gọi liên tục). Không dùng khóa API trả phí. | Luân phiên 04 tài khoản sinh viên, chia nhỏ prompt/context theo từng module thay vì gửi cả repo, tái sử dụng mẫu `rules/prompt` đã tối ưu và chuyển sang tự viết/review thủ công với các tác vụ CRUD nhỏ. |
| **GitHub & GitHub Projects (Free)** | `0 VNĐ` | Dung lượng tối đa `100 MB/tệp` (không đẩy tệp nén/thư viện nặng); giới hạn phút chạy CI/Actions nếu sử dụng cho tài khoản cá nhân. | Không commit `node_modules/`, tệp rác, video/dataset lớn; kiểm thử và build hoàn toàn trên máy cá nhân trước khi tạo PR. |
| **Cloud thử nghiệm (Colab / Kaggle / VPS)** | `0 VNĐ` | `0 giờ GPU / 0 VNĐ` — dự án **không sử dụng** (`OS4`, `OS6`) do bài toán xếp ghép `200–500` SV chạy trên CPU cục bộ mất `< 1 giây`. | Nếu phát sinh nhu cầu benchmark lớn ngoài dự kiến, ưu tiên tối ưu thuật toán/truy vấn cục bộ và chạy trên máy có RAM cao nhất trong nhóm (`16 GB`). |
| **Hệ quản trị CSDL & lưu trữ cục bộ (`MySQL`/`PostgreSQL`)** | `0 VNĐ` | Giới hạn theo phần cứng laptop cá nhân (`RAM 8–16 GB`, dung lượng SSD trống từng máy). | Chuyển sang `SQLite` hoặc `Docker Compose` cấu hình gọn nhẹ nếu máy thành viên yếu; xuất sẵn file seed `JSON`/`SQL` tĩnh để khôi phục nhanh khi demo. |

---

## 2. Ma trận kỹ năng đội dự án (Skill Matrix)

### 2.1. Quy ước thang điểm đánh giá năng lực (Thang 1–5)

- **1 — Mới làm quen:** Chưa có kinh nghiệm thực tế, mới biết khái niệm cơ bản, cần hướng dẫn chi tiết.
- **2 — Cơ bản:** Làm được tác vụ đơn giản theo mẫu có sẵn, cần người hỗ trợ khi gặp lỗi.
- **3 — Trung bình (Độc lập cơ bản):** Tự hoàn thành được công việc tiêu chuẩn, có thể cần rà soát lại phần phức tạp.
- **4 — Khá (Thành thạo):** Chủ động thiết kế, triển khai tốt và hỗ trợ/review được cho thành viên khác.
- **5 — Thành thạo cao / Chuyên sâu:** Làm chủ hoàn toàn công nghệ, xử lý tốt bài toán tối ưu và sự cố khó.

### 2.2. Bảng đánh giá năng lực theo nhóm kỹ năng cốt lõi

| STT | Kỹ năng cốt lõi (ánh xạ WBS)                                        | Vũ Thị Nga (PM) | Phạm Tiến Anh (QA / Risk) | Nguyễn Thạc Gia Huy (BA / Dev) | Dương Thế Sơn (BA / Dev) | Trung bình kỹ năng | Ghi chú nhận diện ban đầu                                               |
| :-: | :------------------------------------------------------------------ | :-------------: | :-----------------------: | :----------------------------: | :----------------------: | :----------------: | :---------------------------------------------------------------------- |
|  1  | Quản lý dự án (`WBS`, `RACI`, tiến độ) & Git/GitHub (`1.1`)         |        4        |             4             |               4                |            4             |      **4.00**      | Đều tay, cả nhóm nắm tốt quy trình Fork/Branch                          |
|  2  | Vận hành & kiểm duyệt Agent-first IDE (`1.1.4`, toàn dự án)         |        4        |             3             |               4                |            4             |      **3.75**      | Đạt yêu cầu phối hợp người – Agent ở 3 giai đoạn                        |
|  3  | Phân tích nghiệp vụ KTX, viết SRS & phân loại MoSCoW (`1.2`)        |        4        |             3             |               4                |            4             |      **3.75**      | Thuận lợi cho giai đoạn phân tích yêu cầu                               |
|  4  | Thiết kế kiến trúc hệ thống & CSDL (`ERD ≥ 3NF`) (`1.3.1`, `1.3.3`) |        3        |             3             |               4                |            3             |      **3.25**      | Huy giữ chính (`4`); cần review chéo để tránh phụ thuộc 1 người         |
|  5  | Phát triển ứng dụng Web (`Frontend` / `Backend` / `API`) (`1.4`)    |        3        |             3             |               4                |            4             |      **3.50**      | Huy & Sơn là lực lượng lập trình chính                                  |
|  6  | Thuật toán xếp ghép phòng (`ràng buộc cứng – mềm`) (`1.4.6`)        |        2        |             2             |               3                |            4             |      **2.75**      | **Điểm thấp nhất** — rủi ro Skill Gap/SPOF ở Sơn; cần Pair Work với Huy |
|  7  | Tạo dữ liệu giả lập, Kiểm thử (`QA`) & Quản lý rủi ro (`1.5`)       |        3        |             4             |               3                |            3             |      **3.25**      | Tiến Anh giữ chính (`4`); cần bổ sung người hỗ trợ test tích hợp        |
|  8  | Biên soạn báo cáo NCKH & Thuyết trình demo (`1.6.2`, `1.6.3`)       |        4        |             4             |               4                |            4             |      **4.00**      | Cả 4 thành viên phối hợp tốt ở khâu tổng kết                            |
|     | **Trung bình năng lực từng thành viên**                             |    **3.38**     |         **3.25**          |            **3.75**            |         **3.75**         |      **3.53**      | _(Số liệu làm đầu vào trực tiếp cho File `03`)_                         |

---

## 3. Quỹ thời gian khả dụng thực tế (Available Hours)

### 3.1. Phân bổ thời gian theo tuần & Giải trình khấu trừ lịch học/thi (`C09`)

Nhóm thống nhất khung tiến độ thực hiện toàn bộ dự án trong **14 tuần** song song với lịch học kỳ chính khóa trên lớp. Quỹ thời gian 1 tuần (`168 giờ`) của mỗi sinh viên được khấu trừ minh bạch như sau:

| Khoản mục thời gian trong 1 tuần                           | Vũ Thị Nga | Phạm Tiến Anh | Nguyễn Thạc Gia Huy | Dương Thế Sơn | Ghi chú                                 |
| :--------------------------------------------------------- | :--------: | :-----------: | :-----------------: | :-----------: | :-------------------------------------- |
| Tổng quỹ thời gian 1 tuần                                  |   `168h`   |    `168h`     |       `168h`        |    `168h`     | `7 ngày × 24 giờ`                       |
| (-) Ngủ, ăn uống, sinh hoạt cá nhân                        |   `-70h`   |    `-70h`     |       `-70h`        |    `-70h`     | Trung bình `10 giờ/ngày`                |
| (-) Lịch học chính khóa & thực hành trên lớp               |   `-24h`   |    `-24h`     |       `-24h`        |    `-24h`     | Tín chỉ học kỳ của lớp `66HTTT1`        |
| (-) Tự học, bài tập lớn các môn khác & ôn thi giữa/cuối kỳ |   `-42h`   |    `-42h`     |       `-40h`        |    `-40h`     | Đã dự trù thời gian ôn tập thi học phần |
| (-) Việc gia đình, di chuyển & dự phòng cá nhân            |   `-22h`   |    `-22h`     |       `-22h`        |    `-22h`     | Khấu trừ lịch bận đột xuất              |
| **(=) Số giờ rảnh danh nghĩa cho dự án / tuần**            | **`10h`**  |   **`10h`**   |      **`12h`**      |   **`12h`**   | **Cơ sở tính `Available Hours`**        |

> **Lưu ý về hiệu suất thực tế (`Focus Factor`):** Áp dụng `Focus Factor = 0.75` (nằm trong chuẩn `0.70–0.80`) cho cả 4 thành viên để phản ánh thời gian chuyển đổi ngữ cảnh, họp nhóm, chờ đồng bộ giữa các thành viên và kiểm duyệt đầu ra từ Agent-first IDE. Tại các tuần cao điểm thi giữa kỳ/cuối kỳ, nhóm chủ động dùng `15%` quỹ dự phòng hoặc điều chỉnh phân bổ theo Milestone.

### 3.2. Bảng tính Quỹ giờ khả dụng thực tế (`Available Hours`) theo Milestone

Áp dụng công thức chuẩn:

$$\text{Available Hours} = \text{Số tuần thực hiện} \times \text{Số giờ rảnh/tuần} \times 0.75$$

- **Vũ Thị Nga / Phạm Tiến Anh:** `10 giờ/tuần × 0.75 = 7.5 giờ khả dụng thực tế/tuần`
- **Nguyễn Thạc Gia Huy / Dương Thế Sơn:** `12 giờ/tuần × 0.75 = 9.0 giờ khả dụng thực tế/tuần`

| Milestone (WBS Cấp 2) | Giai đoạn tương ứng                                        | Số tuần | Vũ Thị Nga (`7.5h/tuần`) | Phạm Tiến Anh (`7.5h/tuần`) | Nguyễn Thạc Gia Huy (`9.0h/tuần`) | Dương Thế Sơn (`9.0h/tuần`) | Tổng Available Hours nhóm |
| :-------------------- | :--------------------------------------------------------- | :-----: | :----------------------: | :-------------------------: | :-------------------------------: | :-------------------------: | :-----------------------: |
| **M1 — `1.1`**        | Khởi động, lập kế hoạch & nghiên cứu Agent-first IDE       |    2    |           15.0           |            15.0             |               18.0                |            18.0             |         **66.0**          |
| **M2 — `1.2`**        | Khảo sát và phân tích yêu cầu (`SRS`, `MoSCoW`)            |    2    |           15.0           |            15.0             |               18.0                |            18.0             |         **66.0**          |
| **M3 — `1.3`**        | Thiết kế hệ thống (`Kiến trúc`, `ERD`, `UI`, `Phân quyền`) |    2    |           15.0           |            15.0             |               18.0                |            18.0             |         **66.0**          |
| **M4 — `1.4`**        | Phát triển ứng dụng Web KTX & Thuật toán xếp ghép          |    4    |           30.0           |            30.0             |               36.0                |            36.0             |         **132.0**         |
| **M5 — `1.5`**        | Dữ liệu mẫu, kiểm thử, sửa lỗi & đánh giá Agent-first IDE  |    2    |           15.0           |            15.0             |               18.0                |            18.0             |         **66.0**          |
| **M6 — `1.6`**        | Triển khai demo, báo cáo tổng kết NCKH & nghiệm thu        |    2    |           15.0           |            15.0             |               18.0                |            18.0             |         **66.0**          |
| **TỔNG DỰ ÁN**        | **Toàn bộ 06 Milestone (`14 tuần`)**                       | **14**  |        **105.0**         |          **105.0**          |             **126.0**             |          **126.0**          |         **462.0**         |

_(Đơn vị tính trong bảng: `person-hours` — giờ công khả dụng thực tế)._

---

## 4. Tổng kết đầu vào bàn giao cho các phần tiếp theo

Các tham số chốt từ tài liệu này làm căn cứ thống nhất cho 3 phần còn lại của Task 03:

1. **Cho File `02_bang_uoc_luong_pert_wbs.md` (Dương Thế Sơn):**
   - Sử dụng đơn vị giờ công (`person-hours`) cho 31 gói WBS Cấp 3 (`1.1.1`–`1.6.3`), tách riêng dòng **Quỹ dự phòng rủi ro = `15%` tổng `E`**.
   - Áp dụng đơn giá nhân công quy đổi giả định (`PM: 120.000 VNĐ/h`, `BA/Dev: 100.000 VNĐ/h`, `QA/Risk: 90.000 VNĐ/h`), đồng thời ghi rõ **chi phí tiền mặt thực chi = `0 VNĐ`**.
2. **Cho File `03_danh_gia_va_can_bang_nguon_luc.md` (Vũ Thị Nga):**
   - Đối chiếu tổng giờ `E` được giao cho từng người với trần `Available Hours` theo từng Milestone (`15.0`–`30.0h` với Nga/Tiến Anh; `18.0`–`36.0h` với Huy/Sơn) và tổng dự án (`105.0h` / `126.0h`, toàn nhóm `462.0h`).
   - Lưu ý xử lý rủi ro kỹ năng ở **thuật toán xếp ghép (`1.4.6`)**, **thiết kế ERD/kiến trúc (`1.3.1`)** và **kiểm thử QA (`1.5.1`–`1.5.3`)** dựa trên Ma trận kỹ năng ở Mục 2.
3. **Cho File `04_checklist_kiem_tra_uoc_luong.md` (Phạm Tiến Anh):**
   - Đối chiếu trực tiếp các tiêu chí `C04`, `C08`, `C09`, `C11`, `C12` tới các bảng `1.1`, `2.2`, `3.1`, `3.2` trong tệp này.
