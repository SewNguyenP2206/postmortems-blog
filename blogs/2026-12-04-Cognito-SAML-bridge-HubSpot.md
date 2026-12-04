---
title: "Khi Cognito không làm được SAML IdP: xây “cầu nối” SAML cho HubSpot bằng Lambda, KMS và DynamoDB"
date: "2026-12-04"
section: "architecture"
category: "AWS Architecture"
tags: ["aws", "cognito", "saml", "kms", "lambda", "dynamodb"]
author: "Phú Nguyễn"
summary: "Cognito chỉ đóng vai SAML Service Provider, trong khi HubSpot cần một IdP. Bài này kể cách xây hubspot-saml-bridge: một Lambda Java nói SAML với HubSpot, chỉ tin ID token Cognito, ký response bằng khoá KMS bất đối xứng và dùng state một lần trong DynamoDB."
---

*Ghi chép của một DevOps sau khi triển khai `hubspot-saml-bridge` cho môi trường DEV và STG.*

![Kiến trúc SAML bridge](blogs/saml-bridge-architecture.png)

## 1. Bối cảnh

Trang FAQ của chúng tôi chạy trên **HubSpot CMS**. Một phần nội dung chỉ dành cho khách hàng đã đăng nhập (*private content*). HubSpot hỗ trợ đăng nhập cho phần này bằng **SAML SSO**, và trước đây vai trò **Identity Provider (IdP)** do **WSO2 Identity Server** đảm nhận.

Khi chuyển toàn bộ việc đăng nhập từ WSO2 sang **Amazon Cognito** (xem [bài trước về lazy migration](blog-post.html?slug=2026-12-03-WSO2-to-Cognito-lazy-migration)), chúng tôi gặp một vấn đề:

> **Cognito chỉ đóng vai SAML Service Provider.** Nó *nhận* SAML từ IdP khác như Azure AD hay Okta, nhưng **không phát** SAML assertion cho ứng dụng bên thứ ba.

Trong khi đó, HubSpot lại *cần* một IdP. Tắt WSO2 thì trang FAQ dành cho thành viên mất luôn cách đăng nhập.

## 2. Ý tưởng: một "cầu nối" nói hai ngôn ngữ

Chúng tôi viết một service nhỏ tên **hubspot-saml-bridge**:

- **Với HubSpot**, nó là **SAML IdP**: nhận `AuthnRequest` và trả về `SAMLResponse` đã ký.
- **Với người dùng**, nó không tự cho đăng nhập. Nó chuyển người dùng sang **Login Portal**, tức trang đăng nhập Cognito đang dùng chung cho mọi ứng dụng, và **chỉ tin một ID token Cognito đã được kiểm chữ ký**.

Vì vậy bridge không lưu mật khẩu, không có form đăng nhập, cũng không có MFA riêng. Mọi chính sách bảo mật vẫn nằm ở một chỗ là Cognito và Portal.

## 3. Kiến trúc

Các bước dưới đây được đánh số tương ứng với sơ đồ ở đầu bài.

| Thành phần | Vai trò |
|---|---|
| **API Gateway (HTTP API)** | 3 route `GET /saml/sso`, `GET /saml/callback`, `GET /health`, gọi Lambda qua **alias `live`** |
| **Lambda bridge** (Java 17, OpenSAML 4, Nimbus JOSE) | Kiểm tra request SAML, điều phối luồng đăng nhập, kiểm tra ID token, tạo và ký response |
| **AWS KMS**, khoá bất đối xứng `RSA_2048` / `SIGN_VERIFY` | Ký SAML Response. **Private key không bao giờ rời KMS** |
| **DynamoDB** (bảng state) | Lưu "phiếu" của lượt đăng nhập đang dở. Mỗi phiếu dùng một lần, gắn với trình duyệt, TTL 10 phút |
| **CloudWatch Logs** | Audit log: `login_started`, `assertion_issued`, `request_refused`. Không ghi token hay email |
| Login Portal, Cognito, token-exchange | **Dùng lại** từ hệ thống đăng nhập có sẵn, không viết thêm gì |

### 3.1 Luồng đăng nhập

1. Người dùng mở một trang private trên HubSpot.
2. HubSpot chuyển trình duyệt tới `GET /saml/sso` kèm `AuthnRequest` và `RelayState` (trang cần quay về).
3. Bridge kiểm tra request rồi tạo **state ngẫu nhiên 256 bit**. Nó lưu `sha256(state)` vào DynamoDB, kèm ID của request, ACS, RelayState, pool cần dùng và hash của cookie trình duyệt.
4. Bridge đặt cookie `__Host-` (HttpOnly, Secure) rồi trả `302` sang Portal `/login?state=…&redirect_uri=<callback>`.
5. Người dùng đăng nhập trên Portal bằng mật khẩu và TOTP, hoặc dùng luôn phiên đã có.
6. Portal gọi `token-exchange /handoff` để lấy một **code dùng một lần**.
7. Portal chuyển trình duyệt về `GET /saml/callback?code=…&state=…`.
8. Bridge **lấy và xoá state trong một thao tác** (`DeleteItem` với `ReturnValues=ALL_OLD`). Sau đó nó kiểm tra hạn và kiểm tra cookie có khớp với trình duyệt đã bắt đầu lượt đăng nhập không.
9. Bridge gọi `token-exchange /token` (server gọi server) để đổi code lấy token. Nó kiểm tra ID token bằng JWKS **của đúng pool đã chọn ở bước 3**: `iss`, `aud`, `exp`, `token_use=id` và claim `email`.
10. Bridge tạo SAML Response, gửi digest sang **KMS** để ký (`kms:Sign`), ký cả Assertion lẫn Response.
11. Bridge trả về một trang HTML có **form tự POST** `SAMLResponse` tới ACS của HubSpot. HubSpot kiểm tra chữ ký bằng chứng chỉ đã nhập sẵn rồi cho người dùng vào.

## 4. Các quyết định thiết kế

### 4.1 KMS với khoá bất đối xứng

SAML Response đi **qua trình duyệt**, nên ai cũng có thể sửa nó trước khi tới HubSpot. Chữ ký số chặn được việc này. Có ba lựa chọn để cất khoá ký:

| Cách | Private key nằm ở đâu | Đánh giá |
|---|---|---|
| File `.pem` trong code hoặc env | Trong gói deploy | Ai đọc được cấu hình là lấy được key |
| Secrets Manager | Lambda nạp key vào bộ nhớ khi ký | Key vẫn đi vào bộ nhớ ứng dụng |
| **KMS asymmetric** ✅ | Chỉ nằm trong HSM của KMS | Lambda gửi dữ liệu vào và nhận chữ ký ra, không bao giờ cầm key |

Vì sao phải là khoá **bất đối xứng**? HubSpot là bên ngoài, cần **tự kiểm tra** chữ ký mà không được giữ bí mật của chúng tôi. Với khoá đối xứng (HMAC), bên kiểm tra phải có chính khoá dùng để ký, và như thế cũng tự ký giả được. Chuẩn SAML (XML Signature) mà HubSpot chấp nhận cũng chỉ hỗ trợ **RSA hoặc ECDSA kèm chứng chỉ X.509**.

KMS không xuất chứng chỉ, chỉ xuất public key. Một tool nhỏ đóng public key vào **chứng chỉ tự ký** và nhờ chính KMS ký chứng chỉ đó. Chứng chỉ `.pem` được nhập vào HubSpot một lần. Khi chứng chỉ sắp hết hạn, chạy lại tool để tạo chứng chỉ mới **cho cùng khoá**.

### 4.2 DynamoDB cho "state" dùng một lần

Lambda không giữ trạng thái giữa hai request `/saml/sso` và `/saml/callback`. Hai request này có thể chạy trên hai instance khác nhau và cách nhau vài phút. Bảng state chặn được ba kiểu tấn công:

- **Replay:** state bị xoá ngay ở lần dùng đầu tiên, bằng một thao tác atomic. Hai request gửi cùng lúc thì chỉ một cái thành công.
- **Login CSRF:** kẻ tấn công tự bắt đầu một lượt đăng nhập rồi gửi link cho nạn nhân. Nạn nhân không có cookie gắn với state đó nên bị từ chối.
- **Đoán hoặc rò state:** state dài 256 bit, và bảng chỉ lưu hash của nó.

Chúng tôi cân nhắc phương án dùng một state tự ký, gói đủ thông tin trong chính nó, nhưng không chọn. State lưu phía server làm được việc tương tự, không cần thêm khoá ký, và **tự nhiên chỉ dùng được một lần**.

Có hai loại cache chúng tôi **không** làm, kèm lý do:

- Cache ID của assertion đã phát: việc chặn assertion lặp lại là trách nhiệm của SP.
- Cache ID của AuthnRequest: HubSpot không ký request, nên kẻ tấn công tạo ID mới tùy ý, cache không chặn được gì.

### 4.3 SnapStart, version và alias

Java cộng OpenSAML có cold start **vài giây**, trong khi luồng SAML là luồng đồng bộ: người dùng ngồi nhìn trình duyệt chờ. Trang FAQ lại ít người dùng, nên gần như lượt nào cũng là cold start.

**Lambda SnapStart** khởi tạo function một lần lúc publish, chụp snapshot bộ nhớ, rồi khôi phục snapshot thay cho việc khởi động lại từ đầu. Với Java, SnapStart không tốn thêm phí. Provisioned Concurrency thì phải trả tiền cả ngày cho một endpoint ít khi được gọi.

Đổi lại, SnapStart **chỉ áp dụng cho version đã publish**. Từ đó có quy trình:

```
sửa $LATEST → Publish version (chờ snapshot ~2–3 phút) → chuyển alias "live" sang version mới
```

API Gateway luôn gọi `…:live`. Nhờ vậy bật bản mới chỉ là một thao tác, và **rollback chỉ là trỏ alias về version cũ**.

Các Lambda Node.js khác trong hệ thống khởi động nhanh nên không dùng SnapStart, và đang gọi thẳng `$LATEST`. Đó là một món nợ kỹ thuật chúng tôi định trả, vì như vậy không có cách rollback nhanh.

### 4.4 Kiểm tra kỹ mọi đầu vào

Bridge đứng ở biên, nhận dữ liệu từ trình duyệt, nên mọi thứ đều được kiểm tra:

- **AuthnRequest:** giới hạn kích thước (chống zip bomb), từ chối `DOCTYPE` (chống XXE), `Issuer` phải khớp từng byte, ACS phải nằm trong allow-list, `IssueInstant` phải còn mới.
- **RelayState:** chỉ được trỏ về đúng host của HubSpot.
- **ID token:** token hợp lệ nhưng của pool khác cũng bị từ chối.
- **Response:** có hiệu lực 5 phút, ràng buộc `Audience`, `Recipient` và `InResponseTo`.
- **Lỗi:** chỉ hiện một trang chung chung cho người dùng. Lý do cụ thể chỉ được ghi vào log.

## 5. Triển khai và vận hành

Mỗi môi trường có **bộ tài nguyên riêng**: KMS key và chứng chỉ, bảng DynamoDB, IAM role, Lambda, API. Riêng HubSpot cần lưu ý: **mỗi domain chỉ trỏ được tới một IdP**. Chuyển trang test từ bridge DEV sang bridge STG nghĩa là DEV tạm thời không dùng được với HubSpot. Rollback chỉ là nhập lại 3 giá trị cũ: SSO URL, Issuer và chứng chỉ.

IAM role của bridge có **quyền tối thiểu**:

- `kms:Sign` trên **một** khoá;
- `PutItem` và `DeleteItem` trên **một** bảng, không có `GetItem` hay `Scan`;
- ghi log vào **một** log group.

## 6. Bài học khi triển khai

1. **Sửa env trên `$LATEST` không có tác dụng.** Đổi `IDP_ENTITY_ID` xong mà không thấy gì thay đổi, vì API đang gọi alias `live` trỏ tới một version cũ không sửa được. Mỗi lần sửa phải publish rồi chuyển alias.
2. **Kiểm tra integration của API có thật sự trỏ vào alias không.** Trên một môi trường, integration trỏ vào function trống (không ghi `:live`), tức là gọi `$LATEST`. Mọi thứ vẫn trả 200, nhưng SnapStart không chạy và cũng mất khả năng rollback. Cách phát hiện đơn giản là xem tên log stream: `[1]…` là đúng, `[$LATEST]…` là sai.
3. **Tạo IAM role trước rồi mới tạo Lambda.** Nếu để Console tự tạo role, ta có một role thừa với quyền rộng, và dễ gắn nhầm vào function.
4. **Lỗi lúc khởi tạo sẽ làm publish thất bại.** Đặt một URL giữ chỗ vào env làm Lambda lỗi ngay lúc INIT. Đây lại là điều tốt: với SnapStart, lỗi lộ ra từ trước khi có người dùng.
5. **Đừng quên TTL của DynamoDB.** Thiếu TTL thì bridge vẫn chạy, chỉ có bảng là phình mãi.
6. **Kiểm tra chứng chỉ khớp với key.** Trước khi gửi `.pem` cho HubSpot, so hash của public key trong chứng chỉ với kết quả `kms get-public-key`. Mỗi môi trường có một key riêng, nên nhầm file là chuyện rất dễ xảy ra.

## 7. Việc tiếp theo

- Đặt **WAF rate rule** trước `/saml/sso`: mỗi request ghi một item vào DynamoDB, nên spam endpoint này sẽ tốn tiền.
- Tạo **CloudWatch alarm** cho `request_refused` và `route_fallback`.
- Rà soát **SnapStart ở mức thư viện**: OpenSAML và Santuario có tạo dữ liệu ngẫu nhiên lúc khởi tạo không. Code của chúng tôi chỉ tạo dữ liệu ngẫu nhiên bên trong request.
- Lập kế hoạch **xoay chứng chỉ**, và triển khai lên PROD khi Portal đã có domain chính thức.

---

*Tóm lại: khi một dịch vụ managed thiếu đúng một tính năng, thường không cần thay cả nền tảng. Một service nhỏ, không trạng thái, ủy quyền mọi việc nhạy cảm cho KMS, Cognito và DynamoDB, có thể lấp chỗ trống đó mà vẫn giữ được bề mặt tấn công rất nhỏ.*
