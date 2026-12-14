---
name: qa-code-reading
description: "Cách QA đọc code trong mirror chỉ đọc buymed.th / buymed.kh để xác nhận rule nghiệp vụ: tìm repo theo MR, tìm page/component FE, route API và error code, so TH với KH, kiểm mirror cũ. Dùng khi phân tích ticket, viết expected cần rule chính xác, hoặc hỏi 'code đang làm gì ở chỗ này', 'TH và KH có giống nhau không'."
---

# qa-code-reading: đọc code để viết expected

Mục đích duy nhất: biết **hành vi** để viết expected và câu hỏi BA. Không đánh giá code, không đề xuất sửa.
Mirror `buymed.th/`, `buymed.kh/` là **chỉ đọc**: không sửa, không git ghi, không checkout branch khác,
không chạy `sync.sh` (user tự chạy). Search luôn ghi rõ path.

## 1. Từ ticket tới repo

- Link MR trong comment dev là chỉ dẫn tốt nhất: `gitlab.buymed.tech/<group>/<path>/-/merge_requests/<n>`
  → `<group>/<path>` chính là thư mục trong workspace khi group là `buymed.th` / `buymed.kh`.
- Group `buymed/backend/...` (service gom nhiều nước) **không** có trong mirror. Ghi "không có source BE
  trong mirror", hiểu BE qua comment dev và network trên stg.

| Cần tìm | TH | KH |
|---|---|---|
| Web khách | `buymed.th/frontend/web` | `buymed.kh/frontend/web` |
| Internal CMS | `buymed.th/frontend/internal-cms` | `buymed.kh/frontend/internal-cms` |
| Order / cart / checkout BE | `buymed.th/marketplace/order-v2` | `buymed.kh/marketplace/order-v2` |
| Giá, phương thức thanh toán | `buymed.th/marketplace/pricing-v2` | tương tự |
| Promotion, voucher | `buymed.th/marketplace/promotion` | tương tự |
| Mobile app | `buymed.th/mobile-app` | `buymed.kh/mobile-app` |

## 2. Kiểm mirror cũ trước

```bash
git -C buymed.th/frontend/web log -1 --date=short --format='%ad %s'
git -C buymed.th/frontend/web branch --show-current   # stg hoặc prd
```

Ngày commit cũ hơn ngày merge MR, hoặc grep không thấy chuỗi đặc trưng của ticket
(error code, tên route, i18n key) → ghi "mirror chưa có code của ticket, cần chạy `sync.sh`" và dừng phần code.

## 3. Web FE (Next.js pages router)

- Màn: `src/pages/<route>` (vd `checkout`, `cart`, `bulk-order`). Từ page lần vào `components*/`, `hooks/`.
- Text hiển thị: grep i18n key / chuỗi Thái trong `src/` và file locale; ghi đúng chuỗi cho Expected.
- Flag, config: grep tên flag (vd `ALLOW_CHECKOUT`) để biết TH/KH còn dùng không.
- Error code từ BE: grep mã lỗi (vd `PAYMENT_METHOD_TEMPORARILY_BLOCKED`) để biết FE hiện gì.
- Không có source mới hơn? Trên stg có thể đọc JS bundle đã load (network) để xác nhận hành vi FE;
  ghi rõ nguồn là bundle.

## 4. BE Go (go-sdk)

- Route: `grep -n SetHandler <repo>/main.go` → handler trong `api/` → logic trong `action/` → `model/`.
- Response: `common.APIResponse{Status, ErrorCode, Message}`. Expected API ghi `status`, `errorCode`, message.
- Khác nước: tìm `conf.Config.Country` / file `action/*_dispatch.go`. Xem `deploy.yaml` để biết nước nào chạy repo.

## 5. So TH với KH

- Cùng path ở hai mirror: `diff -rq buymed.th/<path> buymed.kh/<path> | head` hoặc grep cùng chuỗi ở cả hai.
- Ticket chỉ một nước: xác nhận nước kia **không** có code mới → TC regression nước kia giữ hành vi cũ.

## 6. Ghi kết quả

- Điều đã xác nhận: `<path>:<line> (branch)` + một câu hành vi. Đưa vào "Confirmed by code", bỏ khỏi câu hỏi BA.
- Code khác ticket: vẫn hỏi BA (ticket muốn đổi hay giữ), kèm `path:line`.
- Không chắc thì không kết luận; ghi thành câu hỏi.
