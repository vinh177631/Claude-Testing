---
name: buymed-service-anatomy
description: "Cách đọc và sửa một service buymed: tìm repo live, tìm route, hiểu cấu trúc go-sdk, quy ước binary đã gom, lệnh build. Dùng khi hỏi 'service này nằm đâu', 'route này do hàm nào xử lý', 'thêm API vào đâu', 'sao không thấy repo', hoặc khi bắt đầu đụng vào một service chưa quen."
---

# Giải phẫu service buymed

## 1. Tìm repo live — đừng tin `go.mod`

Đường dẫn thư mục = đường dẫn GitLab. **Module path trong `go.mod` thì không.**
`buymed/backend/marketplace-order-service` khai
`module gitlab.com/thuocsi.vn/marketplace/order-v2`.

**Hai tín hiệu, dùng đúng việc — đây là chỗ hay sai nhất:**

| Câu hỏi | Tín hiệu |
|---|---|
| Hai bản sao của **cùng một nước**, bản nào live? | **Ngày commit** |
| Repo gom ngang này có phục vụ nước X không? | **`deploy.yaml`** |

```bash
git -C <path> log -1 --date=short --format=%ad
cat <path>/deploy.yaml
```

⚠️ **Repo mới nhất không phải bản live của mọi nước.** Ví dụ thật:

```
buymed/backend/marketplace-order-service   2026-09-28  nhưng th=false kh=false
buymed.th/marketplace/order-v2             2026-07-02  ← TH chạy cái này
buymed.kh/marketplace/order-v2             2025-12-25  ← KH chạy cái này
```

Việc cho TH mà vào sửa `marketplace-order-service` là sửa nhầm repo, và CI sẽ
không bao giờ deploy nó cho TH.

**Luật: việc có nêu nước thì phải kiểm `deploy.yaml` của repo vừa tìm được có
`<nước>: deploy: true` không. Không có → tìm repo fork của nước đó.**

### Bẫy repo chết

Ngày 2026-10-23, 12 bản sao `thuocsi.vn/marketplace/*` và `thuocsi.vn/seller/*`
đã bị **xoá cục bộ**. Repo live ở `buymed/backend/<name>-service`. Đường dẫn
không tồn tại là cố ý, không phải checkout hỏng.

**Một ca ngược:** repo live của purchasing-worker là
`thuocsi.vn/seller/purchasing-worker`; bản ở `buymed/backend/` đã chết.

`_duplicates/` (30 repo) **không** phải bản canonical, nhưng vài repo trong đó
có commit chưa push — kiểm `git status` trước khi bỏ qua.

## 2. Protocol đọc 4 tầng — rẻ trước, đắt sau

1. `docs/buymed-group-service-catalog.md` — tra repo, vai trò, phạm vi.
2. `grep SetHandler main.go` — bề mặt route.
3. `client/` — service này gọi ra ngoài tới đâu.
4. Source thật.

Đừng grep mù cả cây. 534 repo.

## 3. Archetype go-sdk

```
service/
├── main.go     # toàn bộ wiring; dài; là bản đồ của service
├── api/        # func(sdk.APIRequest, sdk.APIResponder) error
├── action/     # business logic; action/consumer, action/worker, action/tool
├── model/      # model Mongo + định nghĩa job/schedule; Init*Model(db)
├── client/     # gọi service khác
├── cache/      # cache in-process, nạp lúc khởi động
├── conf/init.go
└── vendor/     # CÓ commit
```

Layering **`api → action → model`**. Không có router file, không codegen.

**Tìm handler của một route:** `grep SetHandler main.go`. Route khai phẳng:

```go
server.SetHandler(common.APIMethod.GET, "/path", api.Handler)
```

**Response luôn là:**

```go
common.APIResponse{Status: common.APIStatus.Ok|Invalid|Error, ErrorCode: ..., Message: ...}
```

`Message` user-facing, phải đúng locale — xem `buymed-country-divergence`.

## 4. Quy ước binary đã gom dọc

Nhiều service cùng nước gộp thành một binary. Mẫu:
`buymed/backend/vn-warehouse-service` (gom `core` + `inbound` + `inventory` +
`picking`). Vẫn fork theo nước: `vn-` / `th-` / `kh-warehouse-service`.

| Thư mục | Quy ước |
|---|---|
| `api/`, `action/` | **file phẳng, prefix tên service cũ**: `core-order.go`, `inbound-config.go`, `inventory-*.go`, `picking-*.go` |
| `model/` | **thư mục con**: `model/core/`, `model/inbound/`, `model/inventory/`, `model/picking/` |
| `conf/` | một file mỗi service cũ + `init.go` |
| `main.go` | **mỗi service cũ giữ DB riêng + callback riêng**: `onCoreDBConnected`, `onInboundDBConnected`, `onPickingDBConnected`, `onInventoryDBConnected`, kèm read-replica và archive |

**Gom ở mức process, không phải mức DB.** Thêm feature vào cụm này phải chọn
đúng prefix và đúng DB callback — nhầm callback thì model init sai database.

## 5. Lệnh

```bash
go build --mod=vendor -o app-exe .   # đúng lệnh CI chạy
go test ./...                        # coverage mỏng ngoài buymed/backend
go vet ./... && go fmt ./...
go mod tidy && go mod vendor         # vendor/ có commit — luôn re-vendor
```

**Không bao giờ sửa tay `vendor/`.**

Shallow clone: 363/534 repo là `--depth 1`, `git log`/`blame`/`bisect` gần như
rỗng. `git rev-parse --is-shallow-repository` để kiểm.
`git fetch --unshallow` tốn mạng và cần VPN → **hỏi người dùng trước khi chạy**.

## 6. Frontend

Next.js **pages router**, `@mui/material` + `@emotion`, còn dùng `@mui/styles`
(API legacy v4), có repo lẫn `tailwindcss`. yarn. Hầu như không có test.

```bash
yarn dev / yarn build / yarn lint:check   # script khác nhau — đọc package.json
```

**Không** phải App Router, **không** phải shadcn. Skill nghề nào dạy App Router
hay shadcn thì bỏ qua phần đó.

## 7. Quy ước

- File Go phần lớn `snake_case.go`, nhưng `kebab-case.go` xuất hiện trong cùng
  cây. **Theo thư mục đang sửa**, không áp một chuẩn.
- Hậu tố `*-bk`, `*-stg`, `*-2`, `clone/` là bản cũ, không phải nguồn sự thật.
- Nhiều repo có `CLAUDE.md` riêng — **cụ thể hơn file gốc, phải đọc trước**.
- Go version rải 1.15 → 1.25. Không nâng version khi không được giao.

## Cờ đỏ

| Ý nghĩ | Thực tế |
|---|---|
| "`go.mod` ghi thuocsi.vn nên repo ở `thuocsi.vn/`" | Module path không phải tín hiệu. Xem ngày commit. |
| "Không thấy repo → checkout hỏng" | 12 repo bị xoá có chủ đích ngày 2026-10-23. |
| "Grep cả cây cho chắc" | 534 repo. Theo protocol 4 tầng. |
| "Tìm file router" | Không có. `grep SetHandler main.go`. |
| "Sửa `vendor/` cho nhanh" | Cấm. `go mod vendor`. |
| "Code cũ quá, refactor luôn" | Quy ước repo thắng chuẩn hiện đại. Không được giao thì không đụng. |
