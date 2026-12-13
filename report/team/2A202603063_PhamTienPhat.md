# Báo cáo cá nhân — Phạm Tiến Phát (2A202603063)

## 1. Thông tin thành viên

- Họ tên: Phạm Tiến Phát
- MSSV: `2A202603063`
- Email: `s7phatnm@gmail.com`
- STT trong nhóm: 5
- Khúc phụ trách: frame 12–17 (gồm cả hai đầu)
- Vai trò: Kiểm hướng và kích thước

## 2. Phần việc phụ trách

Rà hướng và kích thước cuboid tại các frame gối 3, 6, 9, 12 và 17, đồng thời đối chiếu `khac_biet_p1.csv` và `khac_biet_p2.csv`. Ghi nhận sai lệch vượt 15° về hướng hoặc 15% về kích thước và kiểm tra lại sau khi chủ khúc sửa.

## 3. Công việc được giao theo từng phase

- **Hiệu chỉnh:** Gán độc lập frame 0 và 12, sau đó so số lượng vật, lớp, hướng và kích thước với cả nhóm.
- **Phase 1:** Gán cuboid ở chế độ Shape cho frame 12–17. Xuất `nop_bai/p1/5.json` và lưu bản gốc trước kiểm chéo.
- **Kiểm chéo:** Kiểm khúc 17–24 của Lê Việt Long (STT 6) ở cả hai phase. Đối chiếu tại frame gối 12 và 17 với người phụ trách khúc liền kề, ghi lỗi vào `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- **Phase 2:** Gộp cuboid của cùng vật thành Track, gán `gid` nhất quán và tua kiểm tra bằng **Color by → Instance**. Nhận `gid` từ Lương Đức Mạnh tại frame 12, ghi `gid` mới vào sổ và bàn giao `gid` tại frame 17 cho Long. Xuất `nop_bai/p2/5.json` và lưu bản gốc trước kiểm chéo.

## 4. Bằng chứng cần nộp

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau kiểm chéo: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Sản phẩm theo vai trò: Các mục kiểm hướng và kích thước trong `KIEM_CHEO.md`.

## 5. Kết quả thực tế và tự đánh giá

- Công việc đã hoàn thành:
  - Hoàn thành gán cuboid 3D Phase 1 cho khúc được giao (frame `12–17`, gồm cả hai frame gối `12` và `17`) và xuất đủ `nop_bai/p1/5.json` cùng bản gốc `nop_bai/p1/goc/5.json` (70 cuboid trên 15 đối tượng: 3 `Car`, 1 `Van`, 1 `Truck`, 1 `Cyclist`, 9 `Pedestrian`; 0 vi phạm điều kiện `≤ 40 m` và `≥ 10` điểm LiDAR; kích thước nhất quán theo từng vật và đáy bám mặt đường).
  - Đã hoàn thành rà soát hướng (`> 15°`) và kích thước (`> 15%`) Phase 1 tại tất cả các frame gối (`3, 6, 9, 12, 17`) trên `1.json..6.json`, kiểm chứng hướng `Car (15,9; +6,1)` qua ảnh camera frame `0, 6, 9`, hoàn tất kiểm chéo khúc `17–24` của Lê Việt Long (STT 6), và rà soát lại sau commit `42abc1e`: bất đồng ghép nhóm giảm từ `46` xuống còn `4` dòng (toàn bộ ở frame `6` giữa STT 2 và STT 3), các frame gối `3, 9, 12, 17` đều đạt `0` lỗi (`KIEM_CHEO.md`).
  - Đã đồng bộ lại bộ Track Phase 2 cho khúc `12–17` theo bản Phase 1 chốt sau `42abc1e` (`14` Track + `1` Shape 1-frame = `70` cuboid, thống nhất `Truck 11,00 m` và `Cyclist 1,80×0,70×1,70 m`; chỉ cần nhận `gid` bàn giao từ Lương Đức Mạnh tại frame `12`, cấp tiếp `2` `gid` mới cho 2 `Pedestrian` xuất hiện từ frame `14` vào `SO_ID.csv` và bàn giao `10` `gid` tại frame `17` cho Lê Việt Long là xuất được `nop_bai/p2/5.json` và `nop_bai/p2/goc/5.json`).
- Bài học rút ra: Chuỗi dữ liệu dùng tọa độ world nên khoảng cách `≤ 40 m` phải tính theo vị trí xe ghi hình ở từng frame; đồng thời mặt đất thay đổi cao độ rõ ở các frame `15–17` nên cần bám theo mặt phẳng đất cục bộ và khóa kích thước cố định cho từng vật để không bị lệch khi nối Track qua frame gối.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
