# BV-1716: issue tracker (cập nhật 2026-12-11)

Gộp từ tracker của QC (9 dòng) + đối chiếu comment Jira, sheet "Các Lệnh Transfer", Teams.
Dòng 10–11 là issue có trong sheet/Teams nhưng tracker chưa có.

| # | Ngày log | Mô tả lỗi | Luồng | Nguồn | Trạng thái | Ghi chú | TC |
|---|---|---|---|---|---|---|---|
| 1 | 2026-10-12 | Audit theo vị trí (AUDIT-MAIN-915) chỉ 2/3 location của SKU; sau khi hoàn thành, tồn ở location không audit bị đẩy vào lô chưa xác định | Kiểm kê | Comment BV-1716 | Chưa rõ | Không thấy ghi nhận fix; cần xác nhận với anh Thi. Có thể thuộc BV-2752 (kiểm kê Lot-Expiry) — Q8, Q22 | TC50 |
| 2 | 2026-12-04 | Modal hoàn thành QC IB bị duplicate line SKU | Nhập (QC IB) | Comment BV-1716 | Đã fix | Fixed 08/12 — cần retest | TC16 |
| 3 | 2026-12-04 | Lot-date chưa tự fill sau khi quét QR sản phẩm | Cắt ngang | Comment BV-1716 | Đã fix | Fixed 08/12 — cần retest | TC03 |
| 4 | 2026-12-04 | SO/RO chưa out được kho Deli (Logistic đã giao nhưng không callback về Kho) | Xuất / RO | Comment BV-1716 | Đã fix | Fixed 08/12 — cần retest; trùng sheet dòng 53 | TC24, TC60 |
| 5 | 2026-12-04 | Phiếu Pick RO chưa validate lot-date | Trả Seller (RO) | Comment BV-1716 | Đã fix | Fixed 08/12 — cần retest | TC53, TC57 |
| 6 | 2026-12-08 | Phiếu Damage chưa kế thừa lot-date từ phiếu Return | Hư hỏng | Comment BV-1716 | Đã fix | Fixed STG 08/12; QC verify OK trên Teams 08/12 | TC38 |
| 7 | 2026-12-08 | Phiếu Pick RO: chưa load list lot-date của SKU ở WH-MAIN-WRONG, chưa hỗ trợ Scan SKU, lệnh Transfer WH-MAIN-WRONG → WH-PACK chưa có lot-date | Trả Seller (RO) | Comment BV-1716 | Đã fix | Fixed STG 08/12 — cần retest | TC53–TC55 |
| 8 | 2026-12-10 | WH-LIQUIDATE có tồn 5, IT chuyển 2 sang WH-DEMOLISHED báo thành công có lot-date, nhưng tồn lot WH-LIQUIDATE vẫn là 5 | Hư hỏng (phân loại) | Teams, nhóm QC & Tech | Đang chờ dev | Retest 11/12 vẫn lỗi: INTERNAL-889151, SKU MEDX.AQQQ72AX. L2 WH-LIQUIDATE = 5, WH-DEMOLISHED = 2 → tổng lot lệch +2 so với tồn số lượng. **Chưa log lên Jira**. Claude retest 11/12 (chỉ xem): L1 LIQUIDATE 3 / L2 5 (+2); L1 DEMOLISHED 3 / L2 2 (−1); tổng L1 285 / L2 286. Lot A ở DEMOLISHED = 0 → lệnh không trừ nguồn, không cộng đích. **Loại giả thuyết Force**: 889153 (NEAR-EXPIRE → DEMOLISHED) cũng Force mà chuyển lot đúng. Màn Tồn Lot-Date báo "0 lệch" vì chỉ đối chiếu WH-MAIN | TC39 (Fail) |
| 9 | | Lot date sai sau khi pick RO không qua bước QC (WH-MAIN-WRONG → WH-PACK → WH-DELIVERY) | Trả Seller (RO) | Tracker Google Sheet, dòng 47 | Chưa rõ | Rule chốt 07/12 (anh Thi): RO nguồn MAIN-WRONG chỉ trừ tồn lot MAIN-WRONG, QC/PACK/DELIVERY skip. Có thể nằm trong fix #7 — cần retest | TC56 |
| 10 | (sheet dòng 5) | WH-INBOUND → WH-INBOUND-WRONG: sai tồn lot-date | Nhập (trả NCC) | Sheet "Các Lệnh Transfer", cột Issue | Chưa rõ | Không có trong danh sách fixed trên Jira; tracker chưa có | TC14 |
| 11 | 2026-12-08 | SKU chỉ có tồn ở lot không xác định, transfer bớt thì WH-MAIN tự cân bằng lot-date dù chưa có lot nào | Cắt ngang | Teams, nhóm Lot Date (anh Quang báo) | Đã fix | Anh Thi báo fixed 09/12 — cần retest | TC68 |
| 12 | 2026-12-11 | DEMOLISHED → VENDOR không trừ tồn lot DEMOLISHED | Hư hỏng (huỷ/trả) | Claude phát hiện khi retest #8 | Mới | INTERNAL-889154, MEDX.AQQQ72AX lot B, 1 cái. Kỳ vọng lot B DEMOLISHED = 1, thực tế 2 | TC71 (Fail) |
| 13 | 2026-12-11 | Nút chọn kho ở màn Tồn Lot-Date ghi "5 kho · 0 lệch" dù LIQUIDATE/DEMOLISHED đang lệch | UI | Claude phát hiện khi retest #8 | Cần BA | Chỉ đối chiếu WH-MAIN; dễ làm QC/kho hiểu nhầm | TC69 (Need confirm) |

| 14 | 2026-12-11 | LOST → LOST-FINAL không trừ tồn lot ở WH-LOST | Missing | Claude chạy TC48 | Mới | INTERNAL-889161, MEDX.AQQQ72AX lot B, 1 cái. WH-LOST vẫn lot B = 1; LOST-FINAL không có lô. Cùng dạng #8, #12 | TC48 (Fail) |
| 15 | 2026-12-11 | Màn Tồn Lot-Date không liệt kê WH-MISSING (nhưng có WH-LOST) | UI | Claude chạy TC47 | Cần BA | Lot ở MISSING chỉ thấy qua dropdown lô khi tạo lệnh. Gộp hỏi BA cùng #13 | TC69 |

Lệnh Claude tạo trên stg 11/12 (SKU MEDX.AQQQ72AX, lot B, 1 cái): 889159 MAIN → MISSING, 889160 MISSING → LOST, 889161 LOST → LOST-FINAL.
**Cập nhật 16:29:47 — HOÀN TẤT:** Kế toán → đối soát HUB REC/HUBBACNINH/H61AXH, số tiền thực nhận 1.300.000 → Đã đối soát (bởi Nguyễn Thế Vinh). Đơn SOHN1594916 đã chạy xong luồng đầy đủ.

**Cập nhật 16:30:** Hub - Kế toán: H61AXH cập nhật Số tiền nộp 1.300.000. Kế toán → Danh sách phiên đối soát HUB: đã mở REC/HUBBACNINH/H61AXH (Chờ đối soát, tab Chờ đối soát 1 đơn). Dừng chờ hướng dẫn.

**Cập nhật 16:26:** Đối soát tài xế phiên 9Q1AXH xong ("Đối soát phiên thành công"). App Go: nộp kế toán phiếu H61AXH 1.300.000đ (16:25:53). Internal Hub - Kế toán: H61AXH đang CHỜ ĐỐI SOÁT. Dừng chờ hướng dẫn.

**Cập nhật 16:19:** App Go (lam.delivery.malo): Pick up order → giao thành công SOHN1594916-F lúc 16:17 (1 ảnh, COD 1.300.000đ). Nộp tiền phiếu REC 9Q1AXH (HUBBACNINH) 1.300.000đ → Pending reconciliation. Đang dừng chờ hướng dẫn bước đối soát.

**Cập nhật gán tài xế:** HUB BẮC NINH, SOHN1594916-F (2R9VLUKYVL) gán `lam.delivery.malo`, đơn chuyển ĐÃ NHẬP KHO → CHỜ GIAO HÀNG. Bước tiếp: app [STG] Buymed Go (adb đang mất kết nối).

**Cập nhật 15:58:** Đặt vận chuyển SOHN1594916: NV Công ty - HN 1, 1 kiện 0.40 kg, BIN BINHN05D168, mã vận đơn 2R9VLUKYVL (15:57:58). Không sinh lệnh chuyển tồn mới; Location và lot WH-DELIVERY vẫn 1, MAIN L1 = L2 = 273. Lần đầu mở phiếu, API shipping-service trả 500 ("Please try again later"); tải lại thì được.

**Cập nhật 15:52:** Pack xong trên app (trạm PACK-01, 1 kiện, 2 ảnh, BIN BINHN05D168) → PACK-889169 WH-PACK → WH-DELIVERY lot A 01/12/2030, 1. Location và lot WH-DELIVERY = 1, WH-PACK = 0. Đã kết thúc ca PACK-01. Còn bước bàn giao vận chuyển.

**Cập nhật 15:38:** QC xong tại QC-03 → PICK_LOT_SYNC-889166 (MAIN → QC, lot A 01/12/2030, 1) và QC-889167 (QC → PACK, lot A, 1).
MAIN L1 273 / chờ chốt 0 / L2 273, lot A2030 85. WH-PACK L1 1, lot A = 1. TC19, TC20 Pass. Phiếu đang Chờ đóng gói.
Lưu ý: WH-DAMAGE L1 0 nhưng L2 lot = 1; DAMAGE-OF-EMP L1 1 nhưng không có lot → có thể IT 889136 (TC41) cũng không trừ/cộng lot, cần xem lại TC41.

Đơn SO test (tạm dừng 11/12 14:45, sau PICK, chưa QC): đơn app 1594916 → **SOHN1594916**, PICK 1057416 / sub-pick 810408,
rổ DCTRO002, kệ FHXT1, 1 Thuốc Trợ Tim, QR lot **A 01/12/2030**. Tồn WH-MAIN: trước L1 274 / L2 274 / chờ chốt 0, lot A2030 = 86;
sau pick L1 273 / chờ chốt 1 / L2 274, lot A2030 = 86 (đúng). Còn lại: QC → kỳ vọng lot A2030 = 85, chờ chốt 0, có PICK_LOT_SYNC; rồi pack, giao.
Đã check-out ZONE-1 trên app kho.

Dạng lỗi chung (#8, #12, #14): lệnh xuất từ LIQUIDATE / DEMOLISHED → VENDOR / LOST → LOST-FINAL không trừ lot ở kho nguồn. Lệnh MAIN → NEAR-EXPIRE → DEMOLISHED, MAIN → MISSING → LOST chạy đúng. Không liên quan Force (mọi lệnh hoàn thành trên UI đều ghi Force = true).

## Tóm tắt

- Còn mở: #8 (đã retest 11/12, vẫn lỗi), #12, #14 (mới).
- Cần BA: #13, #15.
- Chưa rõ, cần làm rõ hoặc retest: #1, #9, #10.
- Đã fix, chờ retest: #2, #3, #4, #5, #7, #11.
- Đã verify OK: #6.
