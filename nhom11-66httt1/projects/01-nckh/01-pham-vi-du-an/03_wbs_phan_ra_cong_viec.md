# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)
- **Đề tài NCKH:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thuỷ Lợi
- **Nhóm thực hiện:** `nhom11-66httt1` (Lớp `66HTTT1`)
- **Người phụ trách:** Vũ Thị Nga — MSSV: `2451160814` 
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

## 1. Sơ đồ phân rã công việc

**Cấp 1:** Dự án xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá Trường Đại học Thủy lợi.

**Cấp 2:** Các giai đoạn chính của dự án.

**Cấp 3:** Các gói công việc (Work Packages) cần thực hiện trong từng giai đoạn.

```text
1.0. DỰ ÁN XÂY DỰNG ỨNG DỤNG QUẢN LÝ XẾP GHÉP PHÒNG KÝ TÚC XÁ
│
├── 1.1. Khởi động và lập kế hoạch dự án
│   ├── 1.1.1. Xác định mục tiêu và phạm vi dự án
│   ├── 1.1.2. Xác định đối tượng sử dụng và các bên liên quan
│   └── 1.1.3. Lập kế hoạch tiến độ và phân công công việc
│
├── 1.2. Khảo sát và phân tích yêu cầu
│   ├── 1.2.1. Khảo sát quy trình quản lý ký túc xá
│   ├── 1.2.2. Thu thập và phân tích yêu cầu chức năng
│   ├── 1.2.3. Phân tích yêu cầu phi chức năng
│   └── 1.2.4. Xác định mức độ ưu tiên của các yêu cầu
│
├── 1.3. Thiết kế hệ thống
│   ├── 1.3.1. Thiết kế kiến trúc hệ thống và cơ sở dữ liệu
│   ├── 1.3.2. Thiết kế giao diện người dùng
│   └── 1.3.3. Thiết kế quy trình nghiệp vụ và phân quyền
│
├── 1.4. Phát triển ứng dụng
│   ├── 1.4.1. Xây dựng chức năng tài khoản và quản lý người dùng
│   ├── 1.4.2. Xây dựng chức năng quản lý thông tin sinh viên
│   ├── 1.4.3. Xây dựng chức năng quản lý tòa nhà, tầng và phòng
│   ├── 1.4.4. Xây dựng chức năng đăng ký ở ký túc xá
│   ├── 1.4.5. Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ
│   ├── 1.4.6. Xây dựng chức năng xếp ghép sinh viên vào phòng
│   ├── 1.4.7. Xây dựng chức năng kiểm tra sức chứa và tình trạng phòng
│   ├── 1.4.8. Xây dựng chức năng tra cứu kết quả xếp phòng
│   ├── 1.4.9. Xây dựng chức năng lưu lịch sử và chuyển phòng
│   ├── 1.4.10. Xây dựng chức năng thông báo kết quả
│   ├── 1.4.11. Xây dựng chức năng thống kê tình trạng sử dụng phòng
│   └── 1.4.12. Xây dựng chức năng AI gợi ý phòng phù hợp
│
├── 1.5. Kiểm thử và hoàn thiện hệ thống
│   ├── 1.5.1. Kiểm thử từng chức năng
│   ├── 1.5.2. Kiểm thử tích hợp toàn hệ thống
│   ├── 1.5.3. Kiểm thử phân quyền và tính chính xác của dữ liệu
│   └── 1.5.4. Sửa lỗi và hoàn thiện ứng dụng
│
└── 1.6. Triển khai và nghiệm thu
    ├── 1.6.1. Chuẩn bị môi trường và triển khai ứng dụng
    ├── 1.6.2. Hướng dẫn người dùng sử dụng hệ thống
    └── 1.6.3. Nghiệm thu và bàn giao sản phẩm
```

## 2. Từ điển WBS

Để bảng dễ đọc và không bị dồn chữ khi xem trên màn hình nhỏ, mỗi gói công việc được trình bày riêng với đầy đủ mã WBS, tên, mô tả và đầu ra dự kiến.

### 1.1. Khởi động và lập kế hoạch dự án

#### 1.1.1. Xác định mục tiêu và phạm vi dự án
- **Mô tả công việc:** Xác định mục tiêu xây dựng ứng dụng, vấn đề cần giải quyết, phạm vi triển khai và giới hạn của dự án.
- **Đầu ra dự kiến:** Tài liệu mục tiêu và phạm vi dự án.

#### 1.1.2. Xác định đối tượng sử dụng và các bên liên quan
- **Mô tả công việc:** Xác định các nhóm người dùng như sinh viên, cán bộ quản lý ký túc xá và quản trị viên; làm rõ vai trò và nhu cầu của từng nhóm.
- **Đầu ra dự kiến:** Danh sách các bên liên quan và mô tả vai trò người dùng.

#### 1.1.3. Lập kế hoạch tiến độ và phân công công việc
- **Mô tả công việc:** Xác định các giai đoạn thực hiện, thời gian dự kiến, nguồn lực và nhiệm vụ của từng thành viên.
- **Đầu ra dự kiến:** Kế hoạch tiến độ và bảng phân công công việc.

### 1.2. Khảo sát và phân tích yêu cầu

#### 1.2.1. Khảo sát quy trình quản lý ký túc xá
- **Mô tả công việc:** Tìm hiểu quy trình quản lý thông tin sinh viên, đăng ký ở, xét duyệt hồ sơ, xếp phòng và chuyển phòng.
- **Đầu ra dự kiến:** Tài liệu khảo sát quy trình nghiệp vụ.

#### 1.2.2. Thu thập và phân tích yêu cầu chức năng
- **Mô tả công việc:** Thu thập, phân tích và mô tả các chức năng cần có của hệ thống, bao gồm quản lý người dùng, sinh viên, phòng ở, đăng ký, xét duyệt, xếp phòng, tra cứu, thông báo và thống kê.
- **Đầu ra dự kiến:** Danh sách và tài liệu mô tả yêu cầu chức năng.

#### 1.2.3. Phân tích yêu cầu phi chức năng
- **Mô tả công việc:** Xác định các yêu cầu về bảo mật, hiệu năng, tính dễ sử dụng, khả năng truy cập và khả năng tương thích trên các thiết bị.
- **Đầu ra dự kiến:** Danh sách yêu cầu phi chức năng.

#### 1.2.4. Xác định mức độ ưu tiên của các yêu cầu
- **Mô tả công việc:** Đánh giá mức độ cần thiết của từng yêu cầu và phân loại theo phương pháp MoSCoW để xác định nội dung ưu tiên triển khai.
- **Đầu ra dự kiến:** Bảng phân loại và thứ tự ưu tiên yêu cầu.

### 1.3. Thiết kế hệ thống

#### 1.3.1. Thiết kế kiến trúc hệ thống và cơ sở dữ liệu
- **Mô tả công việc:** Xác định cấu trúc tổng thể của ứng dụng, thiết kế các bảng dữ liệu và mối quan hệ giữa thông tin sinh viên, tài khoản, phòng ở và hồ sơ đăng ký.
- **Đầu ra dự kiến:** Sơ đồ kiến trúc hệ thống, sơ đồ cơ sở dữ liệu và mô hình ERD.

#### 1.3.2. Thiết kế giao diện người dùng
- **Mô tả công việc:** Thiết kế giao diện đăng nhập, quản lý thông tin, đăng ký ở ký túc xá, quản lý phòng và tra cứu kết quả.
- **Đầu ra dự kiến:** Bản thiết kế giao diện hoặc bản mẫu giao diện.

#### 1.3.3. Thiết kế quy trình nghiệp vụ và phân quyền
- **Mô tả công việc:** Xây dựng luồng xử lý các nghiệp vụ chính và xác định quyền thao tác của sinh viên, cán bộ quản lý và quản trị viên.
- **Đầu ra dự kiến:** Sơ đồ quy trình nghiệp vụ và bảng phân quyền.

### 1.4. Phát triển ứng dụng

#### 1.4.1. Xây dựng chức năng tài khoản và quản lý người dùng
- **Mô tả công việc:** Phát triển chức năng đăng nhập, đăng xuất, quản lý tài khoản và phân quyền người dùng.
- **Đầu ra dự kiến:** Chức năng quản lý tài khoản và phân quyền hoạt động.

#### 1.4.2. Xây dựng chức năng quản lý thông tin sinh viên
- **Mô tả công việc:** Phát triển chức năng thêm, xem, cập nhật và quản lý thông tin sinh viên.
- **Đầu ra dự kiến:** Chức năng quản lý hồ sơ sinh viên.

#### 1.4.3. Xây dựng chức năng quản lý tòa nhà, tầng và phòng
- **Mô tả công việc:** Phát triển chức năng quản lý thông tin tòa nhà, tầng, phòng, sức chứa và tình trạng sử dụng.
- **Đầu ra dự kiến:** Chức năng quản lý cơ sở vật chất ký túc xá.

#### 1.4.4. Xây dựng chức năng đăng ký ở ký túc xá
- **Mô tả công việc:** Phát triển chức năng để sinh viên gửi thông tin và nguyện vọng đăng ký ở ký túc xá.
- **Đầu ra dự kiến:** Chức năng đăng ký ở ký túc xá.

#### 1.4.5. Xây dựng chức năng tiếp nhận và xét duyệt hồ sơ
- **Mô tả công việc:** Phát triển chức năng để cán bộ tiếp nhận, kiểm tra thông tin và phê duyệt hoặc từ chối hồ sơ đăng ký.
- **Đầu ra dự kiến:** Chức năng tiếp nhận và xét duyệt hồ sơ.

#### 1.4.6. Xây dựng chức năng xếp ghép sinh viên vào phòng
- **Mô tả công việc:** Phát triển chức năng phân bổ sinh viên vào phòng theo các điều kiện và tiêu chí đã xác định.
- **Đầu ra dự kiến:** Chức năng xếp ghép sinh viên vào phòng.

#### 1.4.7. Xây dựng chức năng kiểm tra sức chứa và tình trạng phòng
- **Mô tả công việc:** Kiểm tra số lượng sinh viên trong phòng, sức chứa tối đa và tình trạng phòng để hạn chế xếp vượt số lượng hoặc xếp vào phòng không đủ điều kiện.
- **Đầu ra dự kiến:** Chức năng kiểm tra sức chứa và tình trạng phòng.

#### 1.4.8. Xây dựng chức năng tra cứu kết quả xếp phòng
- **Mô tả công việc:** Phát triển chức năng cho phép sinh viên và cán bộ tra cứu thông tin phòng đã được phân bổ.
- **Đầu ra dự kiến:** Chức năng tra cứu kết quả xếp phòng.

#### 1.4.9. Xây dựng chức năng lưu lịch sử và chuyển phòng
- **Mô tả công việc:** Lưu lại thông tin đăng ký, kết quả xếp phòng và các lần thay đổi phòng của sinh viên.
- **Đầu ra dự kiến:** Chức năng quản lý lịch sử và chuyển phòng.

#### 1.4.10. Xây dựng chức năng thông báo kết quả
- **Mô tả công việc:** Phát triển chức năng thông báo tình trạng hồ sơ và kết quả xếp phòng đến người dùng.
- **Đầu ra dự kiến:** Chức năng thông báo kết quả.

#### 1.4.11. Xây dựng chức năng thống kê tình trạng sử dụng phòng
- **Mô tả công việc:** Tổng hợp dữ liệu về số lượng phòng, số chỗ đã sử dụng, số chỗ còn trống và tình hình phân bổ sinh viên.
- **Đầu ra dự kiến:** Màn hình thống kê và báo cáo tình trạng sử dụng phòng.

#### 1.4.12. Xây dựng chức năng AI gợi ý phòng phù hợp
- **Mô tả công việc:** Nghiên cứu và phát triển chức năng đề xuất phòng phù hợp dựa trên các tiêu chí đã xác định; thực hiện khi đáp ứng điều kiện về thời gian và nguồn lực.
- **Đầu ra dự kiến:** Chức năng gợi ý phòng phù hợp hoặc bản thử nghiệm chức năng.

### 1.5. Kiểm thử và hoàn thiện hệ thống

#### 1.5.1. Kiểm thử từng chức năng
- **Mô tả công việc:** Kiểm tra hoạt động của từng chức năng, phát hiện lỗi và đối chiếu kết quả với yêu cầu đã đặt ra.
- **Đầu ra dự kiến:** Kết quả kiểm thử chức năng.

#### 1.5.2. Kiểm thử tích hợp toàn hệ thống
- **Mô tả công việc:** Kiểm tra sự phối hợp giữa các chức năng quản lý sinh viên, đăng ký, xét duyệt, xếp phòng và tra cứu.
- **Đầu ra dự kiến:** Báo cáo kiểm thử tích hợp.

#### 1.5.3. Kiểm thử phân quyền và tính chính xác của dữ liệu
- **Mô tả công việc:** Kiểm tra quyền truy cập của từng nhóm người dùng và tính chính xác, nhất quán của dữ liệu.
- **Đầu ra dự kiến:** Báo cáo kiểm thử phân quyền và dữ liệu.

#### 1.5.4. Sửa lỗi và hoàn thiện ứng dụng
- **Mô tả công việc:** Khắc phục các lỗi phát hiện trong quá trình kiểm thử và điều chỉnh hệ thống trước khi triển khai.
- **Đầu ra dự kiến:** Phiên bản ứng dụng đã được hoàn thiện.

### 1.6. Triển khai và nghiệm thu

#### 1.6.1. Chuẩn bị môi trường và triển khai ứng dụng
- **Mô tả công việc:** Chuẩn bị môi trường cần thiết, cấu hình và đưa ứng dụng vào hoạt động.
- **Đầu ra dự kiến:** Ứng dụng được triển khai trên môi trường sử dụng.

#### 1.6.2. Hướng dẫn người dùng sử dụng hệ thống
- **Mô tả công việc:** Soạn tài liệu và hướng dẫn sinh viên, cán bộ quản lý ký túc xá sử dụng các chức năng của hệ thống.
- **Đầu ra dự kiến:** Tài liệu hướng dẫn sử dụng.

#### 1.6.3. Nghiệm thu và bàn giao sản phẩm
- **Mô tả công việc:** Đánh giá mức độ hoàn thành của sản phẩm so với mục tiêu và yêu cầu dự án; thực hiện bàn giao.
- **Đầu ra dự kiến:** Biên bản nghiệm thu và sản phẩm bàn giao.

## 3. Lưu ý về phạm vi dự án

- **Must Have:** Các chức năng thiết yếu để hệ thống có thể vận hành quy trình quản lý đăng ký, xét duyệt và xếp ghép phòng.
- **Should Have:** Các chức năng quan trọng giúp nâng cao hiệu quả quản lý như lưu lịch sử, thông báo và thống kê.
- **Could Have:** Chức năng bổ sung như AI gợi ý phòng, được thực hiện khi có đủ thời gian và nguồn lực.
- **Won't Have:** Các chức năng được xác định chưa triển khai trong phiên bản đầu tiên và có thể xem xét ở giai đoạn sau.

## 4. Kết luận

Cấu trúc phân rã công việc WBS giúp chia dự án thành các giai đoạn và gói công việc cụ thể, xác định rõ nội dung thực hiện cũng như đầu ra của từng công việc. Nhờ đó, nhóm có cơ sở để phân công nhiệm vụ, theo dõi tiến độ, kiểm soát phạm vi và hạn chế phát sinh công việc ngoài kế hoạch.
