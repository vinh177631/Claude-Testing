# Hướng dẫn chạy luồng full 1 đơn hàng VN trên stg (web + app)

Tài liệu cho team QC. Mô tả cách chạy 1 đơn từ lúc khách đặt hàng tới lúc đối soát xong.

- **Kho và khách hàng:** mỗi người tự chọn **Bình Dương** hoặc **Bắc Ninh (Hà Nội)**, nhưng khu vực của khách phải khớp với kho xuất.
  Ví dụ trong tài liệu dùng **Kho Bắc Ninh (HN)** và **HUB BẮC NINH**. Nếu chạy Bình Dương thì đổi sang kho, hub, đơn vị vận chuyển và tài xế tương ứng (trong URL ERP, đổi `/wms/HN/` thành mã kho đang chọn).
- **Hình thức thanh toán:** luồng này dùng **COD (thu tiền khi nhận hàng)**, nên có bước tài xế nộp tiền và đối soát ở mục 5.3 và 6.

> **Quy tắc chung**
> - Chỉ thao tác trên **stg**. Không đụng production.
> - Không tự ý sửa cấu hình kho (Validation Mode, zone/vị trí, tuyến, giữ hàng…). Cần đổi thì hỏi lead trước.
> - Dùng SKU test và số lượng nhỏ, vì kho stg là kho dùng chung.
> - Mỗi người tự đăng nhập tài khoản của mình. Không chia sẻ mật khẩu.

---

## 0. Môi trường

| Hệ thống | Dùng cho | Địa chỉ |
|---|---|---|
| ERP (UI mới) | Chỉ menu **Kho (WMS)**: phiếu PICK, QC, đặt vận chuyển, rổ/BIN trống | `https://erp-stg.thuocsi.vn/wms/HN/...` |
| Internal v2 (UI cũ) | CRM (xác nhận đơn), Giao vận (HUB, đối soát), Kế toán | `https://internal.v2-stg.thuocsi.vn` |
| SSO | Đăng nhập ERP và Internal | `https://sso.stg.buymed.tech` |
| App khách **[STG] Buymed Vietnam** | Đặt đơn | package `com.buymed.app.stg` |
| App kho stg | Pick, Pack | package `com.buymed.warehouse.stg` |
| App **[STG] Buymed Go** | Tài xế: nhận đơn, giao, nộp tiền | package `com.buymed.go.stg` |
| Product QR Generator | Sinh mã QR sản phẩm để "quét" khi pick/QC | `https://buymed-solutions.vercel.app/` |

### 0.1. Tài khoản đăng nhập

Tài khoản test (khách, tài xế, QR Generator): hỏi trưởng nhóm QC. Mỗi người tự đăng nhập, Claude không gõ mật khẩu/OTP.

---

## 1. Kết nối Windows với điện thoại Android

Mục đích: xem và điều khiển điện thoại ngay trên máy tính bằng **scrcpy**, và dùng **adb** để gõ mã hoặc chụp màn hình.

### 1.1. Cài công cụ trên Windows (làm 1 lần)

Mở PowerShell rồi chạy:

```powershell
winget install --exact Genymobile.scrcpy
```

Gói scrcpy đã có sẵn `adb`. Cài xong thì **mở lại PowerShell**, rồi kiểm tra:

```powershell
adb version
```

### 1.2. Bật chế độ nhà phát triển trên điện thoại (làm 1 lần)

1. Vào **Cài đặt → Thông tin điện thoại → Thông tin phần mềm**, chạm **Số hiệu bản tạo (Build number)** 7 lần.
2. Vào **Cài đặt → Tùy chọn nhà phát triển (Developer options)**, bật **Gỡ lỗi USB (USB debugging)**.

### 1.3. Cách A: kết nối qua cáp USB

1. Cắm cáp **có truyền dữ liệu**. Cáp chỉ sạc thì máy tính sẽ không nhận điện thoại.
2. Trên điện thoại, kéo thanh thông báo xuống, chọn chế độ USB là **Truyền tệp**.
3. Khi hiện hộp thoại "Cho phép gỡ lỗi USB?", tick "Luôn cho phép" rồi bấm **Cho phép**.
4. Trên máy tính, chạy:

   ```powershell
   adb devices
   ```

   Thấy một dòng có chữ `device` là đã kết nối được.

Nếu danh sách trống:
- Đổi cáp, hoặc cắm thẳng vào cổng trên laptop thay vì qua hub.
- Nếu vẫn không được thì chuyển sang Cách B.

### 1.4. Cách B: kết nối qua Wi-Fi (Wireless debugging)

Điện thoại và laptop phải **dùng chung mạng Wi-Fi**.

1. Trên điện thoại: Tùy chọn nhà phát triển → bật **Gỡ lỗi qua Wi-Fi (Wireless debugging)** → chạm vào dòng đó để mở.
2. **Ghép nối lần đầu:** chọn **Ghép nối thiết bị bằng mã ghép nối**. Màn hình sẽ hiện mã 6 số và `IP:port ghép nối`. Trên máy tính, chạy:

   ```powershell
   adb pair <IP:port ghép nối>
   ```

   Khi được hỏi thì nhập mã 6 số.
3. **Kết nối:** lấy `IP:port` ở dòng "Địa chỉ IP và cổng" (khác với port ghép nối), rồi chạy:

   ```powershell
   adb connect <IP:port>
   ```

4. Kiểm tra bằng `adb devices`.

Port kết nối sẽ đổi mỗi lần bạn tắt/bật Wireless debugging hoặc đổi mạng. Khi đó chỉ cần chạy lại `adb connect` với port mới, không phải ghép nối lại.

### 1.5. Xem và điều khiển điện thoại trên máy tính

```powershell
scrcpy
```

Cửa sổ điện thoại sẽ hiện trên máy tính, dùng chuột và bàn phím để thao tác.

Một số lệnh adb hữu ích:

| Việc | Lệnh |
|---|---|
| Gõ một mã vào ô đang chọn (chỉ chữ không dấu) | `adb shell input text "SOHN1594916"` |
| Bấm Enter (xác nhận ô nhập thủ công) | `adb shell input keyevent 66` |
| Chụp màn hình về máy tính | `adb exec-out screencap -p > shot.png` |
| Mở app Buymed Go | `adb shell monkey -p com.buymed.go.stg -c android.intent.category.LAUNCHER 1` |

**Lưu ý:** ở các ô "Nhập thủ công" trên app, phải bấm **Enter** hoặc **Xác nhận**. Bấm **Back** sẽ đóng hộp mà không lưu.

---

## 2. Tạo mã QR sản phẩm (Product QR Generator)

Khi pick hoặc QC, thay vì quét QR thật trên hộp thuốc, ta sinh chuỗi QR rồi dán vào app hoặc web.

1. Mở `https://buymed-solutions.vercel.app/` và đăng nhập.
2. Điền các trường:

   | Trường | Giá trị |
   |---|---|
   | Country | `VN` |
   | Environment | **Production**. Trang này chỉ sinh chuỗi QR, không thao tác gì trên production. |
   | Product ID | **Mã Admin** của sản phẩm. Xem ở ERP → Tồn kho → chi tiết SKU, ô "Mã Admin", vd `2432075`. |
   | Seller | **Mã nhà bán hàng = phần trước dấu chấm của SKU.** Ví dụ SKU `MEDX.ABC` thì Seller là `MEDX`. SKU của seller ngoài sàn cũng lấy theo cách này. |
   | Lot | Lô muốn xuất, vd `A` |
   | Expiry | Hạn dùng của lô đó, vd `01/12/2030` |
   | VAT | Theo sản phẩm, vd `5` |
   | PO | Linh hoạt. Nếu có PO thật của lô thì nhập đúng mã PO, không có thì để `1`. |
   | Computer / Increase | `1` |

3. Bấm Generate rồi copy chuỗi QR (dạng link).
4. **Mỗi sản phẩm hoặc mỗi lô thì generate một mã mới.**

Chọn Lot và HSD của lô đang có hàng tại vị trí cần pick, để app nhận mã khi quét.

---

## 3. Đặt đơn (app [STG] Buymed Vietnam)

1. Mở app **[STG] Buymed Vietnam** (`com.buymed.app.stg`) và đăng nhập tài khoản khách test.
2. Kiểm tra banner khu vực, phải khớp với kho bạn muốn xuất: kho Bắc Ninh thì khu vực **TP. Hà Nội**, kho Bình Dương thì khu vực tương ứng.
3. Ô **Tìm kiếm** → nhập **tên không dấu** (vd `thuoc tro tim`) → Enter. Không tìm theo mã SKU.
4. Bấm **+** trên thẻ sản phẩm để chọn số lượng nhỏ (1–2), rồi bấm icon **giỏ hàng** ở góc phải trên.
5. Trong giỏ, kiểm tra đúng sản phẩm và số lượng, rồi bấm **Mua Hàng**.
6. Ở màn **Thanh toán**, kiểm tra:
   - Thông tin giao hàng, phải đúng khu vực của kho.
   - Phương thức thanh toán là **Thanh toán tiền mặt (COD)**.
   - Tổng thanh toán.
7. Bấm **Đặt hàng**. Màn "Đặt hàng thành công" sẽ hiện **Mã đơn** (vd `1594924`). Ghi lại mã này, vì sau khi xác nhận, mã SO sẽ là `SOHN` + mã đơn.

Mẹo:
- Nếu màn "Thông tin xuất hoá đơn" báo mã số thuế không hợp lệ thì vẫn đặt hàng được bình thường, chỉ là đơn đó sẽ không xuất hoá đơn.
- Nếu mở app mà kẹt ở màn "Đặt hàng thành công" của đơn trước, bấm Back không thoát được, thì tắt hẳn app rồi mở lại.

### 3.1. Xác nhận đơn (Internal v2, CRM)

1. Internal v2 → **Khách hàng & đơn hàng** (CRM) → Đơn hàng (`/crm/order`) → ô **ID đơn hàng** nhập mã đơn → Áp dụng → mở đơn.
2. Bấm vào chip trạng thái **CHỜ XÁC NHẬN** → chọn **Đã xác nhận** → **Đồng ý**.
3. Tải lại trang: trạng thái thành **ĐÃ XÁC NHẬN**, dòng SO hiện mã `SOHN<mã đơn>`.

Đơn phải được xác nhận thì mới sinh mã **SO** (`SOHN<id>`) và phiếu PICK xuống kho.

---

## 4. Thao tác kho: Pick → QC → Pack → Đặt vận chuyển

### 4.1. Chuẩn bị phiếu PICK (ERP)

1. Ctrl+K, tìm mã SO để mở phiếu PICK (`/wms/HN/pick/<id>`).
2. Nếu phiếu chưa active: bấm **Active phiếu**. Lý do nhập tuỳ ý, miễn đủ **5 từ**, vd `A B C X Z`, hoặc bấm chọn một câu gợi ý.
   Trên stg, phiếu PICK hay báo lỗi (vd trang 404 "Phiếu ở trạng thái Đang xử lý"). Gặp lỗi thì cứ **tải lại trang (F5)** là được.
3. Xem zone của sub-pick, vd `ZONE-1`.

### 4.2. Pick (app kho)

1. Mở app kho → chọn kho (vd **Bắc Ninh**; nếu chạy Bình Dương thì chọn kho Bình Dương) → Phòng ban của tôi: phòng ban của kho đó (vd **Kho Hà Nội**) → **Picking**.
2. Quét mã vị trí → Nhập thủ công → nhập zone của sub-pick (vd `ZONE-1`) → Enter.
3. Trên ERP, vào phiếu PICK → Sub-pick → **Gán nhân viên** → chọn tài khoản của bạn.
4. Quay lại app → **Nhận đơn hàng mới** → **Thêm rổ**.
   Mã rổ trống lấy ở ERP → Quản lý kho → Quản lý vị trí → **Đơn vị lưu trữ → Rổ**, lọc trạng thái **Đang trống**.
5. **Quét vị trí** → nhập mã kệ (vd `FHXT1`) → **Quét SKU** → dán chuỗi QR từ mục 2 → xác nhận số lượng → **Hoàn tất** → Có.
6. Về trang chủ app → **Check out**. Phải check out khỏi zone pick thì mới vào ca QC được.

Mẹo:
- Popup "Các đơn thuộc tuyến bàn giao cần được ưu tiên" thì bấm **Đã hiểu**.
- Màn quét QR của app có nút **Nhập thủ công** để gõ hoặc dán mã.

### 4.3. QC (ERP web)

1. ERP → Outbound → **QC kiểm tra** (`/wms/HN/quality-control`).
2. Nhập trạm, vd `QC-03` → **Bắt đầu ca**.
3. Nhập **mã SO**. Nhập mã rổ sẽ báo "Không tìm thấy thông tin đơn hàng".
4. Bấm **Đã hiểu, bắt đầu QC**.
5. Màn QC không có ô nhập mà nhận dữ liệu qua dán. Copy chuỗi QR, đứng ở màn QC, bấm **Ctrl+V** rồi **Enter**. Thao tác này được tính là đã quét sản phẩm.
   **Mỗi đơn vị sản phẩm phải dùng một QR khác nhau.** Đơn số lượng 2 thì generate 2 mã (cùng Lot/HSD). Dán lại mã cũ sẽ báo "Mã QR này đã được scan. Lượt quét này không được tính". Gặp báo trùng thì cứ **generate lại thêm một lần** trên QR Generator, không tự sửa chuỗi QR.
   Ở bước pick trên app thì một QR là đủ, app tự điền đủ số lượng.
6. Bấm **Hoàn thành**, rồi **Kết thúc ca** QC.

### 4.4. Pack (app kho)

1. App kho → **Pack** → Quét mã vị trí → nhập trạm, vd `PACK-01`. Danh sách trạm ở Quản lý vị trí → Trạm làm việc.
2. **Quét mã đơn** = mã SO → **Bắt đầu Pack**.
3. Số lượng kiện: `1`.
4. **Thêm hình** 2 ảnh (trước và sau khi chèn vật lót). Trên stg chụp đại cũng được.
5. **Quét BIN**: lấy một BIN trống ở ERP → Đơn vị lưu trữ → **BIN**, lọc trạng thái **Đang trống** → nhập mã → Xác nhận. **Ghi lại mã BIN** để dùng ở bước đặt vận chuyển.
6. Bấm icon ghi chú ở góc phải trên → tick **"Tôi đã đọc những ghi chú này"** → Đóng.
7. **Hoàn tất** → Có → **Kết thúc ca**.

Nếu app báo "Vị trí chưa được tạo" rồi tự về màn Đăng nhập, nghĩa là phiên đăng nhập đã hết hạn. Đăng nhập lại rồi làm lại bước đó.

### 4.5. Đặt vận chuyển (ERP web)

1. ERP → Vận chuyển → **Đặt vận chuyển** (`/wms/HN/delivery/booking`) → quét hoặc nhập mã SO → Enter.
2. Chọn đơn vị vận chuyển là nhân viên công ty của khu vực, vd kho Bắc Ninh chọn **NV Công ty - HN 1**. Mặc định có thể đang là NTT_INTERNAL_TPHCM, phải đổi cho đúng khu vực.
3. Ô Mã BIN: nhập lại mã BIN đã quét lúc pack → Enter, phải hiện "BIN đã quét 1 / 1 kiện".
4. **Đặt vận chuyển** → Xác nhận. Màn sẽ hiện **mã vận đơn**, hãy ghi lại.
5. Nếu modal in hiện lên thì bỏ qua, không cần in thật.

Nếu ô đơn vị vận chuyển báo "Please try again later", tải lại trang rồi nhập lại BIN.

---

## 5. Giao hàng: HUB + app Go

### 5.1. Gán tài xế (Internal v2)

1. Internal → **Giao vận** → **HUB** → tìm hub của khu vực, vd "Bắc Ninh" → mở **HUB BẮC NINH**.
2. Tab **ĐÃ NHẬP KHO** → lọc theo mã vận đơn hoặc mã SO.
3. **Tick chọn đơn trước.** Nếu chưa tick, các mục trong menu Thao tác sẽ bị mờ.
4. **Thao tác** → **Gán tài xế** → chọn nhân viên giao, vd `lam.delivery.malo` → Xác nhận.
5. Đơn chuyển sang **CHỜ GIAO HÀNG**.

### 5.2. Giao hàng (app [STG] Buymed Go)

Đăng nhập app Go bằng tài khoản tài xế vừa gán.

1. Dashboard → **Delivery** (không phải Picking) → tab **Pending** → **Pick up order**. Đơn chuyển sang tab Delivering.
2. Tab **Delivering** → bấm vào **card đơn**, không bấm nút Call.
3. Cuộn xuống mục **Delivery proof image** → **Add photo** → Take a photo → chụp → **Use this photo**. Chưa có ảnh thì bấm Delivery successful sẽ không có phản hồi.
   Camera phải chờ có GPS mới cho chụp. Trên stg chụp đại cũng được.
4. **Delivery successful** → **CORRECT (I'm here)** → **OK** để xác nhận số tiền thu.
5. Nếu app hiện "You have … BIN orders to pick up": bấm **VIEW** rồi back về Home.

### 5.3. Nộp tiền COD (app Go)

1. Home → kéo xuống mục *Cash & reconciliation* → **Payment**.
2. Mở phiếu **REC** ở tab Pending payment → tick đơn → **Submit payment** → xác nhận.
3. Phiếu chuyển sang **Pending reconciliation**.

---

## 6. Đối soát (đến đây đơn hoàn tất)

### 6.1. Đối soát tài xế (Internal v2)

1. Giao vận → **Đối soát** → **Hub - Tài xế**.
2. Mở phiên, mã phiên trùng với mã REC trên app.
3. Bấm **ĐỐI SOÁT** → Xác nhận. Màn báo "Đối soát phiên thành công".

### 6.2. Nộp kế toán (app Go)

1. Back về Home → **Accounting Reconciliation** → tab **PENDING PAYMENT** → mở phiếu.
2. Tick **Select all**. Tick riêng dòng đơn đôi khi không ăn.
3. **Submit payment** → OK.

### 6.3. Cập nhật phiếu nộp tiền (Internal v2)

1. Giao vận → Đối soát → **Hub - Kế toán**.
2. Mở phiếu ở trạng thái Chờ đối soát.
3. **Số tiền nộp** = đúng tổng tiền của đơn → **CẬP NHẬT** → Xác nhận.

### 6.4. Đối soát HUB (Internal v2, menu lớn **Kế toán**)

Lưu ý: mục này nằm trong menu **Kế toán**, không phải Marketing.

1. Kế toán → **Danh sách phiên đối soát HUB**.
2. Lọc theo mã phiên → Áp dụng → bấm vào mã phiên.
3. **Số tiền thực nhận** = đúng tổng tiền → **BẮT ĐẦU ĐỐI SOÁT** → Xác nhận.
4. Phiên chuyển sang **Đã đối soát**. Đến đây đơn đã hoàn tất.

---

## Tóm tắt thứ tự

| # | Bước | Ở đâu |
|---|---|---|
| 1 | Đặt đơn | App [STG] Buymed Vietnam |
| 2 | Xác nhận đơn để có SO | Internal → CRM |
| 3 | Active phiếu PICK, gán nhân viên | ERP |
| 4 | Pick (zone, rổ, kệ, QR) → check out | App kho |
| 5 | QC (trạm, mã SO, dán QR) → kết thúc ca | ERP |
| 6 | Pack (trạm, kiện, 2 ảnh, BIN, ghi chú) → kết thúc ca | App kho |
| 7 | Đặt vận chuyển (NV Công ty - HN 1, BIN) | ERP |
| 8 | Gán tài xế | Internal → Giao vận → HUB |
| 9 | Pick up → giao thành công → nộp tiền | App Go |
| 10 | Đối soát tài xế | Internal → Hub - Tài xế |
| 11 | Nộp kế toán | App Go → Accounting |
| 12 | Cập nhật số tiền nộp | Internal → Hub - Kế toán |
| 13 | Đối soát HUB → Đã đối soát | Internal → Kế toán |

---

## 7. Cho Claude chạy tự động luồng này

Phần này dành cho người muốn giao cả luồng cho Claude (Claude desktop app, tab **Code**). Claude đọc file này rồi tự bấm trên web (browser pane) và trên điện thoại (qua adb).

### 7.1. Chuẩn bị (người làm, trước khi giao Claude)

1. **Kết nối PC với điện thoại test chung** theo **mục 1** (adb + scrcpy, USB hoặc Wi-Fi). Kiểm tra `adb devices` thấy máy. Đây là phần setup chính cần làm.
2. **Đăng nhập:** tự đăng nhập tài khoản internal (SSO stg) trên trình duyệt Claude và tài khoản khách / kho / tài xế trên app. Claude không gõ mật khẩu/OTP. Claude báo cần đăng nhập ở đâu thì bạn đăng nhập ở đó rồi bảo Claude chạy tiếp.
3. Tạo script chụp màn hình điện thoại `C:\qa-tools\shot.ps1` (làm 1 lần), nội dung:

```powershell
param([string]$Name = "shot")
$env:Path = [Environment]::GetEnvironmentVariable('Path','User') + ';' + [Environment]::GetEnvironmentVariable('Path','Machine')
$dir = Join-Path $env:TEMP "qa-phone"
New-Item -ItemType Directory -Force $dir | Out-Null
$out = Join-Path $dir "$Name.png"
Start-Process -FilePath adb -ArgumentList 'exec-out','screencap','-p' -RedirectStandardOutput $out -NoNewWindow -Wait | Out-Null
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile($out)
$w = 540; $h = [int]($img.Height * $w / $img.Width)
$bmp = New-Object System.Drawing.Bitmap $w, $h
$g = [System.Drawing.Graphics]::FromImage($bmp); $g.DrawImage($img, 0, 0, $w, $h); $g.Dispose(); $img.Dispose()
$small = Join-Path $dir "$Name-s.png"
$bmp.Save($small, [System.Drawing.Imaging.ImageFormat]::Png); $bmp.Dispose()
$small
```

### 7.2. Câu lệnh mẫu giao cho Claude

> Đọc file `huong-dan-luong-full-don-VN-stg.md`, chạy full 1 đơn: SKU `MEDX.AQQQ72AX` (Thuốc Trợ Tim), số lượng 2, kho Bắc Ninh, COD. Đặt hàng luôn không cần hỏi. Gộp thao tác, chỉ chụp màn hình ở điểm cần kiểm tra.

### 7.3. Quy tắc cho Claude (bắt buộc)

- **Chỉ thao tác trên stg** (host có `stg`). Không mở production, kể cả chỉ xem.
- **Không tự sửa config kho** (cấu hình kho, zone/vị trí, tuyến, giữ hàng…). Cần đổi thì hỏi người dùng.
- Không gõ mật khẩu/OTP. Gặp trang đăng nhập thì dừng, nhờ người dùng đăng nhập.
- Không bấm in thật (modal in phiếu giao thì bỏ qua). Không bấm nút gọi (Call) trong app Go.
- Chỉ dùng SKU test, số lượng nhỏ. Đơn test COD được đặt luôn không cần hỏi.
- QR bị báo trùng thì **generate lại** trên QR Generator, không tự sửa chuỗi QR hay giá trị input.
- Gộp nhiều thao tác vào một lệnh, chỉ chụp màn hình ở điểm quyết định (dialog, kết quả, hoặc khi tap có vẻ không ăn).

### 7.4. Mẹo kỹ thuật cho Claude

**Điện thoại (adb, PowerShell):**
- Trước mỗi lệnh adb, nạp lại PATH: `$env:Path = [Environment]::GetEnvironmentVariable('Path','User') + ';' + [Environment]::GetEnvironmentVariable('Path','Machine')`.
- Chụp: `& C:\qa-tools\shot.ps1 <tên>` → ảnh 540px. **Toạ độ tap = toạ độ trên ảnh × 2** (máy test 1080x2340).
- Gõ chữ: `adb shell input text "..."`. Enter: `adb shell input keyevent 66`. Back: `keyevent 4`.
- Mở app: `adb shell monkey -p <package> -c android.intent.category.LAUNCHER 1`. Tắt app: `adb shell am force-stop <package>`.
  Package: khách `com.buymed.app.stg`, kho `com.buymed.warehouse.stg`, Go `com.buymed.go.stg`.
- Mọi màn quét mã trên app đều có **Nhập thủ công**: tap vào đó, gõ mã, Enter.
- Toạ độ đã dùng trên máy test chung (toạ độ thật, 1080x2340):

  | Màn | Nút | Toạ độ |
  |---|---|---|
  | App kho, chọn kho / phòng ban | Chọn | 540 2112 |
  | App kho, home | Picking / Pack | 200 856 / 540 1462 |
  | Màn quét mã | Nhập thủ công | 540 1526 |
  | Pick | Nhận đơn hàng mới / Check out | 540 1964 / 540 2114 |
  | Pick | Thêm rổ / Quét vị trí / Hoàn tất | 892 442 / 800 2112 / 278 2112 |
  | Dialog Có/Không | Có | 782 1312 |
  | Dialog "Đã hiểu" | Đã hiểu | 540 1424 |
  | Pack | Quét mã đơn / Bắt đầu Pack / Kết thúc ca | 540 1870 / 540 2112 / 540 2020 |
  | Camera (Thêm hình) | Chụp / OK | 540 1940 / 782 2102 |
  | App Go, home | Delivery | 794 868 |
  | App Go, đơn | Delivery successful | 794 2136 |
  | App Go, dialog OK | OK | 782 1432 |

  Màn có thể xê dịch theo nội dung, nên luôn chụp kiểm tra ở các bước quan trọng.

**Web (browser pane):**
- Màn **QC** không có ô nhập. Dán QR bằng cách bắn sự kiện paste rồi Enter trong trang:

```js
const qr='<chuỗi QR>';
const dt=new DataTransfer(); dt.setData('text/plain',qr);
(document.activeElement||document.body).dispatchEvent(new ClipboardEvent('paste',{clipboardData:dt,bubbles:true,cancelable:true}));
await new Promise(r=>setTimeout(r,500));
const o={key:'Enter',code:'Enter',keyCode:13,which:13,bubbles:true};
(document.activeElement||document.body).dispatchEvent(new KeyboardEvent('keydown',o));
(document.activeElement||document.body).dispatchEvent(new KeyboardEvent('keyup',o));
```

- Ô nhập số tiền: Hub - Kế toán là `input[name=bankAmount]`, Đối soát HUB là `#accountantAmount`. Focus rồi chọn hết trước khi gõ, để tránh dính số 0 ở đầu.
- Ctrl+K trên ERP mở ô **Tìm chứng từ**. Nếu gõ không vào, focus ô `input` trong dialog rồi gõ lại.
- Phiếu PICK báo 404 / "Đang xử lý" thì chờ vài giây rồi tải lại trang.
- Gán tài xế ở HUB: phải tick đơn trước, rồi mới mở **Thao tác → Gán tài xế**.
