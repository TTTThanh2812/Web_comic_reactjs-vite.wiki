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

Quan hệ: Thuộc về 1 user, một user có thể có nhiều thông tin đăng nhập (local + social).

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

Quan hệ: Thuộc về 1 user, mỗi external provider liên kết tới một người dùng.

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

Quan hệ: Thuộc về 1 user, một người dùng có thể có nhiều lượt xác nhận email.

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

Quan hệ: Thuộc về 1 user, một người dùng có thể có nhiều yêu cầu reset mật khẩu.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng yêu cầu reset mật khẩu
reset_token | String | Mã token reset mật khẩu
is_used | Boolean | Token đã sử dụng hay chưa
created_at | Timestamp | Thời điểm tạo token
expires_at | Timestamp | Thời điểm token hết hạn
used_at | Timestamp (nullable) | Thời điểm token được dùng

## Quan hệ giữa các bảng

Bảng A | Bảng B | Loại quan hệ | Mô tả quan hệ
-- | -- | -- | --
User | LoginCredential | 1-n | Một user có thể có nhiều thông tin đăng nhập (local + social)
LoginCredential | ExternalAuthProvider | n-1 (nullable) | Một thông tin đăng nhập có thể liên kết với một provider ngoài
ExternalAuthProvider | User | n-1 | Mỗi external provider liên kết tới một người dùng
User | EmailConfirmation | 1-n | Một người dùng có thể có nhiều lượt xác nhận email
User | PasswordReset | 1-n | Một người dùng có thể có nhiều yêu cầu reset mật khẩu

![User and authenticate](https://github.com/user-attachments/assets/2974408e-7ffe-4c75-8542-9be5de76c5c0)

# Nhóm 2: Bảo mật & MFA
## 6. UserMFASetting
Chức năng: Cấu hình xác thực đa yếu tố (MFA) cho user.

Trường: `user_id`, `is_mfa_enabled`, `mfa_type`, `backup_codes`.

Quan hệ: Thuộc về 1 user, một người dùng có thể có hoặc không cài đặt MFA.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng
is_mfa_enabled | Boolean | MFA được bật hay chưa
mfa_type | String | Loại MFA (app, SMS, email)
backup_codes | String (JSON/text) | Mã dự phòng MFA
created_at | Timestamp | Thời điểm tạo
updated_at | Timestamp | Thời điểm cập nhật


## 7. MFAVerificationLog
Chức năng: Lưu nhật ký xác thực MFA của user.

Trường: `user_id`, `method (SMS, app, email...)`, `success`, `ip_address`, `user_agent`.

Quan hệ: Thuộc về 1 user, một người dùng có nhiều bản ghi xác thực MFA.

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng
method | String | Phương thức MFA
success | Boolean | Xác thực thành công hay không
ip_address | String | IP đăng nhập
user_agent | String | Thông tin trình duyệt/thiet bị
created_at | Timestamp | Thời điểm xác thực MFA

## Quan hệ giữa các bảng

Bảng A | Bảng B | Loại quan hệ | Mô tả quan hệ
-- | -- | -- | --
User | UserMFASetting | 1-1 | Một người dùng có thể có hoặc không cài đặt MFA
User | MFAVerificationLog | 1-n | Một người dùng có nhiều bản ghi xác thực MFA

![Security and MFA](https://github.com/user-attachments/assets/0d83bd5c-fc37-4c6d-a1d9-3c2f404d788a)

# Nhóm 3: Phân quyền hệ thống
## 8. Role
Chức năng: Định nghĩa vai trò (Admin, Author, Reader, Moderator,...).

Trường: `name`, `description`.

Quan hệ: 1 role có nhiều user; role liên kết nhiều permission qua RolePermission

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh duy nhất của vai trò
name | String | Tên vai trò (admin, author, reader...)
description | String | Mô tả vai trò

## 9. Permission
Chức năng: Định nghĩa quyền cụ thể (quản lý truyện, sửa người dùng,...).

Trường: `name`, `category`, `description`.

Quan hệ: Nhiều permission có thể thuộc nhiều role qua RolePermission

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh duy nhất của quyền
name | String | Tên quyền (ví dụ: "manage_stories")
category | String | Phân loại quyền (User Management...)
description | String | Mô tả quyền

## 10. RolePermission
Chức năng: Bảng nối nhiều-nhiều giữa Role và Permission.

Trường: `role_id`, `permission_id`.

Quan hệ: Nối Role với Permission

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
role_id | UUID / Integer (PK, FK) | Mã vai trò
permission_id | UUID / Integer (PK, FK) | Mã quyền

## Quan hệ giữa các bảng

Bảng A | Bảng B | Loại quan hệ | Mô tả quan hệ
-- | -- | -- | --
Role | Permission | n-n | Một vai trò có nhiều quyền, một quyền có thể thuộc nhiều vai trò (thông qua bảng RolePermission)
RolePermission | Role | n-1 | Nhiều bản ghi quyền tương ứng một vai trò
RolePermission | Permission | n-1 | Nhiều bản ghi tương ứng một quyền

![Role and Permission](https://github.com/user-attachments/assets/900b18e3-1b43-412c-b543-8d171bb2359f)
