# 02. Mạng công việc và đường găng CPM

**Nhóm 11 · 66HTTT1 · Dương Thế Sơn · 2451160821**

Đề tài nghiên cứu ứng dụng Agent-first IDE trong xây dựng hệ thống quản lý và xếp ghép phòng ký túc xá Trường Đại học Thủy Lợi.

> **Lịch cơ sở gồm 31 gói công việc, trong đó 17 gói nằm trên đường găng.** Thời gian hoàn thành theo CPM là **116 ngày lịch**, vượt mục tiêu 14 tuần (98 ngày) **18 ngày**. Đây là phương án trước tối ưu. Lịch dùng để lập ngân sách và theo dõi tiến độ là **98 ngày** tại mục 9.

## 1. Cơ sở tính thời lượng

Bảng CPM sử dụng cột **D (ngày lịch)** tại mục 1.3 và các công việc tiền nhiệm tại mục 2.2 của [File 01 – Quan hệ phụ thuộc và thời lượng](01_quan_he_phu_thuoc_va_thoi_luong.md). Mạng gồm 31 gói WBS và 49 quan hệ kết thúc – bắt đầu, độ trễ bằng 0.

Công sức E lấy từ [bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md). Theo [quỹ giờ khả dụng](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), Nga và Tiến Anh mỗi người có 7,5 giờ/tuần, Huy và Sơn mỗi người có 9 giờ/tuần. Gọi H là tổng số giờ khả dụng mỗi tuần của những người trực tiếp thực hiện gói.

**D = ⌈7 × E / H⌉**. Chỉ làm tròn lên ở bước cuối để thu được số nguyên ngày lịch. Ví dụ, gói 1.4.6 cần 21 giờ công. Huy và Sơn có tổng cộng 18 giờ/tuần nên D = ⌈7 × 21 / 18⌉ = **9 ngày**.

## 2. Mạng công việc PDM

Mỗi nút là một gói WBS. Mũi tên biểu diễn quan hệ kết thúc – bắt đầu (FS), không có độ trễ. Nút đỏ thuộc đường găng. Dòng dưới mỗi nút ghi thời điểm bắt đầu sớm (ES), kết thúc sớm (EF) và dự trữ toàn phần (TF), tính theo ngày. Ba hình nối nhau qua các mã WBS lặp lại ở biên, mỗi gói chỉ tính một lần.

Khảo sát có thể bắt đầu sau khi chốt phạm vi và các bên liên quan, trong lúc nhóm lập kế hoạch. Kiến trúc cần cả yêu cầu ưu tiên và quy tắc dùng IDE. Nhóm có thể chuẩn bị dữ liệu mẫu ngay sau thiết kế kiến trúc và phân quyền. Kiểm thử hiệu năng dùng bản xếp phòng độc lập, còn kiểm thử tích hợp phải chờ cả thông báo, thống kê, AI và dữ liệu mẫu.

### Khởi tạo, phân tích và thiết kế

```mermaid
flowchart LR
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W0["Bắt đầu<br/>ES 0 / EF 0 | TF 0"]
W1["1.1.1 · Phạm vi<br/>ES 0 / EF 4 | TF 0"]:::gang
W2["1.1.2 · Bên liên quan<br/>ES 0 / EF 3 | TF 1"]
W3["1.1.3 · Kế hoạch<br/>ES 4 / EF 10 | TF 9"]
W4["1.1.4 · Agent-first IDE<br/>ES 10 / EF 16 | TF 9"]
W5["1.2.1 · Khảo sát<br/>ES 4 / EF 8 | TF 0"]:::gang
W6["1.2.2 · Chức năng<br/>ES 8 / EF 18 | TF 0"]:::gang
W7["1.2.3 · Phi chức năng<br/>ES 8 / EF 14 | TF 4"]
W8["1.2.4 · Ưu tiên<br/>ES 18 / EF 23 | TF 0"]:::gang
W9["1.3.1 · Kiến trúc và ERD<br/>ES 23 / EF 30 | TF 2"]
W10["1.3.2 · Giao diện<br/>ES 23 / EF 33 | TF 7"]
W11["1.3.3 · Phân quyền<br/>ES 23 / EF 32 | TF 0"]:::gang
W0 --> W1
W0 --> W2
W1 --> W3
W2 --> W3
W3 --> W4
W1 --> W5
W2 --> W5
W5 --> W6
W5 --> W7
W6 --> W8
W7 --> W8
W4 --> W9
W8 --> W9
W8 --> W10
W8 --> W11
```

### Phát triển chức năng

```mermaid
flowchart LR
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W9["1.3.1 · Kiến trúc và ERD<br/>ES 23 / EF 30 | TF 2"]
W10["1.3.2 · Giao diện<br/>ES 23 / EF 33 | TF 7"]
W11["1.3.3 · Phân quyền<br/>ES 23 / EF 32 | TF 0"]:::gang
W12["1.4.1 · Tài khoản<br/>ES 32 / EF 40 | TF 0"]:::gang
W13["1.4.2 · Hồ sơ SV<br/>ES 40 / EF 48 | TF 0"]:::gang
W14["1.4.3 · Phòng<br/>ES 40 / EF 49 | TF 12"]
W15["1.4.4 · Đăng ký<br/>ES 48 / EF 57 | TF 0"]:::gang
W16["1.4.5 · Duyệt hồ sơ<br/>ES 57 / EF 62 | TF 0"]:::gang
W17["1.4.6 · Xếp phòng<br/>ES 62 / EF 71 | TF 0"]:::gang
W18["1.4.7 · Sức chứa<br/>ES 49 / EF 59 | TF 12"]
W19["1.4.8 · Tra cứu<br/>ES 71 / EF 77 | TF 6"]
W20["1.4.9 · Chuyển phòng<br/>ES 71 / EF 79 | TF 0"]:::gang
W21["1.4.10 · Thông báo<br/>ES 77 / EF 83 | TF 6"]
W22["1.4.11 · Thống kê<br/>ES 79 / EF 89 | TF 0"]:::gang
W23["1.4.12 · AI gợi ý<br/>ES 57 / EF 63 | TF 26"]
W9 --> W12
W11 --> W12
W10 --> W13
W12 --> W13
W9 --> W14
W12 --> W14
W13 --> W15
W15 --> W16
W14 --> W17
W16 --> W17
W14 --> W18
W17 --> W19
W18 --> W19
W17 --> W20
W18 --> W20
W19 --> W21
W20 --> W22
W14 --> W23
W15 --> W23
```

### Kiểm thử, đánh giá và bàn giao

```mermaid
flowchart LR
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W9["1.3.1 · Kiến trúc và ERD<br/>ES 23 / EF 30 | TF 2"]
W11["1.3.3 · Phân quyền<br/>ES 23 / EF 32 | TF 0"]:::gang
W12["1.4.1 · Tài khoản<br/>ES 32 / EF 40 | TF 0"]:::gang
W17["1.4.6 · Xếp phòng<br/>ES 62 / EF 71 | TF 0"]:::gang
W18["1.4.7 · Sức chứa<br/>ES 49 / EF 59 | TF 12"]
W21["1.4.10 · Thông báo<br/>ES 77 / EF 83 | TF 6"]
W22["1.4.11 · Thống kê<br/>ES 79 / EF 89 | TF 0"]:::gang
W23["1.4.12 · AI gợi ý<br/>ES 57 / EF 63 | TF 26"]
W24["1.5.1 · Dữ liệu mẫu<br/>ES 32 / EF 43 | TF 46"]
W25["1.5.2 · Tích hợp<br/>ES 89 / EF 96 | TF 0"]:::gang
W26["1.5.3 · Hiệu năng<br/>ES 71 / EF 77 | TF 19"]
W27["1.5.4 · Sửa lỗi<br/>ES 96 / EF 103 | TF 0"]:::gang
W28["1.5.5 · Đánh giá IDE<br/>ES 103 / EF 109 | TF 0"]:::gang
W29["1.6.1 · Triển khai<br/>ES 103 / EF 107 | TF 6"]
W30["1.6.2 · Báo cáo<br/>ES 109 / EF 113 | TF 0"]:::gang
W31["1.6.3 · Nghiệm thu<br/>ES 113 / EF 116 | TF 0"]:::gang
W32["Kết thúc<br/>ES 116 / EF 116 | TF 0"]
W9 --> W24
W11 --> W24
W21 --> W25
W22 --> W25
W23 --> W25
W24 --> W25
W17 --> W26
W18 --> W26
W24 --> W26
W12 --> W26
W25 --> W27
W26 --> W27
W27 --> W28
W27 --> W29
W28 --> W30
W29 --> W31
W30 --> W31
W31 --> W32
```

## 3. Tính tiến và tính lùi

Mốc 0 là đầu ngày đầu tiên. Mọi thời điểm tính bằng ngày kể từ mốc này, không cộng thêm 1 ngày khi chuyển việc.

1. Tính tiến từ đầu mạng. ES là thời điểm bắt đầu sớm nhất, bằng EF lớn nhất của các việc trước, hoặc 0 nếu không có việc trước. EF = ES + D là thời điểm kết thúc sớm nhất.
2. Tính lùi từ cuối mạng. Đặt LF của gói cuối bằng 116. Với các gói khác, LF là thời điểm kết thúc muộn nhất, bằng LS nhỏ nhất của các việc sau. LS = LF − D là thời điểm bắt đầu muộn nhất.
3. Độ dự trữ toàn phần TF = LS − ES = LF − EF. TF tính theo mốc hoàn thành của mạng, không theo hạn 98 ngày.

Ví dụ tính cho gói **1.4.6 – Xếp phòng** với D = 9 ngày.

- Tính tiến. Quản lý phòng (1.4.3) kết thúc ở mốc 49, duyệt hồ sơ (1.4.5) kết thúc ở mốc 62. Gói xếp phòng phải chờ cả hai nên ES = max(49, 62) = 62 và EF = 62 + 9 = 71.
- Tính lùi. Ba gói kế tiếp 1.4.8, 1.4.9 và 1.5.3 có LS lần lượt là 77, 71 và 90. Do đó LF = min(77, 71, 90) = 71 và LS = 71 − 9 = 62.
- TF = 62 − 62 = 0. Gói này nằm trên đường găng.

## 4. Bảng kết quả CPM

Tên công việc được rút gọn. Cột trước chỉ ghi các gói phụ thuộc trực tiếp. Các dòng in đậm có TF bằng 0.

| WBS | Issue | Công việc | Người thực hiện | Trước | E (giờ) | D | ES | EF | LS | LF | TF |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| **1.1.1** | **#30** | **Phạm vi** | **Huy, Sơn** | **–** | **8,17** | **4** | **0** | **4** | **0** | **4** | **0** |
| 1.1.2 | #31 | Bên liên quan | Nga, Tiến Anh | – | 5,17 | 3 | 0 | 3 | 1 | 4 | 1 |
| 1.1.3 | #32 | Kế hoạch | Nga, Tiến Anh | 1.1.1, 1.1.2 | 12,33 | 6 | 4 | 10 | 13 | 19 | 9 |
| 1.1.4 | #2 | Agent-first IDE | Huy, Sơn | 1.1.3 | 14,67 | 6 | 10 | 16 | 19 | 25 | 9 |
| **1.2.1** | **#3** | **Khảo sát** | **Nga, Huy** | **1.1.1, 1.1.2** | **9,33** | **4** | **4** | **8** | **4** | **8** | **0** |
| **1.2.2** | **#4** | **Chức năng** | **Sơn** | **1.2.1** | **12,33** | **10** | **8** | **18** | **8** | **18** | **0** |
| 1.2.3 | #5 | Phi chức năng | Tiến Anh | 1.2.1 | 6,33 | 6 | 8 | 14 | 12 | 18 | 4 |
| **1.2.4** | **#6** | **Ưu tiên** | **Nga** | **1.2.2, 1.2.3** | **4,33** | **5** | **18** | **23** | **18** | **23** | **0** |
| 1.3.1 | #7 | Kiến trúc và ERD | Nga, Huy | 1.1.4, 1.2.4 | 14,67 | 7 | 23 | 30 | 25 | 32 | 2 |
| 1.3.2 | #8 | Giao diện | Sơn | 1.2.4 | 12,33 | 10 | 23 | 33 | 30 | 40 | 7 |
| **1.3.3** | **#9** | **Phân quyền** | **Tiến Anh** | **1.2.4** | **9,33** | **9** | **23** | **32** | **23** | **32** | **0** |
| **1.4.1** | **#10** | **Tài khoản** | **Huy** | **1.3.1, 1.3.3** | **9,33** | **8** | **32** | **40** | **32** | **40** | **0** |
| **1.4.2** | **#11** | **Hồ sơ SV** | **Nga** | **1.3.2, 1.4.1** | **8,33** | **8** | **40** | **48** | **40** | **48** | **0** |
| 1.4.3 | #12 | Phòng | Sơn | 1.3.1, 1.4.1 | 11,33 | 9 | 40 | 49 | 52 | 61 | 12 |
| **1.4.4** | **#13** | **Đăng ký** | **Huy** | **1.4.2** | **10,33** | **9** | **48** | **57** | **48** | **57** | **0** |
| **1.4.5** | **#14** | **Duyệt hồ sơ** | **Nga, Tiến Anh** | **1.4.4** | **9,33** | **5** | **57** | **62** | **57** | **62** | **0** |
| **1.4.6** | **#15** | **Xếp phòng** | **Huy, Sơn** | **1.4.3, 1.4.5** | **21,0** | **9** | **62** | **71** | **62** | **71** | **0** |
| 1.4.7 | #16 | Sức chứa | Sơn | 1.4.3 | 12,33 | 10 | 49 | 59 | 61 | 71 | 12 |
| 1.4.8 | #17 | Tra cứu | Tiến Anh | 1.4.6, 1.4.7 | 6,33 | 6 | 71 | 77 | 77 | 83 | 6 |
| **1.4.9** | **#18** | **Chuyển phòng** | **Huy** | **1.4.6, 1.4.7** | **9,33** | **8** | **71** | **79** | **71** | **79** | **0** |
| 1.4.10 | #19 | Thông báo | Tiến Anh | 1.4.8 | 6,17 | 6 | 77 | 83 | 83 | 89 | 6 |
| **1.4.11** | **#20** | **Thống kê** | **Nga** | **1.4.9** | **10,5** | **10** | **79** | **89** | **79** | **89** | **0** |
| 1.4.12 | #1 | AI gợi ý | Nga, Sơn | 1.4.3, 1.4.4 | 13,0 | 6 | 57 | 63 | 83 | 89 | 26 |
| 1.5.1 | #21 | Dữ liệu mẫu | Tiến Anh | 1.3.1, 1.3.3 | 11,33 | 11 | 32 | 43 | 78 | 89 | 46 |
| **1.5.2** | **#22** | **Tích hợp** | **Nga, Tiến Anh** | **1.4.10, 1.4.11, 1.4.12, 1.5.1** | **14,67** | **7** | **89** | **96** | **89** | **96** | **0** |
| 1.5.3 | #23 | Hiệu năng | Tiến Anh, Sơn | 1.4.6, 1.4.7, 1.5.1, 1.4.1 | 12,33 | 6 | 71 | 77 | 90 | 96 | 19 |
| **1.5.4** | **#24** | **Sửa lỗi** | **Huy, Sơn** | **1.5.2, 1.5.3** | **17,0** | **7** | **96** | **103** | **96** | **103** | **0** |
| **1.5.5** | **#25** | **Đánh giá IDE** | **Nga, Huy** | **1.5.4** | **12,33** | **6** | **103** | **109** | **103** | **109** | **0** |
| 1.6.1 | #27 | Triển khai | Huy, Sơn | 1.5.4 | 8,5 | 4 | 103 | 107 | 109 | 113 | 6 |
| **1.6.2** | **#28** | **Báo cáo** | **Nga, Tiến Anh, Huy, Sơn** | **1.5.5** | **18,33** | **4** | **109** | **113** | **109** | **113** | **0** |
| **1.6.3** | **#29** | **Nghiệm thu** | **Nga, Tiến Anh, Huy, Sơn** | **1.6.1, 1.6.2** | **12,33** | **3** | **113** | **116** | **113** | **116** | **0** |

## 5. Đường găng và tiến độ bàn giao

1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.2 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.9 → 1.4.11 → 1.5.2 → 1.5.4 → 1.5.5 → 1.6.2 → 1.6.3

Tổng thời lượng 17 gói găng là **116 ngày lịch**. Tính ngày 05/12/2026 là ngày làm việc đầu tiên, mốc 116 tương ứng với cuối ngày **30/03/2027**. So với hạn cuối ngày 12/03/2027, lịch cơ sở chậm **18 ngày**. Nếu tính lùi từ hạn 98 ngày, các gói găng có độ dự trữ −18 ngày.

### Tổng hợp đường găng và các nhánh cận găng

| Loại | Đoạn đường đi | Điểm hội tụ | TF (ngày) | Khi nào ảnh hưởng đến lịch? |
|---|---|---|---:|---|
| Găng | 17 gói từ 1.1.1 đến 1.6.3 theo chuỗi trên | Kết thúc | 0 | Chậm 1 ngày ở bất kỳ gói nào sẽ lùi ngày bàn giao 1 ngày nếu các gói khác giữ nguyên. |
| Cận găng | Bắt đầu → 1.1.2 (Bên liên quan) | 1.2.1 (Khảo sát) | 1 | 1.1.2 xong ngày 3, còn 1.1.1 xong ngày 4. Chậm 2 ngày ở 1.1.2 sẽ lùi khảo sát 1 ngày. |
| Cận găng | 1.2.4 → 1.3.1 (Kiến trúc và ERD) | 1.4.1 (Tài khoản) | 2 | 1.3.1 xong ngày 30, còn 1.3.3 xong ngày 32. Chậm 3 ngày ở 1.3.1 sẽ lùi việc làm tài khoản 1 ngày. |

Trong khoảng TF từ 1 đến 3 ngày, chỉ có hai gói trên. Khi dùng hết thời gian dự trữ, nhánh tương ứng cũng trở thành nhánh găng. Hai gói nằm ở hai điểm hội tụ khác nhau nên không cộng TF của chúng thành một khoản dự trữ chung.

## 6. Bước 5 – Xác suất hoàn thành đúng hạn theo PERT–CPM

### 6.1. Quy đổi độ lệch chuẩn từ giờ công sang ngày lịch

Với mỗi gói găng, lấy ước lượng lạc quan $O_i$ và bi quan $P_i$ từ bảng PERT, lấy quỹ giờ mỗi tuần $H_i$ từ File 01. Độ lệch chuẩn của công sức và thời lượng lần lượt là

$$
\sigma_{E,i}=\frac{P_i-O_i}{6},\qquad
\sigma_{D,i}=\frac{7}{H_i}\sigma_{E,i}.
$$

Ví dụ, gói **1.4.6 – Xếp phòng** có độ lệch chuẩn công sức bằng (32 − 14)/6 = 3 giờ. Với 18 giờ/tuần, độ lệch chuẩn thời lượng là 7 × 3/18 ≈ 1,1667 ngày. Phương sai tương ứng là 1,3611 ngày². Bảng hiển thị bốn chữ số thập phân, các phép tính dùng giá trị chưa làm tròn.

| WBS | O (giờ) | P (giờ) | H (giờ/tuần) | σ_E (giờ) | σ_D (ngày) | σ_D² (ngày²) |
|---|---:|---:|---:|---:|---:|---:|
| 1.1.1 | 5 | 12 | 18,0 | 1,1667 | 0,4537 | 0,2058 |
| 1.2.1 | 6 | 14 | 16,5 | 1,3333 | 0,5657 | 0,3200 |
| 1.2.2 | 8 | 18 | 9,0 | 1,6667 | 1,2963 | 1,6804 |
| 1.2.4 | 3 | 7 | 7,5 | 0,6667 | 0,6222 | 0,3872 |
| 1.3.3 | 6 | 14 | 7,5 | 1,3333 | 1,2444 | 1,5486 |
| 1.4.1 | 6 | 14 | 9,0 | 1,3333 | 1,0370 | 1,0754 |
| 1.4.2 | 6 | 12 | 7,5 | 1,0000 | 0,9333 | 0,8711 |
| 1.4.4 | 7 | 15 | 9,0 | 1,3333 | 1,0370 | 1,0754 |
| 1.4.5 | 6 | 14 | 15,0 | 1,3333 | 0,6222 | 0,3872 |
| 1.4.6 | 14 | 32 | 18,0 | 3,0000 | 1,1667 | 1,3611 |
| 1.4.9 | 6 | 14 | 9,0 | 1,3333 | 1,0370 | 1,0754 |
| 1.4.11 | 7 | 16 | 7,5 | 1,5000 | 1,4000 | 1,9600 |
| 1.5.2 | 10 | 22 | 15,0 | 2,0000 | 0,9333 | 0,8711 |
| 1.5.4 | 10 | 28 | 18,0 | 3,0000 | 1,1667 | 1,3611 |
| 1.5.5 | 8 | 18 | 16,5 | 1,6667 | 0,7071 | 0,4999 |
| 1.6.2 | 12 | 26 | 33,0 | 2,3333 | 0,4949 | 0,2450 |
| 1.6.3 | 8 | 18 | 33,0 | 1,6667 | 0,3535 | 0,1250 |
| **Tổng 17 gói** | | | | | | **15,0499** |

### 6.2. Độ lệch chuẩn đường găng và điểm Z

Giả sử thời lượng các gói độc lập và đường găng không đổi, ta cộng phương sai của 17 gói rồi lấy căn bậc hai.

$$
\sigma_{CP}=\sqrt{\sum_{i\in CP}\sigma_{D,i}^{2}}
\approx\sqrt{15{,}0499}\approx 3{,}8794\ \text{ngày}.
$$

Gọi $X$ là thời gian hoàn thành dự án. Dùng lịch CPM đã làm tròn theo ngày làm mốc trung bình xấp xỉ $D_{CP}=116$ ngày và hạn bàn giao $T=98$ ngày, ta có

$$
Z=\frac{T-D_{CP}}{\sigma_{CP}}
=\frac{98-116}{3{,}8794}\approx -4{,}6399.
$$

Theo xấp xỉ chuẩn, với $\Phi$ là hàm phân phối tích lũy chuẩn tắc,

$$
P(X\le T)=P(X\le 98)\approx\Phi(-4{,}6399)
\approx 1{,}743\times10^{-6}=0{,}0001743\%.
$$

**Khả năng kịp hạn 12/03/2027 rất thấp theo lịch cơ sở.** Hạn này sớm hơn mốc CPM khoảng 4,64 độ lệch chuẩn. Nhóm cần rút ngắn đường găng và tính lại xác suất sau khi điều chỉnh lịch. Đây là ước tính theo mô hình vì các gói có thể dùng chung nhân lực, hai nhánh cận găng có thể trở thành găng và thời lượng CPM đã được làm tròn lên từng ngày.

## 7. Phân tích ảnh hưởng đến tiến độ

| Tình huống | Tác động và cách xử lý |
|---|---|
| Thuật toán 1.4.6 chậm 2 ngày | Nếu các điều kiện khác giữ nguyên, thời gian hoàn thành tăng từ 116 lên 118 ngày. Huy và Sơn cần thống nhất các ca kiểm thử sức chứa trước khi bắt đầu. |
| Thông báo 1.4.10 chậm 2 ngày | EF tăng từ 83 lên 85. Kiểm thử tích hợp vẫn bắt đầu ở mốc 89 vì phải đợi thống kê. Nhánh tra cứu – thông báo còn 4 ngày dự trữ chung. |
| Tạm hoãn AI 1.4.12 | Giải phóng 13 giờ công nhưng thời gian theo CPM vẫn là 116 ngày vì gói này có 26 ngày dự trữ. |
| Tiến Anh trùng lịch tra cứu và kiểm thử hiệu năng | Có thể chuyển 1.5.3 từ mốc 71 sang mốc 83 sau khi hoàn tất thông báo. Gói này sẽ kết thúc ở mốc 89, trước khi sửa lỗi bắt đầu ở mốc 96. |
| Nga trùng lịch lập kế hoạch và khảo sát | Hai gói 1.1.3 và 1.2.1 cùng bắt đầu ở mốc 4. Có thể dời 1.1.3 sang mốc 8 trong 9 ngày dự trữ. Cần rà soát tiếp lịch của Tiến Anh ở 1.2.3 và của Sơn ở 1.1.4 khi điều chỉnh. |

## 8. Kết luận và đề xuất cho biểu đồ Gantt

Để đạt mục tiêu 98 ngày, nhóm cần rút ngắn ít nhất **18 ngày** trên lịch cơ sở. Biện pháp FT-01 của nhóm là xây dựng thống kê từ kết quả xếp phòng và sức chứa trước khi hoàn tất lịch sử chuyển phòng. Khi đó 1.4.11 phụ thuộc vào 1.4.6 và 1.4.7, còn 1.4.9 trở thành đầu vào trực tiếp của 1.5.2 để vẫn được kiểm thử.

Theo giả định này, thống kê hoàn tất ở mốc 81 và thông báo hoàn tất ở mốc 83. Kiểm thử tích hợp có thể bắt đầu ở mốc 83 thay vì 89. Dự án còn **110 ngày**, vẫn vượt mục tiêu **12 ngày**. Các bước tối ưu tiếp theo được trình bày trong [File 03 – Biểu đồ Gantt và tối ưu tiến độ](03_bieu_do_gantt_va_toi_uu_tien_do.md). Bảng CPM ở mục 4 giữ nguyên lịch cơ sở 116 ngày để đối chiếu.

## 9. Đối chiếu lịch dùng cho đồ án cuối kỳ

Mạng 49 cung FS ở trên mô tả phương án ban đầu 116 ngày. Khi tính PV, dùng [bảng 4.1 của lịch đã tối ưu](03_bieu_do_gantt_va_toi_uu_tien_do.md) từ 05/12/2026 đến hết 12/03/2027.

| Biện pháp | Quan hệ thay đổi | Số ngày còn lại |
|---|---|---:|
| FT-01 | 1.4.11 chờ 1.4.6 và 1.4.7. Chuyển điều kiện chờ 1.4.9 sang 1.5.2. | 110 |
| FT-02 | 1.4.4 chờ 1.3.2 và 1.4.1, chạy song song với 1.4.2. Cả hai hội tụ tại 1.4.5. | 102 |
| FT-03 | 1.6.2 bắt đầu sau thời điểm bắt đầu 1.5.5 hai ngày (SS+2). | 98 |

Ba thay đổi rút 18 ngày lịch. Công sức PERT vẫn là 343,17 giờ.

### Kiểm tra đường găng sau tối ưu

Theo bảng 4.1 của tệp 03, 16 gói mang nhãn `critical-path` đi theo trình tự sau.

`1.1.1` → `1.2.1` → `1.2.2` → `1.2.4` → `1.3.3` → `1.4.1` → `1.4.4` → `1.4.5` → `1.4.6` → `1.4.8` → `1.4.10` → `1.5.2` → `1.5.4` → `1.5.5` → `1.6.2` → `1.6.3`

Tổng thời lượng riêng của 16 gói là 102 ngày. Gói 1.5.5 chạy từ 04/03 đến 09/03, trong khi 1.6.2 chạy từ 06/03 đến 09/03. Bốn ngày từ 06/03 đến 09/03 được tính trong cả hai gói. Vì vậy thời gian thực của chuỗi là **102 − 4 = 98 ngày**. Ngày 10/03 bắt đầu nghiệm thu và ngày 12/03 kết thúc dự án.

Riêng gói 1.4.6 có 21 giờ công chia đều cho Huy và Sơn. Với tổng năng lực 18 giờ/tuần, thời lượng làm tròn lên là 9 ngày lịch. Gói này dự kiến thực hiện từ 28/01 đến hết 05/02/2027. Nếu trễ, cần rà lại ngày bắt đầu tra cứu 1.4.8 trước khi điều chỉnh ngày bàn giao.
