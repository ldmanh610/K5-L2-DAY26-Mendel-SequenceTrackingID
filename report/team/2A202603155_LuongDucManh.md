# Báo cáo cá nhân — Lương Đức Mạnh (2A202603155)

## 1. Thông tin thành viên

- Họ tên: Lương Đức Mạnh
- MSSV: `2A202603155`
- Email: 369ldmanh@gmail.com
- STT trong nhóm: 4
- Khúc phụ trách: frame 9–12 (gồm cả hai đầu)
- Vai trò: Trưởng nhóm

## 2. Phần việc phụ trách

Điền `TEAM.md` theo STT đã phân công và chuẩn bị ba sổ từ `mau/`. Ghép tệp của sáu thành viên ở cả hai phase, bàn giao các dòng bất đồng cho người phụ trách, rồi ghép lại sau khi sửa. Chạy `tools/kiem_tra.py` với `--so-nguoi 6` ở cả hai mốc và phụ trách push bài nhóm.

## 3. Công việc được giao theo từng phase

- **Hiệu chỉnh:** Gán độc lập frame 0 và 12, sau đó so số lượng vật, lớp, hướng và kích thước với cả nhóm.
- **Phase 1:** Gán cuboid ở chế độ Shape cho frame 9–12. Xuất `nop_bai/p1/4.json` và lưu bản gốc trước kiểm chéo.
- **Kiểm chéo:** Kiểm khúc 12–17 của Phạm Tiến Phát (STT 5) ở cả hai phase. Đối chiếu tại frame gối 9 và 12 với người phụ trách khúc liền kề, ghi lỗi vào `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- **Phase 2:** Gộp cuboid của cùng vật thành Track, gán `gid` nhất quán và tua kiểm tra bằng **Color by → Instance**. Nhận `gid` từ Đỗ Phương Mạnh tại frame 9, ghi `gid` mới vào sổ và bàn giao `gid` tại frame 12 cho Phát. Xuất `nop_bai/p2/4.json` và lưu bản gốc trước kiểm chéo.

## 4. Bằng chứng cần nộp

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau kiểm chéo: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Sản phẩm theo vai trò: `TEAM.md` và hai bản ghép `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`.

## 5. Kết quả thực tế và tự đánh giá

- **Chuẩn bị nhóm:** Cập nhật `TEAM.md` theo phân công 6 thành viên và đưa ba sổ nhóm ra thư mục gốc.
- **Phase 1:** Bản gốc trước kiểm chéo tại `nop_bai/p1/goc/4.json` có 55 cuboid. Bản `nop_bai/p1/4.json` tại commit `74dee56` có 64 cuboid, lần lượt 16, 17, 18 và 13 ở frame 9–12. Trường `source` trong bản này ghi 59 `auto`, 4 `semi-auto` và 1 `manual`.
- **Kiểm chéo:** Bản ghép tại commit `42abc1e` khớp 16/16 cuboid với STT 3 ở frame 9 và 13/13 với STT 5 ở frame 12. Lần rà soát ghi trong `KIEM_CHEO.md` xác nhận cả hai frame gối không còn chênh lệch phải xử lý về ghép cặp, lớp, hướng hoặc kích thước. Hướng xe `Car` gần tọa độ (15,9, 6,1) đã thống nhất gần 0°. Xe buýt gán lớp `Truck` với chiều dài 11,0 m.
- **Phase 2:** Đã tạo task P2 trên CVAT (job `#4820847`). Backup đã kiểm tra vẫn có 64 Shape, 0 Track và 0 `gid` trong frame 9–12. Đang chờ ZIP xuất từ CVAT có Track và bảng `gid` frame 9 từ Đỗ Phương Mạnh (STT 3). Sau khi đối chiếu ID, bàn giao bảng `gid` frame 12 cho Phạm Tiến Phát (STT 5). Hai tệp `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json` chưa nộp.
- **Ghi chú kỹ thuật:** Có thể đảo yaw 180° để sửa hướng mà giữ nguyên tâm và kích thước. Sau khi chỉnh, cần kiểm tra các frame liền kề và đối chiếu lại ở frame gối.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
