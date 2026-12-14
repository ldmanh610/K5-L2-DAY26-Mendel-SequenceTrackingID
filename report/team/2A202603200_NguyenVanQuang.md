# Báo cáo cá nhân — Nguyễn Văn Quang (2A202603200)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Văn Quang
- MSSV: `2A202603200`
- Email: nguyenvanquang30112k4@gmail.com
- STT trong nhóm: 1
- Khúc phụ trách: frame 0–3 (gồm cả hai đầu)
- Vai trò: Kiểm soát chất lượng (QC)

## 2. Phần việc phụ trách

Điều phối kiểm chéo theo vòng ở cả hai phase. Tổng hợp frame, vật hoặc `gid`, lỗi và trạng thái sửa vào `KIEM_CHEO.md`. Xác nhận các lỗi đã được chủ khúc xử lý trước khi ghép lại.

## 3. Công việc được giao theo từng phase

- **Hiệu chỉnh:** Gán độc lập frame 0 và 12, sau đó so số lượng vật, lớp, hướng và kích thước với cả nhóm.
- **Phase 1:** Gán cuboid ở chế độ Shape cho frame 0–3. Xuất `nop_bai/p1/1.json` và lưu bản gốc trước kiểm chéo.
- **Kiểm chéo:** Kiểm khúc 3–6 của Nguyễn Thị Minh Trang (STT 2) ở cả hai phase. Đối chiếu tại frame gối 3 với người phụ trách khúc liền kề, ghi lỗi vào `KIEM_CHEO.md` và sửa các lỗi trong khúc của mình.
- **Phase 2:** Gộp cuboid của cùng vật thành Track, gán `gid` nhất quán và tua kiểm tra bằng **Color by → Instance**. Cấp các `gid` đầu tiên theo thứ tự tăng dần, ghi vào `SO_ID.csv` và bàn giao `gid` tại frame 3 cho Trang. Xuất `nop_bai/p2/1.json` và lưu bản gốc trước kiểm chéo.

## 4. Bằng chứng cần nộp

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau kiểm chéo: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Sản phẩm theo vai trò: `KIEM_CHEO.md`.

## 5. Kết quả thực tế và tự đánh giá

- Công việc đã hoàn thành:
  - Phase 1: gán cuboid frame 0–3, 17 vật mỗi frame (`nop_bai/p1/1.json`, `goc/1.json`).
  - Phase 2: gộp thành 17 Track, cấp `gid` 1–17, ghi vào `SO_ID.csv` (`nop_bai/p2/1.json`, `goc/1.json`).
  - Kiểm chéo: đối chiếu bài của Trang (STT 2) tại frame gối 3, ghi vào `KIEM_CHEO.md`; bản sau sửa khớp 17/17 vật.
  - Lần nộp đầu của Phase 1 tôi vẽ nhầm chế độ Track; đã xóa và nộp lại bằng Shape. Lịch sử git còn dấu bản cũ do thành viên khác merge lại.
- Bài học rút ra: kiểm tra đang ở chế độ Shape hay Track trước khi vẽ; mỗi vật phải có một `gid` riêng; giữ nguyên kích thước một người qua các frame; không viết lại lịch sử trên repo dùng chung vì người khác có thể merge bản cũ trở lại.

[Xem quy trình phân công nhóm 6 người](../../PHOI_HOP.md).
