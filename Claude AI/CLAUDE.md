# thuocsi-src workspace

## Purpose

Workspace **để test new feature của thuocsi VN** (manual QA trên stg), theo từng ticket Jira:
phân tích ticket → hỏi BA → viết test case → chạy trên stg → báo kết quả.
User là QC VN, test tính năng chỉ có ở VN (gồm WMS / Internal kho). **Bỏ qua TH và KH**: không mặc định
đối chiếu mirror `buymed.th/`, `buymed.kh/`, không test URL TH/KH, không đưa TH/KH vào test case,
trừ khi user yêu cầu rõ. Ticket không ghi nước thì coi là VN.

Không thuộc phạm vi workspace này:
- Viết code automation (Playwright…), sửa source, review code của dev.
- Môi trường production.
- Regression toàn hệ thống ngoài ticket: chỉ regression phần ticket có thể ảnh hưởng.

Gặp yêu cầu ngoài phạm vi thì nói rõ là ngoài phạm vi workspace trước khi làm.

## Layout

```
thuocsi-src/
├── CLAUDE.md
├── .claude/
│   ├── agents/      ← qa-ticket-analyst, qa-testcase-writer, qa-result-reviewer, qa-env-setup, qa-test-executor
│   └── skills/      ← QA: qa-testcase-design, qa-sheet-format, qa-stg-playbook, qa-code-reading, qa-reporting
│                       dev: buymed-service-anatomy, buymed-country-divergence
├── buymed.th/       ← mirror source TH, CHỈ ĐỌC
├── buymed.kh/       ← mirror source KH, CHỈ ĐỌC
│                       (VN: chưa có mirror — xem Rules)
├── qa/<KEY>/        ← analysis.md (câu hỏi BA), explore.md (quan sát stg), env-<n>.md (phiếu config stg),
│                       CSV test case khi không ghi được sheet
├── claude.zip       ← bộ agent/skill dev gửi (bản gốc, không dùng trong workspace này)
├── sync.sh          ← cập nhật mirror (user tự chạy)
└── sync.log
```

## Rules

**Bắt buộc (user chốt 2026-12-11):**
- **Chỉ test trên stg. Tuyệt đối không thao tác trên production**, kể cả chỉ xem. Host không có `stg` thì dừng ngay, báo user.
- **Không tự ý sửa config kho** (WMS: cấu hình kho, Validation Mode, zone/vị trí, tuyến, giữ hàng…).
  Mọi thay đổi config kho phải nêu rõ màn hình, giá trị cũ → mới và chờ user xác nhận rồi mới làm.
- User là QA manual: chỉ cập nhật skill/agent phục vụ manual test (`qa-*`).
  Bỏ qua phần coding: skill dev (`buymed-service-anatomy`, `buymed-country-divergence`), automation, sửa source.

- `buymed.th/`, `buymed.kh/`: chỉ đọc. Không sửa, không commit, không checkout branch khác.
  Search luôn ghi rõ path (ví dụ `buymed.th/frontend/web/src`).
- Mirror có thể cũ. Không thấy code của ticket mới merge thì báo user chạy `sync.sh`.
- VN chưa có mirror source: rule nghiệp vụ lấy từ ticket, comment, tài liệu BA và hành vi quan sát trên stg.
  Expected nào không có nguồn rõ thì ghi "Chưa xác nhận từ code" và đưa vào câu hỏi BA, không tự suy.
- Jira: `cloudId` là `buymed.atlassian.net`. Chỉ đọc ticket; không comment, không đổi trạng thái
  nếu user không yêu cầu rõ.

## QA flow: ticket → câu hỏi BA → test case → review → chạy trên stg → báo cáo

Khi user đưa ticket Jira:

1. **Phân tích:** giao agent `qa-ticket-analyst` (ticket key). Chuyển cho user: summary, số câu hỏi
   theo mức, "Message to BA", path `qa/<KEY>/analysis.md`. **Dừng** chờ user mang câu hỏi đi hỏi BA.
   User chỉ muốn tóm tắt/viết TC ngay thì bỏ qua bước này.
2. **Viết TC:** không cần hỏi link sheet. Mặc định ghi vào sheet chung (link trong skill `qa-sheet-format`),
   mỗi ticket một tab tên = ticket key, agent tự tạo tab. Chỉ dùng sheet khác khi user đưa link khác.
   Connector Google Sheets không tạo được file spreadsheet mới, chỉ tạo được tab.
3. Giao agent `qa-testcase-writer`, truyền: ticket key, link sheet nếu user đưa sheet khác, câu trả lời của BA (nếu có, ghi theo Q<n>).
4. **Review coverage:** giao `qa-result-reviewer` mode `coverage`. Có điểm `Sai` thì giao lại writer sửa
   (truyền danh sách điểm) trước khi báo user. Chuyển cho user: số TC theo module, số TC ad-hoc,
   AC chưa phủ, link sheet, câu hỏi còn mở.
5. **Explore (tuỳ chọn, trước hoặc sau bước 2):** giao `qa-test-executor` mode `explore` (ticket key,
   Q<n> nếu chỉ làm một phần). Chuyển cho user: câu nào đã có câu trả lời từ stg, câu nào vẫn cần BA,
   "Message to BA" cập nhật, config đã đổi trên stg.
6. **Dựng môi trường (khi TC cần config/khung giờ):** giao `qa-env-setup` mode `setup` (ticket key + yêu cầu cụ thể).
   Nhận phiếu `qa/<KEY>/env-<n>.md`. Đặt đơn test do main session hoặc user bấm, không giao subagent.
7. **Chạy TC:** giao `qa-test-executor` mode `run` (ticket key, nước, danh sách TC nếu chỉ chạy một phần,
   path phiếu env nếu có).
8. **Review kết quả:** giao `qa-result-reviewer` mode `result`. Chuyển cho user: số đếm (đã đối chiếu),
   Fail, Need confirm, Blocked, các ô reviewer đề xuất đổi (ghi sau khi user đồng ý), việc user cần làm.
9. **Hoàn tác:** giao `qa-env-setup` mode `restore` với phiếu còn `OPEN`, trừ khi user bảo giữ nguyên.
10. **Báo cáo (khi user cần):** soạn theo skill `qa-reporting`. Chỉ đưa user bản nháp, không tự đăng.

Trước bước 5–9: mục `Test environments` phải có URL. Agent không tự đăng nhập: agent báo cần login thì
nhắc user đăng nhập trong browser pane (đúng host agent báo) rồi giao lại.

Mỗi chuẩn nằm ở đúng một skill, sửa thì sửa ở đó:
- Thiết kế TC (AC, ad-hoc, priority): `qa-testcase-design`.
- Layout sheet, nghĩa status, cách ghi: `qa-sheet-format`.
- Thao tác stg (URL, đặt đơn, sửa config, an toàn): `qa-stg-playbook`. Học được điều mới trên stg thì thêm vào đây.
- Đọc code mirror: `qa-code-reading`.
- Comment kết quả, message BA, nháp bug (chỉ soạn, không tự đăng): `qa-reporting`.

## Test environments

Chỉ chạy test trên các URL ở đây. Đăng nhập: user tự đăng nhập trong built-in browser pane.

| Nước | App | URL stg |
|---|---|---|
| VN | ERP — UI mới, **chỉ menu Kho (WMS)** | `https://erp-stg.thuocsi.vn` (vd `/wms/HN/...`) |
| VN | Internal v2 — CRM, Marketing, đơn hàng, internal-seller… (các menu ngoài Kho, giữ UI cũ) | `https://internal.v2-stg.thuocsi.vn` |

Test WMS/kho thì dùng `erp-stg`. Các menu khác (CRM, Marketing, xác nhận đơn…) vẫn dùng `internal.v2-stg`.
| VN | Web khách hàng (sàn) | `https://web.v2-stg.thuocsi.vn` |
| VN | App mobile stg (Android, adb Wi-Fi) | khách `com.buymed.app.stg`, kho `com.buymed.warehouse.stg` |

Internal v2 và ERP VN đăng nhập qua SSO `https://sso.stg.buymed.tech`.
TH/KH: ngoài phạm vi hiện tại (user là QC VN), chỉ dùng khi user yêu cầu rõ.
