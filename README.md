# Rule #1 Screener VN

Lọc cổ phiếu HOSE, UPCoM (299 mã HNX đã sang HOSE từ 28/12/2026) theo phương pháp Phil Town (Big 5, Sticker Price, MOS Price, Payback Time, 3M).
Website tự đọc dữ liệu báo cáo tài chính và giá mới nhất mỗi khi mở.

## Các file

| File | Vai trò | Cập nhật |
|---|---|---|
| `index.html` | Website | Khi sửa giao diện |
| `rule1_data.csv` | Báo cáo tài chính (tỷ VND) + LNST 4 quý gần nhất (TTM) + số CP điều chỉnh | **Tự động** 01:00 Chủ nhật hằng tuần trong mùa BCTC (T1–5, 7–8, 10–11), ngày 1 các tháng 6, 9, 12 |
| `prices.json` | Giá đóng cửa + thanh khoản TB 20 phiên | **Tự động** 16:30 thứ Hai–thứ Sáu |
| `update_prices.py` | Script lấy giá | — |
| `.github/workflows/prices.yml` | Lịch chạy tự động | — |
| Nhánh `charts-data` | Dữ liệu nến 3 năm mỗi mã (`{MÃ}.json`) cho tab **Biểu đồ nến**; chỉ giữ bản mới nhất | **Tự động** cùng lượt cập nhật giá |
| `insider.json` | Đăng ký mua/bán của người nội bộ, người liên quan, tổ chức (biểu tượng B/S) | **Tự động** cùng lượt cập nhật BCTC hằng tuần |

## Cập nhật giá ngay (không chờ lịch)

Vào tab **Actions → Giá đóng cửa nhanh → Run workflow** (~1 phút), rồi **Cập nhật giá hàng ngày → Run workflow** (nến và chỉ báo, ~20–30 phút).

Hoặc sửa nội dung file `.github/run-prices` (ví dụ ghi giờ hiện tại) và commit lên `main`: cả hai workflow chạy ngay. Lịch tự động của GitHub thường trễ 2–15 giờ, nên tác vụ hẹn giờ bên ngoài dùng cách này lúc 15:06 giờ VN các ngày giao dịch.

## Cập nhật báo cáo tài chính

Tự động theo lịch (workflow **Cập nhật BCTC**, HOSE và UPCoM chạy song song, ~40 phút). Sàn nào lỗi hoặc thiếu dữ liệu (< 90% số mã) thì giữ dữ liệu cũ và GitHub gửi email báo.
Chạy ngay: **Actions → Cập nhật BCTC → Run workflow** (để trống ô mã).

Giá trong `rule1_data.csv` sẽ được thay bằng giá trong `prices.json` khi mở website.
