# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom11-66httt1`
- **Tên lớp học phần:** Quản Lý Dự Án Công Nghệ Thông Tin - Lớp `66HTTT1`
- **Tên đề tài / dự án:** Tìm hiểu và áp dụng Agent-first IDE cho nhiệm vụ phân tích và xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá của Trường Đại học Thủy Lợi
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên           | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án               | Nhiệm Vụ Phân Công                                                                             | Tỷ Lệ Đóng Góp (%) | Email                   |
| :-: | :------------------ | :----------: | :-----------: | :-------------------------------- | :--------------------------------------------------------------------------------------------- | :----------------: | :---------------------- |
|  1  | Vũ Thị Nga          |  2451160814  |    66HTTT1    | Nhóm trưởng (PM)                  | Lập Project Charter, WBS, quản lý tiến độ và điều phối nhóm                                    |        25%         | vunga130606@gmail.com   |
|  2  | Phạm Tiến Anh       |  2451160747  |    66HTTT1    | Thành viên (QA / Quản lý rủi ro) | Lập ma trận RACI, quy trình kiểm soát thay đổi phạm vi, quản lý rủi ro và kiểm thử hệ thống    |        25%         | tienanhpham60@gmail.com |
|  3  | Nguyễn Thạc Gia Huy |  2451160791  |    66HTTT1    | Thành viên (BA / Dev)             | Xây dựng tổng quan, mục tiêu dự án (SMART), phân tích các bên liên quan và phát triển mã nguồn |        25%         | rainly0502@gmail.com    |
|  4  | Dương Thế Sơn       |  2451160821  |    66HTTT1    | Thành viên (BA / Dev)             | Phân tích yêu cầu, lập tuyên bố phạm vi và tiêu chí nghiệm thu dự án                           |        25%         | potatoguy1511@gmail.com |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) được đặt trong thư mục `nhom11-66httt1/` theo cấu trúc:

```text
nhom11-66httt1/
├── danhsachnhom.md                         # Tệp tin thông tin nhóm này
├── README.md                               # Tổng quan dự án và hướng dẫn xem tài liệu/chạy demo
├── projects/                               # Hồ sơ triển khai đề tài NCKH theo từng giai đoạn
│   └── 01-nckh/
│       └── 01-pham-vi-du-an/               # Task 01: Xác định phạm vi dự án
│           ├── 01_tong_quan_va_muc_tieu.md
│           ├── 02_tuyen_bo_pham_vi.md
│           ├── 03_wbs_phan_ra_cong_viec.md
│           └── 04_raci_va_kiem_soat_pham_vi.md
├── docs/                                   # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/                 # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/                        # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/                 # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf                     # Báo cáo tổng kết đồ án
└── src/                                    # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu

- **Công cụ quản lý dự án và soạn thảo:** Git / GitHub, Agent-first IDE, Markdown, Microsoft Excel
- **Hệ điều hành (dự kiến chạy demo):** Windows 11
- **Nền tảng thực thi (dự kiến cho `src/`):** Ngăn xếp Web mã nguồn mở (Node.js >= 18.x / Python >= 3.10) — sẽ cập nhật lệnh cài đặt cụ thể khi hoàn thiện mã nguồn trong `src/`
- **Cơ sở dữ liệu (dự kiến cho `src/`):** Hệ quản trị CSDL quan hệ mã nguồn mở (MySQL / PostgreSQL)

### 4.2. Các bước cài đặt và khởi chạy

1. **Bước 1:** Thiết lập cấu hình môi trường cục bộ (sao chép tệp cấu hình mẫu `.env.example` sang `.env` khi triển khai `src/`).
2. **Bước 2:** Cài đặt các gói phụ thuộc theo hướng dẫn cụ thể của `src/backend/` và `src/frontend/`.
3. **Bước 3:** Nạp dữ liệu mẫu giả lập KTX vào `src/database/` và khởi chạy ứng dụng hoặc mở tệp kế hoạch dự án tương ứng trong `projects/` và `docs/`.
