# Sổ quyết định

## Hiệu chỉnh frame 0 và frame 12

Khi đối chiếu số lượng vật, kiểm tra ngưỡng tối đa 40 m và tối thiểu 10 điểm LiDAR theo guideline. Khi đối chiếu hướng, kích thước và cao độ đáy, dùng các góc nhìn Top, Side và Front cùng ảnh camera ở frame liền kề nếu cần. Chưa có số dòng bất đồng riêng của buổi hiệu chỉnh frame 0 và 12.

**Lưu ý khi so trên CVAT:** Ảnh chụp tab **Labels** liệt kê năm lớp `Car`, `Van`, `Truck`, `Pedestrian` và `Cyclist`. `Truck` đang tắt hiển thị. Bật lại hiển thị và dùng tab **Objects** ở từng frame để đếm cuboid thực tế.

## Số liệu đối chiếu từ job 36

Số mục và lớp dưới đây được đọc từ tab **Objects** của task 38, job 36. Các mục trong job hiện có dạng `CUBOID TRACK`. Dùng số liệu này làm mốc cho một bản gán khi so với các thành viên khác.

| Frame | Tổng mục | Car | Van | Truck | Pedestrian | Cyclist |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 16 | 3 | 1 | 0 | 11 | 1 |
| 12 | 13 | 4 | 1 | 0 | 7 | 1 |

## Kết quả đã chốt sau kiểm chéo Phase 1

Các mục dưới đây dựa trên bản ghép `42abc1e` và lần rà soát của Phạm Tiến Phát tại `7b30567`. Chi tiết nằm trong [biên bản kiểm chéo](KIEM_CHEO.md).

| Frame, vật | Bất đồng | Kết quả và căn cứ |
|---|---|---|
| Frame gối 6, 9, 12 · `Car` gần (15,9 m, +6,1 m) | Hai hướng chênh nhau gần 180°. | Hướng gần **0° (+X)**. Đối chiếu ảnh camera frame 0, 6 và 9 cho thấy cốp và đèn hậu quay về phía xe ghi hình. |
| Frame gối 6 · `Cyclist` gần (23,4 m, +4,1 m) | Hai khúc lệch hướng gần 180° và dùng chiều dài 1,0 m hoặc 1,8 m. | STT 2 và STT 3 đã thống nhất hướng gần **180°** và kích thước **1,80 × 0,70 × 1,70 m** trên bản sau kiểm chéo. |
| Frame 6–24 · Xe buýt đỏ trắng giữa đường | Các khúc từng dùng chiều dài 6,5 m hoặc 11,0 m. | Ảnh frame 9 xác nhận đây là xe buýt. Bản ghép dùng lớp **`Truck`** và chiều dài **11,0 m**. Các khung ở frame gối 9, 12 và 17 đã khớp theo công cụ. |
| Frame gối 6–9 · `Car` (9,0 m, +6,2 m) / (7,2 m, +6,0 m) | Chỉ có trong bản Phase 1 của STT 3 và STT 4; STT 1 và STT 2 không gán. | **Không gán ở Phase 2** (không cấp `gid`). Đối chiếu ảnh camera frame 0 và frame 6 cho thấy phía trước hatchback xanh (`KA-CS 859`, `gid=1`) là bụi cây thấp, gốc cây và biển báo xanh, không có xe hơi (bị cắt ngoài mép trái camera từ frame 6 nên nhìn LiDAR dễ nhầm). STT 3 đã bỏ ở `p2/3.json`; đề nghị STT 4 bỏ ở frame 9–11 khi xuất `p2/4.json`. |
| Frame gối 6 · 3 `Pedestrian` cụm vỉa hè phải (`gid` 9, 10, 12) | Lệch kích thước > 15% giữa STT 2 (một cạnh ~1,0 m) và STT 3 (0,60 × 0,60 × 1,75 m). | Thống nhất theo kích thước chuẩn guideline **0,60 × 0,60 × 1,75 m** (khớp giữa STT 3 và STT 4). Bản Phase 2 nối Track bình thường qua đúng `gid` 9, 10, 12. |
| Frame gối 6 · `Pedestrian` (`gid` 11, 13,63 m, −6,72 m) | Có mặt trong khúc STT 1–2 (frame 0–6), không xuất hiện trong khung hình ở khúc sau. | Giữ dạng `CUBOID SHAPE` 1-frame tại frame 6 mang `gid=11` trong `nop_bai/p2/3.json` (theo `HUONG_DAN.md`) để khớp 17/17 `gid` tại frame gối 6 với STT 2; `SO_ID.csv` ghi `frame_cuoi = 6`. |

## Việc còn cần đối chiếu

- Ghi chú ảnh Top View từ buổi hiệu chỉnh còn hai vị trí chưa có số frame đối chiếu. Cụm khối xanh lá cần so số vật và khối viền đỏ hẹp cần xác nhận lớp, hướng và điều kiện gán.

[Tiêu chí gán nhãn](GUIDELINE.md) · [Quy trình hiệu chỉnh](PHOI_HOP.md)
