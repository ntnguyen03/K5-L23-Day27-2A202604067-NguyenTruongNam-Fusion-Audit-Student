## Trung vị sai lệch tâm hình chiếu so với detection 2D

| Sequence và camera | Frame | Xe đỗ (px) | Xe chạy (px) |
|---|---|---:|---:|
| 01 cam03 | 0–7 | 1,37 | 2,89 |
| 01 cam03 | 8–19 | 18,71 | 20,53 |
| 03 cam05 | 0–9 | 1,93 | 12,48 |
| 03 cam05 | 10–19 | 2,13 | 4,98 |

Từ frame 8 cả hai nhóm trên cam03 cùng tăng hơn 17 px, phù hợp với thay đổi ngoại tham số. Trên cam05, sai lệch ở xe đỗ quanh 2 px trong khi xe chạy lệch nhiều hơn ở đầu chuỗi, nghi lệch thời gian. Các trung vị tính trên toàn bộ cặp ghép trong từng đoạn.

# Kết quả chạy bộ kiểm tra Day 27 · cá nhân

## Phân bố nền và lựa chọn ngưỡng

Track health trên sequence 01–04 có 41 track. Tốc độ trung vị 0.58 m/s, p90 12.88 m/s, lớn nhất 13.36 m/s. `size_cv` p95 là 0.0208, lớn nhất 0.1111; `max_yaw_jump_deg` có 40/41 track bằng 0 và một track 180°. Residual median có 40 số đo: p50 2.7 px, p90 4.6 px, p95 4.8 px, max 8.5 px. Cơ sở chọn ngưỡng ghi trong `thresholds.yaml`.

## Kết quả luật trên sequence 01–04

| Sequence | Số cờ | Cờ chính |
|---|---:|---|
| 01 | 2 | calib_step cam03, 1.10° frame 8–19; size_drift track 3, 25% frame 10–19 |
| 02 | 0 | Không có cờ theo ngưỡng hiện tại; chưa được xác nhận ảnh |
| 03 | 4 | moving_only cam05, chênh moving-static 9.7 px frame 0–9; yaw_flip track 2; implied_speed track 4 và 6, 84 m/s |
| 04 | 2 | size_plausible track 5, chiều dài 9.50 m; no_support track 90 frame 4–11 |

## Kết quả rà soát

P1 xác nhận 8/8 cờ sau khi xem 13 ảnh trên trang HTML cục bộ. Nhật ký được tổng hợp từ danh sách ảnh và số đo của script. Còn 17/30 lượt. Riêng yaw cần dựa vào dữ liệu 3D vì hình chữ nhật chiếu lên ảnh không thể hiện chiều đầu xe.

| Luật | Đúng/đã xem |
|---|---:|
| calib_step | 1/1 |
| size_drift | 1/1 |
| moving_only | 1/1 |
| yaw_flip | 1/1 |
| implied_speed | 2/2 |
| size_plausible | 1/1 |
| no_support | 1/1 |

Precision trên mẫu là 8/8. Hai cờ tốc độ có thể cùng xuất phát từ một lần đổi ID. Sequence 02 có một ảnh kiểm mẫu ở cam01, chưa đủ để loại trừ lỗi bỏ sót. Giữ nguyên ngưỡng vì chưa có bằng chứng cần điều chỉnh.
