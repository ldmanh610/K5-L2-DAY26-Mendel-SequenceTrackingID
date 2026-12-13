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
  - **Phase 2 & Giữ sổ ID (`SO_ID.csv`):**
    - Nhận đủ 17 `gid` (`1–17`) tại frame gối 6 từ STT 2 (`26c974f`), đối chiếu trực tiếp với bộ Track đã Merge tay ở khúc 6–9 và kiểm chứng lại 4 điểm lệch ở frame 6 bằng ảnh camera frame 0 & 6: xác nhận vị trí `(9,0; +6,2)` phía trước hatchback xanh (`KA-CS 859`, `gid=1`) là bụi cây + biển báo xanh nên **bỏ khối `Car` này ở Phase 2** (ghi vào `QUYET_DINH.md`), sửa yaw `Car gid=1` về `0°`, giữ `gid=11` dạng `CUBOID SHAPE` 1-frame tại frame 6 để khớp 17/17 với STT 2, và giữ trạng thái `Occluded` cho `Pedestrian gid=14` `(22,14; −9,05)` tại frame 9 để nối liền Track sang frame 10 của STT 4.
    - Đã xuất và nộp `nop_bai/p2/3.json` cùng bản gốc `nop_bai/p2/goc/3.json` (16 Track `gid` 1–10, 12–17 + 1 Shape 1-frame `gid` 11; không phát sinh `gid` mới). Chạy ghép thử `tools/ghep.py --track` trên `p2/1.json + 2.json + 3.json` đạt **17 Track liên tục**, **0 lỗi `gid` / lớp / hướng / thừa thiếu khối** tại frame 3 và frame 6.
    - Cập nhật `SO_ID.csv` (`frame_cuoi` đến 9 cho 16 vật còn tiếp tục và đến 6 cho `gid=11`), cập nhật `QUYET_DINH.md`, `KIEM_CHEO.md` và lập bảng bàn giao 16 `gid` tại frame 9 cho Lương Đức Mạnh (STT 4).
  - **Còn lại:** chờ STT 4, 5, 6 nộp Phase 2 để kiểm chéo khúc 9–12 của STT 4, đối chiếu `SO_ID.csv` lần cuối sau khi ghép toàn chuỗi `p2/nhom.json`, chạy `tools/kiem_tra.py --phase 2 --so-nguoi 6` và tự nộp link repo lên LMS.
- Bài học rút ra:
  - **Phải soát lại cả point cloud lẫn ảnh camera ở nhiều frame (kể cả frame đầu) trước khi kết luận vật bị cắt mép.** Khối `(9,0; +6,2)` có hơn 300 điểm LiDAR và bị cắt ngoài mép trái camera ở frame 6–9 nên từng bị tưởng nhầm là xe đỗ, nhưng đối chiếu lại ảnh frame 0 thì thực tế là bụi cây thấp và biển báo xanh.
  - **Hướng của vật phải xác định từ chuyển động qua các frame và chi tiết đầu/đuôi trong ảnh camera, không mặc định 0° hay đoán từ LiDAR.** Một lỗi hướng ở frame gối sẽ thành lỗi ghép của cả nhóm.
  - **Ca chưa có trong guideline (xe buýt, vật bị che khuất 1 frame như `gid=14`, vật chỉ xuất hiện 1 frame ở biên như `gid=11`) phải chốt sớm trong `QUYET_DINH.md` và ghi rõ khi bàn giao frame gối.** Nhờ vậy `ghep.py --track` ghép liền Track qua ranh giới mà không bị vỡ hay đổi ID.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
