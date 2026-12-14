# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03, 8–19 | Rework | 1,10°, xe đỗ lệch 18,71 px và xe chạy 20,53 px | Đối chiếu ngoại tham số trước và sau frame 8, yêu cầu sai lệch góc không quá 0,5° |
| 01 | Track 3, 10–19 | Rework | Chiều dài tăng 25% | So với thân xe ở frame 9, kiểm lại CV chiều dài ≤ 0,05 sau sửa |
| 02 | Ba camera | Hold | 0 cờ trên 20 frame | Kiểm mẫu từng camera trước khi phát hành |
| 03 | cam05, 0–9 | Rework | Xe chạy 12,48 px, xe đỗ 1,93 px | Đối chiếu timestamp với LiDAR rồi đo lại chênh lệch dưới 6 px |
| 03 | Track 2, 6–9 | Rework | Yaw nhảy 180° | Kiểm hướng đầu xe trên LiDAR vì hộp chữ nhật 2D không phân biệt được hướng đối nhau |
| 03 | Track 4 và 6, 11–12 | Rework | Cùng đạt 84 m/s | Theo từng xe qua hai frame, kiểm ID và thời gian trước khi sửa |
| 04 | Track 5, 0–19 | Rework | Dài 9,50 m so với giới hạn 6 m | Xác minh lớp và kích thước theo điểm LiDAR |
| 04 | Track 90, 4–11 | Rework | Dưới 10 điểm trong 8 frame | Kiểm che khuất và vật thật trước khi loại box |
| 05 | Ba camera | Hold | 3 cờ chưa xác nhận | Kiểm cam01 từ frame 12 và đối chiếu ID 3/8 ở bước 14–15 |

Sau khi khóa ngưỡng tại `lock-d27` (8dec2c4), sequence 05 có 3 cờ. Cam01 lệch 0,75° ở frame 12–19. Track 3 và 8 có vận tốc suy ra lần lượt 95 và 91 m/s ở bước 14–15. Giữ Hold để kiểm tra ảnh và tính liên tục của ID.

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
