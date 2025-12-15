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

# Nhóm 4: Ghi nhận hoạt động
## 11. LoginHistory

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng
login_time | Timestamp | Thời điểm đăng nhập
ip_address | String | IP đăng nhập
user_agent | String | Trình duyệt/thiet bị
success | Boolean | Đăng nhập thành công hay không
note | String (nullable) | Ghi chú thêm (nếu có)

## 12. ActivityLog

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
user_id | UUID / Integer (FK) | Người dùng
action | String | Hành động thực hiện (thêm, sửa, xóa)
entity_type | String | Loại đối tượng tác động (Story, Comment...)
entity_id | UUID / Integer | ID đối tượng thay đổi
old_value | Text (nullable) | Giá trị cũ
new_value | Text (nullable) | Giá trị mới
timestamp | Timestamp | Thời điểm hành động
ip_address | String | IP thực hiện

# Nhóm 5: Quản lý nhóm người dùng
## 13. Group

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã định danh
name | String | Tên nhóm (Admin, Author...)
description | String (nullable) | Mô tả nhóm

## 14. UserGroup

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
user_id | UUID / Integer (PK, FK) | Người dùng
group_id | UUID / Integer (PK, FK) | Nhóm
joined_at | Timestamp | Thời điểm người dùng gia nhập nhóm


# Nhóm 6: Quản lý truyện, tác giả & nội dung
## 15. Author

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
user_id | UUID / Integer (PK, FK) | Người dùng là tác giả
pen_name | String | Bút danh tác giả
biography | Text (nullable) | Tiểu sử tác giả
avatar_url | String (nullable) | Ảnh đại diện tác giả

## 16. Story

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã truyện
title | String | Tên truyện
slug | String | Chuỗi thân thiện URL
description | Text (nullable) | Mô tả truyện
cover_url | String (nullable) | Ảnh bìa truyện
status | Enum | Trạng thái truyện (Đang ra, Hoàn thành, ...)
author_id | UUID / Integer (FK) | Tác giả của truyện
type | Enum ("novel", "comic") | Loại truyện
view_count | Integer | Lượt xem truyện
rating_avg | Float | Điểm đánh giá trung bình

## 17. NovelChapter

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã chương
story_id | UUID / Integer (FK) | Thuộc truyện
chapter_number | Integer | Số chương
title | String | Tên chương
content | Text | Nội dung chương văn bản
view_count | Integer | Lượt xem chương

## 18. ComicChapter
| Tên trường       | Loại dữ liệu       | Ý nghĩa                                  |
|------------------|--------------------|-----------------------------------------|
| id               | UUID / Integer (PK)| Mã chương                              |
| story_id         | UUID / Integer (FK)| Thuộc truyện                           |
| chapter_number   | Integer            | Số chương                             |
| title            | String             | Tên chương                           |
| view_count       | Integer            | Lượt xem chương                      |

## 19. ComicPage

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã trang
comic_chapter_id | UUID / Integer (FK) | Thuộc chương truyện tranh
page_number | Integer | Số trang
image_url | String | Đường dẫn ảnh trang

## 20. Genre

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã thể loại
name | String | Tên thể loại
description | String (nullable) | Mô tả thể loại

## 21. StoryGenre

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
story_id | UUID / Integer (PK, FK) | Truyện
genre_id | UUID / Integer (PK, FK) | Thể loại

## 22. Rating
Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
user_id | UUID / Integer (PK, FK) | Người dùng
story_id | UUID / Integer (PK, FK) | Truyện
score | Integer (1-5) | Điểm đánh giá (1 sao đến 5 sao)
comment | Text (nullable) | Bình luận kèm theo đánh giá

## 23. Comment

Tên trường | Loại dữ liệu | Ý nghĩa
-- | -- | --
id | UUID / Integer (PK) | Mã bình luận
user_id | UUID / Integer (FK) | Người bình luận
story_id | UUID / Integer (FK) | Truyện được bình luận
novel_chapter_id | UUID / Integer (nullable, FK) | Chương tiểu thuyết (nullable nếu comic)
comic_chapter_id | UUID / Integer (nullable, FK) | Chương truyện tranh (nullable nếu novel)
novel_paragraph_index | Integer (nullable) | Đoạn trong chương (chỉ dành cho novel)
content | Text | Nội dung bình luận
parent_comment_id | UUID / Integer (nullable, FK) | Bình luận trả lời
is_reported | Boolean | Đánh dấu bình luận bị báo cáo
created_at | Timestamp | Thời điểm tạo bình luận

# Tổng hợp quan hệ giữa các bảng

Bảng A | Bảng B | Loại quan hệ | Mô tả quan hệ
-- | -- | -- | --
User | Role | n-1 | Mỗi người dùng chỉ có một vai trò, nhưng một vai trò có nhiều người dùng
Role | Permission | n-n | Một vai trò có nhiều quyền, một quyền có thể thuộc nhiều vai trò (thông qua bảng RolePermission)
RolePermission | Role | n-1 | Nhiều bản ghi quyền tương ứng một vai trò
RolePermission | Permission | n-1 | Nhiều bản ghi tương ứng một quyền
User | LoginCredential | 1-n | Một user có thể có nhiều thông tin đăng nhập (local + social)
LoginCredential | ExternalAuthProvider | n-1 (nullable) | Một thông tin đăng nhập có thể liên kết với một provider ngoài
ExternalAuthProvider | User | n-1 | Mỗi external provider liên kết tới một người dùng
User | EmailConfirmation | 1-n | Một người dùng có thể có nhiều lượt xác nhận email
User | PasswordReset | 1-n | Một người dùng có thể có nhiều yêu cầu reset mật khẩu
User | UserMFASetting | 1-1 | Một người dùng có thể có hoặc không cài đặt MFA
User | MFAVerificationLog | 1-n | Một người dùng có nhiều bản ghi xác thực MFA
User | LoginHistory | 1-n | Một người dùng có thể đăng nhập nhiều lần
User | ActivityLog | 1-n | Một người dùng có nhiều hành động ghi lại
User | UserGroup | 1-n | Một người dùng có thể tham gia nhiều nhóm
Group | UserGroup | 1-n | Một nhóm có nhiều thành viên
User | Author | 1-1 | Một user có thể trở thành tác giả (mỗi tác giả là 1 user)
Author | Story | 1-n | Một tác giả có thể viết nhiều truyện
Story | NovelChapter | 1-n | Một truyện (novel) có nhiều chương
Story | ComicChapter | 1-n | Một truyện (comic) có nhiều chương
ComicChapter | ComicPage | 1-n | Một chương comic có nhiều trang
Story | StoryGenre | 1-n | Một truyện có nhiều thể loại
Genre | StoryGenre | 1-n | Một thể loại thuộc nhiều truyện
User | Rating | 1-n | Một người dùng có thể đánh giá nhiều truyện
Story | Rating | 1-n | Một truyện có thể có nhiều đánh giá
User | Comment | 1-n | Một người dùng có thể bình luận nhiều lần
Story | Comment | 1-n | Một truyện có thể có nhiều bình luận
NovelChapter | Comment | 1-n | Một chương novel có thể có nhiều bình luận (bình luận từng đoạn)
ComicChapter | Comment | 1-n | Một chương comic có thể có nhiều bình luận
Comment | Comment | 1-n (self) | Một bình luận có thể có nhiều phản hồi (self-referencing)

