# 01. Thiết Lập GitHub Project Và Quy Ước Ánh Xạ

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Nguyễn Thạc Gia Huy — MSSV: `2451160791` — Vai trò: `Thành viên (BA / Dev)` (`@rainlyyy`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Tổng quan và mục tiêu dự án (01_tong_quan_va_muc_tieu.md)](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md)
  - [Tuyên bố phạm vi dự án (02_tuyen_bo_pham_vi.md)](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](./02_bang_anh_xa_wbs_issues.md)
- **Phiên bản:** `1.0`

---

## 1. Thông tin kho lưu trữ, bảng GitHub Project và đội ngũ thực hiện

Để chuyển hóa hồ sơ phạm vi tĩnh (Task 01) thành công cụ điều hành tiến độ trực quan trong thực tế, Nhóm 11 thiết lập đồng bộ giữa **kho mã nguồn Fork trên GitHub** và **bảng quản trị GitHub Projects**:

- **Kho lưu trữ gốc (Upstream):** `https://github.com/oanhcuongdo/project-qldacnttt`
- **Kho Fork của nhóm (Origin):** `https://github.com/ngaciu136/project-qldacnttt`
- **Nhánh làm việc duy nhất của nhóm:** `nhom11-66httt1`
- **Thư mục quản lý hồ sơ nhóm:** `nhom11-66httt1/`
- **Bảng GitHub Project:** **`nhom11-66httt1 QLDA`**
- **Đường dẫn bảng Project:** `https://github.com/users/ngaciu136/projects/10`
- **Đường dẫn danh sách Issues:** `https://github.com/ngaciu136/project-qldacnttt/issues`

### Bảng 1.1. Danh sách thành viên, tài khoản GitHub và quyền thao tác

| STT | Họ và Tên | MSSV | Vai trò trong dự án | Tài khoản GitHub | Tỷ lệ đóng góp | Quyền thao tác trên GitHub & Project Board |
| :-: | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | **Vũ Thị Nga** | `2451160814` | **Nhóm trưởng (PM)** | `@ngaciu136` | `25%` | Chủ sở hữu kho Fork & Project (`Admin`); phê duyệt Change Request, đóng Issue (`Done`) và gán nhiệm vụ theo RACI (`A`). |
| 2 | **Phạm Tiến Anh** | `2451160747` | **QA / Quản lý rủi ro** | `@tienanhpham60-jpg` | `25%` | Collaborator (`Write`); chịu trách nhiệm `A/R` tại cổng kiểm thử (`1.5.1`–`1.5.3`), kiểm duyệt thẻ tại cột `Testing` trước khi đóng. |
| 3 | **Nguyễn Thạc Gia Huy** | `2451160791` | **Thành viên (BA / Dev)** | `@rainlyyy` | `25%` | Collaborator (`Write`); cập nhật tiến độ thẻ được giao (`Todo → In Progress → Testing`), liên kết commit/PR vào Issue. |
| 4 | **Dương Thế Sơn** | `2451160821` | **Thành viên (BA / Dev)** | `@duteso` | `25%` | Collaborator (`Write`); cập nhật tiến độ thẻ được giao (`Todo → In Progress → Testing`), phụ trách đặc tả SRS, UI và thuật toán `1.4.6`. |

---

## 2. Thiết kế bảng Kanban 5 cột và luồng trạng thái công việc

Bảng **`nhom11-66httt1 QLDA`** sử dụng bố cục **Board (Kanban)** gồm **05 cột trạng thái** phản ánh vòng đời khép kín của mỗi gói công việc WBS từ lúc dự phòng đến khi được QA kiểm duyệt và nghiệm thu hoàn tất:

```text
[Backlog] ──(Duyệt phạm vi/đủ nguồn lực)──▶ [Todo] ──(Bắt đầu thực hiện)──▶ [In Progress] ──(Hoàn tất đầu ra)──▶ [Testing] ──(QA/PM đạt chuẩn)──▶ [Done (Closed)]
   (1)                                        (25)                              (2)                                 (0)                             (3)
```

### Bảng 2.1. Định nghĩa quy trình vận hành 5 cột trên GitHub Projects

| STT | Tên cột (Status) | Mục đích quản trị | Điều kiện đầu vào (Entry Criteria) | Điều kiện đầu ra (Exit Criteria) | Người chuyển trạng thái | Số thẻ tại mốc TH2 |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | **`Backlog`** | Lưu trữ hạng mục mở rộng tùy chọn (`Could Have`), chưa đưa vào triển khai ngay để bảo vệ lõi MVP khỏi Scope Creep. | Issue đã gắn nhãn `could do` và có đánh giá tác động sơ bộ từ PM/BA. | Được PM phê duyệt qua quy trình Change Request khi lõi MVP hoàn tất và còn dư thời gian/nguồn lực. | PM (`@ngaciu136`) | **`1`** |
| 2 | **`Todo`** | Hàng đợi công việc đã chốt phạm vi (`Must Have` / `Should Have`), sẵn sàng triển khai theo thứ tự giai đoạn WBS. | Issue khớp 1:1 WBS, có nhãn MoSCoW, gán đủ `Assignees` theo RACI và thuộc phạm vi In-Scope. | Thành viên giữ `R` bắt đầu thực hiện thực tế; Issue có đầy đủ 3 phần mô tả theo mẫu chuẩn. | Thành viên giữ `R` / PM | **`25`** |
| 3 | **`In Progress`** | Theo dõi các công việc đang được thực thi trực tiếp trong tuần hiện tại, giới hạn tải song song để tránh dàn trải. | Gói công việc tiền quyết đã xong (hoặc đủ đầu vào); thành viên `R` chủ động nhận việc. | Hoàn tất tài liệu/mã nguồn đầu ra, đẩy commit hợp lệ lên nhánh `nhom11-66httt1` và tự rà soát checklist cá nhân. | Thành viên giữ `R` | **`2`** |
| 4 | **`Testing`** | **Cổng kiểm duyệt chất lượng (QA Gate):** rà soát chéo tài liệu, đối chiếu tiêu chí nghiệm thu, kiểm thử chức năng/ràng buộc/hiệu năng. | Thành viên `R` hoàn tất tự kiểm tra và đánh dấu sẵn sàng review/test trên nhánh nhóm. | Đạt 100% checklist nghiệm thu trong thân Issue (tài liệu khớp chuẩn hoặc test case Pass theo ngưỡng). | QA (`@tienanhpham60-jpg`) / PM | **`0`** |
| 5 | **`Done`** | Lưu vết các gói công việc đã được nghiệm thu hoàn chỉnh và chuyển trạng thái GitHub Issue sang **`Closed`**. | QA hoặc PM xác nhận đạt toàn bộ tiêu chí đầu ra, tệp/mã nguồn đã hợp nhất ổn định trên nhánh `nhom11-66httt1`. | Đóng Issue (`Close Issue`) kèm tham chiếu minh chứng commit/tệp bàn giao (`D01`–`D08`). | PM (`@ngaciu136`) / QA (`1.5.1`–`1.5.3`) | **`3`** |

### Cấu hình hiển thị trực quan trên giao diện Board

1. **Tiêu đề Project:** Đồng bộ chính xác tên **`nhom11-66httt1 QLDA`** khớp 100% với mã nhóm và tên nhánh `nhom11-66httt1`.
2. **Trường hiển thị trên thẻ (`View → Fields`):** Bật đồng thời **`Labels`**, **`Assignees`** và **`Status`** để mọi thành viên và giảng viên hướng dẫn quan sát trực tiếp mức độ ưu tiên MoSCoW cùng người phụ trách ngay trên bảng Kanban mà không cần mở từng thẻ.
3. **Chế độ xem bổ trợ:** Sử dụng tab **`Table`** khi cần rà soát hàng loạt trường dữ liệu (Milestone, Estimate PERT) và tab **`Board`** khi họp đồng bộ tiến độ hằng tuần hoặc demo trực tiếp.

---

## 3. Hệ thống nhãn phân loại ưu tiên (MoSCoW Labels) và kiểm soát phạm vi

Nhóm áp dụng phương pháp ưu tiên **MoSCoW** làm hệ nhãn bắt buộc trên toàn bộ Issues của kho `ngaciu136/project-qldacnttt` để liên kết trực tiếp mức độ ưu tiên trong [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) với kế hoạch thực thi trên GitHub Projects.

### Bảng 3.1. Bộ nhãn MoSCoW thực tế trên kho GitHub

| Tên nhãn (Label) | Mã màu | Mô tả & Ý nghĩa quản trị | Số lượng thẻ (TH2) | Phạm vi áp dụng cụ thể |
| :--- | :---: | :--- | :---: | :--- |
| **`must do`** | `#91274f` | **Bắt buộc (`Must Have`):** Các công việc cốt lõi bảo đảm dự án hoàn thành đúng mục tiêu SMART và quy chuẩn QLDACNTT. | **`26`** | Hồ sơ QLDA (`1.1`), phân tích & thiết kế (`1.2`–`1.3`), các mô-đun KTX cốt lõi (`1.4.1`–`1.4.6`, `1.4.8`), kiểm thử & đánh giá (`1.5`), triển khai & tổng kết (`1.6`). |
| **`should do`** | `#ed50e5` | **Quan trọng (`Should Have`):** Nâng cao tính hoàn thiện và giá trị vận hành cho cán bộ KTX & sinh viên; thực hiện sau hoặc song song phần lõi. | **`4`** | `#16` (`1.4.7` điều chỉnh thủ công có cảnh báo), `#18` (`1.4.9` lưu lịch sử chuyển phòng), `#19` (`1.4.10` thông báo kết quả), `#20` (`1.4.11` thống kê & xuất CSV/Excel). |
| **`could do`** | `#fabe19` | **Mở rộng tùy chọn (`Could Have`):** Chỉ kích hoạt khi phần lõi MVP ổn định và còn quỹ thời gian/nhân lực; dùng làm vùng đệm chống quá tải. | **`1`** | `#1` (`1.4.12 – Xây dựng chức năng AI gợi ý phòng phù hợp`), giữ cố định tại cột `Backlog`. |
| **`won't do`** | `#34cfe1` | **Ngoài phạm vi (`Won't Have`):** Các hạng mục loại trừ tường minh để ngăn phình phạm vi (Scope Creep). | **`0`** | Áp dụng cho `OS1`–`OS6` (SSO thật, thanh toán online, app mobile native, production, thẻ từ/bãi xe, tự train LLM) — **không mở Issue** trên bảng. |

### Nhãn kỹ thuật bổ trợ trên kho GitHub

- **Nhãn mặc định có sẵn trên repo:** `bug` (`#d73a4a`), `documentation` (`#0075ca`), `enhancement` (`#a2eeef`), `accessibility` (`#f143ab`), `duplicate` (`#cfd3d7`), `good first issue` (`#7057ff`), `help wanted` (`#008672`), `invalid` (`#e4e669`), `question` (`#d876e3`), `wontfix` (`#ffffff`). Trong giai đoạn lập trình (`1.4`) và kiểm thử (`1.5`), các lỗi phát sinh được gắn nhãn `bug` để theo dõi sửa lỗi tại `#24` (`1.5.4`).
- **Đề xuất mở rộng ở Task 03:** Bổ sung nhãn cảnh báo bất định cao (`high-uncertainty`) cho 04 gói có phương sai PERT cao nhất (`1.4.6`, `1.5.4` với `σ² = 9.00` và `1.4.12`, `1.6.2` với `σ² = 5.44`) nhằm tập trung giám sát rủi ro tiến độ.

---

## 4. Quy ước chuẩn hóa khởi tạo Issue và mẫu mô tả (Issue Template)

Để bảo đảm tính đồng nhất 100% giữa tài liệu WBS/RACI trên nhánh `nhom11-66httt1` và từng thẻ công việc trên GitHub Projects, mọi Issue đều phải tuân thủ 04 quy chuẩn cấu trúc dưới đây.

### Bảng 4.1. Quy chuẩn cấu trúc các trường thông tin của một GitHub Issue

| Trường thông tin | Nguồn ánh xạ | Quy chuẩn đặt giá trị trên GitHub | Ví dụ chuẩn thực tế (`#15`) |
| :--- | :--- | :--- | :--- |
| **`Title`** | Mã WBS + Tên gói công việc (`03_wbs`) | `<Mã WBS 1.x.y> <Tên gói công việc ngắn gọn, rõ nghĩa>` | `1.4.6 Xây dựng thuật toán xếp ghép sinh viên vào phòng` |
| **`Labels`** | Mức độ ưu tiên MoSCoW (`03_wbs`) | Gắn đúng **01 nhãn ưu tiên chính**: `must do`, `should do` hoặc `could do`. | `must do` |
| **`Assignees`** | Ma trận trách nhiệm RACI (`04_raci`) | Gán đầy đủ người giữ **`R`** (trực tiếp làm) và PM (`@ngaciu136` giữ **`A`** để giám sát); riêng `1.5.1`–`1.5.3` giao độc lập `A/R` cho QA (`@tienanhpham60-jpg`). | `@duteso`, `@ngaciu136` |
| **`Body`** | Từ điển WBS & Tiêu chí nghiệm thu | Gồm **03 phần cố định**: (1) Thông tin WBS & Phân công RACI, (2) Mô tả công việc, (3) Đầu ra & Tiêu chí nghiệm thu dạng checklist `- [ ]`. | Đủ 3 phần, có checklist 3 ý đo lường (`< 5 giây`, `200+ SV`, `100%` ràng buộc cứng) |

### Mẫu mô tả chuẩn (Issue Body Template) dùng chung cho toàn nhóm

```markdown
### Thông tin WBS & Phân công
- **Mã WBS:** `<Mã WBS, VD: 1.2.3>` (Giai đoạn `<1.x – Tên giai đoạn>`)
- **Sản phẩm bàn giao liên quan:** `<D01–D08>`
- **Phân công RACI:**
  - **Responsible (R):** `<Họ tên (@github_handle)>`
  - **Accountable (A):** `<Họ tên (@github_handle)>`
  - **Consulted (C):** `<Danh sách thành viên góp ý>`

### Mô tả công việc
<Lấy đúng nội dung "Mô tả công việc" tương ứng trong tài liệu 03_wbs_phan_ra_cong_viec.md>

### Đầu ra & Tiêu chí nghiệm thu
- [ ] <Chuyển hóa ý "Đầu ra dự kiến" trong 03_wbs_phan_ra_cong_viec.md thành đầu việc kiểm chứng được>
- [ ] Cập nhật tiến độ, đẩy commit lên nhánh `nhom11-66httt1` và kiểm duyệt qua cổng QA/PM trước khi chuyển `Done`.
```

### Quy ước liên kết Commit / Pull Request với GitHub Issues

1. **Cú pháp commit chuẩn cho giai đoạn ánh xạ GitHub Projects:**
   ```bash
   git commit -m "docs(nhom11-66httt1): [task02] <mo ta ngan gon thay doi>"
   ```
2. **Tham chiếu Issue trong thông điệp commit hoặc mô tả PR:**
   - Khi đang thực hiện công việc thuộc thẻ nào, gắn `Refs #<số_issue>` (ví dụ: `Refs #4`) để lưu vết lịch sử.
   - Chỉ sử dụng từ khóa tự động đóng thẻ (`Closes #<số_issue>`) trong Pull Request hoặc commit đã được QA (`@tienanhpham60-jpg`) và PM (`@ngaciu136`) xác nhận đạt 100% checklist nghiệm thu.
3. **Tính toàn vẹn kho lưu trữ:** Mọi tài liệu minh chứng liên kết với Issues bắt buộc nằm trọn vẹn trong `nhom11-66httt1/`; tuyệt đối không thao tác ngoài thư mục nhóm hoặc commit trực tiếp vào `main`.
