# 04. Kịch Bản Demo Và Checklist Nghiệm Thu Ánh Xạ GitHub Projects

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Phạm Tiến Anh — MSSV: `2451160747` — Vai trò: `Thành viên (QA / Quản lý rủi ro)` (`@tienanhpham60-jpg`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Danh sách nhóm và phân công nhiệm vụ (danhsachnhom.md)](../../../danhsachnhom.md)
  - [Cấu trúc phân rã công việc WBS (03_wbs_phan_ra_cong_viec.md)](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md)
  - [Ma trận trách nhiệm RACI và kiểm soát phạm vi (04_raci_va_kiem_soat_pham_vi.md)](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)
  - [Thiết lập GitHub Project và quy ước ánh xạ (01_thiet_lap_github_project_va_quy_uoc.md)](./01_thiet_lap_github_project_va_quy_uoc.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](./02_bang_anh_xa_wbs_issues.md)
  - [Phân công, tiến độ và kiểm soát phạm vi trên GitHub Projects (03_phan_cong_tien_do_va_kiem_soat_pham_vi.md)](./03_phan_cong_tien_do_va_kiem_soat_pham_vi.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.0`

---

## 1. Checklist 4 bước chuẩn bị môi trường trước khi trình diễn / quay video TH2

Trước khi thuyết trình trực tiếp hoặc quay video minh chứng bài **TH2 — Ánh xạ phạm vi dự án NCKH vào GitHub Projects**, người điều phối/thành viên trình diễn thực hiện kiểm tra nhanh 04 bước kỹ thuật sau:

1. **Kiểm tra tên bảng GitHub Project:** Xác nhận tiêu đề bảng hiển thị chính xác **`nhom11-66httt1 QLDA`** tại `https://github.com/users/ngaciu136/projects/10`, đồng bộ 100% với tên nhánh và thư mục `nhom11-66httt1`.
2. **Bật đầy đủ trường thông tin trên thẻ (`Board View`):** Mở tab **`Board`** → chọn **`View`** (góc trên bên phải) → **`Fields`** → bật **`Labels`**, **`Assignees`** và **`Status`** để nhãn ưu tiên MoSCoW (`must do`, `should do`, `could do`) cùng thành viên phụ trách hiển thị trực quan ngay trên từng thẻ.
3. **Xác nhận trạng thái các thẻ chuẩn trước giờ demo:**
   - Cột **`Backlog`** (`1`): Giữ cố định **`#1`** (`1.4.12 – AI gợi ý phòng phù hợp`, nhãn `could do`).
   - Cột **`Todo`** (`25`): Giữ **`#4`** (`1.2.2 Thu thập và phân tích yêu cầu chức năng`) tại cột `Todo` để thực hiện thao tác kéo trực tiếp lúc đang trình diễn.
   - Cột **`In Progress`** (`2`): Đặt sẵn **`#2`** (`1.1.4`) và **`#3`** (`1.2.1`).
   - Cột **`Testing`** (`0`): Trống (đang chờ đầu ra từ `#2`, `#3`).
   - Cột **`Done`** (`3`): Hiển thị **`#30`** (`1.1.1`), **`#31`** (`1.1.2`), **`#32`** (`1.1.3`) ở trạng thái `Closed`.
4. **Canh tỷ lệ hiển thị trình duyệt:** Đặt mức zoom trình duyệt **`90% – 100%`** trên màn hình rộng để quan sát gọn các cột Kanban; kiểm tra thao tác cuộn ngang sang phải tới cột **`Done`** và mở thử thẻ `#4` để bảo đảm kết nối GitHub ổn định.

---

## 2. Kịch bản trình diễn trực tiếp (Live Demo Workflow — 4 bước)

Mục tiêu của kịch bản trình diễn là **chứng minh trực tiếp tính đồng bộ 100%** giữa hồ sơ WBS/RACI tĩnh trên nhánh `nhom11-66httt1` và bảng điều phối công việc động trên GitHub Projects.

### Bảng 2.1. Kịch bản thao tác Live Demo 4 bước

| Bước | Tên bước thực hiện | Đường dẫn / URL thao tác | Thao tác chi tiết trên màn hình | Kết quả & Minh chứng kỳ vọng | Phụ trách gợi ý |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Kiểm chứng hồ sơ nguồn trên Repo** | `github.com/ngaciu136/project-qldacnttt/tree/nhom11-66httt1` | - Mở đúng nhánh `nhom11-66httt1` và thư mục `projects/01-nckh/01-pham-vi-du-an/`.<br>- Chỉ nhanh tệp `03_wbs_phan_ra_cong_viec.md` (31 gói WBS) và `04_raci_va_kiem_soat_pham_vi.md`.<br>- Mở lịch sử `Commits` trên nhánh nhóm. | Chứng minh 100% hồ sơ nằm đúng nhánh nhóm; **4/4 thành viên** đều có commit cá nhân hợp lệ. | Vũ Thị Nga (`@ngaciu136`) |
| **2** | **Kiểm chứng danh sách 31 Issues** | `github.com/ngaciu136/project-qldacnttt/issues` | - Cho xem tổng quan **28 Open · 3 Closed** (`31` Issues).<br>- Thực hiện lọc theo nhãn **`must do` / `should do` / `could do`**.<br>- Thực hiện lọc theo **`Assignee`** (`@rainlyyy`, `@duteso`, `@tienanhpham60-jpg`). | Chứng minh không có Issue vô chủ; số lượng và người phụ trách khớp 100% với WBS và RACI. | Nguyễn Thạc Gia Huy (`@rainlyyy`) |
| **3** | **Trình diễn bảng Kanban 5 cột & Thẻ trọng tâm** | `github.com/users/ngaciu136/projects/10` | - Giới thiệu bố cục 5 cột (`Backlog`, `Todo`, `In Progress`, `Testing`, `Done`) đã bật `Labels` & `Assignees`.<br>- Cuộn ngang mở xem chi tiết 3 thẻ đại diện: `#30` (`Done`), `#15` (`Todo` — thuật toán `1.4.6`), `#1` (`Backlog` — kiểm soát Scope Creep). | Chứng minh cấu trúc 3 phần chuẩn trong thân Issue và quyết định giữ `#1` tại `Backlog` để bảo vệ lõi MVP. | Dương Thế Sơn (`@duteso`) |
| **4** | **Thao tác kéo thả cập nhật tiến độ trực tiếp** | `github.com/users/ngaciu136/projects/10` | - Chọn thẻ **`#4` (`1.2.2 Thu thập và phân tích yêu cầu chức năng`)** đang ở cột `Todo`.<br>- Kéo thả trực tiếp thẻ `#4` từ cột **`Todo` → `In Progress`**. | Bộ đếm cột cập nhật tức thì trên giao diện: **`Todo`: `25 → 24`** và **`In Progress`: `2 → 3`**; phản ánh đúng quy trình vận hành thực tế. | Dương Thế Sơn (`@duteso`) |

---

## 3. Bảng checklist đối chiếu nghiệm thu bài TH2 (`GH01`–`GH10`)

### 3.1. Đối chiếu tổng thể 03 mục yêu cầu cốt lõi của đề bài TH2

| Mục | Yêu cầu cốt lõi của bài TH2 | Trạng thái | Minh chứng xác thực của Nhóm 11 (`nhom11-66httt1`) |
| :-: | :--- | :---: | :--- |
| **01** | Phân tích và liệt kê các đầu việc, nhiệm vụ cụ thể trong phạm vi dự án NCKH. | **Đạt 100%** | Hoàn thiện 04 tệp phạm vi Task 01 (`01`–`04`); WBS 3 cấp phân rã thành **06 giai đoạn** và **31 gói công việc** gắn đủ 08 đầu ra `D01`–`D08`. |
| **02** | Tạo GitHub Project mới và thiết lập các bảng (boards), cột (columns) phù hợp. | **Đạt 100%** | Khởi tạo bảng **`nhom11-66httt1 QLDA`** với **05 cột Kanban** (`Backlog`, `Todo`, `In Progress`, `Testing`, `Done`), ánh xạ **1:1** sang **31 Issues** và bộ nhãn **MoSCoW**. |
| **03** | Phân công nhiệm vụ cho từng thành viên, cập nhật tiến độ và báo cáo kết quả. | **Đạt 100%** | `Assignees` khớp **100% vai trò `R`** trong ma trận RACI (`0` thẻ vô chủ); đóng `3` thẻ `Done` (`D03`: `#30`–`#32`), đang thực hiện `2` thẻ `In Progress` (`#2`, `#3`) + `1` thẻ demo (`#4`), và 4/4 thành viên có commit trên nhánh nhóm. |

### 3.2. Checklist kiểm tra chất lượng chi tiết (`GH01`–`GH10`)

| Mã kiểm tra | Tiêu chí kiểm tra QA | Điều kiện đạt chuẩn | Kết quả kiểm chứng | Ghi chú & Bằng chứng đối chiếu |
| :---: | :--- | :--- | :---: | :--- |
| **`GH01`** | Cấu trúc thư mục & nhánh làm việc | Toàn bộ hồ sơ nằm trong `nhom11-66httt1/projects/01-nckh/`, làm việc trên nhánh `nhom11-66httt1`, không sửa tệp gốc ngoài thư mục nhóm. | **Đạt** | Đã kiểm chứng cây thư mục và `git status` trên nhánh `nhom11-66httt1`. |
| **`GH02`** | Độ phủ ánh xạ `WBS ↔ Issues` | Đúng **31 Issues** khớp 1:1 với **31 gói WBS Cấp 3** (`1.1.1`–`1.6.3`), không bỏ sót gói nào. | **Đạt** | Bảng ánh xạ tại [02_bang_anh_xa_wbs_issues.md](./02_bang_anh_xa_wbs_issues.md) đủ `31/31` gói (`#1`–`#25`, `#27`–`#32`). |
| **`GH03`** | Cấu trúc bảng Kanban 5 cột | Có đủ 5 cột `Backlog`, `Todo`, `In Progress`, `Testing`, `Done` phản ánh vòng đời có cổng kiểm duyệt QA. | **Đạt** | Cổng `Testing` gắn vai trò rà soát của QA (`@tienanhpham60-jpg`). |
| **`GH04`** | Chuẩn hóa nhãn ưu tiên MoSCoW | Mọi Issue gắn đúng 01 nhãn MoSCoW (`must do`, `should do`, `could do`), chặn `OS1`–`OS6` (`won't do = 0`). | **Đạt** | Thống kê thực tế trên repo: `26 must do`, `4 should do`, `1 could do`, `0 won't do`. |
| **`GH05`** | Khớp phân công `RACI ↔ Assignees` | 100% người giữ `R` trong RACI được gán tương ứng trên GitHub Issues; `0` thẻ unassigned. | **Đạt** | Huy `17/17`, Sơn `13/13`, Tiến Anh `7/7`, Nga `4/4 R` (`26/28 A`); `0` thẻ vô chủ. |
| **`GH06`** | Chuẩn nội dung 08 Issues trọng tâm | Các Issue đã hoàn thành, đang chạy và đại diện demo/backlog có đủ 3 phần (WBS/RACI, Mô tả, Checklist). | **Đạt** | Đã hoàn thiện đủ Body chuẩn cho `#1`, `#2`, `#3`, `#4`, `#15`, `#30`, `#31`, `#32`. |
| **`GH07`** | Nghiệm thu sản phẩm bàn giao `D03` | Các thẻ thuộc Task 01 được kiểm duyệt, chuyển sang cột `Done` và đóng (`Closed`) trên GitHub. | **Đạt** | `#30`, `#31`, `#32` ở trạng thái `Closed` và nằm tại cột `Done`. |
| **`GH08`** | Kiểm soát Scope Creep thực tế | Tính năng mở rộng tùy chọn (`1.4.12`) không chen vào hàng đợi cốt lõi, giữ tại `Backlog` với lý do rõ ràng. | **Đạt** | Issue `#1` gắn nhãn `could do`, giữ tại `Backlog` kèm đánh giá tác động. |
| **`GH09`** | Tuân thủ bảo mật & quy chuẩn Git | Không chứa dữ liệu cá nhân nhạy cảm thật, không đưa tệp rác (`.env`, `~$*`, `node_modules/`), đủ commit 4/4 thành viên. | **Đạt** | Kiểm chứng lịch sử commit trên nhánh `nhom11-66httt1` ghi nhận đủ 4 tác giả. |
| **`GH10`** | Sẵn sàng kịch bản Live Demo | Có checklist 4 bước chuẩn bị và kịch bản demo 4 bước rõ đường dẫn, thao tác và kết quả kỳ vọng. | **Đạt** | Thẻ `#4` giữ tại `Todo` sẵn sàng kéo sang `In Progress` khi trình diễn. |

---

## 4. Ghi nhận điểm cần hoàn thiện tiếp theo (Minor Findings & Action Items)

Qua quá trình rà soát thực tế giữa kho GitHub `ngaciu136/project-qldacnttt` và bộ hồ sơ `01-pham-vi-du-an` / `03-uoc-luong-nguon-luc`, QA ghi nhận **03 điểm cần bổ sung tiếp** (không ảnh hưởng mốc nghiệm thu TH2 nhưng bắt buộc hoàn tất trước khi triển khai giai đoạn `1.3`–`1.4`):

| Mã phát hiện | Mô tả hiện trạng thực tế | Mức độ | Biện pháp khắc phục cụ thể | Phụ trách | Thời hạn hoàn thành |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **`MF01`** | **23/31 Issues** (`#5`–`#14`, `#16`–`#25`, `#27`–`#29`) hiện mới có tiêu đề, nhãn và `Assignees`, chưa điền phần thân (Body) chi tiết trên GitHub. | Trung bình | Áp dụng khung mẫu 03 phần tại Mục 4 của [File 01](./01_thiet_lap_github_project_va_quy_uoc.md) và Từ điển WBS để điền đủ mô tả + checklist nghiệm thu trước khi kéo bất kỳ thẻ nào sang `In Progress`. | Thành viên giữ `R` của từng thẻ | Trước khi bắt đầu từng giai đoạn `1.2`–`1.6` |
| **`MF02`** | Hai Issue [`#1`](https://github.com/ngaciu136/project-qldacnttt/issues/1) (`1.4.12`) và [`#27`](https://github.com/ngaciu136/project-qldacnttt/issues/27) (`1.6.1`) chưa gắn `@ngaciu136` vào `Assignees` dù PM giữ vai trò `A` trong bảng RACI. | Thấp | Bổ sung `@ngaciu136` vào `Assignees` của `#1` và `#27` để thống nhất quy chuẩn hiển thị vai trò giám sát `A` trên 28/28 thẻ thuộc trách nhiệm PM. | Vũ Thị Nga (`@ngaciu136`) | Ngay trong đợt cập nhật Board sau Task 03 |
| **`MF03`** | Bảng GitHub Project chưa gắn **06 Milestones (`M1`–`M6`)** theo lịch trình 14 tuần sau cân bằng và trường **`Estimate` (giờ PERT)**. | Trung bình | Tạo 06 Milestones theo cấu trúc `[2.0, 1.5, 1.5, 5.0, 2.5, 1.5]` tuần, gán `Estimate` từ cột `E` của bảng PERT, kéo sớm `#21` (`1.5.1`) sang `M4` và bổ sung `Assignees` cho các gói `Pair Work` theo Mục 6 của [File 03 Task 03](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md). | Vũ Thị Nga & Phạm Tiến Anh | Trước khi khởi động Giai đoạn `1.3` (`M3`) |
