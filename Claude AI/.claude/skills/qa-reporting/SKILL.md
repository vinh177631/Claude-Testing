---
name: qa-reporting
description: "Soạn báo cáo QA từ sheet test case và file explore: comment kết quả cho Jira, message gửi BA, bản nháp bug cho TC Fail. Chỉ soạn để user dán, không tự đăng. Dùng khi nói 'soạn comment kết quả', 'tổng hợp kết quả test', 'viết message hỏi BA', 'log bug cho TC fail', 'báo cáo ticket BV-xxxx'."
---

# qa-reporting: soạn báo cáo QA

**Chỉ soạn.** Không gọi `addCommentToJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`,
không gửi Slack. User đọc, sửa rồi tự đăng, hoặc yêu cầu rõ thì mới đăng (bug theo skill `jira-ticket`).

## Nguồn

- Sheet tab `<KEY>` (đọc `A1:K<n>`, nghĩa status theo `qa-sheet-format`).
- `qa/<KEY>/analysis*.md` (câu hỏi Q<n>), `qa/<KEY>/explore*.md` (hành vi quan sát, config đã đổi).
- Ticket Jira: comment dev (cần cấu hình, chưa làm).
- Số liệu lấy từ sheet tại lúc soạn, không chép từ output cũ.

## 1. Comment kết quả trên Jira (tiếng Anh)

```markdown
**QC result on STG: <PASSED | PASSED with notes | FAILED | BLOCKED>** (<YYYY-MM-DD>)

Test cases: <link sheet tab>
- Pass <n> / Fail <n> / Need confirm <n> / Blocked <n> / Not run <n> (total <n>; High <pass>/<total>)
- Platforms: web desktop, mobile web, <app nếu có>

**Failed**
- TC<id> <title>: <actual ngắn>

**Need confirm (waiting for BA)**
- TC<id>: <hành vi hiện tại> (Q<n>)

**Blocked / config needed before prd**
- <config thiếu>: <ảnh hưởng> (TC<id>)

**Not covered**
- <phần không test được + lý do>
```

Kết luận:
- `PASSED`: không Fail, mọi `High` Pass.
- `PASSED with notes`: không Fail, mọi `High` Pass, còn Need confirm / Blocked không phải luồng chính.
- `FAILED`: có Fail. `BLOCKED`: luồng chính chưa chạy được.
Bỏ mục trống. Không ghi tên người, email.

## 2. Message gửi BA (tiếng Việt, dán Slack/Jira)

- Chỉ các Q<n> còn mở; ưu tiên Q gây `Need confirm` / `Blocked`.
- Mỗi câu: câu hỏi ngắn + "Hiện stg đang: <hành vi>" + TC bị treo. Đánh số theo Q<n> gốc.
- Lịch sự, không dài quá 1 màn hình.

## 3. Bản nháp bug (cho TC Fail)

Theo format skill `jira-ticket` (tiếng Anh). Mỗi bug:
- Summary `[TH][<Module>] <hành vi sai ngắn>`.
- Steps to reproduce (từ Steps của TC), Expected (cột F + nguồn AC), Actual (cột G), Environment (URL stg, ngày, platform).
- Link ticket gốc và TC id. Không tự chọn priority/label: để user quyết.
- `Need confirm` **không** log bug; đưa vào message BA.

## Output

Ba khối trên (bỏ khối không có nội dung), mỗi khối trong code block để copy. Cuối cùng một dòng
ghi số liệu đã lấy từ sheet lúc nào.
