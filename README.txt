KENBO PWA V1 - thử nghiệm offline
1. Giải nén ZIP. Đưa toàn bộ file trong thư mục lên cùng một thư mục hosting HTTPS (GitHub Pages hoặc Cloudflare Pages). Không mở index.html từ Files để kiểm tra PWA.
2. Safari iPhone: mở URL HTTPS, Chia sẻ > Thêm vào màn hình chính. Mở icon, chờ thông báo bộ nhớ offline. Tạo dữ liệu mẫu. Đóng app, bật chế độ máy bay, mở lại icon và kiểm tra lịch sử, so sánh, xuất/nhập.
3. Chia sẻ JSON qua menu hệ thống nếu hỗ trợ; nếu không, xuất file rồi gửi từ Files. Nhập file trên máy nhận. Dữ liệu lưu localStorage, có thể mất khi xóa dữ liệu web; xuất file để sao lưu.
4. API kiểm tra dự kiến GET http://192.168.4.1/api/status trả {"protocol":"kenbo-v1"}. Firmware chưa tích hợp; Safari có thể chặn mixed content. START/STOP cố ý khóa trong V1. Không phải bộ đo thực tế.
5. JSON schema kenbo-laptime-v1, laps là giây từng vòng đã hoàn thành, không chứa lượt qua vạch mốc 0. ignoreFirst mặc định true. Ghost chỉ lưu lựa chọn, chưa chạy đua ảo.
