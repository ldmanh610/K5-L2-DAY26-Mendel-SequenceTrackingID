# Báo cáo cá nhân — Đỗ Phương Mạnh (2A202603148)

## 1. Thông tin thành viên

- Họ tên: Đỗ Phương Mạnh
- MSSV: `2A202603148`
- Email: dophuongmanh04@gmail.com
- STT trong nhóm: 3
- Khúc phụ trách: frame 6–9 (gồm cả hai đầu)
- Vai trò: Giữ sổ ID

## 2. Phần việc phụ trách

Quản lý `SO_ID.csv`. Đối chiếu các `gid` mới do từng người cấp, kiểm tra lớp, mô tả, frame đầu, frame cuối và người cấp. Phối hợp xử lý các lỗi thiếu, trùng hoặc đổi `gid` trong `khac_biet_p2.csv`.

## 3. Công việc được giao theo từng phase

- **Hiệu chỉnh:** Gán độc lập frame 0 và 12, sau đó so số lượng vật, lớp, hướng và kích thước với cả nhóm.
- **Phase 1:** Gán cuboid ở chế độ Shape cho frame 6–9. Xuất `nop_bai/p1/3.json` và lưu bản gốc trước kiểm chéo.
- **Kiểm chéo:** Kiểm khúc 9–12 của Lương Đức Mạnh (STT 4) ở cả hai phase. Đối chiếu tại frame gối 6 và 9 với người phụ trách khúc liền kề, ghi lỗi vào `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- **Phase 2:** Gộp cuboid của cùng vật thành Track, gán `gid` nhất quán và tua kiểm tra bằng **Color by → Instance**. Nhận `gid` từ Trang tại frame 6, ghi `gid` mới vào sổ và bàn giao `gid` tại frame 9 cho Lương Đức Mạnh. Xuất `nop_bai/p2/3.json` và lưu bản gốc trước kiểm chéo.

## 4. Bằng chứng cần nộp

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau kiểm chéo: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Sản phẩm theo vai trò: `SO_ID.csv`.

## 5. Kết quả thực tế và tự đánh giá

- Công việc đã hoàn thành:
  - **Phase 1:** gán tay 67 cuboid (17 vật) ở frame 6–9 gồm 4 Car, 1 Van, 1 xe buýt (tạm gán `Truck`), 1 Cyclist và 10 Pedestrian. Trước khi chốt bản gốc, tự rà lại bằng point cloud và ảnh camera, rồi sửa: bổ sung Car đỗ sát lề trái bị cắt ở mép ảnh (thiếu ở cả 4 frame), xoay 180° cho 3 Pedestrian đang đi về phía xe ghi hình, nâng đáy khối của 2 Pedestrian và Van đang ăn xuống mặt đường. Đã nộp `nop_bai/p1/3.json` và `goc/3.json` (commit `e9b1089`).
  - **Kiểm chéo Phase 1 khúc 9–12 (STT 4):** ghi 5 dòng vào `KIEM_CHEO.md`: cả 55 khối có `source: auto`; xe buýt gán lớp Truck và dài 6,5 m so với 11 m bên khúc 3; Car (15,9; 6,1) ngược hướng 180°; có thể thiếu 3 Pedestrian ở frame 9–12; Pedestrian (22,3; −9,1) ở frame 9 chỉ có 2–3 điểm nên không gán là đúng.
  - **Frame gối 6 với STT 2:** đối chiếu 17 khối của mình với 10 khối của STT 2. Kết quả: STT 2 thiếu 8 vật, xe ở (36; 3,6) cần chốt lớp Van, Car (15,9; 6,2) và Cyclist bị ngược hướng ở bản STT 2. STT 2 đã ghi các lỗi này vào `KIEM_CHEO.md`.
  - **Phase 2:** đã gộp 17 vật thành 17 Track xuyên frame 6–9. Đặt `Occluded` cho Pedestrian (21,1; −9,2) ở frame 9 (chỉ còn 2–3 điểm) để giữ một Track. Đang chờ `gid` của STT 2 tại frame 6 để điền và nộp `nop_bai/p2/3.json`.
- Bài học rút ra:
  - **Phải soát lại cả point cloud lẫn ảnh camera trước khi chốt bản gốc.** Chiếc xe đỗ gần nhất bị cắt ở mép ảnh nên mình bỏ sót ở cả 4 frame, dù nó có hơn 300 điểm LiDAR. Vật càng gần và bị cắt ở mép càng dễ bị bỏ qua.
  - **Hướng của vật phải xác định từ chuyển động qua các frame, không mặc định 0°.** Người đi bộ đi về phía xe ghi hình phải quay mũi khối về phía xe. Xe đỗ thì phải nhìn đầu hay đuôi xe trong ảnh camera. Một lỗi hướng ở frame gối sẽ thành lỗi ghép của cả nhóm.
  - **Ca chưa có trong guideline (xe buýt) phải chốt sớm trong `QUYET_DINH.md`.** Nếu không, mỗi khúc gán một lớp và một kích thước khác nhau, và `ghep.py` không ghép được khối ở chỗ nối.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
