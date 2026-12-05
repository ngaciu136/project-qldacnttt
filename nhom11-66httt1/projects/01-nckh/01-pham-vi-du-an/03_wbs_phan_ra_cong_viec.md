# 03. Cấu Trúc Phân Rã Công Việc (WBS)

## 1. Sơ đồ phân rã công việc (tối thiểu 3 cấp)
- Cấp 1: Dự án
- Cấp 2: Giai đoạn / Hạng mục
- Cấp 3: Gói công việc (Work Packages)

## 2. Từ điển WBS

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :--- | :--- | :--- | :--- |
| | | | |
# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)

## 1. Sơ đồ phân rã công việc

**Cấp 1:** Dự án xây dựng ứng dụng quản lý xếp ghép phòng ký túc xá
Trường Đại học Thủy lợi.

**Cấp 2:** Các giai đoạn chính của dự án.

**Cấp 3:** Các gói công việc (Work Packages) cần thực hiện trong từng
giai đoạn.

``` text
1.0. DỰ ÁN QUẢN LÝ XẾP GHÉP PHÒNG KÝ TÚC XÁ TLU
│
├── 1.1. Khởi động và lập kế hoạch dự án
│   ├── 1.1.1. Xác định mục tiêu và phạm vi dự án
│   ├── 1.1.2. Xác định đối tượng sử dụng và các bên liên quan
│   └── 1.1.3. Lập kế hoạch tiến độ và phân công công việc
│
├── 1.2. Khảo sát và phân tích yêu cầu
│   ├── 1.2.1. Khảo sát quy trình quản lý ký túc xá
│   ├── 1.2.2. Phân tích yêu cầu chức năng HM-01 đến HM-12
│   ├── 1.2.3. Phân tích yêu cầu phi chức năng
│   └── 1.2.4. Phân loại và ưu tiên yêu cầu theo MoSCoW
│
├── 1.3. Thiết kế hệ thống
│   ├── 1.3.1. Thiết kế kiến trúc và cơ sở dữ liệu
│   ├── 1.3.2. Thiết kế giao diện người dùng
│   └── 1.3.3. Thiết kế quy trình nghiệp vụ và phân quyền
│
├── 1.4. Phát triển ứng dụng
│   ├── 1.4.1. Xây dựng chức năng tài khoản và quản lý sinh viên
│   ├── 1.4.2. Xây dựng chức năng quản lý tòa nhà, tầng và phòng
│   ├── 1.4.3. Xây dựng chức năng đăng ký và xét duyệt hồ sơ
│   ├── 1.4.4. Xây dựng chức năng xếp ghép và kiểm tra chỗ trống
│   ├── 1.4.5. Xây dựng chức năng tra cứu kết quả phân phòng
│   ├── 1.4.6. Xây dựng chức năng lịch sử và chuyển phòng
│   ├── 1.4.7. Xây dựng chức năng thông báo và thống kê
│   └── 1.4.8. Phát triển chức năng AI gợi ý phòng phù hợp
│
├── 1.5. Kiểm thử và hoàn thiện hệ thống
│   ├── 1.5.1. Kiểm thử từng chức năng
│   ├── 1.5.2. Kiểm thử tích hợp các chức năng
│   ├── 1.5.3. Kiểm thử phân quyền và dữ liệu
│   └── 1.5.4. Sửa lỗi và hoàn thiện hệ thống
│
└── 1.6. Triển khai và nghiệm thu
    ├── 1.6.1. Triển khai ứng dụng trên môi trường sử dụng
    ├── 1.6.2. Hướng dẫn sử dụng hệ thống
    └── 1.6.3. Nghiệm thu và bàn giao sản phẩm
```

## 2. Từ điển WBS

  -----------------------------------------------------------------------
  Mã WBS            Tên gói công việc Mô tả công việc   Đầu ra dự kiến
  ----------------- ----------------- ----------------- -----------------
  1.1.1             Xác định mục tiêu Xác định mục      Tài liệu mục tiêu
                    và phạm vi dự án  tiêu, giới hạn và và phạm vi dự án
                                      các chức năng của 
                                      hệ thống quản lý  
                                      KTX.              

  1.1.2             Xác định đối      Xác định vai trò  Danh sách các bên
                    tượng sử dụng     và nhu cầu của    liên quan
                                      sinh viên, cán bộ 
                                      KTX và quản trị   
                                      viên.             

  1.1.3             Lập kế hoạch dự   Xác định tiến độ, Kế hoạch thực
                    án                nguồn lực và phân hiện dự án
                                      công nhiệm vụ cho 
                                      các thành viên.   

  1.2.1             Khảo sát quy      Tìm hiểu quy      Tài liệu khảo sát
                    trình quản lý KTX trình đăng ký,    nghiệp vụ
                                      xét duyệt, xếp    
                                      phòng và chuyển   
                                      phòng.            

  1.2.2             Phân tích yêu cầu Phân tích 12 hạng Danh sách yêu cầu
                    chức năng         mục chức năng     chức năng
                                      HM-01 đến HM-12   
                                      trong phạm vi     
                                      phiên bản 1.0.    

  1.2.3             Phân tích yêu cầu Xác định yêu cầu  Danh sách yêu cầu
                    phi chức năng     về bảo mật, hiệu  phi chức năng
                                      năng, tính dễ sử  
                                      dụng và khả năng  
                                      truy cập.         

  1.2.4             Phân loại yêu cầu Phân loại 16 hạng Bảng phân loại
                    MoSCoW            mục theo Must     MoSCoW
                                      Have, Should      
                                      Have, Could Have  
                                      và Won't Have.    

  1.3.1             Thiết kế kiến     Xây dựng kiến     Sơ đồ kiến trúc,
                    trúc và cơ sở dữ  trúc hệ thống và  ERD và thiết kế
                    liệu              mô hình dữ liệu   cơ sở dữ liệu
                                      quản lý sinh      
                                      viên, phòng và hồ 
                                      sơ đăng ký.       

  1.3.2             Thiết kế giao     Thiết kế giao     Bản thiết kế giao
                    diện người dùng   diện đăng nhập,   diện
                                      đăng ký KTX, quản 
                                      lý phòng và tra   
                                      cứu kết quả.      

  1.3.3             Thiết kế quy      Thiết kế luồng xử Sơ đồ quy trình
                    trình và phân     lý nghiệp vụ và   và bảng phân
                    quyền             quyền của từng    quyền
                                      nhóm người dùng.  

  1.4.1             Tài khoản và quản Xây dựng chức     Chức năng HM-01,
                    lý sinh viên      năng đăng nhập,   HM-02
                                      phân quyền và     
                                      quản lý hồ sơ     
                                      sinh viên.        

  1.4.2             Quản lý tòa nhà,  Xây dựng chức     Chức năng HM-03
                    tầng và phòng     năng quản lý danh 
                                      mục tòa nhà,      
                                      tầng, phòng và    
                                      sức chứa.         

  1.4.3             Đăng ký và xét    Xây dựng chức     Chức năng HM-04,
                    duyệt hồ sơ       năng sinh viên    HM-05
                                      gửi đơn và cán bộ 
                                      xét duyệt hồ sơ.  

  1.4.4             Xếp ghép và kiểm  Xây dựng chức     Chức năng HM-06,
                    tra chỗ trống     năng xếp sinh     HM-07
                                      viên vào phòng,   
                                      kiểm tra sức chứa 
                                      và điều kiện      
                                      phòng.            

  1.4.5             Tra cứu kết quả   Xây dựng chức     Chức năng HM-08
                    phân phòng        năng tra cứu kết  
                                      quả và danh sách  
                                      sinh viên theo    
                                      phòng.            

  1.4.6             Lịch sử và chuyển Xây dựng chức     Chức năng HM-09
                    phòng             năng chuyển       
                                      phòng, trả phòng  
                                      và lưu lịch sử cư 
                                      trú.              

  1.4.7             Thông báo và      Xây dựng chức     Chức năng HM-10,
                    thống kê          năng gửi thông    HM-11
                                      báo và thống kê   
                                      tình trạng sử     
                                      dụng phòng.       

  1.4.8             AI gợi ý phòng    Phân tích tiêu    Chức năng HM-12
                    phù hợp           chí và đề xuất    
                                      phòng phù hợp cho 
                                      sinh viên; triển  
                                      khai nếu đủ thời  
                                      gian và nguồn     
                                      lực.              

  1.5.1             Kiểm thử từng     Kiểm tra hoạt     Kết quả kiểm thử
                    chức năng         động của từng     chức năng
                                      chức năng sau khi 
                                      phát triển.       

  1.5.2             Kiểm thử tích hợp Kiểm tra sự phối  Kết quả kiểm thử
                                      hợp giữa đăng ký, tích hợp
                                      xét duyệt, xếp    
                                      phòng và tra cứu. 

  1.5.3             Kiểm thử phân     Kiểm tra quyền    Báo cáo kiểm thử
                    quyền và dữ liệu  truy cập, tính    phân quyền và dữ
                                      chính xác và nhất liệu
                                      quán của dữ liệu. 

  1.5.4             Sửa lỗi và hoàn   Khắc phục lỗi     Phiên bản hệ
                    thiện             phát hiện trong   thống hoàn thiện
                                      quá trình kiểm    
                                      thử.              

  1.6.1             Triển khai ứng    Triển khai ứng    Hệ thống được
                    dụng              dụng Web          triển khai
                                      Responsive trên   
                                      môi trường sử     
                                      dụng phù hợp.     

  1.6.2             Hướng dẫn sử dụng Xây dựng tài liệu Tài liệu hướng
                                      hướng dẫn cho     dẫn sử dụng
                                      sinh viên và cán  
                                      bộ KTX.           

  1.6.3             Nghiệm thu và bàn Kiểm tra sản phẩm Biên bản nghiệm
                    giao              theo yêu cầu và   thu và sản phẩm
                                      bàn giao kết quả  bàn giao
                                      dự án.            
  -----------------------------------------------------------------------

## 3. Lưu ý về phạm vi WBS

-   **Must Have (HM-01 đến HM-08):** Ưu tiên triển khai trước để hoàn
    thành phiên bản MVP, bảo đảm quy trình đăng ký, xét duyệt, xếp ghép
    và tra cứu phòng có thể vận hành.
-   **Should Have (HM-09 đến HM-11):** Triển khai sau khi các chức năng
    cốt lõi ổn định nhằm nâng cao hiệu quả quản lý.
-   **Could Have (HM-12):** Chỉ triển khai khi còn đủ thời gian và nguồn
    lực.
-   **Won't Have (HM-13 đến HM-16):** Không triển khai trong phiên bản
    1.0; được xem xét ở các giai đoạn nâng cấp tiếp theo.

Các hạng mục HM-13 đến HM-16 không được đưa thành gói phát triển trong
WBS phiên bản 1.0 vì nằm ngoài phạm vi đã xác định.

## 4. Kết luận

Cấu trúc phân rã công việc WBS giúp chia dự án thành các giai đoạn và
gói công việc cụ thể, xác định rõ nội dung thực hiện cũng như đầu ra của
từng công việc. Nhờ đó, nhóm có cơ sở để phân công nhiệm vụ, theo dõi
tiến độ, kiểm soát phạm vi và hạn chế phát sinh công việc ngoài kế
hoạch.
