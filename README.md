# VN30F1M Intraday Mean-Reversion — Public Benchmark

Backtest benchmark của chiến lược trade thủ công VN30F1M futures,
giai đoạn **2018-08 → 2026-12** (~8.4 năm, 1650 trading days).

## Spec (v9.6b champion)
```
Direction : ALWAYS SHORT, mọi ngày giao dịch
Window    : 09:00 - 14:17 (VN time)
Grid      : ~76s buổi sáng / ~74s từ 12:15
Size      : 1 HĐ/lệnh (~200tr VND notional), tối đa 10 vị thế đồng thời
Hold      : 40 phút (backstop)
Cooldown  : 30 checks (~45 phút) sau lệnh thua
Daily stop: -8tr VND realized
TP/SL     : adaptive = k × day-range-so-far, clamp [16,250]bps
            <13:53 → 0.15/2.0 ; >=13:53 → 0.25/0.5
Trailing  : arm ở +22bps favorable, thoát 10bps sau peak
Cost      : 6bps round-trip
```

## Kết quả tổng quan ( Conservative = +3bps slippage trên market exits )

| Year | Days | Total P&L | P&L/day | Win days | MaxDD | Trades | Return on 200tr |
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
| **ALL** | **1650** | **+10,229.0M** | **+6.2M** | **81.8%** | — | — | **+5115%** |

Mỗi năm giả sử budget **200tr VND** margin (~10 HĐ × ~10% margin rate).
Chi tiết từng năm: [results/](results/) — raw backtest vs conservative
(conservative trừ thêm 3bps slippage cho mọi market exit: SL/trail/timeout;
TP limit orders giữ nguyên). Daily P&L data: [data/](data/)

## Disclaimer

- These are **backtest** results, not live trading performance. Past performance does not guarantee future results.
- Estimated edge is ~13bps per trade. The strategy is highly sensitive to execution quality; real-world slippage and commission may reduce or eliminate the edge.
- Conservative figures include an additional 3bps slippage assumption on all market exits (stop-loss, trailing stop, timeout). Limit take-profit orders are assumed to fill at limit price when traded through.
- Data coverage is incomplete: 2023 is a partial year (~50% of trading days), 2018 starts in August, 2024 covers H1 only, and 2025 covers September–December only.
- 2019 (a strong bull-trend year for VN30F1M) is the weakest period: win days ~68–76%. The strategy remained net positive but with materially lower consistency.
- Results reflect a single strategy specification selected after extensive research on the same dataset; selection bias cannot be fully excluded. See [METHODOLOGY.md](METHODOLOGY.md) for details and the pre-publication audit.
- Not financial advice. Trading derivatives involves substantial risk of loss.

## Files
- `results/YYYY.md` — benchmark chi tiết từng năm (cả raw + conservative)
- `monthly/2026.md` — breakdown từng tháng 2026
- `data/daily_*.csv` — P&L từng ngày (VND), 2 scenarios
- `METHODOLOGY.md` — data sources, execution model, known limitations