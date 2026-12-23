# 03. Biểu Đồ Gantt, Schedule Baseline Và Đồng Bộ GitHub Roadmap

- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` — Vai trò: `Nhóm trưởng (PM)` (`@ngaciu136`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Tài liệu tham chiếu:**
  - [Mạng công việc và đường găng CPM (02_mang_cong_viec_va_duong_gang_cpm.md)](./02_mang_cong_viec_va_duong_gang_cpm.md)
  - [Bảng ánh xạ WBS sang GitHub Issues (02_bang_anh_xa_wbs_issues.md)](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md)
  - [Đánh giá và cân bằng nguồn lực dự án (03_danh_gia_va_can_bang_nguon_luc.md)](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md)
- **Phiên bản:** `1.0`

---

## 1. Quy ước quy đổi lịch và biểu đồ Gantt sơ bộ theo CPM (Trước tối ưu)

### 1.1. Quy ước mốc thời gian quy đổi từ bảng CPM

- **Ngày khởi đầu (`Mốc 0`):** `2026-12-05` (`00:00` ngày 05/12/2026), khớp thời điểm khởi tạo kho lưu trữ và mốc bắt đầu trên bảng **`nhom11-66httt1 QLDA`**.
- **Hạn cuối mục tiêu (14 tuần = 98 ngày lịch):** kết thúc hết ngày **`2027-03-12`** (`Mốc 98,0`).
- **Quy đổi ngày lịch cho GitHub Projects & Mermaid Gantt:**
  - `Start Date` = `2026-12-05 + floor(ES)` ngày.
  - `Target Date` *(bao gồm ngày cuối làm việc trên GitHub)* = `2026-12-05 + max(floor(ES), ceil(EF) - 1)` ngày.
  - Trong cú pháp `mermaid` `gantt`, tham số ngày kết thúc là **mốc đóng (exclusive)** nên viết bằng `Target Date + 1 ngày` để thanh Gantt hiển thị đúng độ dài ngày làm việc thực tế; toàn bộ gói thuộc đường găng (`TF = 0`) được đánh dấu từ khóa **`crit`**.

### 1.2. Biểu đồ Gantt sơ bộ khớp 100% bảng CPM (`109,6` ngày — vượt hạn `11,6` ngày)

Biểu đồ dưới đây phản ánh chính xác `ES`, `EF` và **17 gói đường găng (`TF = 0`)** trong [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md) trước khi tối ưu:

```mermaid
gantt
    title Biểu đồ Gantt sơ bộ theo CPM (109,6 ngày: 05/12/2026 - 24/03/2027)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1 - Khởi động và Kế hoạch
    1.1.1 Phạm vi (Issue 30) [TF=0]            :crit, w111, 2026-12-05, 2026-12-09
    1.1.2 Bên liên quan (Issue 31)              :w112, 2026-12-05, 2026-12-08
    1.1.3 Kế hoạch (Issue 32)                   :w113, 2026-12-08, 2026-12-14
    1.1.4 Agent-first IDE (Issue 2)             :w114, 2026-12-14, 2026-12-20

    section M2 - Khảo sát và Phân tích
    1.2.1 Khảo sát (Issue 3) [TF=0]             :crit, w121, 2026-12-08, 2026-12-13
    1.2.2 Chức năng (Issue 4) [TF=0]            :crit, w122, 2026-12-12, 2026-12-23
    1.2.3 Phi chức năng (Issue 5)               :w123, 2026-12-12, 2026-12-19
    1.2.4 Ưu tiên (Issue 6) [TF=0]              :crit, w124, 2026-12-22, 2026-12-27

    section M3 - Thiết kế hệ thống
    1.3.1 Kiến trúc và ERD (Issue 7)            :w131, 2026-12-26, 2027-01-03
    1.3.2 Giao diện (Issue 8)                   :w132, 2026-12-26, 2027-01-05
    1.3.3 Phân quyền (Issue 9) [TF=0]           :crit, w133, 2026-12-26, 2027-01-05

    section M4 - Phát triển và Dữ liệu mẫu
    1.4.1 Tài khoản (Issue 10) [TF=0]           :crit, w141, 2027-01-04, 2027-01-12
    1.4.2 Hồ sơ SV (Issue 11) [TF=0]            :crit, w142, 2027-01-11, 2027-01-20
    1.4.3 Phòng (Issue 12)                      :w143, 2027-01-11, 2027-01-21
    1.4.4 Đăng ký (Issue 13) [TF=0]             :crit, w144, 2027-01-19, 2027-01-28
    1.4.5 Duyệt hồ sơ (Issue 14) [TF=0]         :crit, w145, 2027-01-27, 2027-02-01
    1.4.6 Xếp phòng (Issue 15) [TF=0]           :crit, w146, 2027-01-31, 2027-02-09
    1.4.7 Sức chứa (Issue 16)                   :w147, 2027-01-20, 2027-01-30
    1.4.8 Tra cứu (Issue 17)                    :w148, 2027-02-08, 2027-02-15
    1.4.9 Chuyển phòng (Issue 18) [TF=0]        :crit, w149, 2027-02-08, 2027-02-17
    1.4.10 Thông báo (Issue 19)                 :w1410, 2027-02-14, 2027-02-21
    1.4.11 Thống kê (Issue 20) [TF=0]           :crit, w1411, 2027-02-16, 2027-02-26
    1.4.12 AI gợi ý (Issue 1 - Backlog)         :w1412, 2027-01-27, 2027-02-03
    1.5.1 Dữ liệu mẫu (Issue 21)                :w151, 2027-01-04, 2027-01-15

    section M5 - Kiểm thử và Đánh giá IDE
    1.5.2 Tích hợp (Issue 22) [TF=0]            :crit, w152, 2027-02-26, 2027-03-05
    1.5.3 Hiệu năng (Issue 23)                  :w153, 2027-02-08, 2027-02-15
    1.5.4 Sửa lỗi (Issue 24) [TF=0]             :crit, w154, 2027-03-04, 2027-03-12
    1.5.5 Đánh giá IDE (Issue 25) [TF=0]        :crit, w155, 2027-03-11, 2027-03-18

    section M6 - Triển khai và Nghiệm thu
    1.6.1 Triển khai (Issue 27)                 :w161, 2027-03-11, 2027-03-15
    1.6.2 Báo cáo (Issue 28) [TF=0]             :crit, w162, 2027-03-17, 2027-03-22
    1.6.3 Nghiệm thu (Issue 29) [TF=0]          :crit, w163, 2027-03-21, 2027-03-25
```

> **Nhận xét:** Theo lịch CPM thô, dự án kết thúc vào ngày `2027-03-24` (`109,6` ngày), trễ **`11,6` ngày** so với hạn `2027-03-12` (`98,0` ngày), đồng thời phát sinh xung đột nhân lực cục bộ (Nga trùng `1.1.3` & `1.2.1` từ ngày `3,2`; Tiến Anh trùng `1.4.8` & `1.5.3` từ ngày `65,9`; Sơn trùng `1.1.4` & `1.2.2`; Huy trùng `1.5.5` & `1.6.1`).

---

## 2. Tối ưu tiến độ (Schedule Compression) và cân bằng lịch cá nhân

Để rút ngắn tổng thời lượng về **≤ 98 ngày (`2027-03-12`)** mà vẫn giữ nguyên giờ công PERT (`343,17` giờ) và không tăng chi phí (`0 VNĐ`), nhóm áp dụng đồng thời **02 kỹ thuật chuẩn**:

### 2.1. Rút ngắn đường găng bằng thực hiện song song (Fast-Tracking)

| Biện pháp Fast-Tracking | Thay đổi quan hệ phụ thuộc (`FS`) | Mức rút ngắn | Cơ sở kỹ thuật & Kiểm soát rủi ro |
| :--- | :--- | :---: | :--- |
| **FT-01:** Tách nhánh *Thống kê (`1.4.11`)* khỏi *Chuyển phòng (`1.4.9`)* | `1.4.11` chỉ phụ thuộc **`1.4.6, 1.4.7`** (thay vì `1.4.9`); đồng thời bổ sung `1.4.9` vào đầu vào của `1.5.2` (*Tích hợp*) | **`-5,3` ngày** | Theo đúng đề xuất tại Mục 6 của File `02`: thống kê tỷ lệ lấp đầy chỉ đọc trạng thái phòng/giường từ kết quả xếp phòng (`1.4.6`) và sức chứa (`1.4.7`), không cần chờ chức năng chuyển phòng (`1.4.9`). |
| **FT-02:** Chạy song song *Đăng ký KTX (`1.4.4`)* với *Hồ sơ SV (`1.4.2`)* | `1.4.4` phụ thuộc **`1.3.2, 1.4.1`** (thay vì chờ `1.4.2`); `1.4.5` (*Duyệt hồ sơ*) chờ cả **`1.4.2, 1.4.4`** | **`-7,8` ngày** | Sau khi chốt giao diện (`1.3.2`), tài khoản (`1.4.1`) và lược đồ DB (`1.3.1`), Huy làm song song API/form đăng ký (`1.4.4`) trong lúc Nga làm CRUD hồ sơ SV (`1.4.2`); cả hai hội tụ tại `1.4.5`. |

**Kết quả sau Fast-Tracking (`FT-01 + FT-02`):** Tổng thời lượng mạng CPM giảm từ **`109,6` ngày xuống còn `96,5` ngày** (rút ngắn **`13,1` ngày**, hoàn thành ngày **`2027-03-11`**, sớm hơn hạn cuối `2027-03-12` **`1,5` ngày**).

### 2.2. Cân bằng lịch từng thành viên trong vùng dự trữ (`Resource Smoothing`)

Sau khi chạy lại CPM trên mạng đã tối ưu (`96,5` ngày), các gói không găng (`TF > 0`) bị trùng nhân lực được dời lịch hoàn toàn **bên trong độ dự trữ tự do/toàn phần** để không làm trễ mốc `96,5` ngày:

| Thành viên | Xung đột lịch ban đầu | Gói được dời & Khoảng dời | Độ dự trữ cho phép | Trạng thái sau điều chỉnh |
| :--- | :--- | :--- | :---: | :--- |
| **Dương Thế Sơn** | `1.1.4` (`9,0–14,8`) trùng `1.2.2` (`7,6–17,2`) | Dời **`1.1.4`** sang **`17,2–23,0`** | `TF = 8,4` (`LF = 23,2`) | Hết trùng với `1.2.2`; `1.3.1` dời nhẹ `23,0–29,9` vẫn xong trước `1.4.1` (`30,1`). |
| **Phạm Tiến Anh** | `1.2.3` (`7,6–13,6`) trùng `1.1.3` (`3,2–9,0`) | Dời **`1.2.3`** sang **`9,0–15,0`** | `TF = 3,6` (`LF = 17,2`) | Hết trùng với `1.1.3`; vẫn xong trước `1.2.4` (`17,2`). |
| **Phạm Tiến Anh** | `1.5.3` (`58,1–63,9`) trùng `1.4.8` (`58,1–64,1`) | Dời **`1.5.3`** sang **`69,9–75,7`** | `TF = 12,9` (`LF = 76,8`) | Hết trùng với `1.4.8` & `1.4.10`; vẫn xong trước `1.5.4` (`76,8`). |
| **Nguyễn Thạc Gia Huy** | `1.6.1` (`83,5–86,9`) trùng `1.5.5` (`83,5–89,3`) | Dời **`1.6.1`** sang **`89,3–92,7`** | `TF = 6,7` (`LF = 93,6`) | Hết trùng với `1.5.5`; vẫn xong trước `1.6.3` (`93,6`). |
| **Nga & Sơn** | `1.4.12` (*AI gợi ý*, `Backlog`) trùng `1.4.5`–`1.4.7` | Giữ `Backlog` (`could do`); nếu kích hoạt xếp **`63,8–69,9`** | `TF = 17,5` (`LF = 69,9`) | Không chạm đường găng; nếu tạm hoãn theo Task 02 giúp giảm thêm `13` giờ công. |

> **Đường găng mới của Schedule Baseline (16 gói có `TF = 0`, tổng `96,5` ngày):**
> `1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.8 → 1.4.10 → 1.5.2 → 1.5.4 → 1.5.5 → 1.6.2 → 1.6.3`

---

## 3. Chốt Schedule Baseline bằng Mermaid Gantt (`96,5` ngày: `05/12/2026` – `11/03/2027`)

Biểu đồ dưới đây là **Schedule Baseline chính thức** của Nhóm 11: khớp 100% ngày bắt đầu và thời lượng sau tối ưu, đánh dấu `crit` cho toàn bộ **16 gói trên đường găng (`TF = 0`)**, kết thúc ngày **`2027-03-11`** (đạt mục tiêu 14 tuần / hạn cuối `2027-03-12`):

```mermaid
gantt
    title Schedule Baseline - Dự án NCKH Nhóm 11 (96,5 ngày: 05/12/2026 - 11/03/2027)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section M1 - Khởi động và Kế hoạch
    1.1.1 Phạm vi (Issue 30) [TF=0]            :crit, b111, 2026-12-05, 2026-12-09
    1.1.2 Bên liên quan (Issue 31)              :b112, 2026-12-05, 2026-12-08
    1.1.3 Kế hoạch (Issue 32)                   :b113, 2026-12-08, 2026-12-14
    1.1.4 Agent-first IDE (Issue 2)             :b114, 2026-12-22, 2026-12-28

    section M2 - Khảo sát và Phân tích
    1.2.1 Khảo sát (Issue 3) [TF=0]             :crit, b121, 2026-12-08, 2026-12-13
    1.2.2 Chức năng (Issue 4) [TF=0]            :crit, b122, 2026-12-12, 2026-12-23
    1.2.3 Phi chức năng (Issue 5)               :b123, 2026-12-14, 2026-12-20
    1.2.4 Ưu tiên (Issue 6) [TF=0]              :crit, b124, 2026-12-22, 2026-12-27

    section M3 - Thiết kế hệ thống
    1.3.1 Kiến trúc và ERD (Issue 7)            :b131, 2026-12-28, 2027-01-04
    1.3.2 Giao diện (Issue 8)                   :b132, 2026-12-26, 2027-01-05
    1.3.3 Phân quyền (Issue 9) [TF=0]           :crit, b133, 2026-12-26, 2027-01-05

    section M4 - Phát triển và Dữ liệu mẫu
    1.4.1 Tài khoản (Issue 10) [TF=0]           :crit, b141, 2027-01-04, 2027-01-12
    1.4.2 Hồ sơ SV (Issue 11)                   :b142, 2027-01-11, 2027-01-20
    1.4.3 Phòng (Issue 12)                      :b143, 2027-01-11, 2027-01-21
    1.4.4 Đăng ký (Issue 13) [TF=0]             :crit, b144, 2027-01-11, 2027-01-20
    1.4.5 Duyệt hồ sơ (Issue 14) [TF=0]         :crit, b145, 2027-01-19, 2027-01-24
    1.4.6 Xếp phòng (Issue 15) [TF=0]           :crit, b146, 2027-01-23, 2027-02-02
    1.4.7 Sức chứa (Issue 16)                   :b147, 2027-01-20, 2027-01-30
    1.4.8 Tra cứu (Issue 17) [TF=0]             :crit, b148, 2027-02-01, 2027-02-08
    1.4.9 Chuyển phòng (Issue 18)               :b149, 2027-02-01, 2027-02-09
    1.4.10 Thông báo (Issue 19) [TF=0]          :crit, b1410, 2027-02-07, 2027-02-13
    1.4.11 Thống kê (Issue 20)                  :b1411, 2027-02-01, 2027-02-11
    1.4.12 AI gợi ý (Issue 1 - Backlog)         :b1412, 2027-02-06, 2027-02-13
    1.5.1 Dữ liệu mẫu (Issue 21)                :b151, 2027-01-04, 2027-01-15

    section M5 - Kiểm thử và Đánh giá IDE
    1.5.2 Tích hợp (Issue 22) [TF=0]            :crit, b152, 2027-02-12, 2027-02-20
    1.5.3 Hiệu năng (Issue 23)                  :b153, 2027-02-12, 2027-02-19
    1.5.4 Sửa lỗi (Issue 24) [TF=0]             :crit, b154, 2027-02-19, 2027-02-27
    1.5.5 Đánh giá IDE (Issue 25) [TF=0]        :crit, b155, 2027-02-26, 2027-03-05

    section M6 - Triển khai và Nghiệm thu
    1.6.1 Triển khai (Issue 27)                 :b161, 2027-03-04, 2027-03-08
    1.6.2 Báo cáo (Issue 28) [TF=0]             :crit, b162, 2027-03-04, 2027-03-09
    1.6.3 Nghiệm thu (Issue 29) [TF=0]          :crit, b163, 2027-03-08, 2027-03-12
```

---

## 4. Đồng bộ ngược lên GitHub Projects Roadmap (`projects/10`)

### 4.1. Bảng ánh xạ `Start Date`, `Target Date` và nhãn `critical-path` cho 100% Issues (31/31)

| WBS | Issue | Công việc | Milestone | Ngày bắt đầu (`Start`) | Ngày kết thúc (`Target`) | Thời lượng (`D`) | `TF` (ngày) | Nhãn đường găng |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.1** | `#30` | Phạm vi | `M1` | `2026-12-05` | `2026-12-08` | `3,2` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.1.2 | `#31` | Bên liên quan | `M1` | `2026-12-05` | `2026-12-07` | `2,5` | `0,7` | — |
| 1.1.3 | `#32` | Kế hoạch | `M1` | `2026-12-08` | `2026-12-13` | `5,8` | `8,4` | — |
| 1.1.4 | `#2` | Agent-first IDE | `M1` | `2026-12-22` | `2026-12-27` | `5,8` | `0,2` *(đã dời)* | — |
| **1.2.1** | `#3` | Khảo sát | `M2` | `2026-12-08` | `2026-12-12` | `4,4` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.2.2** | `#4` | Chức năng | `M2` | `2026-12-12` | `2026-12-22` | `9,6` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.2.3 | `#5` | Phi chức năng | `M2` | `2026-12-14` | `2026-12-19` | `6,0` | `2,2` *(đã dời)* | — |
| **1.2.4** | `#6` | Ưu tiên | `M2` | `2026-12-22` | `2026-12-26` | `4,1` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.3.1 | `#7` | Kiến trúc & ERD | `M3` | `2026-12-28` | `2027-01-03` | `6,9` | `0,2` *(đã dời)* | — |
| 1.3.2 | `#8` | Giao diện | `M3` | `2026-12-26` | `2027-01-04` | `9,6` | `6,5` | — |
| **1.3.3** | `#9` | Phân quyền | `M3` | `2026-12-26` | `2027-01-04` | `8,8` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.4.1** | `#10` | Tài khoản | `M4` | `2027-01-04` | `2027-01-11` | `7,3` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.4.2 | `#11` | Hồ sơ SV | `M4` | `2027-01-11` | `2027-01-19` | `7,8` | `0,3` | — |
| 1.4.3 | `#12` | Phòng | `M4` | `2027-01-11` | `2027-01-20` | `8,9` | `2,2` | — |
| **1.4.4** | `#13` | Đăng ký | `M4` | `2027-01-11` | `2027-01-19` | `8,1` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.4.5** | `#14` | Duyệt hồ sơ | `M4` | `2027-01-19` | `2027-01-23` | `4,4` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.4.6** | `#15` | Xếp phòng | `M4` | `2027-01-23` | `2027-02-01` | `8,2` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.4.7 | `#16` | Sức chứa | `M4` | `2027-01-20` | `2027-01-29` | `9,6` | `2,2` | — |
| **1.4.8** | `#17` | Tra cứu | `M4` | `2027-02-01` | `2027-02-07` | `6,0` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.4.9 | `#18` | Chuyển phòng | `M4` | `2027-02-01` | `2027-02-08` | `7,3` | `4,5` | — |
| **1.4.10** | `#19` | Thông báo | `M4` | `2027-02-07` | `2027-02-12` | `5,8` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.4.11 | `#20` | Thống kê | `M4` | `2027-02-01` | `2027-02-10` | `9,8` | `2,0` | — |
| 1.4.12 | `#1` | AI gợi ý *(Backlog)* | `M4` | `2027-02-06` | `2027-02-12` | `6,1` | `17,5` | — *(Backlog / could do)* |
| 1.5.1 | `#21` | Dữ liệu mẫu *(Fast-Track M4)* | `M4` | `2027-01-04` | `2027-01-14` | `10,6` | `29,2` | — |
| **1.5.2** | `#22` | Tích hợp | `M5` | `2027-02-12` | `2027-02-19` | `6,9` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.5.3 | `#23` | Hiệu năng | `M5` | `2027-02-12` | `2027-02-18` | `5,8` | `1,1` *(đã dời)* | — |
| **1.5.4** | `#24` | Sửa lỗi | `M5` | `2027-02-19` | `2027-02-26` | `6,7` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.5.5** | `#25` | Đánh giá IDE | `M5` | `2027-02-26` | `2027-03-04` | `5,8` | **`0,0`** | **`critical-path`** (`#B60205`) |
| 1.6.1 | `#27` | Triển khai | `M6` | `2027-03-04` | `2027-03-07` | `3,4` | `0,9` *(đã dời)* | — |
| **1.6.2** | `#28` | Báo cáo | `M6` | `2027-03-04` | `2027-03-08` | `4,3` | **`0,0`** | **`critical-path`** (`#B60205`) |
| **1.6.3** | `#29` | Nghiệm thu | `M6` | `2027-03-08` | `2027-03-11` | `2,9` | **`0,0`** | **`critical-path`** (`#B60205`) |

### 4.2. Cập nhật `Due Date` từng Milestone khớp `EF` gói cuối

| Milestone | Tên Milestone trên GitHub | Gói kết thúc muộn nhất (`EF`) | `Due Date` cập nhật trên GitHub |
| :---: | :--- | :--- | :---: |
| **`M1`** | `M1 (1.1) - Khởi động, lập kế hoạch & quy trình Agent-first IDE` | `1.1.4` (`EF = 23,0` ngày, đã cân bằng tải Sơn) | **`2026-12-27`** |
| **`M2`** | `M2 (1.2) - Khảo sát & phân tích yêu cầu` | `1.2.4` (`EF = 21,3` ngày) | **`2026-12-26`** |
| **`M3`** | `M3 (1.3) - Thiết kế hệ thống & ERD 3NF` | `1.3.2` (`EF = 30,9` ngày) / `1.3.3` (`30,1`) | **`2027-01-04`** |
| **`M4`** | `M4 (1.4 + #21) - Phát triển ứng dụng & dữ liệu mẫu` | `1.4.10` (`EF = 69,9` ngày) | **`2027-02-12`** |
| **`M5`** | `M5 (1.5) - Kiểm thử tích hợp, hiệu năng, sửa lỗi & đánh giá IDE` | `1.5.5` (`EF = 89,3` ngày) | **`2027-03-04`** |
| **`M6`** | `M6 (1.6) - Triển khai demo, báo cáo NCKH & nghiệm thu` | `1.6.3` (`EF = 96,5` ngày — sớm hơn hạn `2027-03-12`) | **`2027-03-11`** |

### 4.3. Checklist thao tác hoàn tất trên GitHub Projects & lưu ảnh minh chứng

1. Tạo nhãn **`critical-path`** với mã màu **`#B60205`** tại `https://github.com/ngaciu136/project-qldacnttt/labels` và gắn cho đúng **16 Issues đường găng** (`#30`, `#3`, `#4`, `#6`, `#9`, `#10`, `#13`, `#14`, `#15`, `#17`, `#19`, `#22`, `#24`, `#25`, `#28`, `#29`).
2. Trên tab **Table / Roadmap** của bảng `https://github.com/users/ngaciu136/projects/10`, cập nhật `Start date` và `Target date` cho **31/31 Issues** theo Bảng 4.1 và cập nhật `Due Date` của **06 Milestones** theo Bảng 4.2.
3. Mở chế độ xem **Roadmap** (bật hiển thị `Labels` + `Milestone` để thấy rõ các thanh có nhãn `critical-path` màu `#B60205`), chụp ảnh toàn cảnh tiến độ Schedule Baseline và lưu vào đường dẫn:
   - `nhom11-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/images/roadmap_baseline.png`
