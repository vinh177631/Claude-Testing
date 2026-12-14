# Claude-Testing: workspace QC manual thuocsi VN (Buymed)

Repo này chứa bộ hướng dẫn, agent, skill và tài liệu task để Claude hiểu cách QC manual tính năng mới của thuocsi VN trên môi trường **stg**.
Người dùng: Nguyễn Thế Vinh (QC VN, WMS / kho).

## Claude: đọc theo thứ tự này

Mọi đường dẫn dưới đây nằm trong folder `Claude AI/`.

1. `README.md` (file này, ở gốc repo): bức tranh tổng.
2. `CLAUDE.md`: phạm vi, luật bắt buộc, quy trình ticket → câu hỏi BA → test case → chạy stg → báo cáo, danh sách URL stg.
3. Task đang làm: `qa/BV-1716/`
   - `analysis.md`: phân tích ticket, lỗ hổng sheet, câu hỏi BA.
   - `issues.md`: bug log và trạng thái mới nhất (đọc mục "Tóm tắt" ở cuối file trước).
   - `testcases.csv`: bộ test case (bản chuẩn). `BV-1716_testcases.xlsx` là bản Excel cùng nội dung.
4. Thao tác trên stg: `.claude/skills/qa-stg-playbook/SKILL.md` và `qa/huong-dan-luong-full-don-VN-stg.md`.
5. Tài khoản test: `qa/tai-khoan-stg.md` (bản trên GitHub **không có mật khẩu**).

## Task hiện tại

| Ticket | Nội dung | Trạng thái |
|---|---|---|
| BV-1716 | [VN][WMS] QC Lot Expiry date control (epic BV-1413 Lot-Expiry Date Management) | IN QC |

Nguyên tắc cốt lõi của task: tồn vị trí (L1) = tồn lot (L2); mọi lệnh chuyển tồn phải mang hoặc kế thừa lot-date.
Jira: `buymed.atlassian.net` (chỉ đọc, không comment hay đổi trạng thái nếu user không yêu cầu).

## Cấu trúc

```
.
├── README.md
├── .gitignore
└── Claude AI/
    ├── CLAUDE.md                  ← luật + quy trình QA + URL stg
    ├── .claude/
    │   ├── agents/                ← qa-ticket-analyst, qa-test-executor, qa-result-reviewer, qa-env-setup
    │   └── skills/                ← qa-testcase-design, qa-sheet-format, qa-stg-playbook, qa-code-reading, qa-reporting
    │                                 (buymed-service-anatomy, buymed-country-divergence: skill dev, bỏ qua)
    └── qa/
        ├── huong-dan-luong-full-don-VN-stg.md
        ├── tai-khoan-stg.md
        └── BV-1716/
            ├── analysis.md
            ├── issues.md
            ├── testcases.csv
            └── BV-1716_testcases.xlsx
```

`CLAUDE.md` có nhắc tới `buymed.th/`, `buymed.kh/`, `sync.sh`: đó là mirror source trên máy của user, **không có trong repo này**.

## Luật quan trọng (tóm tắt từ CLAUDE.md)

- Chỉ test trên stg. Không thao tác trên production, kể cả chỉ xem.
- Không tự sửa config kho; mọi thay đổi phải nêu màn hình, giá trị cũ → mới và chờ user xác nhận.
- Claude không gõ mật khẩu / OTP. Gặp trang đăng nhập thì dừng, user tự đăng nhập.
- Bỏ qua TH và KH trừ khi user yêu cầu rõ.

## Ghi chú bảo mật

Không commit mật khẩu, token, OTP, file `.env` hay dữ liệu khách hàng thật vào repo này.
