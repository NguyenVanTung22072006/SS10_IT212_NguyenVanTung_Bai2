## Phần 1 – Prompt :

\[VAI TRÒ\]  
Act as a Senior System Analyst chuyên viết tài liệu SRS cho các hệ thống Web bảo mật cao.

\[MỤC TIÊU\]  
Xây dựng tài liệu Functional Requirements (FR) cho module Authentication của dự án Shop AI.

\[NGỮ CẢNH\]  
Shop AI sử dụng:  
\- JWT (JSON Web Token) để xác thực.  
\- RBAC (Role-Based Access Control) để phân quyền.  
\- Người dùng đăng nhập bằng email \+ mật khẩu.  
\- Sau khi đăng nhập thành công hệ thống cấp Access Token.  
\- Các API được bảo vệ bằng JWT và RBAC.

\[RÀNG BUỘC\]  
Tài liệu phải đặc tả đầy đủ:  
1\. Luồng đăng nhập thành công.  
2\. Quy tắc xác thực JWT.  
3\. Luồng kiểm tra quyền RBAC.  
4\. Xử lý các trường hợp dữ liệu biên (bắt buộc):

Edge Case 1:  
Người dùng nhập sai mật khẩu quá 5 lần:  
\- Quy định khóa tài khoản bao lâu.  
\- Có ghi log hay không.  
\- Trả mã lỗi nào.

Edge Case 2:  
JWT token hết hạn trong lúc phiên đang hoạt động:  
\- API phản hồi gì.  
\- Có hỗ trợ refresh token hay bắt đăng nhập lại.  
\- Cách xử lý bảo mật.

Edge Case 3:  
Tài khoản ở trạng thái Inactive nhưng vẫn cố đăng nhập:  
\- Điều kiện từ chối.  
\- Nội dung phản hồi.  
\- Cơ chế audit.

5\. Không mô tả kỹ thuật triển khai code.  
6\. Tập trung vào nghiệp vụ và hành vi hệ thống.

\[ĐỊNH DẠNG ĐẦU RA\]  
Sinh tài liệu Functional Requirements theo cấu trúc:

1\. Module Overview  
2\. Actors  
3\. Preconditions  
4\. Functional Requirements (FR-ID)  
5\. Exception Handling  
6\. Business Rules  
7\. Acceptance Criteria

Trình bày dạng Markdown.

## Phần 2 – Functional Requirements do AI sinh ra

\# Functional Requirements – Authentication Module (Shop AI)

\#\# 1\. Module Overview

Module Authentication cho phép người dùng xác thực danh tính và truy cập tài nguyên theo mô hình phân quyền RBAC sử dụng JWT.

\---

\#\# 2\. Actors

| Actor | Mô tả |  
|---|---|  
| Guest User | Người chưa đăng nhập |  
| Authenticated User | Người đã xác thực |  
| Admin | Quản trị hệ thống |

\---

\#\# 3\. Preconditions

\- Người dùng đã có tài khoản.  
\- Tài khoản tồn tại trong hệ thống.  
\- Hệ thống xác thực đang hoạt động.

\---

\#\# 4\. Functional Requirements

\#\#\# FR-01 – Đăng nhập

Mô tả:  
Người dùng nhập email và mật khẩu.

Input:  
\- email  
\- password

Output:  
\- accessToken  
\- userProfile  
\- role

Điều kiện:  
\- Tài khoản tồn tại  
\- Mật khẩu hợp lệ  
\- Trạng thái Active

\---

\#\#\# FR-02 – Sinh JWT

Sau đăng nhập thành công:

Hệ thống:  
\- Sinh Access Token  
\- Gắn thời gian hết hạn  
\- Trả token cho client

\---

\#\#\# FR-03 – Kiểm tra JWT

Mỗi API yêu cầu:

\- Kiểm tra chữ ký  
\- Kiểm tra thời gian sống  
\- Kiểm tra trạng thái người dùng

Nếu hợp lệ:  
→ cho phép truy cập.

\---

\#\#\# FR-04 – Phân quyền RBAC

Hệ thống xác định:

ROLE\_USER  
ROLE\_ADMIN

Nếu không đủ quyền:

HTTP 403 Forbidden

\---

\#\# 5\. Exception Handling

\#\#\# EX-01 – Sai mật khẩu quá 5 lần

Điều kiện:  
\- Liên tiếp \> 5 lần thất bại.

Xử lý:  
\- Chuyển trạng thái tài khoản:  
LOCKED

\- Khóa:  
30 phút

\- Ghi Audit Log:  
email  
timestamp  
ip

Phản hồi:

HTTP 423 Locked

Thông báo:

Account temporarily locked.

\---

\#\#\# EX-02 – JWT hết hạn trong phiên

Điều kiện:  
Token vượt thời gian hiệu lực.

Xử lý:

Nếu có Refresh Token:  
→ cấp token mới

Nếu không:  
→ đăng nhập lại

Phản hồi:

HTTP 401 Unauthorized

Thông báo:

Session expired.

\---

\#\#\# EX-03 – Tài khoản Inactive

Điều kiện:  
status \= INACTIVE

Xử lý:

\- Từ chối xác thực  
\- Không sinh token  
\- Ghi Audit Event

Phản hồi:

HTTP 403 Forbidden

Thông báo:

Account inactive.

\---

\#\# 6\. Business Rules

BR-01:  
JWT phải có thời hạn.

BR-02:  
Mỗi người dùng có ít nhất 1 role.

BR-03:  
Không cho phép tài khoản bị khóa đăng nhập.

BR-04:  
Phiên hết hạn phải yêu cầu xác thực lại.

\---

\#\# 7\. Acceptance Criteria

AC-01:  
Đăng nhập đúng → nhận JWT.

AC-02:  
Sai mật khẩu \> 5 → khóa tài khoản.

AC-03:  
JWT hết hạn → từ chối truy cập.

AC-04:  
Inactive → không đăng nhập được.  
