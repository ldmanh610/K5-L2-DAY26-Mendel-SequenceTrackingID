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

## Việc còn cần đối chiếu

- Ở frame gối 6, STT 2 và STT 3 cần kiểm tra một `Car` chỉ có trong bản STT 3 và ba `Pedestrian` lệch kích thước trước khi chốt các `gid` liên quan. Vị trí cụ thể nằm trong [biên bản kiểm chéo](KIEM_CHEO.md).
- Ghi chú ảnh Top View từ buổi hiệu chỉnh còn hai vị trí chưa có số frame đối chiếu. Cụm khối xanh lá cần so số vật và khối viền đỏ hẹp cần xác nhận lớp, hướng và điều kiện gán.

[Tiêu chí gán nhãn](GUIDELINE.md) · [Quy trình hiệu chỉnh](PHOI_HOP.md)
