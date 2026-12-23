---
title: "Bỏ access key khỏi CI/CD: vì sao chúng tôi chọn OIDC khi chuyển pipeline sang GitHub Actions"
date: "2026-12-23"
section: "architecture"
category: "AWS Architecture"
tags: ["aws", "github-actions", "oidc", "iam", "cicd"]
author: "Phú Nguyễn"
summary: "Chuyển CI/CD từ GitLab tự host sang GitHub Actions, câu hỏi khó nhất là job lấy quyền gọi AWS từ đâu. Bài này so sánh access key, runner tự host và OIDC, giải thích vì sao chọn OIDC, cách cấu hình trust policy theo environment và những lỗi đã gặp."
---

Khi chuyển CI/CD từ GitLab sang GitHub Actions, phần khó nhất không phải viết lại YAML. Khó nhất là trả lời câu hỏi: **job trên GitHub lấy quyền gọi AWS từ đâu?** Bài này kể lại bối cảnh, các phương án đã cân nhắc, lý do chọn OpenID Connect (OIDC), và những lỗi đã gặp khi làm.

## 1. Bối cảnh

### Trước đây: runner nằm trong AWS

Pipeline cũ chạy trên GitLab tự host. Runner là các máy EC2 nằm ngay trong account AWS. Mỗi môi trường có runner riêng: một runner cho dev và staging, một runner cho production.

Job không cầm access key nào. Nó dùng luôn IAM role gắn với máy runner (instance profile). Cách này không có key để lộ, nhưng có hai điểm yếu:

- Quyền gắn với **máy**, không gắn với **job**. Job nào chạy trên máy đó cũng có toàn bộ quyền của role, dù là job build frontend hay job deploy backend.
- Phải tự vận hành runner: vá hệ điều hành, theo dõi dung lượng, trả tiền cả lúc máy nằm không.

### Bây giờ: runner nằm ngoài AWS

Trên GitHub, chúng tôi dùng runner do GitHub cung cấp (`ubuntu-latest`). Runner này là máy ảo tạm của GitHub, không nằm trong AWS, nên **không có instance profile**. Cách cũ không dùng được nữa.

Trong khi đó, pipeline vẫn phải làm đủ việc với AWS:

- build image và đẩy lên ECR
- deploy lên EKS bằng Helm
- đẩy frontend lên S3 và làm mới cache CloudFront
- cập nhật code Lambda
- đọc và ghi cấu hình trong Secrets Manager

Hạ tầng chia hai account: **preprod** (dev và staging, region `us-west-2`) và **production** (region `ap-northeast-1`).

## 2. Ba phương án

| Phương án | Ưu điểm | Nhược điểm |
|---|---|---|
| **IAM user + access key** lưu trong GitHub Secrets | Làm 5 phút là chạy | Key sống lâu. Lộ một lần là ai cũng dùng được, từ bất cứ đâu, cho tới khi có người phát hiện và thu hồi. Phải tự xoay vòng key. |
| **Runner tự host trên EC2** (giữ cách cũ) | Không cần key | Lại phải vận hành máy runner. Quyền vẫn gắn với máy, không gắn với job. |
| **OIDC** | Không có key. Credential tạm, cấp riêng cho từng job. | Phải thiết lập provider và trust policy một lần. Phải hiểu claim `sub`. |

Chúng tôi chọn OIDC. Lý do chi tiết ở mục 4. Trước hết, xem cơ chế chạy thế nào.

## 3. OIDC chạy thế nào

```
Job GitHub ──(1) xin token──▶ GitHub OIDC
    │                              │
    │◀────(2) JWT có chữ ký ───────┘
    │
    └──(3) AssumeRoleWithWebIdentity + JWT──▶ AWS STS
                                               │ kiểm chữ ký
                                               │ so điều kiện trust policy
    ◀──(4) credential tạm (mặc định 1 giờ) ────┘
```

1. Job xin GitHub một token dạng JWT. Job phải được cấp quyền `id-token: write` mới xin được.
2. Token có chữ ký của GitHub và mang các thông tin (claim) về chính lần chạy đó. Quan trọng nhất là:
   - `aud`: token dùng cho ai, ở đây là `sts.amazonaws.com`.
   - `sub`: ai đang chạy. Nếu job khai báo environment, `sub` có dạng `repo:<org>/<repo>:environment:<tên environment>`.
3. Job gửi token cho AWS STS để xin vào một IAM role.
4. AWS kiểm chữ ký với OIDC provider đã đăng ký trong account, rồi so `aud` và `sub` với trust policy của role. Khớp thì trả về credential tạm, mặc định sống 1 giờ. Không khớp thì từ chối.

Không có bước nào lưu secret lâu dài. Token chỉ dùng được vài phút, credential tự hết hạn.

Nếu bạn từng làm IRSA trên EKS (cho pod dùng IAM role) thì đây là cùng một cơ chế: một bên phát token OIDC, AWS tin bên đó, trust policy khóa đúng chủ thể. Cụm EKS của chúng tôi đã dùng IRSA cho service, nên team quen sẵn cách đọc trust policy kiểu này.

## 4. Vì sao chọn OIDC

### 4.1. Không còn secret dài hạn để lộ

Thứ duy nhất lưu trong GitHub là ARN của role. ARN không phải mật khẩu: biết ARN mà không có token hợp lệ từ đúng repo và đúng environment thì cũng không vào được role.

Không còn key để xoay vòng, không còn cảnh lục lại "key này ai tạo, còn ai dùng".

### 4.2. Quyền gắn với "ai đang chạy", không gắn với "máy nào"

Trust policy chỉ tin đúng một repo: **repo `infrastructure`**. Các repo chứa code ứng dụng (backend, frontend, authentication) **không assume được role AWS nào**.

Vậy repo code deploy bằng cách nào? Khi merge vào `develop2` hoặc `staging`, repo code chỉ gửi một sự kiện `repository_dispatch` sang repo `infrastructure` thông qua một GitHub App. Repo `infrastructure` mới là nơi build và deploy.

Hệ quả: một developer sửa workflow trong repo backend cũng không thể tự lấy credential AWS. Muốn chạm vào AWS thì phải sửa repo `infrastructure`, nơi ít người có quyền ghi hơn.

### 4.3. Cổng duyệt production trở thành cổng credential

Trên GitHub có hai environment là `preprod` và `production`. Environment `production` bật hai lớp:

- **Required reviewers**: phải có người duyệt thì job mới chạy.
- **Branch policy**: chỉ một số branch hoặc tag được deploy vào environment này.

Role production trên AWS chỉ tin token có `sub = repo:<org>/infrastructure:environment:production`. Muốn có token như vậy, job phải được duyệt để vào environment `production`.

Chưa ai duyệt thì job chưa chạy, chưa có token, nên không có credential. Việc duyệt deploy production không còn là quy trình trên giấy, mà được AWS thực thi bằng kỹ thuật.

### 4.4. Tách môi trường bằng account và role

Mỗi account có role riêng:

- role preprod nằm trong account preprod và chỉ tin `environment:preprod`
- role production nằm trong account production và chỉ tin `environment:production`

Một job dev chạy hỏng, hoặc bị ai đó chỉnh sửa, cũng không chạm được vào production.

### 4.5. Không phải vận hành runner

Runner do GitHub quản lý: mỗi job một máy sạch, chạy xong là xóa. Không còn EC2 runner để vá lỗi, theo dõi hay trả tiền lúc nằm không.

### 4.6. Dễ truy vết

Mỗi lần job xin role, CloudTrail ghi một sự kiện `AssumeRoleWithWebIdentity` kèm thông tin của token. Nhìn vào là biết lần gọi AWS đó đến từ repo nào, environment nào. Với cách dùng chung access key, mọi lần gọi trông như nhau.

## 5. Cấu hình thực tế

### Phía AWS (làm một lần cho mỗi account)

**Bước 1. Đăng ký GitHub làm OIDC provider.** Vào IAM → Identity providers → Add provider → OpenID Connect:

- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

**Bước 2. Tạo role với trust policy khóa chặt `aud` và `sub`.** Ví dụ cho preprod:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:<ORG>/infrastructure:environment:preprod"
      }
    }
  }]
}
```

Role production làm tương tự trong account production, chỉ đổi `sub` thành `...:environment:production`.

> Đừng dùng wildcard rộng kiểu `repo:<ORG>/*` hay `repo:*`. Viết như vậy là cho mọi repo, mọi branch được vào role.

**Bước 3. Gắn quyền tối thiểu theo việc pipeline làm:**

| Việc | Quyền chính |
|---|---|
| Push image | `ecr:GetAuthorizationToken` và các quyền upload layer, `ecr:PutImage` trên đúng repository |
| Deploy EKS | `eks:DescribeCluster`, cộng thêm access entry trong cluster (xem lưu ý bên dưới) |
| Frontend | `s3:ListBucket`, `s3:PutObject`, `s3:DeleteObject` trên đúng bucket; `cloudfront:CreateInvalidation` |
| Lambda | `lambda:GetFunctionConfiguration`, `lambda:UpdateFunctionCode` trên đúng function |
| Cấu hình | `secretsmanager:GetSecretValue`, và `PutSecretValue` khi pipeline cần ghi, trên đúng secret |

> **Lưu ý về EKS:** IAM role chỉ cho phép gọi API của AWS. Muốn chạy `helm upgrade` trong cluster, role còn phải được map vào cluster qua access entry (hoặc `aws-auth` ở cụm đời cũ) và có quyền RBAC trên namespace cần deploy.

### Phía GitHub

- Tạo environment `preprod` và `production`. Bật required reviewers và branch policy cho `production`.
- Trong mỗi environment, tạo secret `AWS_ROLE_ARN` trỏ tới role tương ứng.
- Trong workflow:

```yaml
permissions:
  contents: read
  id-token: write          # bắt buộc để xin token OIDC

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment == 'production' && 'production' || 'preprod' }}
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ inputs.environment == 'production' && 'ap-northeast-1' || 'us-west-2' }}
```

Nhờ dòng `environment:` mà cùng một workflow tự chọn đúng role, đúng account và đúng region. Không cần thêm bước `if` nào.

## 6. Những lỗi đã gặp

**`Could not load credentials from any providers`, lỗi xuất hiện ngay trong 1 giây.** Thông báo này dễ làm người đọc nghĩ OIDC hỏng. Thực ra `role-to-assume` đang **rỗng**: secret `AWS_ROLE_ARN` nằm trong environment, nhưng repo lúc đó chưa tạo environment nào. Khi không có role, action không thử OIDC mà đi tìm access key, không thấy nên báo lỗi.

**Đọc lỗi để biết hỏng ở đâu:**

- `Not authorized to perform sts:AssumeRoleWithWebIdentity`: token đã tới AWS nhưng `sub` hoặc `aud` không khớp trust policy.
- `No OpenIDConnect provider found`: account chưa đăng ký provider GitHub.

**Chuyển repo thì `sub` đổi theo.** Chúng tôi thử nghiệm trên một repo cá nhân trước, sau đó chuyển sang repo của organization. `sub` chứa cả tên owner và tên repo, nên trust policy phải sửa theo. Giá trị này phân biệt hoa thường: `Infrastructure` khác `infrastructure`.

**Job không khai báo `environment:` thì `sub` có dạng khác.** Lúc đó `sub` sẽ là `repo:<org>/<repo>:ref:refs/heads/<branch>`, không khớp trust policy viết theo environment. Mọi job cần gọi AWS đều phải khai báo environment.

**Reusable workflow không tự nâng quyền được.** Chúng tôi có một workflow điều phối (`dispatch-router`) nhận sự kiện từ repo code rồi gọi workflow con qua `workflow_call`. Workflow con khai báo `id-token: write` là chưa đủ: workflow cha cũng phải khai báo, vì workflow con không được có quyền cao hơn workflow gọi nó.

**Credential mặc định sống 1 giờ.** Job build và deploy dài hơn mức này sẽ lỗi giữa chừng. Khi đó tăng `role-duration-seconds`, và tăng cả max session duration của role.

**Runner của GitHub nằm ngoài VPC.** Điểm này không phải do OIDC, mà do dùng runner của GitHub, nhưng nên biết sớm. API server của EKS và mọi endpoint mà job phải gọi tới đều phải truy cập được từ internet. Nếu không, bạn cần runner tự host đặt trong mạng nội bộ.

## 7. Tóm lại

Ban đầu OIDC tốn thời gian thiết lập hơn access key một chút: đăng ký một provider, viết trust policy, tạo hai environment. Đổi lại:

- không còn key dài hạn nào để lộ hay xoay vòng
- chỉ repo `infrastructure` chạm được vào AWS; repo code chỉ gửi yêu cầu deploy
- deploy production phải có người duyệt, và AWS thực thi việc đó bằng kỹ thuật
- preprod và production tách hẳn nhau ở cả account lẫn role
- không còn máy runner phải nuôi

Nếu team bạn đang lưu `AWS_ACCESS_KEY_ID` trong secrets của CI, chuyển sang OIDC là một trong những việc bảo mật có lợi nhất so với công bỏ ra.
