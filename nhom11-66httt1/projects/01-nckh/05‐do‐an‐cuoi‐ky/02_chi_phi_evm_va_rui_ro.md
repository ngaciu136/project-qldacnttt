# 02. Chi phí, giá trị đạt được và rủi ro

**Dương Thế Sơn · 2451160821 · Nhóm 11 · CSE392 · [FINAL-02](https://github.com/ngaciu136/project-qldacnttt/issues/34)**

## 1. Cơ sở lập kế hoạch

Dự toán cho ứng dụng xếp ghép phòng ký túc xá Trường Đại học Thủy Lợi bao gồm 31 gói, kể cả tính năng gợi ý AI 1.4.12 đang ở Backlog. Chỉ ghi nhận giá trị tính năng này khi được nghiệm thu. Nếu loại khỏi phạm vi, nhóm phải phê duyệt lại ngân sách.

Nguồn đối chiếu gồm [bảng PERT](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md), [lịch 98 ngày](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) và [phạm vi cuối kỳ](01_tong_hop_du_an_va_baseline.md). Mốc bảo vệ học phần tháng 1 tách biệt với ngày kết thúc dự án mô phỏng tháng 3.

## 2. Dự toán ngân sách (BAC)

### 2.1. Nhân công

Chọn đơn giá giả định 200.000 đồng/giờ, trung điểm khoảng 150.000–250.000 đồng/giờ của đề bài. Dùng mức chung vì nhiều gói có hai người cùng thực hiện. Giờ của gói đã bao gồm phần việc của các thành viên trực tiếp. Đơn giá giả định đã bao gồm chi phí điều phối nên không cộng thêm 34,32 giờ A/C hoặc dự phòng 15% của Task 03.

Mỗi gói có E = (O + 4M + P)/6. Tổng E = (224 + 4 × 330 + 515)/6 ≈ 343,17 giờ. Để tổng bảng khớp đến 0,01 giờ, lấy hiệu hai tổng E lũy kế liên tiếp đã làm tròn theo thứ tự WBS. Ví dụ 1.1.1 có E = 49/6 ≈ 8,17 giờ, tương ứng 1.634.000 đồng.

#### 1.1. Khởi động

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.1.1 | Phạm vi | M1 | 8,17 | 1.634.000 |
| 1.1.2 | Bên liên quan | M1 | 5,16 | 1.032.000 |
| 1.1.3 | Kế hoạch | M1 | 12,34 | 2.468.000 |
| 1.1.4 | Agent-first IDE | M1 | 14,66 | 2.932.000 |
| **Cộng** | | | **40,33** | **8.066.000** |

#### 1.2. Phân tích yêu cầu

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.2.1 | Khảo sát | M2 | 9,34 | 1.868.000 |
| 1.2.2 | Chức năng | M2 | 12,33 | 2.466.000 |
| 1.2.3 | Phi chức năng | M2 | 6,33 | 1.266.000 |
| 1.2.4 | Ưu tiên | M2 | 4,34 | 868.000 |
| **Cộng** | | | **32,34** | **6.468.000** |

#### 1.3. Thiết kế

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.3.1 | Kiến trúc & ERD | M3 | 14,66 | 2.932.000 |
| 1.3.2 | Giao diện | M3 | 12,34 | 2.468.000 |
| 1.3.3 | Phân quyền | M3 | 9,33 | 1.866.000 |
| **Cộng** | | | **36,33** | **7.266.000** |

#### 1.4. Phát triển

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.4.1 | Tài khoản | M4 | 9,33 | 1.866.000 |
| 1.4.2 | Hồ sơ SV | M4 | 8,34 | 1.668.000 |
| 1.4.3 | Phòng | M4 | 11,33 | 2.266.000 |
| 1.4.4 | Đăng ký | M4 | 10,33 | 2.066.000 |
| 1.4.5 | Duyệt hồ sơ | M4 | 9,34 | 1.868.000 |
| 1.4.6 | Xếp phòng | M4 | 21,00 | 4.200.000 |
| 1.4.7 | Sức chứa | M4 | 12,33 | 2.466.000 |
| 1.4.8 | Tra cứu | M4 | 6,33 | 1.266.000 |
| 1.4.9 | Chuyển phòng | M4 | 9,34 | 1.868.000 |
| 1.4.10 | Thông báo | M4 | 6,16 | 1.232.000 |
| 1.4.11 | Thống kê | M4 | 10,50 | 2.100.000 |
| 1.4.12 | AI gợi ý | M4 | 13,00 | 2.600.000 |
| **Cộng** | | | **127,33** | **25.466.000** |

#### 1.5. Kiểm thử và đánh giá

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.5.1 | Dữ liệu mẫu | M4 | 11,34 | 2.268.000 |
| 1.5.2 | Tích hợp | M5 | 14,66 | 2.932.000 |
| 1.5.3 | Hiệu năng | M5 | 12,34 | 2.468.000 |
| 1.5.4 | Sửa lỗi | M5 | 17,00 | 3.400.000 |
| 1.5.5 | Đánh giá IDE | M5 | 12,33 | 2.466.000 |
| **Cộng** | | | **67,67** | **13.534.000** |

#### 1.6. Triển khai và nghiệm thu

| WBS | Gói | Mốc | Giờ phân bổ | Thành tiền (đồng) |
|---|---|---|---:|---:|
| 1.6.1 | Triển khai | M6 | 8,50 | 1.700.000 |
| 1.6.2 | Báo cáo | M6 | 18,33 | 3.666.000 |
| 1.6.3 | Nghiệm thu | M6 | 12,34 | 2.468.000 |
| **Cộng** | | | **39,17** | **7.834.000** |

### 2.2. Hạ tầng

| Hạng mục giả định | Đồng/ngày | 98 ngày (đồng) |
|---|---:|---:|
| Máy chủ thử nghiệm ứng dụng | 12.000 | 1.176.000 |
| Cơ sở dữ liệu thử nghiệm | 6.000 | 588.000 |
| Lưu bản sao dữ liệu | 2.000 | 196.000 |
| **Tổng** | **20.000** | **1.960.000** |

Đây là phương án thuê tương đương phục vụ lập giá. Nhóm có thể dùng máy cá nhân và hạn mức miễn phí khi thực hành. Các mức trên là giả định học thuật, chưa phát sinh hóa đơn.

### 2.3. Giá trị chuyển sang hồ sơ gói thầu

| Khoản | Phép tính | Đồng |
|---|---|---:|
| Nhân công | 343,17 × 200.000 | 68.634.000 |
| Chi phí trực tiếp | 68.634.000 + 1.960.000 | 70.594.000 |
| Dự phòng rủi ro | 10% × 70.594.000 | 7.059.400 |
| **BAC** | **70.594.000 + 7.059.400** | **77.653.400** |

Đề xuất dùng **77.653.400 đồng** làm giá gói thầu tại tệp 04. Không cộng dự phòng lần thứ hai.

### 2.4. Độ nhạy của ngân sách

Giữ nguyên hạ tầng và tỷ lệ dự phòng, mỗi 10.000 đồng/giờ thay đổi làm BAC biến động 3.774.870 đồng. Nếu dùng hai đầu khoảng đơn giá, BAC lần lượt là 58.779.050 và 96.527.750 đồng. Khi nhận báo giá, cần kiểm tra phạm vi giờ công trước khi so sánh tổng giá.

## 3. Giá trị kế hoạch (PV)

Mỗi gói phân bổ đều chi phí theo ngày lịch, tính cả ngày đầu và cuối. Tại cuối ngày t, tỷ lệ kế hoạch của gói là số ngày đã đi qua trong khoảng thực hiện chia cho tổng số ngày của gói. Trước khi bắt đầu tỷ lệ bằng 0, sau khi kết thúc bằng 1.

**PV(t) = 1,10 × [20.000 × t + Σ(chi phí nhân công từng gói × tỷ lệ kế hoạch)]**.

Phân bổ dự phòng theo tỷ trọng chi phí cơ sở để PV cuối kỳ bằng BAC. Khoản này nằm trong đơn giá kế hoạch của công việc, không tự phát sinh chi thực tế. Gói 1.5.1 thuộc nhóm kiểm thử nhưng thực hiện tại M4.

### 3.1. Phân bổ theo thời gian (đồng)

M2 đến hạn sớm hơn M1. Cột tăng thêm gồm mọi công việc diễn ra từ sau mốc trước đến hết ngày chốt, kể cả công việc thuộc mốc khác.

| Mốc | Hạn | Ngày thứ | PV tăng thêm | PV lũy kế | % BAC |
|---|---|---:|---:|---:|---:|
| M2 | 27/12/2026 | 23 | 15.955.867 | 15.955.867 | 20,55% |
| M1 | 28/12/2026 | 24 | 1.059.080 | 17.014.947 | 21,91% |
| M3 | 06/01/2027 | 33 | 8.174.428 | 25.189.375 | 32,44% |
| M4 | 17/02/2027 | 75 | 30.948.025 | 56.137.400 | 72,29% |
| M5 | 09/03/2027 | 95 | 18.735.200 | 74.872.600 | 96,42% |
| M6 | 12/03/2027 | 98 | 2.780.800 | 77.653.400 | 100,00% |

**Cách kiểm tra hai mốc đầu.** Đến hết ngày 27/12, M2 đã hoàn tất theo lịch, còn 1.1.4 mới thực hiện 5/6 ngày. Ngày 28/12, phần tăng thêm gồm ngày cuối của 1.1.4, ngày đầu của 1.3.2 và 1.3.3 cùng một ngày hạ tầng. Dùng chi phí chưa làm tròn của từng phần rồi nhân 1,10 để thu được 1.059.080 đồng.

### 3.2. Đường tích lũy ngân sách

```mermaid
xychart-beta
    title "PV cuối mỗi tuần"
    x-axis "Tuần" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
    y-axis "Triệu đồng" 0 --> 80
    line [0.000, 4.628, 10.102, 14.455, 20.944, 26.200, 30.742, 36.205, 41.340, 45.901, 51.565, 58.008, 63.344, 67.074, 77.653]
```

Đường biểu diễn dùng triệu đồng làm tròn đến ba chữ số thập phân. Tuần 7 là điểm kiểm tra giữa kỳ.

### 3.3. Ngân sách nhân công theo mốc

Bảng này nhóm theo gói được giao cho từng mốc, khác với dòng tiền theo ngày ở mục 3.1. M4 bao gồm 1.5.1 với 2.268.000 đồng chuyển từ nhóm kiểm thử.

| Mốc | Số gói | Nhân công (đồng) |
|---|---:|---:|
| M1 | 4 | 8.066.000 |
| M2 | 4 | 6.468.000 |
| M3 | 3 | 7.266.000 |
| M4 | 13 | 27.734.000 |
| M5 | 4 | 11.266.000 |
| M6 | 3 | 7.834.000 |
| **Tổng** | **31** | **68.634.000** |

## 4. Phân tích giá trị đạt được (EVM)

### 4.1. Tình huống giả định cuối ngày 22/01/2027

Ngày 49/98 tương ứng 50% thời gian nhưng mới có **46,62% ngân sách** theo lịch. Cả 16 gói đến hạn đều đã kết thúc trên kế hoạch. Giả sử 15 gói đạt nghiệm thu, riêng biểu mẫu đăng ký 1.4.4 chưa qua kiểm tra liên kết hồ sơ. Gói này nằm trên đường găng và có thể chặn bước duyệt 1.4.5 từ 23/01.

Áp dụng quy tắc 0/100 cho từng gói, dịch vụ hạ tầng ghi nhận theo ngày sử dụng. Dữ liệu nghiệm thu và chi phí sau đây chỉ dùng để mô phỏng.

### 4.2. Dữ liệu đầu vào

| Đại lượng | Cách tính | Đồng |
|---|---|---:|
| PV – giá trị kế hoạch | (31.934.000 + 49 × 20.000) × 1,10 | 36.205.400 |
| EV – giá trị đạt được | PV − 2.066.000 × 1,10 | 33.932.800 |
| AC – chi phí giả định đã dùng | 175 giờ × 200.000 + 1.000.000 hạ tầng | 36.000.000 |

AC gồm cả thời gian làm biểu mẫu chưa đạt. Khi có số liệu thật, thay giả định bằng nhật ký giờ công, biên bản nghiệm thu và chứng từ cùng ngày chốt.

### 4.3. Sai lệch và hiệu suất

| Chỉ số | Công thức | Kết quả | Diễn giải |
|---|---|---:|---|
| CV | EV − AC | -2.067.200 đồng | Chi phí cao hơn giá trị đã nghiệm thu |
| SV | EV − PV | -2.272.600 đồng | Thiếu đúng giá trị kế hoạch của 1.4.4 |
| CPI | EV / AC | 0,94 | Mỗi đồng chi tạo khoảng 0,94 đồng giá trị |
| SPI | EV / PV | 0,94 | Đạt 93,72% khối lượng kế hoạch tính theo giá trị |

SV đo bằng tiền. Muốn xác định số ngày trễ cần cập nhật ngày kết thúc 1.4.4 và tính lại mạng công việc.

### 4.4. Dự báo hoàn thành

Giả sử hiệu suất chi phí tiếp tục như tuần 7. Dùng tỷ số chưa làm tròn để dự báo.

| Chỉ số | Công thức | Kết quả |
|---|---|---:|
| EAC – tổng chi phí dự kiến | BAC / CPI | 82.384.077 đồng |
| ETC – số tiền còn cần | EAC − AC | 46.384.077 đồng |
| VAC – chênh lệch cuối kỳ | BAC − EAC | -4.730.677 đồng |
| TCPI – hiệu suất cần để giữ BAC | (BAC − EV) / (BAC − AC) | 1,05 |

Nếu phần còn lại đạt CPI = 1, EAC = AC + BAC − EV = 79.720.600 đồng. Khi đó vẫn vượt 2.067.200 đồng do phần chi phí đã phát sinh.

### 4.5. Hành động tại điểm kiểm tra

1. Huy và Nga đối chiếu trường bắt buộc giữa biểu mẫu và hồ sơ, kiểm thử lại trường hợp thiếu mã sinh viên và đăng ký trùng.
2. Tiến Anh lưu kết quả kiểm thử. Chỉ cộng 2.272.600 đồng vào EV khi 1.4.4 đạt yêu cầu, giữ nguyên PV lịch sử.
3. Sơn tính lại CPI, SPI sau một tuần. Nếu một trong hai vẫn dưới 0,95, trình Nga phương án điều chỉnh nguồn lực và đánh giá lùi tính năng 1.4.12 trước khi thay đổi phạm vi.

## 5. Quản lý rủi ro

### 5.1. Cách xếp hạng

Đây là đánh giá ban đầu của nhóm theo kịch bản. Xác suất P từ 1 đến 5 lần lượt ứng với dưới 10%, từ 10 đến dưới 30%, từ 30 đến dưới 50%, từ 50 đến dưới 70% và từ 70% trở lên. Tác động I theo số ngày làm lại dự kiến lần lượt là dưới 1, 1–2, 3–4, 5–6 và từ 7 ngày. Lỗi làm mất dữ liệu hoặc ngăn nghiệm thu chức năng bắt buộc nhận I = 5.

Điểm = P × I. Thấp từ 1–5, trung bình từ 6–14, cao từ 15–25.

| P / I | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 1 | 1 | 2 | 3 | 4 | 5 |
| 2 | 2 | 4 | 6 | 8 | 10 |
| 3 | 3 | 6 | 9 | 12 | **15** |
| 4 | 4 | 8 | 12 | **16** | **20** |
| 5 | 5 | 10 | **15** | **20** | **25** |

### 5.2. Sổ rủi ro mức cao

| Mã | Rủi ro và dấu hiệu kích hoạt | P × I | Phụ trách | Phòng ngừa | Khi xảy ra |
|---|---|---:|---|---|---|
| [R01](https://github.com/ngaciu136/project-qldacnttt/issues/39) | Xếp phòng 1.4.6 mất từ 5 giây trở lên hoặc trễ 05/02 | 4 × 5 = 20 | Sơn, Huy | Đo với dữ liệu mẫu trước khi tích hợp | Phân tích bước chậm, tối ưu và đo lại |
| [R02](https://github.com/ngaciu136/project-qldacnttt/issues/40) | Tích hợp 1.5.2 hoặc hồi quy 1.5.4 làm hỏng luồng đăng ký | 3 × 5 = 15 | Nga, Tiến Anh | Chốt dữ liệu vào/ra và bộ kiểm thử | Trở về bản ổn định, cô lập thay đổi gây lỗi |
| [R03](https://github.com/ngaciu136/project-qldacnttt/issues/41) | IDE còn dưới 20% hạn mức hoặc sinh mã sai lược đồ | 4 × 4 = 16 | Huy, Tiến Anh | Theo dõi hạn mức, duyệt từng thay đổi | Chuyển sang viết thủ công, chạy lại kiểm thử |

### 5.3. Rủi ro về yêu cầu và dữ liệu

| Mã | Rủi ro và dấu hiệu kích hoạt | P × I | Phụ trách | Phòng ngừa | Khi xảy ra |
|---|---|---:|---|---|---|
| R04 | Thêm quy tắc ưu tiên sau khi chốt SRS | 3 × 3 = 9 | Sơn | Xác nhận ví dụ với bên sử dụng | Lập yêu cầu thay đổi, tính lại giờ |
| R05 | Dữ liệu mẫu thiếu ca hết chỗ hoặc trùng hồ sơ | 3 × 4 = 12 | Tiến Anh | Lập danh sách ca biên | Bổ sung dữ liệu, kiểm thử lại trước M5 |
| R06 | Không phục hồi được bản sao CSDL | 2 × 5 = 10 | Huy | Diễn tập khôi phục hằng tuần | Dừng ghi, phục hồi bản tốt gần nhất, đối soát số phòng |

### 5.4. Rủi ro nguồn lực và bàn giao

| Mã | Rủi ro và dấu hiệu kích hoạt | P × I | Phụ trách | Phòng ngừa | Khi xảy ra |
|---|---|---:|---|---|---|
| R07 | Lịch thi làm hụt trên 20% giờ tuần | 3 × 3 = 9 | Nga | Chốt lịch rảnh mỗi tuần | Chuyển việc còn độ dự trữ cho người đủ giờ |
| R08 | Chi phí máy chủ vượt 20.000 đồng/ngày | 2 × 2 = 4 | Huy | Đặt cảnh báo chi phí | Tắt tài nguyên nhàn rỗi, chuyển thử nghiệm về máy cá nhân |
| R09 | Báo cáo 1.6.2 thiếu nhật ký IDE ngày 06/03 | 3 × 3 = 9 | Sơn | Tổng hợp nhật ký theo tuần | Viết trước phần thiết kế, bổ sung số liệu đã xác minh |
| R10 | Môi trường trình diễn không chạy trên máy dự phòng | 2 × 2 = 4 | Tiến Anh | Chạy thử từ bản cài sạch | Dùng bản cục bộ đã kiểm tra và dữ liệu mẫu |

### 5.5. Kế hoạch kiểm chứng R01

Sơn và Tiến Anh dùng dữ liệu mẫu của gói 1.5.1 để dựng ba tình huống gồm trường hợp còn chỗ, vừa đủ chỗ và vượt sức chứa. Mỗi tình huống cần ít nhất 200 hồ sơ giả lập và 30 phòng thuộc ít nhất 2 khu nhà. Với mỗi bộ, lưu số sinh viên, số phòng, cấu hình máy và mã phiên bản. Huy đo thời gian từ lúc nhận yêu cầu đến khi lưu xong kết quả, loại một lượt làm nóng rồi chạy 10 lượt.

Đối chiếu với [tiêu chí D05 và D06](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md) như sau.

- Mọi lượt đo phải **dưới 5 giây**. So sánh thời gian gốc trước khi làm tròn.
- Mỗi sinh viên chỉ có một kết quả. Phòng phải sẵn sàng, đúng quy định giới tính và còn giường trống.
- Danh sách đã xếp và danh sách chờ không giao nhau, hợp của hai danh sách phải đúng bằng tập hồ sơ hợp lệ. Mỗi hồ sơ chờ có lý do cụ thể.

Ghi thời gian lớn nhất và lỗi từng lượt vào [#39](https://github.com/ngaciu136/project-qldacnttt/issues/39). Chưa có kết quả chạy thực tế.

Hạn 14/01/2027 của Issue #39 thuộc kế hoạch bảo vệ học phần. Tại mốc này, nhóm bàn giao kịch bản, dữ liệu đầu vào dự kiến và tiêu chí đánh giá. Theo lịch dự án, gói #15 kết thúc ngày 05/02 và gói #23 kiểm thử hiệu năng từ 18/02 đến 23/02. Chỉ kết luận về hiệu năng khi có nhật ký chạy thử.

### 5.6. Nếu thuật toán trễ 7 ngày

Nếu không bù tiến độ, 1.4.6 kết thúc ngày 12/02 thay vì 05/02. Nhánh găng qua tra cứu và thông báo đẩy hạn dự án từ 12/03 đến 19/03/2027. Bảy ngày thuê thêm tốn 140.000 đồng. Nếu cần thêm 12 giờ sửa lỗi, tổng phát sinh là 140.000 + 12 × 200.000 = **2.540.000 đồng**.

Sơn đề xuất Huy hỗ trợ rà truy vấn, Tiến Anh chuẩn bị trước dữ liệu kiểm thử. Nga kiểm tra khả năng rút thời gian ở 1.4.8, 1.5.2 và 1.5.4 trước khi cam kết lại ngày giao.

### 5.7. Theo dõi dự phòng

Nếu duyệt riêng kịch bản R01 trên, quỹ còn 7.059.400 − 2.540.000 = **4.519.400 đồng**. Đây là phương án độc lập với mô phỏng EVM tuần 7. Không cộng lại chi phí đã tính vào AC.

Mỗi lần đề nghị sử dụng quỹ, người phụ trách ghi mã rủi ro, căn cứ phát sinh, số tiền, số dư và người duyệt. Nếu vượt số dư, nhóm lập yêu cầu thay đổi ngân sách trước khi cam kết chi.

### 5.8. Chu kỳ rà soát

Mỗi tuần Sơn cùng Tiến Anh cập nhật điểm và người xử lý. Với mức cao, báo Nga ngay trong ngày và theo dõi hằng ngày đến khi có bằng chứng.

| Issue | Bằng chứng cần lưu trước khi đề nghị đóng |
|---|---|
| #39 | Nhật ký đo và đối soát sức chứa đạt mục 5.5 |
| #40 | Kết quả tích hợp và hồi quy đạt trên cùng phiên bản |
| #41 | Kết quả kiểm tra mã sinh ra và một lần hoàn thành công việc khi không dùng IDE hỗ trợ AI |

## 6. Bàn giao và đối soát

| Nơi sử dụng | Dữ liệu cần chuyển |
|---|---|
| Tệp 03 – Chất lượng | Ca kiểm thử R01 và bằng chứng kiểm soát R02–R03 |
| Tệp 04 – Gói thầu | BAC **77.653.400 đồng**, 31 gói, thời hạn 98 ngày |
| Tệp 05 – Đóng dự án | PV ngày 49 là 36.205.400 đồng. Thay EV và AC mô phỏng bằng dữ liệu nghiệm thu trước khi đánh giá thực tế. |

Kiểm tra cuối kỳ bằng cách cộng sáu khoản PV tăng thêm. Tổng phải bằng PV ngày 98 và bằng BAC. Nếu thay đổi đơn giá hoặc phạm vi, cập nhật đồng thời bảng nhân công, đường PV, dự báo và giá gói thầu.
