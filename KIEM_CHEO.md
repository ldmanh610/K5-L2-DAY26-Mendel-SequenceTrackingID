# Biên bản kiểm chéo

Cột **Vấn đề** lưu ghi nhận lúc kiểm chéo. Cột **Trạng thái** ghi kết quả xử lý đến lần rà soát gần nhất.

| Phase | Người kiểm → chủ khúc                               | Frame   | Vật                                                     | Vấn đề                                                                                                                                                                                                                                                                                                                                     | Trạng thái |
| ----- | --------------------------------------------------- | ------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| P1    | 3 (Đỗ Phương Mạnh) → 4 (Lương Đức Mạnh)             | 9–12    | Toàn bộ 55 khối                                         | Cả 55 khối trong `4.json` có `source: auto`, còn các bản gán tay khác (ví dụ `5.json`) có `source: manual`. Cần xác nhận khối được vẽ tay trong CVAT, không nhập từ nhãn có sẵn hoặc mô hình (RUBRIC: vi phạm thì 0 điểm).                                                                                                                 | Còn theo dõi nguồn nhãn. Bản 64 cuboid có 59 `auto`, 4 `semi-auto` và 1 `manual`. |
| P1    | 3 → 4                                               | 9–12    | "Truck" ở giữa đường, cách ~33–36 m                     | Ảnh camera frame 9 cho thấy đây là **xe buýt** đỏ trắng, không phải xe tải. Hướng dẫn chưa có lớp cho xe buýt, nên nhóm cần chốt lớp trong `QUYET_DINH.md`. Ở frame 9, khúc 3 vẽ dài 11 m còn khúc 4 vẽ 6,5 m: lệch quá 15%, tâm lệch hơn 2 m nên `ghep.py` sẽ không ghép được hai khối. Đuôi xe ở cả hai bản đều nằm tại x ≈ 30.          | Đã đồng bộ lớp `Truck` và chiều dài 11,0 m ở frame 9–12. |
| P1    | 3 → 4                                               | 9       | Pedestrian ở (22,3; −9,1)                               | Point cloud frame 9 chỉ có 2–3 điểm tại vị trí này (dưới 10), nên khúc 4 không gán ở frame 9 là đúng.                                                                                                                                                                                                                                      | Không phải lỗi |
| P1    | 3 → 4                                               | 9–12    | Car ở (15,9; 6,1)                                       | Khúc 4 đặt hướng 0°, nhưng ảnh camera frame 9 cho thấy xe đỗ quay đầu về phía xe ghi hình, nên hướng đúng là 180°. Hướng lệch 180° nên `ghep.py` sẽ báo ở frame 9.                                                                                                                                                                         | Kết luận sau rà soát: yaw gần 0° ở frame 9–12, khớp tại hai frame gối. |
| P1    | 3 → 4                                               | 9       | 3 Pedestrian ở (14,3; −8,3), (14,7; −7,5), (14,9; −6,5) | Khúc 4 chỉ gán 1 người ở (15,0; −5,1), trong khi mỗi vị trí trên có khoảng 190–230 điểm LiDAR và ảnh camera có nhóm người bên phải. Khúc 4 có thể thiếu 3 khối ở frame 9–12.                                                                                                                                                               | Frame 9 đã khớp 16/16. Việc theo dõi ba vật qua các frame còn lại thuộc kiểm tra Track Phase 2. |
| P1    | 2 (Nguyễn Thị Minh Trang) → 3 (Đỗ Phương Mạnh)      | 6       | frame gối                                               | STT2 chỉ có 10 cuboid, STT3 có 17; STT2 thiếu Car (9,0; 6,2), Car (29,3; 6,3), Truck (32,9; 0,4) size 11×2,5×2,5 và cụm Pedestrian (22,5; 7,9/8,6), (34,0; −3,8/−4,7/−5,3); STT2 còn 1 Pedestrian (13,6; −6,7) không khớp STT3.                                                                                                            | Sau khi rà lại ở `42abc1e`, còn 1 `Car` chỉ có trong STT 3 và 3 `Pedestrian` lệch kích thước. Xem bảng cuối phần Phase 1. |
| P1    | 2 → 3                                               | 6       | xe (35,7; 3,6)                                          | STT2 gán Car, STT3 gán Van (4,8×1,9×2,0); cần chốt lớp Van/Car.                                                                                                                                                                                                                                                                            | Hai bản sau kiểm chéo đều dùng `Van` ở frame 6. |
| P1    | 2 → 3                                               | 6       | Cyclist (23,4; 4,1) và Pedestrian                       | Cyclist STT2 size 1,0×0,65×1,49 yaw 0 so với STT3 1,8×0,7×1,7 yaw π; nhiều Pedestrian STT2 size ~1,0 thay vì 0,6×0,6×1,75.                                                                                                                                                                                                                 | Cyclist đã khớp. Còn 3 `Pedestrian` lệch kích thước ở frame 6. |
| P1    | 5 (Phạm Tiến Phát — Kiểm hướng & kích thước) → 1, 2 | 3       | Car (23,6; +6,1) và 4 Pedestrian                        | Frame gối 3: Car lệch chiều rộng 16,1% (STT1 1,67 m vs STT2 1,94 m); 4 Pedestrian tại (12,9; -5,1), (12,3; -8,2), (12,8; -6,0), (20,4; -9,4) lệch kích thước 17,7%–37,4% (dài tới 0,95–1,07 m thay vì ~0,6×0,6×1,75 m). Ngoài ra STT2 thiếu 8 vật so với STT1.                                                                             | Đã sửa (42abc1e: frame gối 3 đạt 0 lỗi ghép/hướng/kích thước) |
| P1    | 5 (Kiểm hướng & kích thước) → 2, 3                  | 6       | Cyclist (23,4; +4,1) và 5 Pedestrian                    | Frame gối 6: Cyclist lệch hướng 180° (STT2 0°, STT3 180° — hướng đúng 180° vì đi ngược chiều về xe ghi hình) và lệch dài 80,0% (1,00 m vs 1,80 m); 5 Pedestrian lệch kích thước 66,7%–75,0% do STT2 để kích thước gần mặc định (~1,0 m).                                                                                                   | Đã sửa một phần (42abc1e): Cyclist đã khớp; còn 3 Pedestrian tại (13,8; -7,4), (13,7; -6,1), (13,8; -5,1) lệch 66,7% |
| P1    | 5 (Kiểm hướng & kích thước) → 2, 3, 4               | 6, 9    | Car (15,6–15,9; +6,1) — xe hatchback xanh đậm lề trái   | Lệch hướng 180° ở cả frame gối 6 (STT2 0° vs STT3 180°) và frame gối 9 (STT3 180° vs STT4 +0,3°). Đối chiếu ảnh camera frame 0 (thấy rõ đèn hậu và cốp sau quay về xe ghi hình) xác nhận hướng đúng là 0° (+X); đề nghị STT3 xoay lại 0° để khớp STT1, 2, 4, 5.                                                                            | Đã sửa (42abc1e): đã thống nhất 0° tại frame 6, 9, 12 |
| P1    | 5 (Kiểm hướng & kích thước) → 1, 3, 4               | 3, 6, 9 | Xe thùng trắng/đỏ giữa đường (Van/Truck)                | Kích thước chiều dài không đồng nhất giữa các khúc: STT1 gán Van dài 4,27 m (frame 3), STT3 gán Truck dài 11,0 m (frame 6, 9), STT4 & STT5 gán Truck dài 6,50 m (frame 9, 12) → lệch > 15% và lệch tâm > 2 m tại frame 9; cần chốt lớp và chiều dài chuẩn trong QUYET_DINH.md.                                                             | Đã sửa (42abc1e): thống nhất Truck dài 11,0 m từ frame 6–24 (khớp tại frame 9, 12, 17) |
| P1    | 5 (Kiểm hướng & kích thước) → 4 (Lương Đức Mạnh)    | 12      | Car (7,2; +6,0) và 13 vật khớp                          | Frame gối 12: 13/13 vật chung khớp tuyệt đối (lệch hướng 0,0°, lệch kích thước 0,0%). Riêng STT4 còn thừa 1 Car ở (7,2; +6,0) nằm phía sau xe ghi hình (x_ego ≈ 9,65 m, không thấy trong ảnh camera frame 12); đề nghị STT4 xóa khối này ở frame 12.                                                                                       | Đã sửa (42abc1e): frame gối 12 đạt 0 lỗi (13/13 cặp khớp, đã bỏ Car 7,2) |
| P1    | 6 (Lê Việt Long) → 5 (Phạm Tiến Phát)               | 17      | Toàn bộ cuboid ở frame gối                              | So `5.json` và `6.json` theo cách ghép tâm của `tools/ghep.py`: STT 5 có 10 khối, STT 6 có 17 khối. Ghép được 8 cặp, cả 8 cùng lớp. Chỉ STT 5 có 2 Pedestrian gần (24,63; +8,64) và (24,69; +9,09). Chỉ STT 6 có 9 khối gồm 6 Pedestrian, 1 Cyclist, 1 Car và 1 Truck. Cần mở cả hai bản trong CVAT để xác minh các khối chỉ có ở một bên. | Frame 17 đã khớp 10/10 cặp ở bản `42abc1e`. |
| P1    | 6 (Lê Việt Long) → 5 (Phạm Tiến Phát)               | 17      | 4 Pedestrian đã ghép cặp                                | Hai cặp gần (49,31; −5,57) và (49,43; −6,49) lệch hướng 179,7°. Hai cặp gần (30,15; −3,94) và (29,81; −3,13) lệch chiều dài khối lần lượt 26,5% và 35,0%. Đối chiếu ảnh camera và LiDAR để chốt hướng và kích thước.                                                                                                                       | Frame 17 còn 0 chênh lệch vượt ngưỡng hướng và kích thước trong lần ghép lại. |
| P1    | 6 (Lê Việt Long) → 5 (Phạm Tiến Phát)               | 17      | Truck giữa đường                                        | Cặp ghép gần (40,32; +0,65) lệch hướng 4,9° và lệch kích thước tối đa 13,8%, đều trong ngưỡng. STT 6 còn một khối Truck chưa ghép tại (41,52; +0,32), cách tâm khối Truck đã ghép của STT 6 khoảng 0,68 m. Rà lại trên CVAT xem hai khối của STT 6 có cùng bao một vật hay không.                                                          | Frame 17 còn 0 dòng sai khác về `Truck` khi ghép lại. |
| P1 | 6 (Lê Việt Long) → 1 (Nguyễn Văn Quang) | 0–3 | Xe giữa đường, tâm frame 0 gần (25,56; +0,37) | Khi đối chiếu bản nộp ban đầu `ca03a88` với bản tự kiểm `4a535e4`, nhãn của cùng khối đã đổi từ `Car` sang `Van` ở cả bốn frame. | Tệp Shape đã được khôi phục, đọc được và đã ghép thành công trong `42abc1e`. |
| P1 | 5 (Phạm Tiến Phát) → 3, 4 | 6–13 | Car (15,9; +6,1) — xe hatchback xanh đậm | Đã phóng to ảnh camera frame 0, 6, 9 kiểm chứng: xe ở (15,9; +6,1) (biển KA-CS 859) quay **cốp sau, gạt mưa sau, đèn hậu đỏ** về xe ghi hình → **hướng đúng là 0° (+X)**, khớp STT 1, 2, 6. Chiếc có đèn pha và lưới tản nhiệt quay về xe ghi hình là Mercedes A-Class đen phía sau tại (23,9; +6,1) (−180°). Đã khôi phục `5.json` frame 12 về +0,35° (khớp frame 13); đề nghị STT 3 và STT 4 chỉnh lại về 0°. | Đã xác minh & thống nhất 0° (42abc1e) |
| P1 | 5 (Phạm Tiến Phát) → 6 (Lê Việt Long) | 17 | Frame gối 17 (9 khối dư ở STT 6, 2 khối thiếu, 4 Pedestrian lệch) | Đối chiếu ảnh camera và LiDAR frame 17 (`x_ego ≈ 13,9 m`): (1) 2 Pedestrian chỉ STT 5 có tại (24,63; +8,64) và (24,69; +9,09) nhìn rõ sau mũi Mercedes trên vỉa hè trái (80–106 điểm) → STT 6 bổ sung; (2) 9 khối chỉ STT 6 có gồm 1 Truck trùng tại (41,52; +0,32) đè lên Truck (40,85; +0,38) và 8 khối nằm ngoài góc nhìn camera frame 17 (`Cyclist (11,7; +4,2)` sau xe ghi hình, `Car (15,3; +6,5)` góc +76°, 5 Pedestrian tại `16,5–17,2; -4,7..-7,8` và `Pedestrian (23,67; -8,42)` đã ra khỏi mép phải) → STT 6 xóa; (3) 2 Pedestrian xa `(49,3; -5,6)` và `(49,4; -6,5)` đi từ x=49,5 (f17) xuống 47,5 (f24) theo chiều −X → hướng đúng −180° (STT 6 đang ngược 0°); (4) 2 Pedestrian `(30,15; -3,94)` và `(29,81; -3,13)` của STT 6 dài 0,78–0,84 m (lệch 26,5–35% so với 0,62 m của STT 5 và 0,63 m của người thứ 3) → đề nghị thu về ~0,62–0,68 m. | Đã sửa (42abc1e): frame gối 17 đạt 0 lỗi (10/10 cặp khớp) |
| P1 | 5 (Phạm Tiến Phát) → 6 (Lê Việt Long) | 17–24 | Khúc 17–24 trong `6.json` | (1) `6.json` còn 4 `CUBOID TRACK` trong Phase 1 (yêu cầu Phase 1 dùng Shape); (2) 2 Pedestrian xa `(49,5 → 47,5; -5..-6,5)` ngược hướng 0° suốt khúc (đúng −180°) và bị thiếu ngắt quãng ở frame 19, 21, 22; (3) Frame 22 có 1 Van `(20,2; +4,0)` ở góc ~50°, cần đối chiếu camera xem còn trong khung hình không. | Một phần (`6.json` vẫn còn 4 `CUBOID TRACK`) |
| P1 | 1 (Nguyễn Văn Quang, QC) → 2 (Nguyễn Thị Minh Trang) | 3 | Frame gối 3 | So bản gốc `goc/2.json` với `1.json` theo tiêu chí của `ghep.py`: STT 2 có 9 vật, STT 1 có 17 (thiếu 5 Pedestrian, 1 Car, 1 Cyclist, 1 Truck); trong 9 cặp ghép được có 1 cặp khác lớp và 4 cặp lệch kích thước quá 15%. | Đã sửa: `2.json` khớp 17/17 |
| P2 | 4 (Lương Đức Mạnh) → 5 (Phạm Tiến Phát) | 12–17 | 14 Track (`gid 1–8, 14–19`) + 1 Shape (`gid=9` f12) | Kiểm chéo khúc 12–17 và frame gối 12 giữa `p2/4.json` và `p2/5.json`: khớp 13/13 `gid` tại frame 12 (0 lỗi `gid`, lớp, hướng, kích thước); kích thước cố định trên từng Track suốt khúc 12–17; cờ `Outside` đặt đúng cho `gid 1, 5` (f14), `gid 14` (f16) và `gid 6` (f17); `gid 18, 19` xuất hiện từ f14 đã ghi vào `SO_ID.csv`. | Đạt (0 lỗi) |

## Kết quả ghép thử Phase 1 trước khi chuẩn hóa

- Khôi phục `nop_bai/p1/1.json` và `nop_bai/p1/goc/1.json` từ bản Shape do Nguyễn Văn Quang đưa lên ở commit `ce25903`. Hai tệp hiện đọc được và bản gốc giữ đúng nội dung của commit khôi phục.
- Frame 9 ghép 16/16 cặp giữa STT 3 và STT 4. Frame 12 ghép 13/13 cặp giữa STT 4 và STT 5 sau khi chỉnh yaw chiếc Car tại tâm khoảng (15,9; 6,1) về −179,67°. Bản gốc STT 5 giữ nguyên.
- Bản ghép thử `nop_bai/p1/nhom.json` có 302 cuboid trên 25 frame. `tools/kiem_tra.py --phase 1 --so-nguoi 6` báo 0 lỗi, 0 cảnh báo về tệp bài nộp.
- Ở lần ghép thử này, `tools/ghep.py` ghi 46 dòng cần xem. STT 1–2 có 13 dòng ở frame 3, STT 2–3 có 18 dòng ở frame 6, STT 5–6 có 15 dòng ở frame 17. Các số này là số dòng báo cáo, có thể có nhiều dòng cho cùng một vật. Nhóm cần đối chiếu lại và chốt lớp, kích thước xe buýt cùng các trường hợp còn tranh luận trước mốc nộp.

## Kết quả rà soát lại sau kiểm chéo (commit `42abc1e` — STT 5 Kiểm hướng & kích thước)

- `python tools/kiem_tra.py --phase 1 --so-nguoi 6` → **ĐẠT Phase 1: 0 lỗi, 0 cảnh báo**; `nop_bai/p1/nhom.json` đã cập nhật gồm **318 cuboid** trên 25 frame.
- Kết quả `tools/ghep.py` giảm từ **46 dòng** bất đồng xuống còn **4 dòng**, đều ở **frame gối 6** giữa STT 2 và STT 3.
- Các frame gối **3, 9, 12 và 17** đều đã đạt **0 lỗi** về ghép cặp, lớp, hướng (`≤ 15°`) và kích thước (`≤ 15%`): `Car (15,9; +6,1)` đã thống nhất hướng `0°` (`+0,1°`), `Cyclist` thống nhất `1,80×0,70×1,70 m`, và xe thùng/xe buýt `Truck` thống nhất dài `11,00 m`.

### Các mục còn lại ở frame gối 6

Kích thước ghi theo thứ tự dài × rộng × cao và lấy từ hai bản Phase 1 sau kiểm chéo.

| Vật | Tâm gần đúng (x, y) | Kích thước STT 2 (m) | Kích thước STT 3 (m) | Kết quả đối chiếu |
|---|---|---|---|---|
| `Car` | (9,0 m, +6,2 m) | — | 4,00 × 1,80 × 1,50 | Chỉ có trong bản STT 3. |
| `Pedestrian` | (13,8 m, −7,4 m) | 0,85 × 1,00 × 1,92 | 0,60 × 0,60 × 1,75 | Lệch kích thước trên 15%. |
| `Pedestrian` | (13,7 m, −6,1 m) | 1,00 × 0,57 × 1,79 | 0,60 × 0,60 × 1,75 | Lệch kích thước trên 15%. |
| `Pedestrian` | (13,8 m, −5,1 m) | 1,00 × 0,82 × 1,97 | 0,60 × 0,60 × 1,75 | Lệch kích thước trên 15%. |

## Phase 2

- **STT 1 (`cea7641`):** Đã nộp `nop_bai/p2/1.json`, `goc/1.json` (17 Track, frame 0–3) và cấp `gid` 1–17 trong [sổ ID](SO_ID.csv).
- **STT 2 (`26c974f`):** Đã nộp `nop_bai/p2/2.json`, `goc/2.json` (17 Track, frame 3–6, `gid` 1–17), khớp 17/17 với STT 1 tại frame gối 3 (0 lỗi `gid`).
- **STT 3 (Đỗ Phương Mạnh):** Đã nộp `nop_bai/p2/3.json` và `goc/3.json` (16 Track `gid` 1–10, 12–17 + 1 Shape 1-frame `gid` 11 tại frame 6; đã sửa yaw `Car gid=1` về 0° và bỏ `Car (9,0; +6,2)` theo đối chiếu ảnh camera frame 0 trong [QUYET_DINH.md](QUYET_DINH.md)); cập nhật `frame_cuoi` đến frame 9 (riêng `gid=11` đến frame 6) trong [SO_ID.csv](SO_ID.csv). Ghép thử `tools/ghep.py --track` trên `p2/1.json + 2.json + 3.json` thu được **17 Track liên tục**, **0 lỗi `gid` / lớp / hướng / thừa thiếu khối** tại cả frame gối 3 và frame gối 6 (chỉ còn 3 cảnh báo kích thước > 15% ở `gid` 9, 10, 12 do bản STT 2 còn giữ một cạnh ~1,0 m).
- **STT 2 kiểm chéo Phase 2 khúc 6–9 của STT 3 (`e2bff4d`):** Đối chiếu `gid` tại frame gối 6 giữa `p2/2.json` và `p2/3.json`: **16/17 `gid` khớp** (độ lệch tâm ≤ 0,44 m, cùng lớp); `gid=11` vắng ở STT 3 là đúng vì vật chỉ tới frame 6 và đã được ghi Shape 1-frame mang `gid=11`. Điểm cần STT 3 xác nhận bằng ảnh camera: `Car gid=1, 4, 6` có tọa độ **giống hệt nhau** ở cả frame 6–9 (bước nhảy 0,00 m/frame) — nếu là xe đỗ yên thì đúng, nếu xe đang chạy thì khối chưa được cập nhật theo frame.
- **STT 2 tự sửa theo kiểm chéo:** Chuẩn hóa kích thước 29 shape `Pedestrian` trong `p2/2.json` về `0,6 × 0,6 × 1,75` (trước đó có khối lệch tới `1,0 × 1,0 × 1,0` ở `gid=17` và cạnh ~1,0 m ở `gid` 9, 10, 12 như cảnh báo trên). `goc/2.json` giữ nguyên bản trước sửa.
- **STT 5 (Phạm Tiến Phát):** Đã nộp `nop_bai/p2/5.json` và `goc/5.json` (`14` Track `gid 1–8, 14–19` + `1` Shape 1-frame `gid=9` tại frame 12; tổng `70` cuboid xuyên frame `12–17`), cập nhật `frame_cuoi` và cấp thêm `gid 18–19` (2 `Pedestrian` xa vào tầm `≤ 40 m` từ frame 14) trong [SO_ID.csv](SO_ID.csv).
- **STT 5 (Kiểm hướng & kích thước) rà Phase 2 `p2/1.json..3.json`:** (1) Frame gối 3 (`1–2`): `17/17` `gid` khớp, `0` lệch hướng/lớp, còn `10` `Pedestrian` (`gid 2, 3, 9–13, 15–17`) lệch kích thước `16,7%–38,3%` do `p2/2.json` đã chuẩn hóa `0,60×0,60×1,75 m` còn `p2/1.json` chưa thu gọn; (2) Frame gối 6 (`2–3`): `16/17` khớp trong ngưỡng, chỉ còn `gid=11` (Shape 1-frame ở `p2/3.json`) dài `1,00 m` lệch `66,7%` so với `0,60 m` của `p2/2.json`.
- **STT 4 (Lương Đức Mạnh, `f793b83`):** Đã nộp `nop_bai/p2/4.json` và `goc/4.json` (`16` Track mang `gid 1–10, 12–17`, gồm `13` Track xuyên frame `9–12` và `3` Track `gid 10, 12, 13` đặt `Outside` ở frame 12; `gid=14` đặt `Occluded` tại frame 9; đã bỏ `Car (7,2; +6,0)` và sửa các khối lệch ở frame 11), đồng thời cập nhật `frame_cuoi = 11` cho `gid 10, 12, 13` trong [SO_ID.csv](SO_ID.csv).
- **STT 4 kiểm chéo Phase 2 khúc 12–17 của STT 5 (`36090df`):** Đối chiếu `p2/4.json` và `p2/5.json` tại frame gối 12 khớp **13/13 `gid`** (`0` lỗi ghép cặp, lớp, hướng, kích thước). Toàn bộ `14` Track (`gid 1–8, 14–19`) và `1` Shape 1-frame (`gid=9` ở f12) giữ kích thước ổn định, đặt `Outside` đúng frame rời vùng (`gid 1, 5` f14; `gid 14` f16; `gid 6` f17) và khớp [SO_ID.csv](SO_ID.csv).
- **Ghép thử toàn nhóm Phase 2 (`f41c378`, `tools/ghep.py --track` trên `1..6.json`):** Bản nháp `nop_bai/p2/nhom.json` có `24` Track trên 25 frame, phát sinh **`19` dòng** cần xử lý trong `khac_biet_p2.csv` (frame gối `9` và `12` đạt `0` lỗi):
  - Frame gối `3` (`1–2`): `10` `Pedestrian` (`gid 2, 3, 9–13, 15–17`) lệch kích thước `> 15%` (chờ **STT 1** chuẩn hóa `p2/1.json`).
  - Frame gối `6` (`2–3`): `1` `Pedestrian` (`gid=11`) lệch kích thước `> 15%` (chờ **STT 3** thu gọn `p2/3.json`).
  - Frame `17–24` (`5–6` và `6`): `8` dòng từ `p2/6.json` gồm thiếu `Pedestrian gid 2, 3` ở frame 17; dư `Car (15,3; +6,5)` f17–23 thiếu `gid`; `Car (39,0; +6,5)` f19–24 thiếu `gid`; 3 Shape `Car (31,0; +7,1)` f22–24 chưa gộp Track và thiếu `gid` (gây `5` Track thiếu `gid` trong `nhom.json`). Ngoài ra `nop_bai/p2/goc/6.json` đang ở định dạng Datumaro nên `tools/kiem_tra.py --phase 2 --so-nguoi 6` báo lỗi rỗng Track/cuboid — chờ **STT 6** xuất lại bản CVAT Backup (`annotations.json`) và hoàn thiện `gid`.
- **Ghép chốt Phase 2 (`tools/ghep.py --track` trên đủ `1..6.json` sau sửa):** Đã chuẩn hóa 10 `Pedestrian` ở `p2/1.json`, thu gọn `gid=11` ở `p2/3.json`, chuyển đổi `goc/6.json` sang định dạng CVAT Backup, hoàn thiện `p2/6.json` (bổ sung `gid 2, 3` ở f17, bỏ `Car (15,3; +6,5)` ngoài góc nhìn, gộp và cấp `gid 20, 21`) và cập nhật `SO_ID.csv` (`gid 1–21`). Kết quả: `nop_bai/p2/nhom.json` gồm **21 Track liên tục**, `khac_biet_p2.csv` giảm từ **19 → 0 dòng bất đồng**, `python tools/kiem_tra.py --phase 2 --so-nguoi 6` đạt **0 lỗi, 0 cảnh báo**.

### Bảng bàn giao `gid` frame 9 từ STT 3 sang STT 4

Tọa độ tâm lấy từ `nop_bai/p2/3.json` tại frame 9. Tổng cộng **16 Track** (`15` đang hiện + `1` `Occluded`), khớp toàn bộ vật thật của STT 4 tại frame 9 (không phát sinh `gid` mới).

| `gid` | Lớp | X (m) | Y (m) | Mô tả / Lưu ý cho STT 4 |
|---:|---|---:|---:|---|
| 1 | `Car` | 15,90 | +6,25 | Hatchback xanh đậm (biển KA-CS 859, yaw 0°) |
| 2 | `Pedestrian` | 23,28 | +8,55 | Vỉa hè trái (ngoài) |
| 3 | `Pedestrian` | 23,27 | +7,97 | Vỉa hè trái (trong) |
| 4 | `Car` | 24,10 | +6,20 | Mercedes đen (yaw 180°) |
| 5 | `Cyclist` | 20,10 | +4,19 | Xe đạp bên trái (yaw 180°) |
| 6 | `Car` | 29,30 | +6,30 | Xe đỗ sau Mercedes (yaw 180°) |
| 7 | `Truck` | 35,48 | +0,44 | Xe buýt đỏ trắng giữa đường (dài 11,0 m, yaw 0°) |
| 8 | `Van` | 33,60 | +3,69 | Van xa nhất bên trái (yaw 180°) |
| 9 | `Pedestrian` | 15,06 | −5,25 | Vỉa hè phải (áo trắng) |
| 10 | `Pedestrian` | 14,89 | −6,55 | Vỉa hè phải (áo khoác nâu) |
| 12 | `Pedestrian` | 14,73 | −7,49 | Vỉa hè phải (người thứ 3 còn ở f9) |
| 13 | `Pedestrian` | 14,30 | −8,29 | Vỉa hè phải (ngoài cùng) |
| 14 | `Pedestrian` | 22,14 | −9,05 | **`Occluded` ở f9** (chỉ còn 2–3 điểm), hiện lại ở f10 tại (22,32; −9,10) → nối tiếp `gid=14` |
| 15 | `Pedestrian` | 33,10 | −5,30 | Cụm xa bên phải (ngoài) |
| 16 | `Pedestrian` | 33,10 | −4,70 | Cụm xa bên phải (giữa) |
| 17 | `Pedestrian` | 33,10 | −3,80 | Cụm xa bên phải (trong) |

- **Lưu ý 1 (`gid=11`):** `Pedestrian (13,63; −6,72)` dừng tại frame 6 (Shape 1-frame để nối khớp với STT 2), không còn ở frame 9.
- **Lưu ý 2 (`Car 7,2; +6,0` ở STT 4 frame 9–11):** STT 3 đã bỏ khối `(9,0; +6,2)` ở Phase 2 vì ảnh camera frame 0 xác nhận đó là bụi cây + biển báo xanh, không có xe. Đề nghị STT 4 bỏ khối này khi xuất `p2/4.json` (khớp luôn bảng frame 12 bên dưới).

### Bảng bàn giao `gid` frame 12 từ STT 4 sang STT 5

Tọa độ tâm lấy từ `nop_bai/p1/4.json`. Sau khi nộp Phase 2 (`f793b83`), đối chiếu `nop_bai/p2/4.json` và `nop_bai/p2/5.json` tại frame 12 khớp đủ **13/13 `gid`** (`0` lỗi).

| Lớp | X (m) | Y (m) | `gid` |
|---|---:|---:|---|
| `Car` | 15,92 | +6,12 | 1 |
| `Car` | 23,93 | +6,05 | 4 |
| `Car` | 29,70 | +6,37 | 6 |
| `Cyclist` | 17,27 | +3,96 | 5 |
| `Pedestrian` | 16,34 | −4,92 | 9 |
| `Pedestrian` | 22,81 | −9,05 | 14 |
| `Pedestrian` | 23,90 | +8,04 | 3 |
| `Pedestrian` | 23,91 | +8,60 | 2 |
| `Pedestrian` | 32,04 | −3,71 | 17 |
| `Pedestrian` | 32,26 | −5,20 | 15 |
| `Pedestrian` | 32,35 | −4,57 | 16 |
| `Truck` | 38,29 | +0,34 | 7 |
| `Van` | 30,52 | +3,51 | 8 |

### Bảng bàn giao `gid` frame 17 từ STT 5 sang STT 6

Tọa độ tâm lấy từ `nop_bai/p2/5.json` tại frame 17. Tổng cộng **10 Track** đang hiện (`8` giữ tiếp từ khúc trước + `2` mới `gid 18, 19`).

| `gid` | Lớp | X (m) | Y (m) | Kích thước `l × w × h` (m) | Hướng (°) | Mô tả / Lưu ý cho STT 6 |
|---:|---|---:|---:|---|---:|---|
| 2 | `Pedestrian` | 24,69 | +9,09 | 0,62 × 0,62 × 1,80 | +0,3 | Vỉa hè trái (ngoài, nam áo đen) |
| 3 | `Pedestrian` | 24,63 | +8,64 | 0,62 × 0,62 × 1,68 | +0,3 | Vỉa hè trái (trong, nữ áo be) |
| 4 | `Car` | 23,27 | +6,53 | 3,80 × 1,76 × 1,58 | −179,7 | Mercedes A-Class đen đỗ lề trái |
| 7 | `Truck` | 42,57 | +0,66 | 11,00 × 2,48 × 2,65 | +0,3 | Xe buýt đỏ trắng giữa đường |
| 8 | `Van` | 25,25 | +4,02 | 4,72 × 1,88 × 1,95 | −179,7 | VW Transporter xanh |
| 15 | `Pedestrian` | 30,11 | −4,62 | 0,62 × 0,62 × 1,84 | −179,7 | Cụm 3 thanh niên vỉa hè phải (ngoài) |
| 16 | `Pedestrian` | 30,15 | −3,94 | 0,62 × 0,62 × 1,78 | −179,7 | Cụm 3 thanh niên vỉa hè phải (giữa) |
| 17 | `Pedestrian` | 29,81 | −3,13 | 0,62 × 0,62 × 1,82 | −179,7 | Cụm 3 thanh niên vỉa hè phải (trong) |
| 18 | `Pedestrian` | 49,31 | −5,57 | 0,62 × 0,62 × 1,74 | −179,7 | Người đi bộ xa vỉa hè phải (trong, mới từ f14) |
| 19 | `Pedestrian` | 49,43 | −6,49 | 0,62 × 0,62 × 1,74 | −179,7 | Người đi bộ xa vỉa hè phải (ngoài, mới từ f14) |
