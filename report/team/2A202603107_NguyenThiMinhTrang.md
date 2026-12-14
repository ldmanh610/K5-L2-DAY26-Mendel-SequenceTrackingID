# Báo cáo cá nhân — Nguyễn Thị Minh Trang (2A202603107)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Minh Trang
- MSSV: `2A202603107`
- Email: …
- STT trong nhóm: 2
- Khúc phụ trách: frame 3–6 (gồm cả hai đầu)
- Vai trò: Giữ guideline

## 2. Phần việc phụ trách

Tổng hợp bất đồng khi hiệu chỉnh frame 0 và 12. Đối chiếu `GUIDELINE.md`, cùng nhóm chốt các ca khó và ghi frame, quyết định và lý do vào `QUYET_DINH.md`.

## 3. Công việc được giao theo từng phase

- **Hiệu chỉnh:** Gán độc lập frame 0 và 12, sau đó so số lượng vật, lớp, hướng và kích thước với cả nhóm.
- **Phase 1:** Gán cuboid ở chế độ Shape cho frame 3–6. Xuất `nop_bai/p1/2.json` và lưu bản gốc trước kiểm chéo.
- **Kiểm chéo:** Kiểm khúc 6–9 của Đỗ Phương Mạnh (STT 3) ở cả hai phase. Đối chiếu tại frame gối 3 và 6 với người phụ trách khúc liền kề, ghi lỗi vào `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- **Phase 2:** Gộp cuboid của cùng vật thành Track, gán `gid` nhất quán và tua kiểm tra bằng **Color by → Instance**. Nhận `gid` từ Quang tại frame 3, ghi `gid` mới vào sổ và bàn giao `gid` tại frame 6 cho Đỗ Phương Mạnh. Xuất `nop_bai/p2/2.json` và lưu bản gốc trước kiểm chéo.

## 4. Bằng chứng cần nộp

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau kiểm chéo: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Sản phẩm theo vai trò: `QUYET_DINH.md`.

## 5. Kết quả thực tế và tự đánh giá

- Công việc đã hoàn thành: hiệu chỉnh frame 0/12; Phase 1 gán khúc 3–6 và xuất `nop_bai/p1/2.json` + `goc/2.json` (commit `6e254d5`, sửa nhãn xe `e556745`); đối chiếu frame gối 6 với STT3 và ghi `KIEM_CHEO.md`. Phase 2: nhận `gid` 1–17 từ Quang tại frame 3, gộp 58 cuboid frames 3–6 thành 17 Track, không phát sinh `gid` mới, bàn giao `gid` 1–17 tại frame 6 cho STT3; xuất `nop_bai/p2/2.json` + `goc/2.json` (commit `26c974f`). Kiểm tra nội bộ: 17 `gid` duy nhất, mọi track đều có mặt tại frame 6, bước nhảy vị trí ≤1,35 m/frame, không track nào đổi lớp.
- Kiểm chéo Phase 2 khúc 6–9 của STT3 (`p2/3.json`): 16/17 `gid` khớp tại frame gối 6, `gid=11` vắng là đúng; đã ghi `KIEM_CHEO.md` và cảnh báo `Car gid=1/4/6` đứng yên cần STT3 xác nhận ảnh.
- Tự sửa theo kiểm chéo: chuẩn hóa 29 shape `Pedestrian` trong `p2/2.json` về `0,6 × 0,6 × 1,75`.
- Còn lại: tự kiểm trực quan bằng **Color by → Instance** trên task `P2` (id 33); chờ STT4–6 nộp `p2/4..6.json`, nhóm ghép `--track`, chạy `kiem_tra.py --phase 2` và nộp link LMS.
- Bài học rút ra: phải đối chiếu frame gối ngay sau khi gán; kích thước Pedestrian chuẩn ~0,6×0,6×1,75, không để khối mặc định 1×1×1; xe lớn phải phân Van/Truck/Car theo ảnh trước khi chốt.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
