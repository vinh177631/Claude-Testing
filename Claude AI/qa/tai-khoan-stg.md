# Tài khoản đăng nhập stg VN (dùng riêng trong workspace này)

Dùng cùng file [huong-dan-luong-full-don-VN-stg.md](huong-dan-luong-full-don-VN-stg.md).

- Bản trên GitHub đã xoá mật khẩu. Cột Mật khẩu do user tự điền ở bản trên máy, để user tự tra khi đăng nhập. Thư mục này nằm trong OneDrive: không chia sẻ file này.
- Claude không gõ mật khẩu/OTP, không đọc, không nhắc lại mật khẩu trong file này. Khi bị đăng xuất, Claude dừng lại và báo cần đăng nhập ở đâu, bằng tài khoản nào (theo bảng dưới). User tự đăng nhập rồi nhắn "tiếp".
- Chỉ dùng trên **stg**. Không dùng trên production.

## Web (trình duyệt Claude)

| Hệ thống | Địa chỉ | Tài khoản | Mật khẩu |
|---|---|---|---|
| ERP (menu Kho) + Internal v2 | Đăng nhập qua SSO `https://sso.stg.buymed.tech` | Tài khoản Buymed của user (tự đăng nhập) |  |
| Product QR Generator | `https://buymed-solutions.vercel.app/` | `truc.tran@buymed.com` | (hỏi trưởng nhóm QC) |

## App trên điện thoại test chung

| App | Package | Tài khoản | Mật khẩu | Kho / khu vực |
|---|---|---|---|---|
| App kho stg | `com.buymed.warehouse.stg` | `vinh.nguyenthe@buymed.com` |  | Kho Bắc Ninh → phòng ban Kho Hà Nội |
| [STG] Buymed Vietnam (khách test) | `com.buymed.app.stg` | `0798009069` | (hỏi trưởng nhóm QC) | Dùng chung cho cả Hà Nội và Bình Dương (đổi khu vực/địa chỉ trong app) |
| [STG] Buymed Go (tài xế) | `com.buymed.go.stg` | `lam.delivery.malo` | (hỏi trưởng nhóm QC) | HUB Bắc Ninh |

## Lưu ý

- Khu vực của khách test phải khớp với kho xuất: khách Hà Nội thì kho Bắc Ninh, khách Bình Dương thì kho Bình Dương.
- Tài xế phải thuộc đúng HUB của đơn thì mới gán được ở bước "Gán tài xế". Chạy kho Bình Dương mà `lam.delivery.malo` không có trong danh sách tài xế của HUB thì báo user.
- App kho: sau khi đăng nhập, chọn kho, rồi vào menu → Phòng ban của tôi để chọn phòng ban của kho đó.
