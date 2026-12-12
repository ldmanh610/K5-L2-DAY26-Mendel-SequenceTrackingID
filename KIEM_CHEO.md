# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 3 (Đỗ Phương Mạnh) → 4 (Lương Đức Mạnh) | 9–12 | Toàn bộ 55 khối | Cả 55 khối trong `4.json` có `source: auto`, còn các bản gán tay khác (ví dụ `5.json`) có `source: manual`. Cần xác nhận khối được vẽ tay trong CVAT, không nhập từ nhãn có sẵn hoặc mô hình (RUBRIC: vi phạm thì 0 điểm). | Chưa |
| P1 | 3 → 4 | 9–12 | "Truck" ở giữa đường, cách ~33–36 m | Ảnh camera frame 9 cho thấy đây là **xe buýt** đỏ trắng, không phải xe tải. Hướng dẫn chưa có lớp cho xe buýt, nên nhóm cần chốt lớp trong `QUYET_DINH.md`. Ở frame 9, khúc 3 vẽ dài 11 m còn khúc 4 vẽ 6,5 m: lệch quá 15%, tâm lệch hơn 2 m nên `ghep.py` sẽ không ghép được hai khối. Đuôi xe ở cả hai bản đều nằm tại x ≈ 30. | Chưa |
| P1 | 3 → 4 | 9 | Pedestrian ở (22,3; −9,1) | Point cloud frame 9 chỉ có 2–3 điểm tại vị trí này (dưới 10), nên khúc 4 không gán ở frame 9 là đúng. | Không phải lỗi |
| P1 | 3 → 4 | 9–12 | Car ở (15,9; 6,1) | Khúc 4 đặt hướng 0°, nhưng ảnh camera frame 9 cho thấy xe đỗ quay đầu về phía xe ghi hình, nên hướng đúng là 180°. Hướng lệch 180° nên `ghep.py` sẽ báo ở frame 9. | Chưa |
| P1 | 3 → 4 | 9 | 3 Pedestrian ở (14,3; −8,3), (14,7; −7,5), (14,9; −6,5) | Khúc 4 chỉ gán 1 người ở (15,0; −5,1), trong khi mỗi vị trí trên có khoảng 190–230 điểm LiDAR và ảnh camera có nhóm người bên phải. Khúc 4 có thể thiếu 3 khối ở frame 9–12. | Chưa |
| P1 | 2 (Nguyễn Thị Minh Trang) → 3 (Đỗ Phương Mạnh) | 6 | frame gối | STT2 chỉ có 10 cuboid, STT3 có 17; STT2 thiếu Car (9,0; 6,2), Car (29,3; 6,3), Truck (32,9; 0,4) size 11×2,5×2,5 và cụm Pedestrian (22,5; 7,9/8,6), (34,0; −3,8/−4,7/−5,3); STT2 còn 1 Pedestrian (13,6; −6,7) không khớp STT3. | Chưa |
| P1 | 2 → 3 | 6 | xe (35,7; 3,6) | STT2 gán Car, STT3 gán Van (4,8×1,9×2,0); cần chốt lớp Van/Car. | Chưa |
| P1 | 2 → 3 | 6 | Cyclist (23,4; 4,1) và Pedestrian | Cyclist STT2 size 1,0×0,65×1,49 yaw 0 so với STT3 1,8×0,7×1,7 yaw π; nhiều Pedestrian STT2 size ~1,0 thay vì 0,6×0,6×1,75. | Chưa |
