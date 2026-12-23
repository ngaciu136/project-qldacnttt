# 02. Mạng công việc và đường găng CPM

**Nhóm 11 · 66HTTT1 · Dương Thế Sơn**
Đề tài nghiên cứu ứng dụng Agent-first IDE trong xây dựng hệ thống quản lý và xếp ghép phòng ký túc xá Trường Đại học Thủy lợi.

> **Lịch cơ sở gồm 31 gói công việc, trong đó 17 gói nằm trên đường găng.** Thời gian hoàn thành theo CPM là **116 ngày lịch**, vượt mục tiêu 14 tuần (98 ngày) **18 ngày**. Lịch này chưa xét xung đột nhân lực.

## 1. Cơ sở tính thời lượng

Bảng CPM sử dụng cột **D (ngày lịch)** tại mục 1.3 và các công việc tiền nhiệm tại mục 2.2 của [File 01 – Quan hệ phụ thuộc và thời lượng](01_quan_he_phu_thuoc_va_thoi_luong.md). Mạng gồm 31 gói WBS và 49 quan hệ kết thúc – bắt đầu, độ trễ bằng 0.

Công sức E lấy từ [bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md). Theo [quỹ giờ khả dụng](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md), Nga và Tiến Anh mỗi người có 7,5 giờ/tuần, Huy và Sơn mỗi người có 9 giờ/tuần. Gọi H là tổng số giờ khả dụng mỗi tuần của những người trực tiếp thực hiện gói.

**D = ⌈7 × E / H⌉**. Chỉ làm tròn lên ở bước cuối để thu được số nguyên ngày lịch. Ví dụ, gói 1.4.6 cần 21 giờ công. Huy và Sơn có tổng cộng 18 giờ/tuần nên D = ⌈7 × 21 / 18⌉ = **9 ngày**.

## 2. Mạng công việc PDM

Mỗi nút là một gói WBS. Mũi tên biểu diễn quan hệ kết thúc – bắt đầu (FS), không có độ trễ. Nút đỏ thuộc đường găng. Ba hình nối nhau qua các mã WBS lặp lại ở biên, mỗi gói chỉ tính một lần.

Khảo sát có thể bắt đầu sau khi chốt phạm vi và các bên liên quan, trong lúc nhóm lập kế hoạch. Kiến trúc cần cả yêu cầu ưu tiên và quy tắc dùng IDE. Nhóm có thể chuẩn bị dữ liệu mẫu ngay sau thiết kế kiến trúc và phân quyền. Kiểm thử hiệu năng dùng bản xếp phòng độc lập, còn kiểm thử tích hợp phải chờ cả thông báo, thống kê, AI và dữ liệu mẫu.

### Khởi tạo, phân tích và thiết kế

```mermaid
flowchart TD
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W0["Bắt đầu"]
W1["1.1.1 · Phạm vi"]:::gang
W2["1.1.2 · Bên liên quan"]
W3["1.1.3 · Kế hoạch"]
W4["1.1.4 · Agent-first IDE"]
W5["1.2.1 · Khảo sát"]:::gang
W6["1.2.2 · Chức năng"]:::gang
W7["1.2.3 · Phi chức năng"]
W8["1.2.4 · Ưu tiên"]:::gang
W9["1.3.1 · Kiến trúc và ERD"]
W10["1.3.2 · Giao diện"]
W11["1.3.3 · Phân quyền"]:::gang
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
flowchart TD
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W9["1.3.1 · Kiến trúc và ERD"]
W10["1.3.2 · Giao diện"]
W11["1.3.3 · Phân quyền"]:::gang
W12["1.4.1 · Tài khoản"]:::gang
W13["1.4.2 · Hồ sơ SV"]:::gang
W14["1.4.3 · Phòng"]
W15["1.4.4 · Đăng ký"]:::gang
W16["1.4.5 · Duyệt hồ sơ"]:::gang
W17["1.4.6 · Xếp phòng"]:::gang
W18["1.4.7 · Sức chứa"]
W19["1.4.8 · Tra cứu"]
W20["1.4.9 · Chuyển phòng"]:::gang
W21["1.4.10 · Thông báo"]
W22["1.4.11 · Thống kê"]:::gang
W23["1.4.12 · AI gợi ý"]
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
flowchart TD
classDef gang fill:#ffe4e4,stroke:#b91c1c,color:#701515,stroke-width:2px
W9["1.3.1 · Kiến trúc và ERD"]
W11["1.3.3 · Phân quyền"]:::gang
W12["1.4.1 · Tài khoản"]:::gang
W17["1.4.6 · Xếp phòng"]:::gang
W18["1.4.7 · Sức chứa"]
W21["1.4.10 · Thông báo"]
W22["1.4.11 · Thống kê"]:::gang
W23["1.4.12 · AI gợi ý"]
W24["1.5.1 · Dữ liệu mẫu"]
W25["1.5.2 · Tích hợp"]:::gang
W26["1.5.3 · Hiệu năng"]
W27["1.5.4 · Sửa lỗi"]:::gang
W28["1.5.5 · Đánh giá IDE"]:::gang
W29["1.6.1 · Triển khai"]
W30["1.6.2 · Báo cáo"]:::gang
W31["1.6.3 · Nghiệm thu"]:::gang
W32["Kết thúc"]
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

## 6. Phân tích ảnh hưởng đến tiến độ

| Tình huống | Tác động và cách xử lý |
|---|---|
| Thuật toán 1.4.6 chậm 2 ngày | Nếu các điều kiện khác giữ nguyên, thời gian hoàn thành tăng từ 116 lên 118 ngày. Huy và Sơn cần thống nhất các ca kiểm thử sức chứa trước khi bắt đầu. |
| Thông báo 1.4.10 chậm 2 ngày | EF tăng từ 83 lên 85. Kiểm thử tích hợp vẫn bắt đầu ở mốc 89 vì phải đợi thống kê. Nhánh tra cứu – thông báo còn 4 ngày dự trữ chung. |
| Tạm hoãn AI 1.4.12 | Giải phóng 13 giờ công nhưng thời gian theo CPM vẫn là 116 ngày vì gói này có 26 ngày dự trữ. |
| Tiến Anh trùng lịch tra cứu và kiểm thử hiệu năng | Có thể chuyển 1.5.3 từ mốc 71 sang mốc 83 sau khi hoàn tất thông báo. Gói này sẽ kết thúc ở mốc 89, trước khi sửa lỗi bắt đầu ở mốc 96. |
| Nga trùng lịch lập kế hoạch và khảo sát | Hai gói 1.1.3 và 1.2.1 cùng bắt đầu ở mốc 4. Có thể dời 1.1.3 sang mốc 8 trong 9 ngày dự trữ. Cần rà soát tiếp lịch của Tiến Anh ở 1.2.3 và của Sơn ở 1.1.4 khi điều chỉnh. |

## 7. Kết luận và đề xuất cho biểu đồ Gantt

Để đạt mục tiêu 98 ngày, nhóm cần rút ngắn ít nhất **18 ngày** trên lịch cơ sở. Một phương án cần kiểm chứng là xây dựng thống kê từ kết quả xếp phòng và sức chứa trước khi hoàn tất lịch sử chuyển phòng. Khi đó 1.4.11 phụ thuộc vào 1.4.6 và 1.4.7, còn 1.4.9 trở thành đầu vào trực tiếp của 1.5.2 để vẫn được kiểm thử.

Theo giả định này, thống kê hoàn tất ở mốc 81 và thông báo hoàn tất ở mốc 83. Kiểm thử tích hợp có thể bắt đầu ở mốc 83 thay vì 89. Dự án còn **110 ngày**, vẫn vượt mục tiêu **12 ngày**. Nhóm cần xác nhận cách cập nhật số liệu chuyển phòng và cân bằng nguồn lực trong [File 03 – Biểu đồ Gantt và tối ưu tiến độ](03_bieu_do_gantt_va_toi_uu_tien_do.md). Bảng CPM ở mục 4 giữ nguyên lịch cơ sở 116 ngày để đối chiếu.
