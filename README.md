# VN30F1M Intraday Mean-Reversion — Benchmark công khai

Kết quả backtest chiến lược trade thủ công VN30F1M futures,
giai đoạn **2018-08 → 2026-12** (~8.4 năm, 1650 ngày giao dịch).

## Spec chiến lược
```
Hướng       : LUÔN SHORT, mọi ngày giao dịch
Entry       : check tín hiệu mỗi ~76 giây (grid), không điều kiện phụ
Khung giờ   : 09:00 - 14:17 (giờ VN)
Grid        : ~76 giây buổi sáng / ~74 giây từ 12:15
Size        : 1 HĐ/lệnh (~200tr VND notional), tối đa 10 vị thế đồng thời
             (notional cap tổng 2.0B VND)
Hold        : 40 phút (backstop, thoát theo giá thị trường)
Cooldown    : 30 checks (~45 phút) sau lệnh thua
Daily stop  : -8tr VND lãi/lỗ đã realized → dừng ngày
TP/SL       : adaptive = k × range-ngày-hiện-tại, clamp [16,250]bps
              <13:53 → TP 0.15× / SL 2.0× range
              >=13:53 → TP 0.25× / SL 0.5× range
Trailing    : arm ở +22bps favorable, thoát 10bps sau đỉnh/đáy
Cost        : 6bps round-trip (commission + spread ước tính)
```

## Kết quả tổng quan (Conservative = +3bps trượt giá trên lệnh thị trường)

| Năm | Số ngày | Tổng P&L | P&L/ngày | Win days | MaxDD | Trades | Return trên 200tr |
|---|---|---|---|---|---|---|---|
| 2018 | 98 | +497.6M | +5.1M | 80.6% | -5.6M | 3301 | +249% |
| 2019 | 250 | +602.8M | +2.4M | 67.6% | -14.2M | 6856 | +301% |
| 2020 | 249 | +1,938.4M | +7.8M | 80.7% | -5.5M | 9910 | +969% |
| 2021 | 250 | +1,654.3M | +6.6M | 82.8% | -12.0M | 9804 | +827% |
| 2022 | 249 | +2,121.6M | +8.5M | 84.7% | -6.1M | 11343 | +1061% |
| 2023 | 126 | +934.5M | +7.4M | 87.3% | -7.0M | 5406 | +467% |
| 2024 | 113 | +531.7M | +4.7M | 83.2% | -5.6M | 3976 | +266% |
| 2025 | 74 | +452.4M | +6.1M | 90.5% | -4.7M | 3219 | +226% |
| 2026 | 241 | +1,495.8M | +6.2M | 87.6% | -6.6M | 10325 | +748% |
| **TẤT CẢ** | **1650** | **+10,229.0M** | **+6.2M** | **81.8%** | — | — | **+5115%** |

Mỗi năm giả sử budget **200tr VND** margin (~10 HĐ × margin rate ~10%).
Chi tiết từng năm: [results/](results/) — cả raw backtest lẫn conservative
(conservative trừ thêm 3bps slippage cho mọi lệnh thoát thị trường:
SL/trailing/timeout; lệnh TP limit giữ nguyên). P&L từng ngày: [data/](data/)

Các năm có đủ/nhiều dữ liệu được breakdown theo tháng tại [monthly/](monthly/):
2019, 2020, 2021, 2022, 2026. Các năm data thiếu (2018, 2023, 2024, 2025)
chỉ có số liệu cả năm — xem ghi chú coverage trong METHODOLOGY.md.

## Disclaimer

- Đây là kết quả **backtest**, không phải kết quả giao dịch thật. Kết quả quá khứ không đảm bảo kết quả tương lai.
- Edge ước tính ~13bps/lệnh. Chiến lược rất nhạy với chất lượng khớp lệnh; slippage và phí thực tế có thể làm giảm hoặc xóa edge.
- Kịch bản conservative đã cộng thêm 3bps slippage cho mọi lệnh thoát dạng thị trường (stop-loss, trailing stop, timeout). Lệnh take-profit limit giả định khớp đúng giá limit khi giá đi xuyên qua.
- Coverage dữ liệu không đầy đủ: 2023 chỉ có ~50% số ngày giao dịch, 2018 bắt đầu từ tháng 8, 2024 chỉ có nửa đầu năm, 2025 chỉ có từ tháng 9.
- Năm 2019 (thị trường bull mạnh) là giai đoạn yếu nhất: win days ~68–76% tùy kịch bản. Chiến lược vẫn dương nhưng consistency thấp hơn rõ rệt.
- Thông số chiến lược được tối ưu trên chính dữ liệu backtest này → selection bias không thể loại trừ hoàn toàn.
- Không phải lời khuyên tài chính. Giao dịch phái sinh có rủi ro thua lỗ đáng kể.

## Cấu trúc repo
- `results/YYYY.md` — kết quả chi tiết từng năm (raw + conservative)
- `monthly/YYYY.md` — breakdown từng tháng cho các năm đủ dữ liệu
- `data/daily_*.csv` — P&L từng ngày (VND), 2 kịch bản
- `source_data/` — toàn bộ dữ liệu thị trường đầu vào, sắp xếp theo năm
- `METHODOLOGY.md` — nguồn dữ liệu, mô hình khớp lệnh, giới hạn đã biết