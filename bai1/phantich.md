 Lỗi trong code cũ
Code cũ có các lỗi:
- Bỏ qua phần tử cuối: Điều kiện while i < len(orders) - 1 khiến vòng lặp không kiểm tra đơn hàng cuối cùng.
- Vòng lặp vô hạn: Khi gặp đơn hàng có trạng thái "Đã hủy", lệnh continue bỏ qua i += 1, khiến biến i không tăng và chương trình lặp mãi tại một vị trí.
- Trả về sai kết quả: Khi không tìm thấy đơn hàng, hàm trả về -1 thay vì None theo yêu cầu.
 Cách sửa
- Sử dụng điều kiện while i < len(orders) để kiểm tra toàn bộ danh sách, bao gồm cả phần tử cuối.
- Tăng biến checked ngay khi kiểm tra một đơn hàng để tính cả đơn hàng đã hủy.
- Chỉ so sánh mã đơn hàng khi trạng thái khác "Đã hủy".
- Đặt i += 1 bên ngoài câu lệnh if để đảm bảo mỗi vòng lặp đều chuyển sang đơn hàng tiếp theo.
- Nếu tìm hết danh sách mà không có kết quả, trả về (None, checked).
 Độ phức tạp thuật toán
Độ phức tạp thời gian:
- Trường hợp tốt nhất: O(1) – tìm thấy đơn hàng ngay ở phần tử đầu tiên.
- Trường hợp xấu nhất: O(n) – phải kiểm tra toàn bộ danh sách.
- Trường hợp trung bình: O(n) – có thể phải kiểm tra nhiều phần tử trước khi tìm thấy kết quả.
Độ phức tạp không gian phụ: O(1) – chỉ sử dụng hai biến i và checked, không tạo thêm danh sách phụ.
 Kết luận
Thuật toán tìm kiếm tuần tự đã được sửa để kiểm tra đầy đủ danh sách, xử lý đúng đơn hàng đã hủy, tránh vòng lặp vô hạn và trả về kết quả đúng theo yêu cầu. Thuật toán có độ phức tạp thời gian O(n) và độ phức tạp không gian phụ O(1).