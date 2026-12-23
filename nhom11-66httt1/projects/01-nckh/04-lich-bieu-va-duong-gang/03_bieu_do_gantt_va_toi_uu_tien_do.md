# 03. Biểu Đồ Gantt, Schedule Baseline Và Đồng Bộ GitHub Roadmap

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` — Vai trò: `Nhóm trưởng (PM)` (`@ngaciu136`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Quan hệ phụ thuộc và thời lượng (01_quan_he_phu_thuoc_va_thoi_luong.md)](./01_quan_he_phu_thuoc_va_thoi_luong.md)
  - [Mạng công việc và đường găng CPM (02_mang_cong_viec_va_duong_gang_cpm.md)](./02_mang_cong_viec_va_duong_gang_cpm.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.2` *(Hoàn chỉnh — Đã đồng bộ 100% số nguyên ngày lịch theo File 01 & File 02)*

---

## 1. Quy ước quy đổi lịch và biểu đồ Gantt sơ bộ theo CPM (Trước tối ưu)

### 1.1. Quy ước mốc thời gian quy đổi từ bảng CPM

- **Ngày khởi đầu (`Mốc 0`):** `2026-12-05` (`00:00` ngày 05/12/2026), khớp thời điểm khởi tạo kho lưu trữ và mốc bắt đầu trên bảng **`nhom11-66httt1 QLDA`**.
- **Thời lượng `D`:** Dùng thống nhất **số nguyên ngày lịch** theo công thức chuẩn $D = \lceil 7 \times E / H \rceil$ từ File `01` và File `02`.
- **Hạn cuối mục tiêu (14 tuần = `98` ngày lịch):** kết thúc hết ngày **`2027-03-12`** (`Mốc 98`).
- **Quy đổi ngày lịch cho GitHub Projects & Mermaid Gantt:**
  - `Start Date` = `2026-12-05 + ES` ngày.
  - `Target Date` *(bao gồm ngày cuối làm việc trên GitHub)* = `2026-12-05 + (EF - 1)` ngày.
  - Trong cú pháp `mermaid` `gantt`, tham số ngày kết thúc là **mốc đóng (exclusive)** nên viết bằng `2026-12-05 + EF` ngày (tức `Target Date + 1 ngày`) để thanh Gantt hiển thị đúng `D` ngày lịch thực tế; toàn bộ gói thuộc đường găng (`TF = 0`) được đánh dấu từ khóa **`crit`**.

### 1.2. Biểu đồ Gantt sơ bộ khớp 100% bảng CPM (`116` ngày — vượt hạn `18` ngày)

Biểu đồ dưới đây phản ánh chính xác `ES`, `EF` và **17 gói đường găng (`TF = 0`)** trong [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md) trước khi tối ưu:
`1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.2 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.9 → 1.4.11 → 1.5.2 → 1.5.4 → 1.5.5 → 1.6.2 → 1.6.3`

```mermaid
gantt
    title Biểu đồ Gantt sơ bộ theo CPM (116 ngày: 05/12/2026 - 30/03/2027)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1 - Khởi động và Kế hoạch
    1.1.1 Phạm vi (Issue 30) [TF=0]            :crit, w111, 2026-12-05, 2026-12-09
    1.1.2 Bên liên quan (Issue 31)              :w112, 2026-12-05, 2026-12-08
    1.1.3 Kế hoạch (Issue 32)                   :w113, 2026-12-09, 2026-12-15
    1.1.4 Agent-first IDE (Issue 2)             :w114, 2026-12-15, 2026-12-21

    section M2 - Khảo sát và Phân tích
    1.2.1 Khảo sát (Issue 3) [TF=0]             :crit, w121, 2026-12-09, 2026-12-13
    1.2.2 Chức năng (Issue 4) [TF=0]            :crit, w122, 2026-12-13, 2026-12-23
    1.2.3 Phi chức năng (Issue 5)               :w123, 2026-12-13, 2026-12-19
    1.2.4 Ưu tiên (Issue 6) [TF=0]              :crit, w124, 2026-12-23, 2026-12-28

    section M3 - Thiết kế hệ thống
    1.3.1 Kiến trúc và ERD (Issue 7)            :w131, 2026-12-28, 2027-01-04
    1.3.2 Giao diện (Issue 8)                   :w132, 2026-12-28, 2027-01-07
    1.3.3 Phân quyền (Issue 9) [TF=0]           :crit, w133, 2026-12-28, 2027-01-06

    section M4 - Phát triển và Dữ liệu mẫu
    1.4.1 Tài khoản (Issue 10) [TF=0]           :crit, w141, 2027-01-06, 2027-01-14
    1.4.2 Hồ sơ SV (Issue 11) [TF=0]            :crit, w142, 2027-01-14, 2027-01-22
    1.4.3 Phòng (Issue 12)                      :w143, 2027-01-14, 2027-01-23
    1.4.4 Đăng ký (Issue 13) [TF=0]             :crit, w144, 2027-01-22, 2027-01-31
    1.4.5 Duyệt hồ sơ (Issue 14) [TF=0]         :crit, w145, 2027-01-31, 2027-02-05
    1.4.6 Xếp phòng (Issue 15) [TF=0]           :crit, w146, 2027-02-05, 2027-02-14
    1.4.7 Sức chứa (Issue 16)                   :w147, 2027-01-23, 2027-02-02
    1.4.8 Tra cứu (Issue 17)                    :w148, 2027-02-14, 2027-02-20
    1.4.9 Chuyển phòng (Issue 18) [TF=0]        :crit, w149, 2027-02-14, 2027-02-22
    1.4.10 Thông báo (Issue 19)                 :w1410, 2027-02-20, 2027-02-26
    1.4.11 Thống kê (Issue 20) [TF=0]           :crit, w1411, 2027-02-22, 2027-03-04
    1.4.12 AI gợi ý (Issue 1 - Backlog)         :w1412, 2027-01-31, 2027-02-06
    1.5.1 Dữ liệu mẫu (Issue 21)                :w151, 2027-01-06, 2027-01-17

    section M5 - Kiểm thử và Đánh giá IDE
    1.5.2 Tích hợp (Issue 22) [TF=0]            :crit, w152, 2027-03-04, 2027-03-11
    1.5.3 Hiệu năng (Issue 23)                  :w153, 2027-02-14, 2027-02-20
    1.5.4 Sửa lỗi (Issue 24) [TF=0]             :crit, w154, 2027-03-11, 2027-03-18
    1.5.5 Đánh giá IDE (Issue 25) [TF=0]        :crit, w155, 2027-03-18, 2027-03-24

    section M6 - Triển khai và Nghiệm thu
    1.6.1 Triển khai (Issue 27)                 :w161, 2027-03-18, 2027-03-22
    1.6.2 Báo cáo (Issue 28) [TF=0]             :crit, w162, 2027-03-24, 2027-03-28
    1.6.3 Nghiệm thu (Issue 29) [TF=0]          :crit, w163, 2027-03-28, 2027-03-31
```

> **Nhận xét:** Theo lịch CPM cơ sở tại File `02`, dự án kết thúc vào cuối ngày **`2027-03-30`** (`116` ngày lịch), trễ **`18` ngày** so với hạn cuối ngày `2027-03-12` (`98` ngày), đồng thời phát sinh xung đột nhân lực cục bộ (Nga trùng `1.1.3` & `1.2.1` từ mốc `4`; Tiến Anh trùng `1.4.8` & `1.5.3` từ mốc `71`; Sơn trùng `1.1.4` & `1.2.2`; Huy trùng `1.5.5` & `1.6.1`).

---

## 2. Tối ưu tiến độ (Schedule Compression) và cân bằng lịch cá nhân

Để rút ngắn tổng thời lượng từ **`116` ngày về `≤ 98` ngày (`2027-03-12`)** mà vẫn giữ nguyên giờ công PERT (`343,17` giờ) và không tăng chi phí (`0 VNĐ`), nhóm áp dụng đồng thời **03 biện pháp Fast-Tracking** kết hợp **Resource Smoothing**:

### 2.1. Rút ngắn đường găng bằng thực hiện song song (Fast-Tracking)

| Biện pháp Fast-Tracking | Thay đổi quan hệ phụ thuộc | Mức rút ngắn | Cơ sở kỹ thuật & Kiểm soát rủi ro |
| :--- | :--- | :---: | :--- |
| **FT-01:** Tách nhánh *Thống kê (`1.4.11`)* khỏi *Chuyển phòng (`1.4.9`)* | `1.4.11` chỉ phụ thuộc **`1.4.6, 1.4.7`** (thay vì `1.4.9`); bổ sung `1.4.9` vào đầu vào của `1.5.2` (*Tích hợp*) | **`-6` ngày** (`116 → 110`) | Đúng đề xuất tại Mục 7 của File `02`: thống kê tỷ lệ lấp đầy đọc trạng thái phòng/giường từ kết quả xếp phòng (`1.4.6`) và sức chứa (`1.4.7`), không chờ lịch sử chuyển phòng (`1.4.9`). |
| **FT-02:** Chạy song song *Đăng ký KTX (`1.4.4`)* với *Hồ sơ SV (`1.4.2`)* | `1.4.4` phụ thuộc **`1.3.2, 1.4.1`** (thay vì chờ `1.4.2`); `1.4.5` (*Duyệt hồ sơ*) chờ cả **`1.4.2, 1.4.4`** | **`-8` ngày** (`110 → 102`) | Sau khi chốt giao diện (`1.3.2`), tài khoản (`1.4.1`) và lược đồ DB (`1.3.1`), Huy làm song song API/form đăng ký (`1.4.4`) trong lúc Nga làm CRUD hồ sơ SV (`1.4.2`); cả hai hội tụ tại `1.4.5`. |
| **FT-03:** Gối đầu *Báo cáo (`1.6.2`)* với *Đánh giá IDE (`1.5.5`)* | Đổi `1.5.5 → 1.6.2` thành `SS + 2` (viết song song phần lý thuyết, HDSD & kết quả hệ thống khi `1.5.5` đang tổng hợp số liệu IDE) | **`-4` ngày** (`102 → 98`) | Phần HDSD và chương tổng quan/thiết kế/triển khai của báo cáo NCKH đã có thể biên soạn ngay khi hoàn tất sửa lỗi (`1.5.4`); chỉ cần ghép bảng số liệu IDE cuối cùng từ `1.5.5` trước khi chốt `1.6.2`. *(Đề xuất cập nhật bổ sung `SS+2` vào bảng PDM ở File `01`/`02` nếu nhóm chốt phương án này.)* |

**Kết quả sau Fast-Tracking (`FT-01 + FT-02 + FT-03`):** Tổng thời lượng mạng CPM giảm từ **`116` ngày xuống còn `98` ngày** (rút ngắn đúng **`18` ngày**, hoàn thành cuối ngày **`2027-03-12`**, khớp hạn cuối 14 tuần).

### 2.2. Cân bằng lịch từng thành viên trong vùng dự trữ (`Resource Smoothing`)

Sau khi chạy lại CPM trên mạng đã tối ưu (`98` ngày), các gói không găng (`TF > 0`) bị trùng nhân lực được dời lịch **bên trong độ dự trữ toàn phần** để không làm trễ mốc `98`:

| Thành viên | Xung đột lịch ban đầu | Gói được dời & Khoảng dời | Độ dự trữ cho phép | Trạng thái sau điều chỉnh |
| :--- | :--- | :--- | :---: | :--- |
| **Nga** | `1.1.3` (`4–10`) trùng `1.2.1` (`4–8`) | Dời **`1.1.3`** sang **`8–14`** | `TF = 9` (`LF = 19`) | Hết trùng với `1.2.1`; giữ đủ quỹ cho `1.1.4`. |
| **Dương Thế Sơn** | `1.1.4` (`14–20`) trùng `1.2.2` (`8–18`) | Dời **`1.1.4`** sang **`18–24`** | `TF = 9` (`LF = 25`) | Hết trùng với `1.2.2`; `1.3.1` (`24–31`) vẫn xong trước `1.4.1` (`32`). |
| **Phạm Tiến Anh** | `1.2.3` (`8–14`) trùng `1.1.3` (`8–14`) | Dời **`1.2.3`** sang **`12–18`** *(hoặc chia sẻ Huy)* | `TF = 4` (`LF = 18`) | Giảm chồng lấn; vẫn xong đúng mốc `18` trước `1.2.4`. |
| **Phạm Tiến Anh** | `1.5.3` (`63–69`) trùng `1.4.8` (`63–69`) | Dời **`1.5.3`** sang **`75–81`** | `TF = 13` (`LF = 82`) | Hết trùng với `1.4.8` & `1.4.10`; xong trước `1.5.4` (`82`). |
| **Nguyễn Thạc Gia Huy** | `1.6.1` (`89–93`) trùng `1.5.5` (`89–95`) | Dời **`1.6.1`** sang **`91–95`** | `TF = 6` (`LF = 95`) | Vẫn hoàn tất trước nút cuối `1.6.3` (`95`). |
| **Nga & Sơn** | `1.4.12` (*AI gợi ý*, `Backlog`) trùng `1.4.5–1.4.7` | Giữ `Backlog` (`Could Have`); nếu kích hoạt xếp **`69–75`** | `TF = 20` (`LF = 75`) | Không chạm đường găng; tạm hoãn theo File `02` giúp giảm thêm `13` giờ công. |

> **Đường găng của Schedule Baseline (16 gói có `TF = 0`, tổng `98` ngày sau `FT-01 + FT-02 + FT-03`):**
> `1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.8 → 1.4.10 → 1.5.2 → 1.5.4 → 1.5.5 → (SS+2) 1.6.2 → 1.6.3`

---

## 3. Chốt Schedule Baseline bằng Mermaid Gantt (`98` ngày: `05/12/2026` – `12/03/2027`)

Biểu đồ dưới đây là **Schedule Baseline chính thức** của Nhóm 11: khớp 100% số nguyên ngày lịch sau tối ưu và khớp tuyệt đối với Bảng 4.1 (mỗi ngày kết thúc trên Mermaid là mốc đóng `Target Date + 1 ngày`), đánh dấu `crit` cho toàn bộ **16 gói trên đường găng (`TF = 0`)**, kết thúc cuối ngày **`2027-03-12`** (đạt mục tiêu 14 tuần):

```mermaid
gantt
    title Schedule Baseline - Dự án NCKH Nhóm 11 (98 ngày: 05/12/2026 - 12/03/2027)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1 - Khởi động và Kế hoạch
    1.1.1 Phạm vi (Issue 30) [TF=0]            :crit, b111, 2026-12-05, 2026-12-09
    1.1.2 Bên liên quan (Issue 31)              :b112, 2026-12-05, 2026-12-08
    1.1.3 Kế hoạch (Issue 32)                   :b113, 2026-12-13, 2026-12-19
    1.1.4 Agent-first IDE (Issue 2)             :b114, 2026-12-23, 2026-12-29

    section M2 - Khảo sát và Phân tích
    1.2.1 Khảo sát (Issue 3) [TF=0]             :crit, b121, 2026-12-09, 2026-12-13
    1.2.2 Chức năng (Issue 4) [TF=0]            :crit, b122, 2026-12-13, 2026-12-23
    1.2.3 Phi chức năng (Issue 5)               :b123, 2026-12-17, 2026-12-23
    1.2.4 Ưu tiên (Issue 6) [TF=0]              :crit, b124, 2026-12-23, 2026-12-28

    section M3 - Thiết kế hệ thống
    1.3.1 Kiến trúc và ERD (Issue 7)            :b131, 2026-12-29, 2027-01-05
    1.3.2 Giao diện (Issue 8)                   :b132, 2026-12-28, 2027-01-07
    1.3.3 Phân quyền (Issue 9) [TF=0]           :crit, b133, 2026-12-28, 2027-01-06

    section M4 - Phát triển và Dữ liệu mẫu
    1.4.1 Tài khoản (Issue 10) [TF=0]           :crit, b141, 2027-01-06, 2027-01-14
    1.4.2 Hồ sơ SV (Issue 11)                   :b142, 2027-01-14, 2027-01-22
    1.4.3 Phòng (Issue 12)                      :b143, 2027-01-14, 2027-01-23
    1.4.4 Đăng ký (Issue 13) [TF=0]             :crit, b144, 2027-01-14, 2027-01-23
    1.4.5 Duyệt hồ sơ (Issue 14) [TF=0]         :crit, b145, 2027-01-23, 2027-01-28
    1.4.6 Xếp phòng (Issue 15) [TF=0]           :crit, b146, 2027-01-28, 2027-02-06
    1.4.7 Sức chứa (Issue 16)                   :b147, 2027-01-23, 2027-02-02
    1.4.8 Tra cứu (Issue 17) [TF=0]             :crit, b148, 2027-02-06, 2027-02-12
    1.4.9 Chuyển phòng (Issue 18)               :b149, 2027-02-06, 2027-02-14
    1.4.10 Thông báo (Issue 19) [TF=0]          :crit, b1410, 2027-02-12, 2027-02-18
    1.4.11 Thống kê (Issue 20)                  :b1411, 2027-02-06, 2027-02-16
    1.4.12 AI gợi ý (Issue 1 - Backlog)         :b1412, 2027-02-12, 2027-02-18
    1.5.1 Dữ liệu mẫu (Issue 21)                :b151, 2027-01-06, 2027-01-17

    section M5 - Kiểm thử và Đánh giá IDE
    1.5.2 Tích hợp (Issue 22) [TF=0]            :crit, b152, 2027-02-18, 2027-02-25
    1.5.3 Hiệu năng (Issue 23)                  :b153, 2027-02-18, 2027-02-24
    1.5.4 Sửa lỗi (Issue 24) [TF=0]             :crit, b154, 2027-02-25, 2027-03-04
    1.5.5 Đánh giá IDE (Issue 25) [TF=0]        :crit, b155, 2027-03-04, 2027-03-10

    section M6 - Triển khai và Nghiệm thu
    1.6.1 Triển khai (Issue 27)                 :b161, 2027-03-06, 2027-03-10
    1.6.2 Báo cáo (Issue 28) [TF=0]             :crit, b162, 2027-03-06, 2027-03-10
    1.6.3 Nghiệm thu (Issue 29) [TF=0]          :crit, b163, 2027-03-10, 2027-03-13
```

---

## 4. Đồng bộ ngược lên GitHub Projects Roadmap (`projects/10`)

### 4.1. Bảng ánh xạ `Start Date`, `Target Date` và nhãn `critical-path` cho 100% Issues (31/31)

| WBS | Issue | Công việc | Milestone | Ngày bắt đầu (`Start`) | Ngày kết thúc (`Target`) | Thời lượng (`D`) | `TF` (ngày) | Nhãn đường găng |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | `#30` | Phạm vi | `M1` | `2026-12-05` | `2026-12-08` | `4` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.1.2 | `#31` | Bên liên quan | `M1` | `2026-12-05` | `2026-12-07` | `3` | `1` | — |
| 1.1.3 | `#32` | Kế hoạch | `M1` | `2026-12-13` | `2026-12-18` | `6` | `5` *(đã dời)* | — |
| 1.1.4 | `#2` | Agent-first IDE | `M1` | `2026-12-23` | `2026-12-28` | `6` | `1` *(đã dời)* | — |
| **1.2.1** | `#3` | Khảo sát | `M2` | `2026-12-09` | `2026-12-12` | `4` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.2.2** | `#4` | Chức năng | `M2` | `2026-12-13` | `2026-12-22` | `10` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.2.3 | `#5` | Phi chức năng | `M2` | `2026-12-17` | `2026-12-22` | `6` | `0` *(đã dời)* | — |
| **1.2.4** | `#6` | Ưu tiên | `M2` | `2026-12-23` | `2026-12-27` | `5` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.3.1 | `#7` | Kiến trúc & ERD | `M3` | `2026-12-29` | `2027-01-04` | `7` | `1` *(đã dời)* | — |
| 1.3.2 | `#8` | Giao diện | `M3` | `2026-12-28` | `2027-01-06` | `10` | `7` | — |
| **1.3.3** | `#9` | Phân quyền | `M3` | `2026-12-28` | `2027-01-05` | `9` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.4.1** | `#10` | Tài khoản | `M4` | `2027-01-06` | `2027-01-13` | `8` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.4.2 | `#11` | Hồ sơ SV | `M4` | `2027-01-14` | `2027-01-21` | `8` | `1` | — |
| 1.4.3 | `#12` | Phòng | `M4` | `2027-01-14` | `2027-01-22` | `9` | `4` | — |
| **1.4.4** | `#13` | Đăng ký | `M4` | `2027-01-14` | `2027-01-22` | `9` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.4.5** | `#14` | Duyệt hồ sơ | `M4` | `2027-01-23` | `2027-01-27` | `5` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.4.6** | `#15` | Xếp phòng | `M4` | `2027-01-28` | `2027-02-05` | `9` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.4.7 | `#16` | Sức chứa | `M4` | `2027-01-23` | `2027-02-01` | `10` | `4` | — |
| **1.4.8** | `#17` | Tra cứu | `M4` | `2027-02-06` | `2027-02-11` | `6` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.4.9 | `#18` | Chuyển phòng | `M4` | `2027-02-06` | `2027-02-13` | `8` | `4` | — |
| **1.4.10** | `#19` | Thông báo | `M4` | `2027-02-12` | `2027-02-17` | `6` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.4.11 | `#20` | Thống kê | `M4` | `2027-02-06` | `2027-02-15` | `10` | `2` | — |
| 1.4.12 | `#1` | AI gợi ý *(Backlog)* | `M4` | `2027-02-12` | `2027-02-17` | `6` | `20` | — *(Backlog / Could Have)* |
| 1.5.1 | `#21` | Dữ liệu mẫu *(Fast-Track M4)* | `M4` | `2027-01-06` | `2027-01-16` | `11` | `32` | — |
| **1.5.2** | `#22` | Tích hợp | `M5` | `2027-02-18` | `2027-02-24` | `7` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.5.3 | `#23` | Hiệu năng | `M5` | `2027-02-18` | `2027-02-23` | `6` | `1` *(đã dời)* | — |
| **1.5.4** | `#24` | Sửa lỗi | `M5` | `2027-02-25` | `2027-03-03` | `7` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.5.5** | `#25` | Đánh giá IDE | `M5` | `2027-03-04` | `2027-03-09` | `6` | **`0`** | **`critical-path`** (`#B60205`) |
| 1.6.1 | `#27` | Triển khai | `M6` | `2027-03-06` | `2027-03-09` | `4` | `0` *(đã dời)* | — |
| **1.6.2** | `#28` | Báo cáo | `M6` | `2027-03-06` | `2027-03-09` | `4` | **`0`** | **`critical-path`** (`#B60205`) |
| **1.6.3** | `#29` | Nghiệm thu | `M6` | `2027-03-10` | `2027-03-12` | `3` | **`0`** | **`critical-path`** (`#B60205`) |

### 4.2. Cập nhật `Due Date` từng Milestone khớp `EF` gói cuối

| Milestone | Tên Milestone trên GitHub | Gói kết thúc muộn nhất (`EF`) | `Due Date` cập nhật trên GitHub |
| :---: | :--- | :--- | :---: |
| **`M1`** | `M1 (1.1) - Khởi động, lập kế hoạch & quy trình Agent-first IDE` | `1.1.4` (`EF = 24`, đã cân bằng tải Sơn) | **`2026-12-28`** |
| **`M2`** | `M2 (1.2) - Khảo sát & phân tích yêu cầu` | `1.2.4` (`EF = 23`) | **`2026-12-27`** |
| **`M3`** | `M3 (1.3) - Thiết kế hệ thống & ERD 3NF` | `1.3.2` (`EF = 33`) / `1.3.3` (`32`) | **`2027-01-06`** |
| **`M4`** | `M4 (1.4 + #21) - Phát triển ứng dụng & dữ liệu mẫu` | `1.4.10` (`EF = 75`) | **`2027-02-17`** |
| **`M5`** | `M5 (1.5) - Kiểm thử tích hợp, hiệu năng, sửa lỗi & đánh giá IDE` | `1.5.5` (`EF = 95`) | **`2027-03-09`** |
| **`M6`** | `M6 (1.6) - Triển khai demo, báo cáo NCKH & nghiệm thu` | `1.6.3` (`EF = 98` — khớp hạn `2027-03-12`) | **`2027-03-12`** |

### 4.3. Checklist thao tác hoàn tất trên GitHub Projects & lưu ảnh minh chứng

1. Tạo nhãn **`critical-path`** với mã màu **`#B60205`** tại `https://github.com/ngaciu136/project-qldacnttt/labels` và gắn cho đúng **16 Issues đường găng** (`#30`, `#3`, `#4`, `#6`, `#9`, `#10`, `#13`, `#14`, `#15`, `#17`, `#19`, `#22`, `#24`, `#25`, `#28`, `#29`).
2. Trên tab **Table / Roadmap** của bảng `https://github.com/users/ngaciu136/projects/10`, cập nhật `Start date` và `Target date` cho **31/31 Issues** theo Bảng 4.1 và cập nhật `Due Date` của **06 Milestones** theo Bảng 4.2.
3. Mở chế độ xem **Roadmap** (bật hiển thị `Labels` + `Milestone` để thấy rõ các thanh có nhãn `critical-path` màu `#B60205`), chụp ảnh toàn cảnh tiến độ Schedule Baseline và lưu vào đường dẫn:
   - `nhom11-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`