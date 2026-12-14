# Báo cáo cá nhân — Nguyễn Trường Nam

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trường Nam
- MSSV: 2A202604067
- Hình thức: cá nhân
- Bí danh & vai trò: P1; tự thực hiện các phần việc trong phạm vi có thể

## 2. Phần việc và trạng thái

Đã giải nén gói thực hành vào thư mục bị loại khỏi Git `data/` và chạy track health, luật kiểm tra cho sequence 01–04. Các bảng số liệu, ngưỡng, flags và báo cáo nằm trong `ket-qua/`. Tôi đã đối chiếu 13 ảnh trên HTML và xác nhận 8/8 cờ. Ở cam03 sequence 01, sai lệch track 7 tăng từ khoảng 2 px lên 24 px giữa frame 7 và 8. Sau khi khóa ngưỡng tại `lock-d27` (8dec2c4), sequence 05 có 3 cờ. Cam01 lệch 0,75° ở frame 12–19. Track 3 và 8 có vận tốc suy ra lần lượt 95 và 91 m/s ở bước 14–15. Giữ Hold để kiểm tra ảnh và tính liên tục của ID.

Tôi chọn ngưỡng CV chiều dài 0,05 vì 40/41 track không vượt 0,021. Track 3 trên sequence 01 đạt 0,1111. Trên sequence 03, hai track có tốc độ tức thời 84 m/s dù tốc độ trung vị thấp, nên cần kiểm tra cả bước chuyển giữa các frame.

## 3. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Nghi lệch đồng bộ thời gian vì xe đứng yên khớp còn vật chuyển động bị lệch; mã có thể là `SNS` hoặc `PRC`. Cần xác nhận trên dữ liệu và frame liên tiếp.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Để giữ sequence 05 làm tập kiểm tra độc lập, tránh điều chỉnh ngưỡng theo kết quả holdout và báo cáo hiệu năng quá lạc quan.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Có thể là ID bị nối nhầm giữa hai xe hoặc timestamp/đồng bộ bị lệch. Mở camera tại frame cờ báo, đối chiếu chiếc xe trong ảnh với cuboid và cùng track ở frame liền trước/sau.

## 4. Tự đánh giá

Tôi dùng xe đỗ làm mốc vì sai lệch riêng trên xe chạy có thể do đồng bộ. Kết quả 8/8 chỉ phản ánh các cờ đã xem.
