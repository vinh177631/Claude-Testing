---
name: qa-testcase-design
description: "Từ ticket Jira (buymed.atlassian.net) ra bộ test case: đọc ticket + comment dev, tách AC, đối chiếu code (chỉ đọc), tóm tắt nghiệp vụ, thiết kế TC có truy vết AC và tag ad-hoc. Dùng khi nói 'test ticket BV-xxxx', 'viết test case cho ticket', 'tóm tắt ticket và viết TC', 'kiểm coverage AC', hoặc dán link Jira kèm yêu cầu test."
---

# qa-testcase-design: từ ticket ra test case

Ghi sheet theo skill `qa-sheet-format`. Đọc code theo skill `qa-code-reading`.
Agent `qa-testcase-writer` chạy skill này; `qa-ticket-analyst` dùng bước 1–3.
Subagent không hỏi được user, nên main session lấy đủ input **trước khi** giao việc.

## Input

| Input | Bắt buộc | Ghi chú |
|---|---|---|
| Ticket key hoặc link Jira | Có | `BV-2665` hoặc `https://buymed.atlassian.net/browse/BV-2665` |
| Link Google Sheet | Không | Thiếu thì dùng sheet mặc định trong `qa-sheet-format` |
| Câu trả lời của BA | Không | Ghi theo Q<n> |

## Bước 1: Đọc ticket

`getJiraIssue` với `cloudId: "buymed.atlassian.net"`, `responseContentFormat: "markdown"`,
`fields`: `summary, description, status, issuetype, labels, parent, issuelinks, subtasks, comment, attachment`.

- **Đọc hết comment.** Comment dev (MR, "đã code xong", "thay đổi") là hành vi **cuối cùng**;
  description là yêu cầu **ban đầu**. Lệch nhau thì test theo comment dev, ghi chỗ lệch thành câu hỏi.
- Ghi riêng mục **"Cần cấu hình"** trong comment dev (IAM, quyền CMS, internal-config, app config, data).
  Đây là precondition chung, và là lý do `Blocked` (không phải Fail) khi stg thiếu.
- Ghi riêng **"Gợi ý test"** và **"Chưa làm / giai đoạn sau"** của dev: cái chưa làm thì ngoài scope.
- Ticket link, parent: đọc summary để biết ranh giới scope (app tách ticket riêng thì không viết TC app).
- Ảnh trong ticket (blob) không đọc được. AC chỉ nằm trong ảnh → câu hỏi.
- Đã có `qa/<KEY>/analysis*.md` (bản số lớn nhất) thì dùng nó, chỉ đọc lại comment mới.

## Bước 2: Tách AC

Liệt kê AC đánh số `AC1`, `AC2`..., mỗi AC một hành vi kiểm được, ghi nguồn (description / comment dev / BA Q<n>).
Bảng AC này dùng cho bước 4 và cho kiểm coverage. Không ghi lên sheet; đưa vào output.

## Bước 3: Tóm tắt

1. Một câu: ticket đổi gì, nước nào, trạng thái.
2. Hành vi mới: ADD / REMOVE / ADJUST (bullet).
3. Rule giữ nguyên cần test lại.
4. Ngoài scope (ticket khác lo, dev ghi "chưa làm").
5. Cần cấu hình trên stg trước khi test.
6. Open questions.

## Bước 4: Thiết kế test case

Mỗi nhóm là một `Module`, theo thứ tự:

1. **Eligibility / điều kiện**: mỗi điều kiện một case dương, ít nhất một case âm.
2. **Selection / priority**: nhiều ứng viên thì chọn cái nào.
3. **Content**: text, ký tự đặc biệt, emoji, HTML, tiếng Thái/Khmer, text dài.
4. **Interaction**: click, popup, đóng popup.
5. **Display locations**: mỗi màn **có** hiển thị một case, mỗi màn **không** hiển thị một case.
6. **Removed behavior**: cái bị bỏ thì không còn ở mọi nơi.
7. **Layout / responsive**.
8. **API**: endpoint, request, response, error code.
9. **Regression / edge**: BE cũ, logout/đổi tài khoản, nước ngoài scope không đổi.

Quy tắc:
- Một TC kiểm **một** hành vi. ID `TC01`, `TC02`...
- `Precondition / Data` nêu đủ data cần dựng. Đánh dấu ở đầu ô khi cần dựng tốn công:
  `[Cần đặt đơn]`, `[Cần khung giờ]`, `[Cần config CMS]`, `[Cần Mobile App]`.
- `Steps` đánh số, xuống dòng trong ô. `Expected` kiểm được: cái gì hiện, ở đâu, giá trị nào.
- **Truy vết:** Note bắt đầu bằng `AC<n>` của AC mà TC kiểm.
- **TC ngoài AC (ad-hoc):** expected không truy được về description, comment dev hoặc câu trả lời BA
  (edge case QA tự nghĩ ra) vẫn được viết, nhưng:
  - Priority = `Low`, Note bắt đầu bằng `[Ad-hoc] Cần confirm BA: Q<n>` (Q<n> có trong Open questions).
  - Expected là kỳ vọng hợp lý của QC. TC ad-hoc **vẫn chạy** như TC thường; lệch thì executor chấm `Need confirm`.
  - BA confirm thì bỏ tag, chỉnh Priority, đổi Note thành `AC<n>` hoặc `BA Q<n>`.
- Expected phụ thuộc câu hỏi chưa trả lời: viết theo giả định, Note thêm `Cần confirm: Q<n>`.
- Câu hỏi BA: có `analysis.md` thì dùng lại số Q<n> trong đó, không sinh câu trùng. Câu mới đánh số tiếp.
- Priority: `High` = luồng chính, AC cốt lõi; `Medium` = case âm, biên; `Low` = cosmetic, ad-hoc.

## Bước 5: Ghi sheet

Theo `qa-sheet-format` (tạo tab, layout, format, kiểm lại).

## Kiểm coverage (dùng cho reviewer)

- Mỗi AC có ít nhất một TC `High`/`Medium` trỏ tới.
- TC không có `AC<n>` / `BA Q<n>` ở Note thì phải có tag `[Ad-hoc]`.
- Mục "Cần cấu hình" của dev có TC hoặc precondition tương ứng.

## Output trả về

1. Tóm tắt (bước 3).
2. Bảng AC → TC (AC nào chưa có TC thì ghi rõ).
3. Bảng đếm TC theo Module; số TC ad-hoc riêng.
4. Link sheet + tên tab (hoặc path CSV).
5. Open questions (chỉ trong output, không lên sheet).
