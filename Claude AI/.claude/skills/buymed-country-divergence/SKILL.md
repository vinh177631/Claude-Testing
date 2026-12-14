---
name: buymed-country-divergence
description: "Cách thêm hoặc sửa logic khác nhau giữa VN/TH/KH trong buymed. Dùng khi code feature mà nước này khác nước kia, khi hỏi 'service này nước nào chạy', 'sửa chỗ này có ảnh hưởng TH/KH không', 'thêm country mới', 'tại sao VN có mà KH không', hoặc khi đụng vào deploy.yaml, countrycode, dispatch."
---

# Country divergence trong buymed

Ba nước VN / TH / KH. Một số service fork theo nước, một số dùng chung source.
Skill này nói **cơ chế thật**, **chỗ đặt nhánh**, và **ai phải duyệt**.

## 1. Cơ chế chọn nước — là biến môi trường, KHÔNG phải header

```go
// conf/load.go, conf/init.go
country, err := countrycode.FromEnv()   // đọc env "country"
conf.Config.Country = country           // cố định suốt vòng đời process
```

`deploy.yaml` quyết định nước nào được deploy:

```yaml
vn: {deploy: true}
th: {deploy: false}
kh: {deploy: false}
```

**Mỗi `true` là một pod k8s riêng.** Chung source, chung image, khác env
`country`. Một pod phục vụ đúng một nước.

### ⚠️ `X-Country-Code` là code chết

`pkg/middleware/country.go` có `Country()` đọc header `X-Country-Code` và
`FromRequest()`. **Không được đăng ký ở đâu** trong `marketplace-order-service`
(đã grep `main.go`, `api/`, `action/`, `conf/`). Nó dành cho kịch bản một binary
fronting nhiều nước, chưa dùng.

→ **Luôn dùng `conf.Config.Country`.** Không dùng header, không dùng
`middleware.FromRequest`. Thấy code mới viết dùng header là sai.

`pkg/countrycode/code.go`: `Code` = `VN|TH|KH`, `EnvVar = "country"`,
`DefaultCode = VN` (chỉ fallback mức request — không dùng lúc khởi động).

## 2. Chỗ đặt logic khác biệt

### Business logic → `action/<concern>_dispatch.go`

Idiom có sẵn: `action/order_dispatch.go`, `action/sku_limit_dispatch.go`,
`action/hold_order_config_dispatch.go`.

```go
func resolveX() T {
    switch conf.Config.Country {
    case countrycode.TH:
        return thX()
    case countrycode.KH:
        return khX()
    default:
        return vnX()
    }
}
```

**Quy tắc: một mối quan tâm = một file `_dispatch.go`.** Không rải
`if conf.Config.Country ==` khắp business logic — lý do: khi thêm nước thứ tư
hoặc khi một nước đổi hành vi, phải sửa đúng một file thay vì đi truy khắp repo.

### Wiring → `main.go`

Country rẽ nhánh **cả ở tầng wiring**, không riêng business logic.
`marketplace-order-service/main.go` nhánh ở dòng 84, 91, 109, 122, 136, 171 —
nước quyết định **DB nào kết nối, job / schedule / consumer nào đăng ký**.

→ Thêm consumer hay schedule mới thường phải kèm guard country trong `main.go`.
Chỉ sửa `action/` là thiếu.

## 3. Bán kính ảnh hưởng — ai phải duyệt

| Sửa ở đâu | Ảnh hưởng | Ai vào |
|---|---|---|
| `sdk/*` (`go-sdk`, `nextjs`, `component-kit`, `js-common`) | **Cả 3 nước, mọi repo.** `sdk/nextjs` một mình có 87 repo FE | **Mặc định CẤM. Hỏi người dùng trước.** Sửa thì cả 3 agent duyệt |
| Trong nhánh một nước (`case countrycode.TH:`) | Chỉ pod nước đó | Agent nước đó tự quyết |
| Đường chung: ngoài dispatch, `model/`, `client/` | Mọi pod có `deploy=true` | Agent chủ viết, agent các nước `true` còn lại duyệt |
| Wiring `main.go` | Mỗi nước đăng ký một tập khác nhau | Kiểm từng nước có `deploy=true` |

**Bước bắt buộc trước khi sửa:** đọc `deploy.yaml` của repo. Không có file đó
thì repo không gom ngang — chỉ một nước chạy.

## 4. Repo đã gom ngang

`pkg/countrycode` hiện có ở 5 repo `buymed/backend/`:
`marketplace-order-service`, `marketplace-order-worker-service`,
`marketplace-customer-service`, `marketplace-promotion-service`,
`marketplace-promotion-worker-service`.

Repo khác chưa gom → fork theo nước, sửa riêng từng repo của từng nước.

## 5. Locale

`common.APIResponse.Message` là chuỗi user-facing, phải đúng locale của nước:
VN tiếng Việt, TH tiếng Thái, KH theo repo `buymed.kh`. Service gom ngang thì
message cũng phải rẽ theo country, không hardcode một ngôn ngữ.

## Cờ đỏ

| Ý nghĩ | Thực tế |
|---|---|
| "Dùng header X-Country-Code cho linh hoạt" | Header là code chết. Dùng `conf.Config.Country`. |
| "Thêm `if country == TH` ngay chỗ này cho nhanh" | Vào `_dispatch.go`. Rải khắp nơi là nợ. |
| "Sửa `action/` là đủ" | Consumer/schedule còn phải guard ở `main.go`. |
| "`vn=true` nên VN chạy, khỏi lo TH" | Đọc `deploy.yaml`. Nhiều repo `vn=false th=true kh=true`. |
| "Sửa `sdk/component-kit` một tí thôi" | 87 repo FE của 3 nước. Phải hỏi người dùng. |
