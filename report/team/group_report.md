# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Nhóm Mendel, lớp L2, 6 thành viên.
- Danh sách thành viên, MSSV, khúc frame và vai trò nằm trong [TEAM.md](../../TEAM.md).

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm dùng frame 0 và 12 để hiệu chỉnh trước khi chia sáu khúc. [Sổ quyết định](../../QUYET_DINH.md) lưu số đếm của bản tham chiếu CVAT và các phương án đã chốt khi rà soát. Chưa có số dòng bất đồng riêng của buổi hiệu chỉnh frame 0 và 12.

Hai khúc liền nhau có chung một frame. Các thành viên lưu bản gốc trước kiểm chéo, rồi đối chiếu sự có mặt, lớp, hướng và kích thước của vật ở frame gối. Nhóm dùng `tools/ghep.py` để thống kê các chênh lệch và ghép lại sau khi sửa.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng ở lần ghép thử | Số dòng ở lần rà soát gần nhất | Chi tiết |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 46 | 4 | Cả 4 dòng ở frame gối 6. Có 1 Car chỉ xuất hiện trong bản STT 3 và 3 Pedestrian lệch kích thước. |
| Phase 2 (`khac_biet_p2.csv`) | 19 | 0 | Đã chuẩn hóa kích thước 10 `Pedestrian` ở `p2/1.json`, thu gọn `gid=11` ở `p2/3.json`, bổ sung `gid 2–3` f17, loại `Car (15,3; 6,5)` ngoài góc camera, gộp và cấp `gid 20–21` ở `p2/6.json`. Cả 5 frame gối (3, 6, 9, 12, 17) đạt 0 bất đồng. |

Bản Phase 1 của nhóm có **318 cuboid trên 25 frame** (`tools/kiem_tra.py --phase 1 --so-nguoi 6`: **0 lỗi, 0 cảnh báo**). Bản Phase 2 chốt `nop_bai/p2/nhom.json` gồm **21 Track liên tục (`gid 1–21`) trên 25 frame**, khớp **0 dòng bất đồng** trong `khac_biet_p2.csv`, đủ 21 dòng `gid` trong [Sổ ID](../../SO_ID.csv), và `tools/kiem_tra.py --phase 2 --so-nguoi 6` báo **0 lỗi, 0 cảnh báo**.

## 4. Ba ca khó nhất

1. **Hướng Car ở frame gối 6, 9 và 12.** Các bản từng lệch gần 180° với xe hatchback ở khoảng (15,9 m, +6,1 m). Khi xem lại ảnh camera ở frame 0, 6 và 9, STT 5 nhận diện đèn hậu và cốp xe quay về phía xe ghi hình. Bản ghép thống nhất hướng xe gần **0° (+X)**.
2. **Hướng và kích thước Cyclist tại frame 6.** STT 2 và STT 3 từng gán ngược hướng, với chiều dài lần lượt khoảng 1,0 m và 1,8 m. Sau kiểm chéo, hai bản thống nhất hướng gần **180°** và kích thước **1,80 × 0,70 × 1,70 m**.
3. **Lớp và chiều dài xe buýt đỏ trắng từ frame 6 đến 24.** Các khúc từng dùng kích thước dài 6,5 m hoặc 11,0 m. Ảnh camera frame 9 giúp nhận diện xe buýt. Bản ghép dùng lớp **`Truck`** và chiều dài **11,0 m**, khớp tại frame gối 9, 12 và 17.

## 5. Tổng hợp đóng góp

| STT | Thành viên | Phần đã ghi nhận trong Phase 1 |
|---:|---|---|
| 1 | Nguyễn Văn Quang | Nộp bản gán và bản gốc cho frame 0–3. Kết quả ghép frame 3 khớp với STT 2. |
| 2 | Nguyễn Thị Minh Trang | Nộp frame 3–6, đối chiếu frame gối 6 và ghi nhận chênh lệch với STT 3. |
| 3 | Đỗ Phương Mạnh | Nộp frame 6–9, kiểm chéo khúc 9–12 và ghi nhận 5 mục trong biên bản. |
| 4 | Lương Đức Mạnh | Nộp 64 cuboid ở frame 9–12, ghép bản nhóm Phase 1 và kiểm tra frame gối 9, 12. |
| 5 | Phạm Tiến Phát | Nộp frame 12–17, rà hướng và kích thước ở các frame gối, kiểm chéo khúc STT 6. |
| 6 | Lê Việt Long | Nộp frame 17–24, đối chiếu frame 17 với STT 5 và ghi nhận kiểm chéo khúc STT 1. |

Chi tiết nằm trong [TEAM.md](../../TEAM.md) và báo cáo cá nhân của từng thành viên.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Khi có xe cỡ lớn khó phân lớp, ghi rõ ảnh hoặc frame tham chiếu, lớp dùng trong bộ nhãn và chiều dài đã chốt trước khi xử lý các khúc liền nhau.
- Với xe đỗ, đối chiếu đầu và đuôi xe trên ảnh camera trước khi chỉnh yaw. Với các vật có kích thước lệch ở frame gối, kiểm tra lại giới hạn khối trên point cloud trước khi bàn giao `gid`.
