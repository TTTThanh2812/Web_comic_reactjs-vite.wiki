<html>
<body>
<h1>Mô tả tổng quan hệ thống</h1>
<h2>Mục tiêu hệ thống</h2>
<ul>
<li><strong>Người đọc</strong> có thể tìm kiếm và đọc truyện với trải nghiệm tốt.</li>
<li><strong>Tác giả</strong> có thể đăng truyện, cập nhật nội dung, theo dõi lượt xem.</li>
<li><strong>Quản trị viên</strong> có thể kiểm duyệt truyện, xử lý bình luận, quản lý người dùng.</li>
<li>Hệ thống phải <strong>đáp ứng hiệu suất cao</strong>, hỗ trợ <strong>hàng ngàn người dùng truy cập đồng thời</strong>.</li>
</ul>
<h2>Đối tượng người dùng</h2>

Nhóm người dùng | Chức năng chính
-- | --
Người đọc | Tìm kiếm truyện, đọc truyện, đánh giá, bình luận, theo dõi truyện yêu thích.
Tác giả | Đăng truyện, cập nhật nội dung, theo dõi lượt xem.
Quản trị viên | Kiểm duyệt truyện, duyệt bình luận, xử lý báo cáo vi phạm.

<h1>Yêu cầu chức năng (Functional Requirements)</h1>
<h2>Chức năng dành cho người đọc</h2>

| Chức năng | Mô tả |
|-----------|-------|
| Tìm kiếm & Lọc truyện | - Tìm theo tên truyện, tác giả, thể loại. <br> - Lọc theo trạng thái (đang ra, hoàn thành), lượt xem, đánh giá. |
| Đăng ký & Đăng nhập | - Hỗ trợ đăng nhập cả local và external: <br> &nbsp;&nbsp;&nbsp;&nbsp;+ Local: email/password <br> &nbsp;&nbsp;&nbsp;&nbsp;+ External: Google, Facebook <br> - Xác thực tài khoản qua email hoặc OTP. |
| Trang đọc truyện | - Hỗ trợ chế độ ban đêm, tùy chỉnh font chữ, kích thước chữ. <br> - Lưu chương đang đọc, tiếp tục đọc từ vị trí trước đó. |
| Theo dõi & Lịch sử đọc | - Lưu truyện yêu thích vào danh sách theo dõi. <br> - Ghi nhớ chương đang đọc. |
| Đánh giá & Bình luận | - Hệ thống đánh giá bằng sao (1-5). <br> - Bình luận theo chương, theo đoạn, báo cáo bình luận vi phạm. |

<h2>Chức năng dành cho tác giả</h2>

Chức năng | Mô tả
-- | --
Đăng truyện mới | - Nhập thông tin truyện: tên, mô tả, thể loại, bìa truyện. <br> - Đăng từng chương với trình soạn thảo WYSIWYG.
Chỉnh sửa truyện | - Cập nhật chương, thay đổi thông tin truyện.
Theo dõi thống kê | - Xem lượt đọc, lượt thích, đánh giá truyện.

<h2>Chức năng dành cho quản trị viên</h2>

Chức năng | Mô tả
-- | --
Duyệt truyện | - Kiểm duyệt nội dung truyện trước khi hiển thị trên website.
Quản lý bình luận | - Kiểm duyệt & xóa bình luận vi phạm.
Xử lý báo cáo vi phạm | - Xử lý báo cáo nội dung xấu từ người dùng.


</body>
</html>