HTTP Status Code giúp client biết chính xác kết quả xử lý của request như: 200 OK, 201 Created, 404 Not Found hay 500 Internal Server Error. Điều này giúp API rõ ràng và dễ xử lý lỗi hơn.

Nếu API trả về null thay vì ResponseEntity với HttpStatus.NOT_FOUND, client sẽ khó xác định dữ liệu bị thiếu hay server đang gặp lỗi, vì response vẫn có thể là 200 OK. Do đó frontend/mobile khó xử lý và hiển thị thông báo phù hợp.

Jackson Dataformat XML là dependency cần thiết để Spring Boot hỗ trợ chuyển đổi object Java sang XML. Nhờ đó API có thể thực hiện Content Negotiation, cho phép client nhận dữ liệu dưới dạng JSON hoặc XML thông qua header Accept.