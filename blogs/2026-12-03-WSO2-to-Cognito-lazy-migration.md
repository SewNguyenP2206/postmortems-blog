---
title: "Chuyển hệ thống đăng nhập từ WSO2 sang Amazon Cognito mà không bắt người dùng đổi mật khẩu"
date: "2026-12-03"
section: "architecture"
category: "AWS Architecture"
tags: ["aws", "cognito", "lambda", "wso2", "migration"]
author: "Phú Nguyễn"
summary: "Ghi chép của một DevOps sau khi dựng hạ tầng xác thực mới cho 3 môi trường DEV, STG và PROD: lazy migration qua trigger Migrate user, một pool cho mỗi tenant, token hand-off bằng code dùng một lần và đường rollback về WSO2."
---

*Ghi chép của một DevOps sau khi dựng hạ tầng xác thực mới cho 3 môi trường DEV, STG và PROD.*

![Kiến trúc tổng thể](blogs/cognito-architecture.png)

## 1. Bối cảnh

Hệ thống của chúng tôi phục vụ nhiều **tenant**. Có một tenant chính và hai tenant khác, mỗi tenant có ứng dụng web, domain và chính sách mật khẩu riêng. Từ trước đến nay, toàn bộ việc đăng nhập do **WSO2 Identity Server** đảm nhận. WSO2 tự host trên EKS, mỗi tenant tương ứng một *tenant domain* trong WSO2.

WSO2 vẫn chạy được, nhưng chi phí duy trì ngày càng lớn:

- **Tự vận hành mọi thứ.** Cluster, database, chứng chỉ, bản vá bảo mật, nâng phiên bản đều do team tự lo. Mỗi CVE của WSO2 hay của JDK bên dưới là một đợt patch.
- **Khó mở rộng tính năng.** Các tính năng mà người dùng ngân hàng yêu cầu như passkey (WebAuthn), MFA linh hoạt hay khoá tài khoản theo chính sách đều phải tự tùy biến trên WSO2.
- **Một điểm lỗi lớn.** WSO2 chết thì không ai đăng nhập được.

Hướng đi được chọn là chuyển sang **Amazon Cognito**, một dịch vụ được AWS quản lý. Ràng buộc lớn nhất là: **người dùng không phải đặt lại mật khẩu, và không được có "ngày big-bang".**

## 2. Bài toán

| Yêu cầu | Vì sao khó |
|---|---|
| Không bắt người dùng đổi mật khẩu | Mật khẩu trong WSO2 được lưu dạng hash. Hash không xuất ra để nhập vào Cognito được |
| Mỗi tenant có chính sách riêng | Tenant đối tác yêu cầu mật khẩu 15–30 ký tự, có passkey. Tenant chính thì không |
| Giữ các nghiệp vụ hiện có | Khoá tài khoản khi đăng nhập sai, lịch sử đăng nhập, reset 2FA, email theo mẫu riêng |
| Ứng dụng FE nhận token an toàn | Không được đưa token vào URL. Mỗi tenant có domain riêng |
| Rollback được | Nếu Cognito có vấn đề phải quay về WSO2, và WSO2 vẫn phải có mật khẩu mới nhất |

## 3. Giải pháp tổng quan

Có 6 thành phần chính:

1. **Mỗi tenant một Cognito user pool.** Pool được tạo bằng một tool nội bộ có tính idempotent và mặc định chỉ chạy thử (dry run). Pool dùng email làm định danh đăng nhập, MFA TOTP tùy chọn, bật deletion protection và có 19 custom attribute để mang dữ liệu từ hệ thống cũ sang.
2. **Login Portal**: một SPA riêng cho việc đăng nhập, đổi mật khẩu, reset 2FA và quản lý passkey. Portal host trên S3 private, phục vụ qua CloudFront (OAC). Ứng dụng FE không tự đăng nhập mà chuyển người dùng sang Portal kèm `?tenant=`.
3. **Lazy migration bằng trigger *Migrate user*.** Người dùng đăng nhập lần đầu mà chưa có trong Cognito thì Cognito gọi Lambda `user-migration`. Lambda này xác thực mật khẩu với WSO2 (ROPC), đọc hồ sơ qua SCIM, rồi trả thông tin để Cognito tạo user **với chính mật khẩu đó**. Từ lần đăng nhập thứ hai, WSO2 không còn được gọi.
4. **Các Lambda nghiệp vụ:**
   - `account-lock` (trigger *Pre authentication*): chặn tài khoản đang bị khoá.
   - `sign-in`: đăng nhập bằng mật khẩu và MFA, báo lần đăng nhập sai và ghi lịch sử về backend.
   - `custom-message`: tạo email theo mẫu riêng của từng tenant.
5. **Token hand-off.** Portal không đưa token sang ứng dụng FE qua URL. Thay vào đó, Lambda `token-exchange` phát một **code dùng một lần**: sống 60 giây, chỉ lưu `sha256(code)` trong DynamoDB, ràng buộc với `redirect_uri`. Ứng dụng FE đổi code lấy token qua `POST /token`.
6. **Backend vẫn là trung tâm nghiệp vụ.** `user-service` (trên EKS) gọi Cognito Admin API qua **IRSA** (không dùng access key) để tạo user, khoá tài khoản và reset MFA. Mỗi lần mật khẩu đổi, nó **ghi mật khẩu mới ngược về WSO2**, để đường rollback luôn còn dùng được.

## 4. Kiến trúc chi tiết

Các bước dưới đây được đánh số tương ứng với sơ đồ ở đầu bài.

### 4.1 Luồng đăng nhập

1. Người dùng mở ứng dụng FE của tenant.
2. FE chuyển sang Login Portal kèm `?tenant=<code>`, Portal tự chọn đúng pool và client.
3. Portal gọi `POST /sign-in` (API Gateway, đến Lambda `sign-in`), Lambda gọi Cognito `InitiateAuth`.
   - Cognito chạy trigger *Pre authentication*. Lambda `account-lock` từ chối nếu tài khoản đang bị khoá.
   - **Nếu đây là lần đầu** (user chưa có trong pool), Cognito chạy trigger *Migrate user*. Lambda `user-migration` (nằm trong VPC, đi ra qua NAT có IP cố định) lấy client ROPC từ Secrets Manager và xác thực với WSO2. Nếu đúng, Cognito tạo user kèm các attribute map từ WSO2.
   - Nếu user bật TOTP thì có thêm bước `POST /sign-in/challenge`.
   - Khi đăng nhập sai, `sign-in` báo về `user-service` để đếm số lần sai và khoá tài khoản theo chính sách cũ.
4. Đăng nhập thành công, Portal gọi `POST /handoff` với refresh token. `token-exchange` gọi `REFRESH_TOKEN_AUTH` để lấy token mới, lưu vào DynamoDB với key `sha256(code)`, rồi trả về `code`.
5. Portal chuyển người dùng về `redirect_uri` của FE kèm `code`. FE gọi `POST /token`.
6. `token-exchange` gọi `DeleteItem` với `ReturnValues=ALL_OLD` để **lấy và xoá item trong một thao tác atomic**. Nhờ vậy, khi hai request cùng đổi một code thì chỉ một request thành công. Code sai, hết hạn hoặc dùng lại đều bị trả `400 invalid_grant`.

### 4.2 Vì sao thiết kế như vậy

| Quyết định | Lý do | Phương án đã loại |
|---|---|---|
| Lazy migration qua trigger | Không cần biết mật khẩu gốc. Người dùng chỉ cần đăng nhập như mọi ngày là được chuyển sang | Export hàng loạt: hash WSO2 không import được, nên người dùng sẽ phải reset mật khẩu |
| Một pool cho mỗi tenant | Chính sách mật khẩu, passkey và giao diện email khác nhau. Tách pool thì một tenant gặp sự cố không ảnh hưởng tenant khác | Một pool chung dùng attribute tenant: chính sách mật khẩu áp cho cả pool, không tách theo tenant được |
| Code dùng một lần thay vì đưa token vào URL | Token không bị ghi vào lịch sử trình duyệt, log proxy hay header Referer. Code chỉ sống 60 giây và chỉ dùng được một lần | Đặt token trong fragment hoặc query: dễ lộ, không thu hồi được |
| Bảng DynamoDB on-demand có TTL | Không cần quản lý dung lượng. TTL tự dọn rác, code còn kiểm tra hạn bằng `expiresAtMs` vì TTL xoá trễ vài phút | Redis: phải vận hành thêm một cụm |
| Lambda `user-migration` nằm trong VPC | Đi ra qua NAT có **IP cố định**, để phía WSO2 chỉ cho client ROPC nhận request từ IP đó | Lambda ngoài VPC: IP thay đổi liên tục, không allow-list được |
| App client public, không có secret | Portal là SPA nên không giữ được secret. Các flow cho phép được giới hạn ở `USER_PASSWORD`, `USER_SRP`, `REFRESH_TOKEN` (và `USER_AUTH` cho passkey) | — |
| IRSA cho `user-service` | Không còn access key tĩnh. Quyền giới hạn đúng 11 action Admin\* trên 3 pool | Access key trong secret Kubernetes |
| Ghi mật khẩu ngược về WSO2 | Rollback bằng cách tắt cờ ở FE, người dùng vẫn đăng nhập WSO2 được bằng mật khẩu mới | Không đồng bộ: rollback sẽ khoá người dùng đã đổi mật khẩu |

### 4.3 Passkey cho tenant đối tác

Pool của tenant đối tác bật `WEB_AUTHN` bên cạnh `PASSWORD`, với `UserVerification=required` và chế độ `MULTI_FACTOR_WITH_USER_VERIFICATION`. Người dùng đã có TOTP thì vẫn dùng passkey được, và passkey được tính luôn là yếu tố thứ hai.

Cần lưu ý: **passkey gắn với domain (relying party).** Nếu Portal đổi domain thì mọi passkey đã đăng ký đều mất hiệu lực. Vì vậy nên chốt domain chính thức của Portal *trước* khi bật passkey trên môi trường thật.

## 5. Triển khai

- **Từng môi trường một: DEV, rồi STG, rồi PROD.**
- **Pool tạo bằng tool, không tạo tay trên Console.**

## 6. Bài học

**1. Thao tác tay trên Console sai nhiều hơn mình nghĩ.** Chỉ trong một ngày dựng PROD đã gặp: Lambda gắn nhầm role do Console tự tạo, handler `index.handler` thay vì `handler.handler`, thiếu 2 route `/token`, và một **dấu cách thừa trong ARN của IAM policy** khiến token-exchange bị `AccessDenied`. Lỗi cuối cùng không ai nhìn thấy cho đến khi gọi thử API. Cách phát hiện hiệu quả nhất là sau mỗi bước:

- đọc lại cấu hình **ở dạng thô**: đừng in JSON qua `tr -d ' '`, vì làm vậy sẽ che mất chính dấu cách gây lỗi;
- chạy **IAM policy simulator**;
- gọi thử API bằng request vô hại (`/health`, code giả phải trả `400 invalid_grant`).

**2. Những việc phải chờ người khác thì khởi động sớm nhất.** SES cần khách hàng thêm bản ghi DKIM vào DNS, và AWS mất thời gian duyệt production access. Trong lúc đó Cognito chỉ gửi được 50 email mỗi ngày.

---

*Nếu bạn đang tính chuyển hệ thống xác thực tự host sang dịch vụ managed, lazy migration qua trigger là cách ít gây phiền cho người dùng nhất: họ không cần biết là đã có một cuộc di chuyển diễn ra.*
