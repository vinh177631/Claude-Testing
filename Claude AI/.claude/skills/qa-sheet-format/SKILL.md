---
name: qa-sheet-format
description: "Chuẩn Google Sheet test case của QA thuocsi: sheet mặc định, layout tab theo ticket, header 11 cột, dropdown, màu, định nghĩa status (Pass/Fail/Need confirm/Blocked/N/A) và cách ghi kết quả. Dùng khi tạo tab test case, đọc hoặc ghi Status/Actual result, đếm kết quả, hoặc hỏi 'status này nghĩa là gì', 'ghi sheet thế nào'."
---

# qa-sheet-format: chuẩn sheet test case

Mọi agent QA đọc hoặc ghi sheet dùng chung chuẩn này. Đổi format thì chỉ sửa ở đây.
Đọc skill `anthropic-skills:google-workspace` (phần Sheets) trước lần ghi đầu tiên.

## Sheet mặc định

`https://docs.google.com/spreadsheets/d/1rn39HC3C4zOTytjUhdNEyzXRjxbyUO-ru7Ns1c6OiP0/edit`
(spreadsheetId `1rn39HC3C4zOTytjUhdNEyzXRjxbyUO-ru7Ns1c6OiP0`)

- Dùng chung cho mọi ticket, **mỗi ticket một tab, tên tab = ticket key**.
- User đưa link khác thì dùng link đó.
- Connector không tạo được file spreadsheet mới, chỉ tạo được tab.

## Layout tab

| Row | Nội dung |
|---|---|
| 1 | A1 `=HYPERLINK("<link ticket>","<KEY>")`, B1:K1 merge, summary ticket. Cả dòng bold, cỡ 16, cao 40px |
| 2 | trống |
| 3 | Header |
| 4+ | Test case (dòng = số TC + 3 khi ID liên tục) |

Sheet **không** chứa Scope, Open questions: những phần đó nằm ở `qa/<KEY>/analysis.md` và output cho main session.

Header (11 cột, A–K):

| Cột | Tên | Ai ghi |
|---|---|---|
| A | ID (`TC01`...) | writer |
| B | Module | writer |
| C | Title | writer |
| D | Precondition / Data | writer |
| E | Steps (`1.` `2.` xuống dòng trong ô) | writer |
| F | Expected result | writer |
| G | Actual result | executor |
| H | Priority: `High` / `Medium` / `Low` | writer |
| I | Type: `Functional` / `UI` / `API` / `Regression` | writer |
| J | Status | executor |
| K | Note (`AC<n>`, `[Ad-hoc]`, `Cần confirm: Q<n>`, lý do Blocked) | writer, executor |

- Chỉ một cột Status cho nước chính của ticket. TC regression nước khác ghi nước ở Title (`KH: ...`).
- Không có cột Automation, Status KH, Scope.

## Status

| Status | Khi nào |
|---|---|
| `Not run` | Mặc định; chưa chạy, hoặc browser không làm được (Mobile App, thiết bị thật, chờ giờ thật > 10 phút) |
| `Pass` | Đã làm đủ Steps **trong lần chạy này** và thấy đủ mọi ý trong Expected |
| `Fail` | Lệch expected **có trong ticket** (description, comment dev, câu trả lời BA) |
| `Need confirm` | Đã chạy, actual lệch expected của QC nhưng expected chưa được BA chốt (TC `[Ad-hoc]` hoặc phụ thuộc Q<n> chưa trả lời). Note ghi Q<n>. BA chốt thì đổi sang Pass/Fail |
| `Blocked` | Không chạy tới được bước kiểm: thiếu data/quyền, lỗi môi trường, **thiếu config mà dev đã ghi trong ticket**, bug ở TC khác chặn (ghi TC đó) |
| `N/A` | TC không còn áp dụng (scope đổi, BA bỏ yêu cầu) |

Không dùng `Blocked` hay `Fail` cho lý do "BA chưa confirm".

## Format

- Header: bold, cỡ 12, nền `#B6D7A8`, chữ `#1A1A1A`, cao 36px. Freeze 3 row.
- Wrap text cột D, E, F, G, K. Độ rộng: A 60, B 130, C 260, D 260, E 300, F 320, G 320, H–J 90, K 220.
- Dropdown (`setDataValidation`, strict) cho H, I, J với đúng các giá trị ở trên.
- Conditional format cột J: `Pass` `#D9EAD3`, `Fail` `#F4CCCC`, `Need confirm` `#D9D2E9`, `Blocked` `#FFF2CC`.

## Tạo tab (writer)

- Sheet chỉ có một tab trống (`Sheet1` / `Trang tính1`) → đổi tên thành ticket key.
- Chưa có tab trùng tên → `addSheet`.
- Tab trùng tên đã có dữ liệu → **không ghi đè**, dừng và báo main session.
- Ghi: một `update_values` cho A1:K<n> (text giống số/ngày thì thêm `'`), một `update_spreadsheet`
  cho format + validation + freeze + merge, rồi `get_values` để kiểm.
- Ghi sheet lỗi → CSV `qa/<KEY>/testcases.csv` (UTF-8, cùng header) và báo lý do.

## Ghi kết quả (executor)

- Đọc `A1:K<n>` trước. Tab cũ khác layout thì dò cột theo header dòng 3.
- Chỉ ghi `G` và `J` (thêm `K` khi cần ghi Q<n> / lý do). Không đụng cột khác.
- `G`: `[<YYYY-MM-DD>] <Status>: <actual quan sát được / lý do>`. Pass ghi ngắn "đúng expected" kèm chi tiết chính.
- Ghi theo khối dòng liên tiếp, mỗi cột một range. Ghi sau mỗi 5–10 TC.
- Xong thì `get_values` cột A + J để kiểm và đếm.
- Không ghi email, tên người, số điện thoại; chỉ loại tài khoản và mã đơn test.

## Đếm kết quả

Đếm theo `J4:J<n>`: Pass / Fail / Need confirm / Blocked / Not run / N/A, và riêng số `High` Pass trên tổng `High`.
