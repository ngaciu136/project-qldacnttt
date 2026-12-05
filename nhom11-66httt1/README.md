# Nhóm 11 - Lớp 66HTTT1 (`nhom11-66httt1`)

Kho lưu trữ tài liệu quản lý dự án, mã nguồn minh họa (nếu có) và báo cáo đồ án học phần **Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)**.

---

## 1. Thông Tin Dự Án

- **Mã nhóm & nhánh làm việc:** `nhom11-66httt1`
- **Lớp sinh hoạt:** `66HTTT1`
- **Tên đề tài / dự án:** [Điền tên đề tài đồ án / dự án CNTT]
- **Giảng viên hướng dẫn:** [Điền tên giảng viên]
- **Kho Fork của nhóm:** `https://github.com/ngaciu136/project-qldacnttt`

---

## 2. Thành Viên Nhóm

| STT | Họ và Tên | MSSV | Lớp | Vai trò |
| :-: | :--- | :-: | :-: | :--- |
| 1 | **Vũ Thị Nga** | 2451160814 | 66HTTT1 | **Nhóm trưởng** (PM) |
| 2 | Phạm Tiến Anh | 2451160747 | 66HTTT1 | Thành viên |
| 3 | Nguyễn Thạc Gia Huy | 2451160791 | 66HTTT1 | Thành viên |
| 4 | Dương Thế Sơn | 2451160821 | 66HTTT1 | Thành viên |

> Chi tiết phân công nhiệm vụ, tỷ lệ đóng góp và email xem tại [danhsachnhom.md](./danhsachnhom.md).

---

## 3. Cấu Trúc Thư Mục Nhóm

```text
nhom11-66httt1/
├── README.md                    # Tổng quan dự án và hướng dẫn làm việc của nhóm
├── danhsachnhom.md              # Danh sách thành viên, vai trò và phân công nhiệm vụ
├── docs/                        # Tài liệu quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án (Project Charter), tuyên bố phạm vi
│   ├── 02_ke_hoach/             # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí, nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro (Risk Register), biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án và slide thuyết trình
└── src/                         # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Đọc Tài Liệu & Chạy Demo

1. **Tài liệu quản lý dự án:** Xem trong thư mục `docs/` theo từng giai đoạn từ `01_project_charter/` đến `03_giam_sat_rui_ro/`.
2. **Mã nguồn demo (nếu có):** Cập nhật hướng dẫn cài đặt môi trường và khởi chạy trong mục 4 của [danhsachnhom.md](./danhsachnhom.md) và tại đây khi hoàn thiện mã nguồn trong `src/`.

---

## 5. Hướng Dẫn Làm Việc Git Cho Thành Viên Nhóm

### 5.1. Lần đầu tham gia (Sau khi được nhóm trưởng thêm làm Collaborator)

1. Cấu hình Git trên máy cá nhân (trùng email tài khoản GitHub):
   ```bash
   git config --global user.name "Họ và Tên"
   git config --global user.email "email_github_cua_ban@example.com"
   ```
2. Clone kho Fork của nhóm và chuyển sang nhánh `nhom11-66httt1`:
   ```bash
   git clone https://github.com/ngaciu136/project-qldacnttt.git
   cd project-qldacnttt
   git checkout --track origin/nhom11-66httt1
   ```

### 5.2. Quy trình cập nhật và nộp tài liệu hằng ngày

```bash
# 1. Đảm bảo đang ở đúng nhánh của nhóm và kéo code mới nhất
git checkout nhom11-66httt1
git pull origin nhom11-66httt1

# 2. Chỉ thêm/sửa tệp bên trong thư mục nhom11-66httt1/
# Kiểm tra trạng thái tệp trước khi add
git status

# 3. CHỈ định đường dẫn thư mục nhóm (KHÔNG dùng git add . ở thư mục gốc)
git add nhom11-66httt1/

# 4. Commit theo quy chuẩn
git commit -m "docs(nhom11-66httt1): <mo ta ngan gon thay doi>"

# 5. Đẩy lên nhánh nhóm
git push origin nhom11-66httt1
```

### 5.3. Lưu ý bắt buộc
- **Không** commit hoặc push trực tiếp vào nhánh `main`.
- **Không** chỉnh sửa bất kỳ tệp nào nằm ngoài `nhom11-66httt1/` (`README.md` gốc, `.gitignore`, `_template_nhom/`).
- **Không** đưa lên kho các tệp tạm/thư viện/tệp nén (`node_modules/`, `.env`, `.DS_Store`, `~$*`, `*.zip`, `*.rar`).
