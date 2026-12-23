---
title: "Lambda SnapStart, version và alias: vì sao một con trỏ tên live đáng giá hơn bạn nghĩ"
date: "2026-12-23"
section: "architecture"
category: "AWS Architecture"
tags: ["aws", "lambda", "snapstart", "java", "deployment"]
author: "Phú Nguyễn"
summary: "SnapStart cắt cold start của Lambda Java, nhưng chỉ chạy trên version đã publish. Muốn dùng nó, chúng tôi phải chuyển sang mô hình version + alias, và nhận ra các Lambda Node.js còn lại đang gọi thẳng $LATEST: không rollback được, không biết đang chạy bản nào. Bài này kể cả hai chuyện và kế hoạch trả món nợ đó."
---

Trong [bài về SAML bridge](blog-post.html?slug=2026-12-04-Cognito-SAML-bridge-HubSpot), có một đoạn ngắn về **Lambda SnapStart** và alias `live`. Đoạn đó nhắc lướt qua một món nợ kỹ thuật: các Lambda Node.js khác trong hệ thống vẫn đang gọi thẳng `$LATEST`.

Bài này đào sâu hơn vào hai chuyện:

- SnapStart giải quyết vấn đề gì, và cái giá phải trả là bắt buộc dùng version.
- Vì sao version + alias đáng dùng **kể cả khi không cần SnapStart**, và kế hoạch chuyển các Lambda còn lại khỏi `$LATEST`.

## 1. Vấn đề: cold start của Java trên một luồng đồng bộ

Bridge SAML viết bằng Java 17, dùng OpenSAML và Nimbus JOSE. Lúc khởi động, JVM phải nạp class, OpenSAML phải khởi tạo thư viện XML và bộ ký số. Một lần cold start mất **vài giây**.

Bình thường vài giây cold start không đáng lo. Nhưng ở đây có hai điều làm nó thành vấn đề:

- **Luồng SAML là luồng đồng bộ.** Người dùng bấm vào trang FAQ, trình duyệt chuyển qua bridge, và người dùng ngồi nhìn màn hình trắng chờ.
- **Trang FAQ ít người dùng.** Lambda giữ môi trường "ấm" một thời gian rồi thu hồi. Lưu lượng thấp nghĩa là gần như lượt đăng nhập nào cũng gặp cold start.

Có ba cách xử lý:

| Cách | Cách hoạt động | Đánh giá |
|---|---|---|
| Ping định kỳ để giữ ấm | EventBridge gọi function vài phút một lần | Chỉ giữ ấm được một môi trường. Hai người dùng cùng lúc thì người thứ hai vẫn chờ. Là mẹo, không phải giải pháp |
| **Provisioned Concurrency** | Lambda giữ sẵn N môi trường đã khởi tạo | Chạy tốt, nhưng trả tiền 24/7 cho một endpoint ít khi được gọi |
| **SnapStart** ✅ | Khởi tạo một lần lúc publish, chụp snapshot, các lần sau khôi phục từ snapshot | Với Java không tốn thêm phí |

## 2. SnapStart hoạt động thế nào

Một lần cold start bình thường gồm ba pha: tạo môi trường, chạy **INIT** (khởi động runtime và chạy code ngoài handler), rồi mới gọi handler.

SnapStart dời pha INIT lên **lúc publish version**:

```
Publish version
   └─ Lambda chạy INIT một lần
   └─ chụp snapshot bộ nhớ + đĩa (Firecracker microVM)
   └─ mã hoá và cache snapshot

Lần gọi đầu tiên trên một môi trường mới
   └─ khôi phục từ snapshot (RESTORE) thay vì chạy lại INIT
   └─ gọi handler
```

Trong log, dòng `REPORT` của một lần khôi phục có `Restore Duration` thay cho `Init Duration`. Đó là cách nhanh nhất để biết SnapStart có thật sự chạy không.

### Cái giá: chỉ áp dụng cho version đã publish

Snapshot được chụp lúc publish, nên SnapStart **chỉ có tác dụng với version đã publish** (`:1`, `:2`…) và alias trỏ tới các version đó. Gọi `$LATEST` thì vẫn cold start như cũ, dù function đã bật SnapStart.

Hệ quả là mọi thứ gọi tới function (API Gateway, trigger, code khác) đều phải gọi **qua version hoặc alias**, không được gọi tên function trần.

### Những điều cần biết trước khi bật

- **Runtime hỗ trợ:** Java (miễn phí), và gần đây có Python, .NET (tính thêm phí cache và restore). **Node.js không hỗ trợ.**
- **Không dùng chung được với Provisioned Concurrency.** Phải chọn một trong hai.
- **Dữ liệu ngẫu nhiên tạo lúc INIT bị nhân bản.** Mọi môi trường khôi phục từ cùng một snapshot đều có chung bộ nhớ. Nếu code tạo một giá trị ngẫu nhiên (seed, ID, khoá tạm) lúc INIT, mọi môi trường sẽ có **cùng giá trị đó**. Với một service làm việc bảo mật như bridge SAML, đây là điểm phải kiểm tra kỹ. Code của chúng tôi chỉ sinh dữ liệu ngẫu nhiên bên trong request. Việc rà soát thư viện (OpenSAML, Santuario) vẫn đang nằm trong danh sách việc cần làm.
- **Kết nối mạng mở lúc INIT có thể đã chết khi khôi phục.** Snapshot có thể được dùng sau đó nhiều giờ. Client nên tự kết nối lại, hoặc mở kết nối trong handler.
- **Lỗi lúc INIT làm publish thất bại.** Đây lại là điểm tốt, xem mục 5.

## 3. Version và alias: ba khái niệm hay bị nhầm

| Khái niệm | Là gì | Có đổi được không |
|---|---|---|
| `$LATEST` | Bản nháp đang sửa: code và cấu hình mới nhất | Có, mỗi lần `update-function-code` hay sửa env |
| Version (`:1`, `:2`…) | Một bản chụp **bất biến** của code **và cấu hình**, kể cả biến môi trường | Không. Muốn đổi thì publish version mới |
| Alias (`:live`) | Một **con trỏ có tên**, trỏ tới một version | Có, trỏ sang version khác bất cứ lúc nào |

Hai điểm hay làm người mới bất ngờ:

- **Biến môi trường thuộc về version.** Sửa env trên `$LATEST` không ảnh hưởng gì tới version đã publish.
- **Alias có ARN riêng** (`arn:aws:lambda:…:function:bridge:live`), và quyền gọi function cấp cho tên trần không tự áp dụng cho alias.

Quy trình deploy của bridge vì thế thành:

```
sửa $LATEST (code / env)
  → publish version mới (chờ snapshot, khoảng 2–3 phút)
  → chuyển alias "live" sang version mới
```

API Gateway luôn gọi `…:live`. Rollback là trỏ alias về version cũ, một lệnh, có hiệu lực ngay, không cần build lại gì.

## 4. Version + alias đáng dùng kể cả khi không có SnapStart

Ban đầu chúng tôi dùng alias chỉ vì SnapStart bắt buộc. Dùng một thời gian mới thấy lợi ích thật nằm ở chỗ khác:

- **Rollback trong vài giây.** Bản mới lỗi thì `update-alias` về version trước. Với `$LATEST`, rollback nghĩa là tìm lại artifact cũ, build lại hoặc upload lại, và hy vọng cấu hình cũ vẫn khớp.
- **Biết chính xác đang chạy gì.** "Production đang chạy version 7" là một câu trả lời kiểm chứng được. "Production đang chạy `$LATEST`" nghĩa là "chạy thứ mà người deploy gần nhất đã upload".
- **Code và cấu hình đi cùng nhau.** Version đóng băng cả hai. Không còn chuyện ai đó sửa một biến môi trường trên Console và production đổi hành vi ngay lập tức, không qua review.
- **Mở đường cho canary.** Alias có thể chia lưu lượng giữa hai version, ví dụ 90% version cũ và 10% version mới. CodeDeploy cũng dùng chính cơ chế này để deploy Lambda theo kiểu canary hoặc linear.
- **Log nói rõ version.** Tên log stream có dạng `2026/12/04/[7]abc…`. Nhìn là biết request chạy trên version nào.

## 5. Bài học khi chạy thật

**Sửa env trên `$LATEST` mà không thấy gì thay đổi.** Chúng tôi đổi `IDP_ENTITY_ID`, gọi thử, và vẫn thấy giá trị cũ. Lý do: API đang gọi alias `live`, trỏ tới một version cũ, và version thì bất biến. Mỗi lần sửa phải publish rồi chuyển alias.

**Integration của API không trỏ vào alias.** Trên một môi trường, integration của API Gateway trỏ vào tên function trần, tức là `$LATEST`. Mọi thứ vẫn trả 200 nên không ai để ý, nhưng SnapStart không chạy và cũng không rollback được. Cách phát hiện nhanh nhất là xem tên log stream: `[1]…` là đúng, `[$LATEST]…` là sai. Cách thứ hai là tìm `Restore Duration` trong dòng `REPORT`.

**Lỗi lúc INIT làm publish thất bại, và đó là điều tốt.** Một URL giữ chỗ trong env làm code khởi tạo lỗi, và lệnh publish không qua được. Với `$LATEST`, lỗi này chỉ lộ ra khi có người dùng thật gọi tới. Với SnapStart, nó lộ ra ngay lúc deploy, trước khi alias được chuyển.

## 6. Món nợ: các Lambda đang gọi thẳng `$LATEST`

Các Lambda Node.js trong hệ thống đăng nhập (`sign-in`, `token-exchange`, các trigger của Cognito…) khởi động nhanh nên không cần SnapStart. Vì không cần, chúng cũng chưa bao giờ được chuyển sang version + alias: API Gateway và Cognito đều gọi thẳng `$LATEST`.

Hệ quả là chúng thiếu đúng những thứ ở mục 4:

- Không rollback nhanh được. Bản lỗi thì phải deploy lại bản cũ.
- Sửa env trên Console là production đổi ngay, không có dấu vết version nào.
- Không trả lời được câu "production đang chạy code nào".

Đây là những function nằm trên đường đăng nhập của mọi người dùng. Đáng ra chúng phải là những function được bảo vệ kỹ nhất.

### Kế hoạch trả nợ

Version + alias không cần SnapStart, và publish một version Node.js gần như tức thì. Kế hoạch cho mỗi function:

**Bước 1. Publish version đầu tiên và tạo alias `live` trỏ vào nó.**

```bash
VERSION=$(aws lambda publish-version --function-name <FUNCTION> \
  --query Version --output text)
aws lambda create-alias --function-name <FUNCTION> \
  --name live --function-version "$VERSION"
```

**Bước 2. Cấp quyền gọi cho alias.** Đây là bước hay quên nhất. Resource-based policy cấp cho tên function trần **không** áp dụng cho `:live`. Chuyển integration sang alias mà quên bước này thì API trả 500 ngay.

```bash
aws lambda add-permission --function-name <FUNCTION> --qualifier live \
  --statement-id apigw-live --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:<REGION>:<ACCOUNT_ID>:<API_ID>/*"
```

Với trigger của Cognito cũng tương tự: cấu hình trigger trỏ sang ARN có `:live`, và cho `cognito-idp.amazonaws.com` quyền gọi alias.

**Bước 3. Chuyển nơi gọi sang alias.** Đổi integration của API Gateway và cấu hình trigger của user pool sang ARN có `:live`. Làm từng function, gọi thử, kiểm tra tên log stream có `[số version]` thay vì `[$LATEST]`.

**Bước 4. Đổi pipeline deploy.** Thay vì chỉ upload code, pipeline publish version rồi chuyển alias:

```bash
VERSION=$(aws lambda update-function-code --function-name <FUNCTION> \
  --zip-file fileb://function.zip --publish \
  --query Version --output text)
aws lambda wait published-version-active \
  --function-name <FUNCTION> --qualifier "$VERSION"
aws lambda update-alias --function-name <FUNCTION> \
  --name live --function-version "$VERSION"
```

Role OIDC của pipeline (xem [bài về OIDC cho GitHub Actions](blog-post.html?slug=2026-12-23-GitHub-Actions-OIDC-AWS)) cần thêm quyền `lambda:PublishVersion` và `lambda:UpdateAlias` trên đúng các function này.

**Bước 5. Khoá cửa sau.** Khi mọi nơi gọi đã đi qua alias, sửa `$LATEST` trên Console không còn ảnh hưởng tới production nữa. Thay đổi chỉ tới được người dùng khi đi qua pipeline. Đây là lợi ích về quy trình, không chỉ về kỹ thuật.

**Bước 6. Dọn version cũ.** Mỗi lần deploy để lại một version, và code của mọi version đều tính vào giới hạn dung lượng code của account. Giữ vài version gần nhất để rollback, xoá phần còn lại định kỳ.

## 7. Tóm lại

- **SnapStart** biến cold start vài giây của Java thành một lần khôi phục snapshot, không tốn thêm phí. Đổi lại, nó chỉ chạy trên version đã publish.
- **Version** là bản chụp bất biến của code và cấu hình. **Alias** là con trỏ có tên. Gọi qua alias thì rollback chỉ là một lệnh.
- **Lợi ích của alias không phụ thuộc SnapStart:** rollback nhanh, biết rõ đang chạy gì, cấu hình không bị sửa ngoài luồng, mở đường cho canary.
- **Kiểm tra bằng log:** `[$LATEST]` trong tên log stream là dấu hiệu nơi gọi chưa đi qua alias. Thiếu `Restore Duration` là dấu hiệu SnapStart không chạy.
- **Món nợ `$LATEST`** của các Lambda Node.js trên đường đăng nhập sẽ được trả theo đúng 6 bước ở trên. Bước dễ quên nhất là cấp quyền gọi cho alias.

Nếu Lambda của bạn đang được gọi thẳng bằng tên trần, bạn không cần SnapStart mới có lý do chuyển sang alias. Chỉ cần một lần phải rollback lúc nửa đêm là đủ.
