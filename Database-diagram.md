# Nhóm 1: Người dùng & Xác thực
## 1. User
Chức năng: Lưu thông tin người dùng.

Các trường chính: `id`, `full_name`, `email (dùng đăng nhập)`, `gender`, `contact`, `address`, `role_id (quyền hạn)`, `is_active`.

Quan hệ: Mỗi user thuộc về 1 Role (role_id), có thể có nhiều LoginCredential, nhiều hoạt động (log).

<html>
<body>
<!--StartFragment--><html><head></head><body>
Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh duy nhất của người dùng
full_name | String | Họ tên đầy đủ của người dùng
email | String (unique) | Địa chỉ email đăng nhập và liên hệ
gender | Enum (male/female/other) | Giới tính người dùng
contact | String | Thông tin liên lạc (số điện thoại hoặc khác)
address | String | Địa chỉ chi tiết của người dùng
role_id | UUID / Integer (FK) | Khóa ngoại tới bảng Role, xác định vai trò của user
is_active | Boolean | Trạng thái tài khoản (true: hoạt động, false: khóa)
created_at | Timestamp | Thời điểm tạo tài khoản
updated_at | Timestamp | Thời điểm cập nhật thông tin tài khoản

</body></html><!--EndFragment-->
</body>
</html>

## 2. LoginCredential
Chức năng: Lưu thông tin đăng nhập, hỗ trợ đăng nhập local (email/password) và external (Google, Facebook).

Trường chính: user_id tham chiếu User, type (local hoặc external), provider (local, google,...), password_hash (chỉ local), provider_user_id (id bên provider cho external).

Quan hệ: Thuộc về 1 user.

## 3. ExternalAuthProvider
Chức năng: Lưu thông tin nhà cung cấp external (Google, Facebook) liên kết với user.

Trường: user_id, provider, provider_user_id.

Quan hệ: Thuộc về 1 user.

4. EmailConfirmation
Chức năng: Quản lý xác thực email, lưu token xác thực, trạng thái đã xác thực chưa.

Trường: user_id, token, is_confirmed.

5. PasswordReset
Chức năng: Lưu các token reset mật khẩu cho user, trạng thái đã dùng chưa, hạn sử dụng.

Trường: user_id, reset_token, is_used, expires_at.