# I. TỔNG QUÁT
Hệ thống app chat đơn giản sử dụng cấu trúc microservices giúp dễ dàng quản lý, xây dựng và phát triển.

---
# II. CHỨC NĂNG CHÍNH
Hệ thống đảm bảo bao gồm các chức năng cơ bản sau đây:
### 1. Đăng ký và đăng nhập tài khoản
Người dùng có thể đăng ký và đăng nhập tài khoản vào hệ thống. Cơ chế đăng ký đăng nhập đơn giản, bỏ qua vấn đề bảo mật và mã hoá giúp đơn giản hoá bài toán.

Người dùng thực hiện đăng ký tài khoản bằng tên đăng nhập và mật khẩu. Tên đăng nhập không trùng và mật khẩu từ 6 ký tự trở lên.

Người dùng đăng nhập vào hệ thống bằng tên đăng nhập và mật khẩu đã đăng ký. Có thông báo lỗi khi sai tài khoản.

### 2. Tìm kiếm và kết bạn
Người dùng có thể thực hiện tìm kiếm người dùng khác thông qua tên tài khoản hoặc ID của người dùng đó. Sau khi tìm thấy người dùng có thể thực hiện kết bạn hoặc xoá kết bạn nếu đã có kết bạn trước đó. Khi thực hiện kết bạn sẽ ở trạng thái đợi chấp nhận của người dùng khác.

Người dùng sẽ có được thông báo yêu cầu kết bạn khi có người muốn kết bạn với mình. Có thể từ chối hoặc chấp nhận lời mời. Khi chấp nhận lời mới kết bạn, phòng chat mới của 2 người sẽ được tạo ra.

### 3. Nhắn tin
Hai người dùng đã kết bạn với nhau có thể vào phòng chat và thực hiện gửi tin nhắn. Tin nhắn được reload cứng và bỏ qua cơ chế real-time để đơn giản nhất có thể (dùng giả real-time là được).

---
# III. CÔNG NGHỆ
BackEnd với Node.js và Express.js, Nodemon để reload server tự động, morgan để xem truy vấn HTTP.
FrontEnd có thể triển khai tạm React.
Database sử dụng MongoDB.

## CẤU TRÚC DỰ ÁN
Dự án bao gồm 2 service chính và 1 phần client giả lập là `user-service`, `chat-service` và `chat-client` trong đó mỗi thành phần đảm bảo các chức năng sau:
**user-service**: Về Auth và các chức năng liên quan đến bạn bè.
**chat-service**: Về gửi tin nhắn và các chức năng liên quan đến tạo phòng chat.
**chat-client**: Về phía client với React framework.