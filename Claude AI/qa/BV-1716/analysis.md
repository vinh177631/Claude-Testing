# BV-1716: [VN][WMS] QC Lot Expiry date control — phân tích (2026-12-11)

Nguồn: description ticket, 10 comment (06/10 → 08/12), parent BV-1413, tab "Các Lệnh Transfer" của sheet QC
(`1NBzHerd9iG7oQ61CuzMCLBN3oEJdRJ_xoeMfghYSbBY`, gid 837583861). VN chưa có mirror source → không đối chiếu code.
Ảnh trong comment (blob) không đọc được.

## 1. Tóm tắt

- **Ticket:** WMS VN quản lý tồn 2 lớp độc lập — tồn vị trí (WH → Zone → Shelf → Location → SKU) và tồn lot
  (WH → SKU → Lot-Expiry). Nguyên tắc: **tồn vị trí = tồn lot**. Mọi lệnh internal transfer phải mang/kế thừa lot-date.
  Trạng thái: IN QC. Môi trường test: kho HN, `internal.v2-stg.thuocsi.vn`.
- **ADD:** Lot-Expiry Control theo kho (True: khác WH bắt buộc lot, cùng WH không bắt buộc; False: không bắt buộc
  nhưng có nhập thì validate). Validation Mode Warning/Reject khi lot không có trong Lot Master. Lot chốt tại QC
  (không phải lúc pick). Lot undefined cho hàng Missing, tự cập nhật sau audit.
- **Rule giữ nguyên cần regression:** luồng PUT, PICK/QC/PACK, Return, Damage, RO, TO giữa kho — tồn số lượng
  không được lệch so với trước khi có lot.
- **Ngoài scope (đề xuất):** WH-TRANSFER → WH-DAMAGE (anh Thi/Duy đã confirm skip giai đoạn này);
  các kho "Không sử dụng" trong danh mục.
- **Cần cấu hình:** Lot-Expiry Control từng kho, Validation Mode — chưa biết vị trí trên stg (explore).

## 2. Rà sheet "Các Lệnh Transfer" — lỗ hổng

| # | Dòng sheet | Vấn đề | Đề xuất |
|---|---|---|---|
| S1 | 34 MISSING→MAIN, 35 MISSING→LOST, 38 LOST→LOST-FINAL | Trống status. Đây là toàn bộ AC-MIS-03/04 + rule chị Hạnh (quét QR / chọn lot đã mất) | Test ưu tiên 1 (TC43–TC50) |
| S2 | 19 QC→DAMAGE | `Skip` nhưng AC-DMG-01 yêu cầu đích danh | Bỏ Skip, test TC29 |
| S3 | 45 LIQUIDATE→DEMOLISHED | `Fail` "không chuyển tồn lot" — chưa có link bug, chưa retest | Log bug / retest TC39 |
| S4 | 31 DAMAGE→MAIN-WRONG, 47 MAIN-WRONG→PACK>DELI | `Pass` nhưng note còn bug; comment 08/12 báo fixed | Retest TC38, TC53–TC56, chấm lại theo lần chạy mới |
| S5 | 53 DELIVERY→VENDOR | `Pass` nhưng note "deli không callback về kho" | Mâu thuẫn — retest TC60 |
| S6 | 5 IB→IB-WRONG | Issue "Sai tồn Lot date" không có trong list fixed trên Jira | Retest TC14 |
| S7 | 4, 21, 27, 53 | `Pass` không có link bằng chứng | Bổ sung link lệnh + tồn lot trước/sau |
| S8 | 26 DELIVERY→MAIN | Sheet: "hư hỏng tại Delivery"; ticket: **hủy** tại Delivery (AC-CX-03) | Q12 |
| S9 | 46/47 | Sheet `→ PACK → DELIVERY`; ticket `→ DELIVERY` trực tiếp | Q4 |
| S10 | 11 MAIN→PACK | Không có trong ticket | Giữ như regression, hỏi Q4 |
| S11 | 4 IB→DAMAGE | Ý nghĩa sheet "trả hàng cho NCC"; ticket "hàng hư/nhận nhầm tại IB" | Chỉnh text sheet |
| S12 | Toàn bộ | Chỉ chấm Pass/Fail theo cặp kho, **không ghi tồn lot trước/sau (+/−/=)** — mà đó là expected của hầu hết AC | Bộ TC mới bắt buộc ghi số trước/sau |
| S13 | — | Không có dòng cho: Lot-Expiry Control True/False, Validation Mode, PUT thiếu → Cycle Count, PUT hàng dư QC, kế thừa khi lot trống, audit một phần location | TC01–TC09, TC13, TC18, TC50, TC62 |
| S14 | 22 PACK→NEAR-EXPIRE | Skip vì 6 năm chưa phát sinh; BR 2.5 vẫn liệt kê | Q11, để Low |

## 3. Mâu thuẫn logic trong ticket

1. **AC-DMG-05**: gọi là "vùng non-lot" nhưng bắt lệnh phải có Lot. (Q1)
2. **Lot ở QC chưa chốt**: AC-OUT-01 nói tồn lot vẫn ở Main tới khi QC chốt, nhưng AC-DMG-01/02 nói QC→DAMAGE/NEAR-EXPIRE
   làm "tồn lot QC giảm", AC-MIS-02 nói QC→MISSING làm "tồn lot **Main** giảm", còn chị Hạnh nói QC→MISSING ghi **lot undefined**
   ở WH-MISSING. Ba câu cho ba đáp án khác nhau về cùng một câu hỏi: hàng đang ở QC chưa chốt lot thì trừ lot của kho nào. (Q2, Q3)
3. **AC-MIS-01**: "tồn Main giảm ở mức số lượng, lot giữ nguyên" → ngay sau lệnh, tồn vị trí ≠ tồn lot tại Main,
   trái nguyên tắc cốt lõi cho tới khi Cycle Count. Cần biết khoảng lệch này có được chấp nhận và hiển thị ở đâu. (Q2)
4. **AC-ST-02** MAIN→INBOUND chỉ nói Main giảm, không nói IB tăng — IB là kho có lot. (Q15)
5. **AC-X-04** "kế thừa kể cả khi trống dữ liệu" — trống kế thừa thành trống hay undefined? (Q7)

## 4. Message to BA

> Hi anh/chị, em đang test BV-1716 (Lot-Expiry Control, kho HN stg). Nhờ anh/chị chốt giúp các điểm sau:
>
> **Q1.** AC-DMG-05 ghi "phân loại trong vùng non-lot" nhưng lại yêu cầu lệnh phải có Lot. WH-DAMAGE và các kho con
> (DEMOLISHED/LIQUIDATE/MAIN-WRONG/COMPENSATION-EMP) là kho có quản lý lot hay không? Lệnh có bắt buộc lot không?
>
> **Q2.** Hàng thiếu tại QC (QC→MISSING): AC-MIS-02 nói tồn lot Main giảm; comment chị Hạnh nói ghi vào lot "undefined"
> ở WH-MISSING. Expected cuối là gì? Tương tự MAIN→MISSING (AC-MIS-01) — trong lúc chờ Cycle Count, tồn vị trí ≠ tồn lot
> ở Main có được chấp nhận không, và chênh lệch hiển thị ở đâu?
>
> **Q3.** Hàng đang ở QC (đã pick, chưa QC xong) bị chuyển DAMAGE / NEAR-EXPIRE / hủy về MAIN: trừ lot ở kho nào
> (Main hay QC), lot lấy từ đâu (scan lúc báo lỗi)?
>
> **Q4.** Luồng trả Seller/MEDX: anh Thi đã chốt trên Teams (07/12) là RO nguồn MAIN-WRONG chỉ trừ tồn lot ở MAIN-WRONG,
> các khâu QC/PACK/DELIVERY skip, lot nhập ở bước PICK rồi các lệnh sau kế thừa. Nhờ anh/chị xác nhận: RO nguồn
> INBOUND-WRONG (trả MEDX) có đi đúng rule này không? MAIN→PACK (hư hỏng tại Pack) có thuộc scope không?
>
> **Q5.** Lot-Expiry Control: cấu hình ở màn nào, kho HN đang True hay False từng kho con? "Khác WH" nghĩa là khác kho con
> (WH-MAIN vs WH-QC) hay khác kho vật lý (HN vs BD)?
>
> **Q6.** Validation Mode Warning/Reject: cấu hình ở đâu, mặc định trên stg là gì? "Exception" xem ở màn nào?
>
> **Q7.** AC-X-04 "kế thừa kể cả khi trống dữ liệu": lệnh nhận hiển thị lot trống hay "undefined"? Có được hoàn thành không?
>
> **Q8.** Audit chỉ một phần location của SKU (comment anh Dương 06/10, issue AUDIT-MAIN-915 ngày 12/10): tồn ở location
> không audit bị đẩy vào "lô chưa xác định". Đây là đúng thiết kế hay bug?
>
> **Q9.** SP có 2 lot-date không tạo được yêu cầu trả hàng Internal → WMS (comment 06/10): đã xử lý chưa, expected là gì?
>
> **Q10.** AC-IN-05 / AC-MIS-01 "đẩy SKU lên ưu tiên Cycle Count": xem kết quả ở màn nào?
>
> **Q11.** PACK→NEAR-EXPIRE có trong mục 2.5 nhưng không có trong AC-DMG-02. Có cần test không?
>
> **Q12.** DELIVERY→MAIN là hủy đơn tại Delivery (AC-CX-03) hay hàng hư tại Delivery? Hai trường hợp có xử lý lot khác nhau không?
>
> **Q13.** Kho Control=False mà user có nhập lot: validate những gì (lot có trong Lot Master, HSD khớp lot, HSD > hôm nay)?
>
> **Q14.** Luân chuyển TO giữa kho (DELIVERY → WH-TRANSFER → INBOUND kho đích): lot có kế thừa sang kho đích không?
>
> **Q15.** AC-ST-02 MAIN→INBOUND: tồn lot IB có tăng tương ứng không?
>
> **Q20.** Migrate data cho SKU thiếu lot-date (đang demo trên stg, 09/12): có thuộc BV-1716 không? Sau migrate,
> tồn đang nằm ở "lot không xác định" chuyển sang lot thật theo rule nào?
>
> **Q21.** Khi giữ hàng (reserve) mà giao dịch đã có lot-date, có giữ tồn theo lot không (anh Quang hỏi 04/12, chưa thấy chốt)?
>
> **Q22.** AC-MIS-04 (kiểm kê xong thì tồn vị trí = tồn lot) nghiệm thu bằng audit cũ (AUDIT-MAIN) hay phiên kiểm
> Lot-Expiry mới (AUDITLE, BV-2752)? Nếu là BV-2752 thì TC kiểm kê của BV-1716 chỉ kiểm phần chuyển tồn sau đồng bộ.
>
> Em cảm ơn!

Câu hỏi chỉ dùng nội bộ QC (edge case, sẽ gửi khi có hành vi stg): Q16 (lot đúng nhưng HSD nhập sai), Q17 (số lượng theo lot
vượt tồn lot nguồn), Q18 (lot đã hết hạn có PUT vào WH-MAIN được không).

## 5. Bảng AC → TC

| AC / nguồn | TC |
|---|---|
| BR-2 tồn vị trí = tồn lot | TC65 (+ kiểm ở mọi TC) |
| BR-3.1 Control=True khác WH bắt buộc lot | TC01, TC03 |
| BR-3.1 cùng WH không bắt buộc | TC02 |
| BR-3.2 Control=False | TC04, TC05 |
| AC-X-01 Validation Mode | TC06, TC07, TC21 |
| AC-IN-01 | TC10, TC11 |
| AC-IN-02 | TC12 |
| AC-IN-03 | TC14 |
| AC-IN-04 | TC15 |
| AC-IN-05 | TC13 |
| AC-ST-01 | TC02 |
| AC-ST-02 | TC17 |
| AC-X-02 | TC18, TC41 |
| AC-OUT-01 | TC19 |
| AC-OUT-02 | TC20, TC23 |
| AC-OUT-03 | TC22 |
| AC-CX-01/02/03 | TC25 / TC26 / TC27 |
| AC-DMG-01 | TC28, TC29 |
| AC-DMG-02 | TC30, TC31 |
| AC-DMG-03 | TC32 |
| AC-DMG-04 | TC33 |
| AC-DMG-05 | TC34–TC37 |
| AC-MIS-01/02/03/04 | TC43 / TC44 / TC46 / TC49 |
| Comment Hạnh 06/10 (undefined, Missing-Lost) | TC44, TC45, TC46, TC47 |
| AC-RET-01/02 | TC51 / TC52 |
| AC-RO-01 | TC55 |
| AC-RO-02 | TC57, TC58 |
| AC-X-04 kế thừa | TC22, TC39, TC40, TC48, TC61, TC62, TC63, TC64 |
| Retest bug fixed 04/12–08/12 | TC03, TC16, TC24, TC38, TC53, TC54, TC56, TC60 |
| Comment Dương 06/10 (2 lot-date) | TC59 |
| Issue audit một phần location | TC50 |

Mọi AC trong ticket đều có ít nhất một TC High/Medium.

## 7. Đối chiếu issue Jira + Teams (v3, 2026-12-11)

Nguồn: comment Jira của QC (12/10 → 08/12); Teams nhóm "Tech (Nội bộ) - QC & Tech", "Lot Date",
"Tech (Nội bộ) - Warehouse/Log" (03/12 → 10/12, lọc theo từ khoá lot / lotdate / lot không xác định).

### 7.1 Issue QC đã note trên Jira

| Ngày | Issue | Trạng thái theo Jira/Teams | TC |
|---|---|---|---|
| 12/10 | Audit một phần location → tồn location không audit bị đẩy sang lô chưa xác định | Chưa thấy kết luận | TC50 (Q8, Q22) |
| 04/12 | Modal hoàn thành QC IB duplicate dòng SKU | Fixed 08/12 | TC16 |
| 04/12 | Lot-date chưa tự fill sau khi quét QR | Fixed 08/12 | TC03 |
| 04/12 | SO/RO chưa out kho Deli (logistic giao nhưng không callback) | Fixed 08/12; trước đó 03/12 vẫn kẹt | TC24, TC60 |
| 04/12 | Phiếu Pick RO chưa validate lot-date (INBOUND-WRONG) | Fixed 08/12 | TC53, TC57 |
| 08/12 | Phiếu Damage chưa kế thừa lot từ phiếu Return | Fixed STG; QC verify OK trên Teams 08/12 | TC38 |
| 08/12 | Pick RO: load list lot MAIN-WRONG, scan SKU, lot vào lệnh MAIN-WRONG → PACK | Fixed STG 08/12 | TC53–TC56 |

### 7.2 Phát hiện mới từ Teams (chưa có trong v2)

| # | Nội dung | Ảnh hưởng |
|---|---|---|
| T1 | **Đang mở (10/12):** LIQUIDATE tồn 5, chuyển 2 sang DEMOLISHED, lệnh báo thành công có lot nhưng tồn lot LIQUIDATE vẫn 5. Chưa thấy dev trả lời. Lệnh IT 889151, SKU MEDX.AQQQ72AX | TC39: expected cụ thể 5 → 3; nếu còn thì Fail + log bug |
| T2 | Rule RO (anh Thi 07/12): RO nguồn MAIN-WRONG chỉ trừ tồn lot MAIN-WRONG; QC/PACK/DELIVERY skip. Anh Quang: lot nhập ở PICK, lệnh sau kế thừa | TC55, TC56 sửa expected; Q4 thu hẹp |
| T3 | Công thức (anh Quang 04/12): **Tồn MAIN = Tồn lot-date − Tồn lot chờ chốt tại QC**. Hàng đã pick chưa QC hiển thị riêng ở "chờ chốt tại QC" | TC19 sửa expected; trả lời một phần Q3 |
| T4 | "Lot không xác định": tồn có trước khi bật lot-date nằm ở lot này. Đơn mới có PICK_LOT_SYNC và trừ đúng lot không xác định; đơn cũ (giữ hàng 25/11, trước khi build) đi luồng cũ, trừ đúng, không âm (QC verify 10/12) | Thêm TC67 (đơn cũ), TC68 |
| T5 | Bug 08/12 (anh Quang): SKU chỉ có tồn lot không xác định, transfer bớt thì MAIN tự cân bằng lot-date dù chưa có lot nào. Anh Thi báo fixed 09/12 | TC68 retest |
| T6 | Màn chi tiết tồn lot-date SKU đã lên FE mới (04/12); UI mất chữ, xin hiện công thức từng ô (07/12, báo fixed) | Thêm TC69 (UI) |
| T7 | Migrate data cho SKU thiếu lot-date, demo trên stg (09/12) | Q20 |
| T8 | Giữ hàng theo lot khi giao dịch đã có lot (anh Quang hỏi 04/12) | Q21 |
| T9 | Kiểm kê Lot-Expiry (AUDITLE-MAIN, PDA) là ticket riêng **BV-2752**. Các lỗi đang bàn: không đồng bộ được (AUDITLE-MAIN-5, -7), lot mới đếm thiếu, không tự tạo lệnh DAMAGE (dev đang sửa thành đề xuất), đang kiểm thì chặn put/pick, hủy hàng thay vì chốt QC thì đồng bộ L2 bị chặn | **Ngoài scope BV-1716.** TC49/TC50 chỉ kiểm phần tồn lot sau đồng bộ. Q22 |
| T10 | TO nhận IB lot-date OK (09/12); luồng DAMAGE của TO và WH-TRANSFER chưa đi | TC63 giữ; WH-TRANSFER → DAMAGE vẫn Skip |
| T11 | Hàng hết hạn sẽ tự tạo phiếu Damage — dev chưa làm (10/12) | Ngoài scope hiện tại, không viết TC |

## 6. Tự rà soát (v1 → v2)

Lỗ hổng tìm thấy ở bản nháp v1 và đã sửa trong bản CSV:

1. v1 chỉ kiểm "lệnh tạo thành công" → **v2 mỗi TC kiểm số**: tồn lot nguồn/đích trước–sau và tồn vị trí, vì đây là
   expected thật của AC (+/−/=). Bỏ được kiểu "Pass không bằng chứng" của sheet cũ.
2. v1 gộp DAMAGE → 4 kho con trong 1 TC → tách TC34–TC37 (một TC một hành vi; 1 đích lỗi không che 3 đích còn lại).
3. v1 viết QC→DAMAGE/NEAR-EXPIRE/MISSING với expected "QC giảm" cứng → phát hiện mâu thuẫn với AC-OUT-01
   (lot chưa chốt ở QC) → đổi sang expected theo giả định + `Cần confirm: Q2/Q3`, executor chấm `Need confirm` nếu lệch.
4. v1 thiếu case âm cho Control=True → thêm TC01 (thiếu lot bị chặn), TC09 (vượt tồn lot), TC21 (QC scan lot không có tồn).
5. v1 bỏ sót các bug dev đã fix 04/12–08/12 → thêm TC retest riêng, vì sheet cũ chấm Pass trước khi fix.
6. v1 không có kiểm bất biến cuối chuỗi → thêm TC65 (tồn vị trí = tồn lot cho mọi SKU test sau khi chạy xong).
7. TC ngoài AC (TC08, TC09, TC42, TC66) gắn `[Ad-hoc]`, Priority Low, có Q tương ứng.
8. Thứ tự chạy theo ưu tiên đã chốt: lỗ hổng sheet trước (TC43–TC50, TC29, TC39, retest), rồi Control/Validation, rồi phần còn lại.
