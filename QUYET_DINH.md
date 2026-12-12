# Sổ quyết định

## Hiệu chỉnh frame 0 và frame 12

Sau khi đối chiếu trên CVAT, ghi mỗi ca bất đồng vào một dòng riêng. Thay các dòng nháp bên dưới bằng vị trí vật, các cách gán khác nhau và lý do nhóm chốt.

| #   | Frame, vật                       | Câu hỏi                                                                                                                                             | Đã chốt                                                   | Người ghi    |
| --- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------ |
| 1   | Frame 0 · [mô tả vật và vị trí]  | Các bản gán có lệch số lượng vật hoặc lớp không? Với vật đang tranh luận, đối chiếu ảnh camera, khoảng cách tối đa 40 m và tối thiểu 10 điểm LiDAR. | Chờ đối chiếu. Ghi có gán hay không, lớp nếu có và lý do. | LÊ VIỆT LONG |
| 2   | Frame 12 · [mô tả vật và vị trí] | Các bản gán có lệch hướng, kích thước hoặc cao độ đáy không? So các góc nhìn Top, Side và Front, rồi xem frame liền kề nếu chưa rõ đầu vật.         | Chờ đối chiếu. Ghi cách đặt khối và lý do.                | LÊ VIỆT LONG |

**Lưu ý khi so trên CVAT:** Ảnh chụp tab **Labels** liệt kê năm lớp `Car`, `Van`, `Truck`, `Pedestrian` và `Cyclist`. `Truck` đang tắt hiển thị. Bật lại hiển thị và dùng tab **Objects** ở từng frame để đếm cuboid thực tế.

## Số liệu đối chiếu từ job 36

Số mục và lớp dưới đây được đọc từ tab **Objects** của task 38, job 36. Các mục trong job hiện có dạng `CUBOID TRACK`. Dùng số liệu này làm mốc cho một bản gán khi so với các thành viên khác.

| Frame | Tổng mục | Car | Van | Truck | Pedestrian | Cyclist |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 16 | 3 | 1 | 0 | 11 | 1 |
| 12 | 13 | 4 | 1 | 0 | 7 | 1 |

## Các vị trí cần đối chiếu từ ảnh Top View

Điền số frame hiển thị trong CVAT (`0` hoặc `12`) khi mở lại ảnh tương ứng. Màu khối bên dưới dùng để chỉ vị trí trên ảnh.

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 3 | Frame … · Khối màu cam ở giữa ảnh | Các bản gán có chọn cùng lớp cho xe này không? Xem ảnh camera để phân biệt `Van` và `Truck`, rồi so cạnh khối và hướng mũi xe. | Chờ nhóm đối chiếu. | … |
| 4 | Frame … · Cụm khối xanh lá ở góc dưới bên phải | Các bản gán có cùng số vật trong cụm không? So từng khối với ảnh camera và cụm điểm LiDAR để tìm vật bị bỏ sót hoặc bị gán trùng. | Chờ nhóm đối chiếu. | … |
| 5 | Frame … · Khối hẹp viền đỏ bên trái khối màu cam | Các bản gán có cùng nhận diện vật này không? Xem ảnh camera để xác định lớp, rồi kiểm tra vật có đủ điều kiện gán và khối có đúng hướng không. | Chờ nhóm đối chiếu. | … |

[Tiêu chí gán nhãn](GUIDELINE.md) · [Quy trình hiệu chỉnh](PHOI_HOP.md)
