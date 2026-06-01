1. Luồng xử lý request cũ:
   Khi tài khoản user truy cập /admin/orders:
   Bước 1: Spring Security kiểm tra dòng đầu tiên: .requestMatchers("/").permitAll(). Vì /admin/orders không phải là trang chủ /, nó bỏ qua và kiểm tra tiếp dòng dưới. 
   Bước 2: Nó gặp dòng tiếp theo: .anyRequest().authenticated(). 
   Bước 3: Hệ thống tự hỏi: "Request này đã đăng nhập chưa?". Vì bạn đã đăng nhập với tài khoản user, câu trả lời là Có (Đã xác thực).

2. Nguyên nhân gốc rễ:
   Hệ thống chỉ kiểm tra xem bạn là ai (đã đăng nhập chưa) chứ hoàn toàn chưa kiểm tra bạn có quyền làm gì (vai trò gì). Do đó, chỉ cần đăng nhập thành công (dù là tài khoản cùi nhất), hệ thống vẫn mở cửa cho vào /admin/orders.