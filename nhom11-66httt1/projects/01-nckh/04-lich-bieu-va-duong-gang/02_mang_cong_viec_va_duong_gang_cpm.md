# 02. Mạng công việc và đường găng CPM

**Nhóm 11 · 66HTTT1 · Dương Thế Sơn**
Đề tài nghiên cứu ứng dụng Agent-first IDE trong xây dựng hệ thống quản lý và xếp ghép phòng ký túc xá Trường Đại học Thủy lợi.

> **Phương án đề xuất** khi [file 01](01_quan_he_phu_thuoc_va_thoi_luong.md) còn trống. Với 31 gói, kể cả AI gợi ý phòng, lịch sớm nhất theo quan hệ công việc dài **109,6 ngày lịch**. So với 14 tuần (98 ngày), dự án vượt **11,6 ngày** ngay cả trước khi xử lý trùng nhân lực. Đây là mô hình lập kế hoạch từ đầu dự án, chưa cập nhật tiến độ thực tế.

## 1. Cơ sở tính thời lượng

- Lấy mã WBS, số Issue và công sức kỳ vọng E từ [bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md). Tổng 31 giá trị đã làm tròn là 343,12 giờ công. Không cộng thêm dự phòng 15% vào từng gói.
- Dùng người thực hiện R trong [ma trận RACI](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [quỹ giờ TH3](../03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md). Với 75% thời gian hữu ích, Nga và Tiến Anh có 7,5 giờ/người/tuần, Huy và Sơn có 9 giờ/người/tuần.
- Giả định công việc chia đều cho n người, thực hiện song song, giờ hữu ích phân bổ đều trên 7 ngày. Gói kết thúc khi người có ít giờ nhất hoàn tất phần mình. Lấy **D = 7 × E / (n × số giờ hữu ích mỗi tuần của người ít giờ nhất)**, làm tròn lên đến 0,1 ngày. Ví dụ 1.4.6 cần 21 giờ, Huy và Sơn mỗi người làm 10,5 giờ nên D = 7 × 10,5 / 9 ≈ 8,2 ngày sau làm tròn lên.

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
2. Tính lùi từ cuối mạng. Đặt LF của gói cuối bằng 109,6. Với các gói khác, LF là thời điểm kết thúc muộn nhất, bằng LS nhỏ nhất của các việc sau. LS = LF − D là thời điểm bắt đầu muộn nhất.
3. Độ dự trữ toàn phần TF = LS − ES = LF − EF. TF tính theo mốc hoàn thành của mạng, không theo hạn 98 ngày.

Ví dụ, 1.4.6 phải đợi cả quản lý phòng và duyệt hồ sơ. ES = max(46,3; 57,7) = 57,7 và EF = 57,7 + 8,2 = 65,9. Khi tính lùi, ba việc kế tiếp là 1.4.8, 1.4.9 và 1.5.3 có LS lần lượt 71,2, 65,9 và 84,1. Vì vậy LF = 65,9, LS = 57,7 và TF = 0.

## 4. Bảng kết quả CPM

Tên công việc được rút gọn. Cột trước chỉ ghi các gói phụ thuộc trực tiếp. Các dòng in đậm có TF bằng 0.

| WBS | Issue | Công việc | Người thực hiện | Trước | E (giờ) | D | ES | EF | LS | LF | TF |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| **1.1.1** | **#30** | **Phạm vi** | **Huy, Sơn** | **–** | **8,17** | **3,2** | **0,0** | **3,2** | **0,0** | **3,2** | **0,0** |
| 1.1.2 | #31 | Bên liên quan | Nga, Tiến Anh | – | 5,17 | 2,5 | 0,0 | 2,5 | 0,7 | 3,2 | 0,7 |
| 1.1.3 | #32 | Kế hoạch | Nga, Tiến Anh | 1.1.1, 1.1.2 | 12,33 | 5,8 | 3,2 | 9,0 | 11,6 | 17,4 | 8,4 |
| 1.1.4 | #2 | Agent-first IDE | Huy, Sơn | 1.1.3 | 14,67 | 5,8 | 9,0 | 14,8 | 17,4 | 23,2 | 8,4 |
| **1.2.1** | **#3** | **Khảo sát** | **Nga, Huy** | **1.1.1, 1.1.2** | **9,33** | **4,4** | **3,2** | **7,6** | **3,2** | **7,6** | **0,0** |
| **1.2.2** | **#4** | **Chức năng** | **Sơn** | **1.2.1** | **12,33** | **9,6** | **7,6** | **17,2** | **7,6** | **17,2** | **0,0** |
| 1.2.3 | #5 | Phi chức năng | Tiến Anh | 1.2.1 | 6,33 | 6,0 | 7,6 | 13,6 | 11,2 | 17,2 | 3,6 |
| **1.2.4** | **#6** | **Ưu tiên** | **Nga** | **1.2.2, 1.2.3** | **4,33** | **4,1** | **17,2** | **21,3** | **17,2** | **21,3** | **0,0** |
| 1.3.1 | #7 | Kiến trúc và ERD | Nga, Huy | 1.1.4, 1.2.4 | 14,67 | 6,9 | 21,3 | 28,2 | 23,2 | 30,1 | 1,9 |
| 1.3.2 | #8 | Giao diện | Sơn | 1.2.4 | 12,33 | 9,6 | 21,3 | 30,9 | 27,8 | 37,4 | 6,5 |
| **1.3.3** | **#9** | **Phân quyền** | **Tiến Anh** | **1.2.4** | **9,33** | **8,8** | **21,3** | **30,1** | **21,3** | **30,1** | **0,0** |
| **1.4.1** | **#10** | **Tài khoản** | **Huy** | **1.3.1, 1.3.3** | **9,33** | **7,3** | **30,1** | **37,4** | **30,1** | **37,4** | **0,0** |
| **1.4.2** | **#11** | **Hồ sơ SV** | **Nga** | **1.3.2, 1.4.1** | **8,33** | **7,8** | **37,4** | **45,2** | **37,4** | **45,2** | **0,0** |
| 1.4.3 | #12 | Phòng | Sơn | 1.3.1, 1.4.1 | 11,33 | 8,9 | 37,4 | 46,3 | 47,4 | 56,3 | 10,0 |
| **1.4.4** | **#13** | **Đăng ký** | **Huy** | **1.4.2** | **10,33** | **8,1** | **45,2** | **53,3** | **45,2** | **53,3** | **0,0** |
| **1.4.5** | **#14** | **Duyệt hồ sơ** | **Nga, Tiến Anh** | **1.4.4** | **9,33** | **4,4** | **53,3** | **57,7** | **53,3** | **57,7** | **0,0** |
| **1.4.6** | **#15** | **Xếp phòng** | **Huy, Sơn** | **1.4.3, 1.4.5** | **21,0** | **8,2** | **57,7** | **65,9** | **57,7** | **65,9** | **0,0** |
| 1.4.7 | #16 | Sức chứa | Sơn | 1.4.3 | 12,33 | 9,6 | 46,3 | 55,9 | 56,3 | 65,9 | 10,0 |
| 1.4.8 | #17 | Tra cứu | Tiến Anh | 1.4.6, 1.4.7 | 6,33 | 6,0 | 65,9 | 71,9 | 71,2 | 77,2 | 5,3 |
| **1.4.9** | **#18** | **Chuyển phòng** | **Huy** | **1.4.6, 1.4.7** | **9,33** | **7,3** | **65,9** | **73,2** | **65,9** | **73,2** | **0,0** |
| 1.4.10 | #19 | Thông báo | Tiến Anh | 1.4.8 | 6,17 | 5,8 | 71,9 | 77,7 | 77,2 | 83,0 | 5,3 |
| **1.4.11** | **#20** | **Thống kê** | **Nga** | **1.4.9** | **10,5** | **9,8** | **73,2** | **83,0** | **73,2** | **83,0** | **0,0** |
| 1.4.12 | #1 | AI gợi ý | Nga, Sơn | 1.4.3, 1.4.4 | 13,0 | 6,1 | 53,3 | 59,4 | 76,9 | 83,0 | 23,6 |
| 1.5.1 | #21 | Dữ liệu mẫu | Tiến Anh | 1.3.1, 1.3.3 | 11,33 | 10,6 | 30,1 | 40,7 | 72,4 | 83,0 | 42,3 |
| **1.5.2** | **#22** | **Tích hợp** | **Nga, Tiến Anh** | **1.4.10, 1.4.11, 1.4.12, 1.5.1** | **14,67** | **6,9** | **83,0** | **89,9** | **83,0** | **89,9** | **0,0** |
| 1.5.3 | #23 | Hiệu năng | Tiến Anh, Sơn | 1.4.6, 1.4.7, 1.5.1, 1.4.1 | 12,33 | 5,8 | 65,9 | 71,7 | 84,1 | 89,9 | 18,2 |
| **1.5.4** | **#24** | **Sửa lỗi** | **Huy, Sơn** | **1.5.2, 1.5.3** | **17,0** | **6,7** | **89,9** | **96,6** | **89,9** | **96,6** | **0,0** |
| **1.5.5** | **#25** | **Đánh giá IDE** | **Nga, Huy** | **1.5.4** | **12,33** | **5,8** | **96,6** | **102,4** | **96,6** | **102,4** | **0,0** |
| 1.6.1 | #27 | Triển khai | Huy, Sơn | 1.5.4 | 8,5 | 3,4 | 96,6 | 100,0 | 103,3 | 106,7 | 6,7 |
| **1.6.2** | **#28** | **Báo cáo** | **Nga, Tiến Anh, Huy, Sơn** | **1.5.5** | **18,33** | **4,3** | **102,4** | **106,7** | **102,4** | **106,7** | **0,0** |
| **1.6.3** | **#29** | **Nghiệm thu** | **Nga, Tiến Anh, Huy, Sơn** | **1.6.1, 1.6.2** | **12,33** | **2,9** | **106,7** | **109,6** | **106,7** | **109,6** | **0,0** |

## 5. Đường găng và tiến độ bàn giao

1.1.1 → 1.2.1 → 1.2.2 → 1.2.4 → 1.3.3 → 1.4.1 → 1.4.2 → 1.4.4 → 1.4.5 → 1.4.6 → 1.4.9 → 1.4.11 → 1.5.2 → 1.5.4 → 1.5.5 → 1.6.2 → 1.6.3

Tổng thời lượng 17 gói trên đường găng là **109,6 ngày**. Nếu bắt đầu lúc 00 giờ ngày 05/12/2026 theo [kế hoạch GitHub](../02-anh-xa-github-project/02_bang_anh_xa_wbs_issues.md), dự án kết thúc trong ngày **24/03/2027**, sau hạn cuối ngày 12/03/2027. Nếu buộc tính lùi từ ngày thứ 98, độ dự trữ của các gói găng sẽ là −11,6 ngày.

## 6. Điều chỉnh trước khi lập Gantt

| Tình huống | Tác động và cách xử lý |
|---|---|
| Thuật toán 1.4.6 chậm 2 ngày | Mốc bàn giao tăng lên 111,6 ngày nếu các yếu tố khác giữ nguyên. Huy và Sơn cần thống nhất bộ ca kiểm thử sức chứa trước khi bắt đầu. |
| Thông báo 1.4.10 chậm 2 ngày | EF tăng từ 77,7 lên 79,7, vẫn trước mốc tích hợp 83,0. Nhánh tra cứu – thông báo còn 3,3 ngày dự trữ chung. |
| Tạm hoãn AI 1.4.12 | Giải phóng 13 giờ công nhưng không rút ngắn đường găng hiện tại. Kiểm thử tích hợp vẫn phải chờ thống kê 1.4.11. |
| Xung đột nguồn lực | Nga cùng lúc làm 1.1.3 và 1.2.1 từ ngày 3,2. Có thể dời 1.1.3 sang ngày 7,6 trong giới hạn TF 8,4 ngày. Cần kiểm tra tiếp lịch Huy và Sơn ở 1.1.4 vì gói này cũng dịch theo. Tiến Anh bị trùng 1.4.8 và 1.5.3, có thể dời 1.5.3 sang ngày 77,7 sau khi xong thông báo, trước LS 84,1. |

Ưu tiên rà soát điều kiện bắt đầu thống kê. Nếu nhóm có thể xây dựng thống kê từ dữ liệu xếp phòng và kiểm tra sức chứa mà không cần lịch sử chuyển phòng, hãy thử thay quan hệ 1.4.9 → 1.4.11 bằng hai đầu vào 1.4.6 và 1.4.7. Khi đó vẫn phải đưa 1.4.9 vào kiểm thử tích hợp. Nhánh thông báo sẽ quyết định mốc tích hợp ở ngày 77,7, giúp giảm 5,3 ngày xuống 104,3 ngày. Phương án này vẫn vượt 6,3 ngày và cần kiểm chứng nghiệp vụ.

## 7. Kết luận

Nhóm cần chốt quan hệ phụ thuộc và thời lượng với người phụ trách file 01, sau đó tính lại CPM và cân bằng lịch từng người trong [biểu đồ Gantt](03_bieu_do_gantt_va_toi_uu_tien_do.md). Nếu vẫn giữ hạn 14 tuần, cần thống nhất thêm các gói có thể làm song song hoặc bổ sung nguồn lực trước khi cam kết ngày bàn giao.
