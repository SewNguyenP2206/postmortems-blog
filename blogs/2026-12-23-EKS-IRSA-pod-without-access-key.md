---
title: "IRSA trên EKS: cho pod gọi AWS mà không cần access key"
date: "2026-12-23"
section: "architecture"
category: "AWS Architecture"
tags: ["aws", "eks", "irsa", "iam", "oidc", "fargate"]
author: "Phú Nguyễn"
summary: "Pod trên EKS lấy quyền AWS ở đâu? Bài này giải thích IRSA, vì sao chọn nó thay cho access key, role của node hay EKS Pod Identity trên cluster chạy toàn Fargate, cấu hình 7 bước cho user-service và những lỗi đã gặp khi chuyển đổi."
---

Bài trước về [OIDC cho GitHub Actions](blog-post.html?slug=2026-12-23-GitHub-Actions-OIDC-AWS) đã giải quyết câu hỏi "pipeline lấy quyền AWS ở đâu". Bài này trả lời câu hỏi tương tự cho **ứng dụng chạy trong Kubernetes**: pod lấy quyền AWS ở đâu?

Câu trả lời của chúng tôi là **IRSA** (IAM Roles for Service Accounts). Bài viết giải thích IRSA là gì, vì sao chọn nó, cách cấu hình từng bước, và những lỗi đã gặp khi chuyển service đầu tiên sang IRSA.

## 1. Bối cảnh

Hệ thống backend chạy trên Amazon EKS, mỗi service một Deployment. Nhiều service cần gọi API của AWS. Ví dụ, `user-service` dùng các API quản trị của Amazon Cognito để tạo user, xoá user, khoá và mở khoá tài khoản, gỡ MFA.

Đây là nhóm quyền rất nhạy cảm: ai có nó thì tạo hoặc xoá được bất kỳ user nào trong user pool.

### Cách cũ: access key trong cấu hình

Trước đây cách làm phổ biến là:

1. Tạo một IAM user, sinh access key.
2. Lưu key vào AWS Secrets Manager.
3. External Secrets đồng bộ key thành Kubernetes Secret.
4. Pod đọc key qua biến môi trường, ví dụ `admin.access-key` và `admin.secret-key`.

Cách này chạy được, nhưng có nhiều vấn đề:

- **Key sống lâu.** Lộ ra (qua log, qua `kubectl describe`, qua ai đó có quyền đọc Secret) là dùng được ở bất cứ đâu, cho tới khi có người phát hiện và thu hồi.
- **Phải xoay vòng.** Không xoay thì key cứ già dần. Xoay thì phải cập nhật Secrets Manager, đợi đồng bộ, rồi restart pod, và dễ quên một chỗ.
- **Khó truy vết.** Nhiều service dùng chung một IAM user thì CloudTrail chỉ thấy "IAM user X gọi API", không biết service nào gọi.
- **Dễ cấp thừa quyền.** Một user dùng cho nhiều việc thì policy cứ phình ra dần.

### Vì sao không dùng role của node?

Trên EKS chạy node EC2, pod có thể "mượn" IAM role của máy (instance profile). Nhưng như vậy **mọi pod trên node đều có cùng quyền đó**. Pod frontend cũng xoá được user Cognito, chỉ vì nó chạy chung máy với `user-service`.

Cluster của chúng tôi còn chạy **toàn bộ bằng Fargate**, nên không có node EC2 nào. Fargate có một *pod execution role*, nhưng role đó chỉ để Fargate kéo image từ ECR và đẩy log. Code trong container không dùng được nó.

Vậy cần một cách cấp quyền AWS **cho từng pod**, không dùng key, và chạy được trên Fargate. Đó là IRSA.

## 2. IRSA là gì?

**IRSA (IAM Roles for Service Accounts)** là cơ chế của EKS cho phép gắn một IAM role vào một **ServiceAccount** của Kubernetes. Pod nào chạy dưới ServiceAccount đó sẽ tự nhận credential AWS tạm thời của role, không cần access key.

Cơ chế này dựa trên **OIDC**, giống hệt cách GitHub Actions vào AWS trong bài trước:

- Mỗi cluster EKS có một **OIDC issuer** riêng, tức một địa chỉ phát hành token, dạng `https://oidc.eks.<region>.amazonaws.com/id/<ID>`.
- Kubernetes phát cho pod một **token ServiceAccount** có chữ ký của issuer này. Token ghi rõ pod chạy dưới ServiceAccount nào, trong namespace nào.
- AWS IAM được cấu hình để **tin** issuer đó. Khi pod đưa token ra, AWS kiểm chữ ký, so với điều kiện trong trust policy của role, khớp thì đổi lấy credential tạm.

### Các thành phần

| Thành phần | Nằm ở đâu | Vai trò |
|---|---|---|
| OIDC issuer | EKS (có sẵn khi tạo cluster) | Ký token cho ServiceAccount |
| IAM OIDC provider | IAM, mỗi cluster tạo một lần | Cho AWS biết "tin token do issuer này ký" |
| IAM role + trust policy | IAM | Chỉ cho đúng `namespace/serviceaccount` assume role |
| Permission policy | IAM, gắn vào role | Quyền thực tế: gọi API nào, trên tài nguyên nào |
| ServiceAccount + annotation | Kubernetes | Chỉ ra ServiceAccount này dùng role nào |
| Pod Identity Webhook | EKS (có sẵn) | Tự chèn token và biến môi trường vào pod |
| AWS SDK | Trong ứng dụng | Đọc token, gọi STS, tự làm mới credential |

### Luồng chạy

```
                         (1) Pod tạo ra dưới ServiceAccount "user-app"
                                         │
                    Pod Identity Webhook chèn vào pod:
                      AWS_ROLE_ARN, AWS_WEB_IDENTITY_TOKEN_FILE,
                      và một token ServiceAccount (có hạn, tự làm mới)
                                         │
 Ứng dụng (AWS SDK) ──(2) AssumeRoleWithWebIdentity + token──▶ AWS STS
                                                                 │ kiểm chữ ký với OIDC provider
                                                                 │ so sub/aud với trust policy
                    ◀──(3) credential tạm (mặc định 1 giờ) ───────┘
                                         │
 Ứng dụng ──(4) gọi Cognito bằng credential tạm──▶ Amazon Cognito
```

Đội phát triển gần như không phải sửa code: AWS SDK tự nhận ra biến `AWS_WEB_IDENTITY_TOKEN_FILE` và tự làm mọi bước trên, kể cả làm mới credential trước khi hết hạn.

## 3. Vì sao chọn IRSA

### 3.1. Không còn key dài hạn

Không còn access key nào trong Secrets Manager, Kubernetes Secret hay file cấu hình. Token ServiceAccount và credential STS đều có hạn ngắn và tự làm mới. Không có gì phải xoay vòng.

Với nhóm quyền nhạy cảm như quản trị user Cognito, đây là lý do quan trọng nhất.

### 3.2. Quyền đúng cho từng service

Trust policy khóa chặt vào một chủ thể duy nhất:

```
system:serviceaccount:<namespace>:<serviceaccount>
```

Chỉ pod chạy dưới ServiceAccount `user-app` trong đúng namespace mới vào được role của `user-service`. Service khác trong cùng cluster, cùng namespace nhưng khác ServiceAccount, đều bị từ chối.

Mỗi service một role, mỗi role chỉ có đúng quyền nó cần, trên đúng tài nguyên.

### 3.3. Chạy được trên Fargate

AWS có một cơ chế mới hơn tên **EKS Pod Identity**, cấu hình gọn hơn IRSA. Nhưng Pod Identity cần một agent chạy dạng DaemonSet trên node, nên **không hỗ trợ Fargate**.

Cluster của chúng tôi chạy toàn Fargate, nên IRSA là lựa chọn đúng. Nếu sau này chuyển sang node EC2, có thể cân nhắc lại.

### 3.4. Truy vết rõ ràng

Mỗi lần pod assume role, CloudTrail ghi một sự kiện `AssumeRoleWithWebIdentity`. Sự kiện đó kèm ServiceAccount gửi yêu cầu, rồi các lệnh gọi Cognito sau đó gắn với đúng session của role. Khi có sự cố ("ai đã xoá user này?"), câu trả lời là "role của `user-service`", không phải "IAM user dùng chung".

### 3.5. Cùng một cách nghĩ với CI/CD

GitHub Actions vào AWS bằng OIDC, pod vào AWS bằng OIDC. Team chỉ cần học một mô hình: **ai phát token, AWS tin ai, trust policy khóa chủ thể nào**. Đọc trust policy của pipeline hay của pod đều theo cùng một cách.

### 3.6. Có sẵn, không mất thêm tiền

IRSA là tính năng có sẵn của EKS và IAM. Không phải cài thêm gì vào cluster, không tốn phí.

## 4. Cấu hình từng bước

Ví dụ dưới đây là cấu hình của `user-service`. Account ID, ID của OIDC và user pool được thay bằng giá trị mẫu.

### Bước 1. Lấy OIDC issuer của cluster

```bash
aws eks describe-cluster --name <CLUSTER> \
  --query 'cluster.identity.oidc.issuer' --output text
# https://oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>
```

### Bước 2. Đăng ký OIDC provider trong IAM (mỗi cluster một lần)

Kiểm tra xem đã có chưa:

```bash
aws iam list-open-id-connect-providers | grep <OIDC_ID>
```

Chưa có thì tạo:

- Bằng Console: **IAM → Identity providers → Add provider → OpenID Connect**. Provider URL là issuer ở bước 1, Audience là `sts.amazonaws.com`.
- Hoặc bằng lệnh `eksctl utils associate-iam-oidc-provider --cluster <CLUSTER> --approve`.

### Bước 3. Tạo IAM role với trust policy khóa đúng ServiceAccount

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>:sub": "system:serviceaccount:<NAMESPACE>:user-app",
        "oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>:aud": "sts.amazonaws.com"
      }
    }
  }]
}
```

> Trình tạo role trên Console (**Web identity**) chỉ thêm điều kiện `aud`. Tạo xong phải vào **Trust relationships → Edit trust policy** để thêm dòng `sub`. Thiếu dòng này thì **mọi ServiceAccount trong cluster** đều assume được role.

### Bước 4. Gắn quyền tối thiểu

Chỉ cho đúng các API service cần, trên đúng user pool:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "cognito-idp:AdminCreateUser",
      "cognito-idp:AdminDeleteUser",
      "cognito-idp:AdminGetUser",
      "cognito-idp:AdminDisableUser",
      "cognito-idp:AdminEnableUser",
      "cognito-idp:AdminUpdateUserAttributes",
      "cognito-idp:AdminDeleteUserAttributes",
      "cognito-idp:AdminDeleteSoftwareToken",
      "cognito-idp:AdminGetUserAuthFactors"
    ],
    "Resource": [
      "arn:aws:cognito-idp:<REGION>:<ACCOUNT_ID>:userpool/<POOL_ID_1>",
      "arn:aws:cognito-idp:<REGION>:<ACCOUNT_ID>:userpool/<POOL_ID_2>"
    ]
  }]
}
```

Danh sách action nên lấy từ code thật của service (grep các lệnh gọi SDK), không đoán. Thiếu action thì lỗi `AccessDenied` chỉ lộ ra khi người dùng bấm đúng chức năng đó.

### Bước 5. Gắn role vào ServiceAccount (Helm values)

```yaml
serviceAccount:
  create: true
  name: user-app
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>
```

Deployment dùng `serviceAccountName: user-app`. Template Helm sinh ra từ `helm create` đã có sẵn phần này.

### Bước 6. Bỏ access key khỏi cấu hình ứng dụng

Để trống `access-key` và `secret-key` (hoặc xoá hẳn) để ứng dụng dùng **default credential chain** của AWS SDK. Nếu còn key tĩnh, nhiều thư viện sẽ ưu tiên key tĩnh và bỏ qua IRSA.

### Bước 7. Restart pod và kiểm tra

Webhook chỉ chèn biến môi trường **lúc pod được tạo**. Pod đang chạy sẽ không tự nhận annotation mới.

```bash
kubectl rollout restart deployment/user-app -n <NAMESPACE>

# Pod mới phải có đủ các biến này
kubectl exec -n <NAMESPACE> deploy/user-app -- env | grep ^AWS_
# AWS_ROLE_ARN=...
# AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/eks.amazonaws.com/serviceaccount/token
# AWS_STS_REGIONAL_ENDPOINTS=regional
# AWS_REGION=...
```

Cuối cùng, thử đúng chức năng nghiệp vụ (tạo user, khoá user...), rồi kiểm tra CloudTrail thấy các lệnh gọi Cognito đi bằng role mới.

## 5. Những lỗi đã gặp và cách tránh

**Thêm annotation nhưng pod vẫn dùng cách cũ.** Lý do: chưa restart pod. Kiểm tra bằng `env | grep AWS_`. Không thấy `AWS_ROLE_ARN` nghĩa là pod được tạo trước khi có annotation.

**Java SDK v2 không nhận IRSA.** Credential provider dùng token web identity nằm trong module `sts`. Thiếu dependency `software.amazon.awssdk:sts`, SDK lặng lẽ bỏ qua bước này và báo không tìm thấy credential. Với SDK v1 thì cần `aws-java-sdk-sts`.

**Key tĩnh vẫn còn trong cấu hình nên được ưu tiên.** Nếu code tạo client bằng `StaticCredentialsProvider` khi có key, thì IRSA không bao giờ được dùng. Phải để trống key, và code phải chuyển sang default chain khi key trống.

**Mỗi môi trường một namespace, nên mỗi môi trường một trust policy.** Dev, staging và production nằm ở namespace khác nhau. `sub` chứa cả namespace, nên copy role hay values file từ môi trường này sang môi trường khác mà không sửa `sub` sẽ gặp lỗi `Not authorized to perform sts:AssumeRoleWithWebIdentity`.

**Bật IRSA thì pod chỉ còn quyền của role IRSA.** Nếu service trước đây gọi thêm dịch vụ khác (S3, SES...) bằng key cũ hoặc role của node, thì sau khi chuyển, các lệnh gọi đó bị `AccessDenied`. Trước khi chuyển, liệt kê **mọi** dịch vụ AWS mà service gọi, rồi đưa hết vào policy của role, hoặc chuyển từng phần có kế hoạch.

**Tạo lại cluster thì OIDC issuer đổi.** Mọi trust policy trỏ vào issuer cũ sẽ hỏng. Khi dựng lại cluster, nhớ tạo OIDC provider mới và cập nhật trust policy.

**Dùng `StringEquals`, đừng dùng wildcard.** `StringLike` với `system:serviceaccount:*:*` là mở cửa cho cả cluster.

## 6. Hiện trạng và bước tiếp theo

Trên cluster production hiện có ba ServiceAccount dùng IRSA:

- **AWS Load Balancer Controller**: tạo và cập nhật ALB.
- **External Secrets**: đọc Secrets Manager để sinh Kubernetes Secret.
- **user-service**: quản trị user Cognito. Đây là service ứng dụng đầu tiên chuyển từ access key sang IRSA.

Một số service vẫn còn dùng access key cho S3 và Lambda. Kế hoạch là chuyển dần từng service theo đúng các bước trên: mỗi service một role, mỗi role chỉ đủ quyền, rồi thu hồi IAM user cũ khi không còn ai dùng.

## 7. Tóm lại

- **IRSA** là cách gắn IAM role vào ServiceAccount để pod nhận credential AWS tạm, dựa trên OIDC.
- **Lý do chọn IRSA:**
  - bỏ được access key dài hạn
  - quyền khóa đúng từng service
  - chạy được trên Fargate, nơi EKS Pod Identity chưa hỗ trợ
  - dễ truy vết
  - không tốn thêm chi phí
- **Cấu hình gồm 7 bước:**
  1. lấy OIDC issuer
  2. đăng ký OIDC provider
  3. tạo role với trust `sub` + `aud`
  4. gắn quyền tối thiểu
  5. annotate ServiceAccount
  6. bỏ key tĩnh
  7. restart pod và kiểm tra
- **Hay sai ở:** quên restart pod, thiếu module `sts`, key tĩnh còn sót, `sub` sai namespace, quên các dịch vụ AWS khác mà service đang gọi.
