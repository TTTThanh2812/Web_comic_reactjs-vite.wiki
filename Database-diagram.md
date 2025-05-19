# Nhóm 1: Người dùng & Xác thực
## 1. User
Chức năng: Lưu thông tin người dùng.

Các trường chính: `id`, `full_name`, `email (dùng đăng nhập)`, `gender`, `contact`, `address`, `role_id (quyền hạn)`, `is_active`.

Quan hệ: Mỗi user thuộc về 1 Role (role_id), có thể có nhiều LoginCredential, nhiều hoạt động (log).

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

## 2. LoginCredential
Chức năng: Lưu thông tin đăng nhập, hỗ trợ đăng nhập **local (email/password)** và **external (Google, Facebook)**.

Trường chính: `user_id` tham chiếu **User**, `type (local hoặc external)`, `provider (local, google,...)`, `password_hash (chỉ local)`, `provider_user_id (id bên provider cho external)`.

Quan hệ: Thuộc về 1 user.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Mã người dùng
type | String | Loại đăng nhập ("local", "external")
provider_id | String | Nhà cung cấp (local, google, facebook)
password_hash | String | Mật khẩu đã được mã hóa (chỉ local)
external_auth_provider_id | UUID / Integer (FK) | Tham chiếu nhà cung cấp bên ngoài
created_at | Timestamp | Thời điểm tạo thông tin đăng nhập

## 3. ExternalAuthProvider
Chức năng: Lưu thông tin nhà cung cấp **external (Google, Facebook)** liên kết với user.

Trường: `user_id`, `provider`, `provider_user_id`.

Quan hệ: Thuộc về 1 user.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Mã người dùng
provider | String | Nhà cung cấp bên ngoài (Google...)
provider_user_id | String | ID tài khoản của user bên provider
created_at | Timestamp | Thời điểm tạo

## 4. EmailConfirmation
Chức năng: Quản lý xác thực email, lưu token xác thực, trạng thái đã xác thực chưa.

Trường: `user_id`, `token`, `is_confirmed`.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng xác nhận email
token | String | Mã token xác nhận email
is_confirmed | Boolean | Đã xác nhận email hay chưa
created_at | Timestamp | Thời điểm tạo mã xác nhận
confirmed_at | Timestamp | Thời điểm xác nhận thành công

## 5. PasswordReset
Chức năng: Lưu các token reset mật khẩu cho user, trạng thái đã dùng chưa, hạn sử dụng.

Trường: `user_id`, `reset_token`, `is_used`, `expires_at`.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng yêu cầu reset mật khẩu
reset_token | String | Mã token reset mật khẩu
is_used | Boolean | Token đã sử dụng hay chưa
created_at | Timestamp | Thời điểm tạo token
expires_at | Timestamp | Thời điểm token hết hạn
used_at | Timestamp (nullable) | Thời điểm token được dùng
