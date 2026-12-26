# VN30F1M Intraday Mean-Reversion — Public Benchmark

Backtest benchmark của chiến lược trade thủ công VN30F1M futures,
giai đoạn **2018-08 → 2026-12** (~8.4 năm, 1650 trading days).

Champion spec **v10.0** — biến thể win-rate-max của v9.6b:
thêm daily profit target 200k VND (ngừng vào lệnh mới sau khi
lãi realized trong ngày đạt target) → win days cao hơn mọi năm,
đánh đổi ~75% PnL so với bản không target. Chọn spec này vì ưu tiên
win rate + quản lý rủi ro; xem [METHODOLOGY.md](METHODOLOGY.md) cho
so sánh đầy đủ các version đã test.

## Spec (v10.0 champion)
```
Direction : ALWAYS SHORT, mọi ngày giao dịch
Window    : 09:00 - 14:17 (VN time)
Grid      : ~76s buổi sáng / ~74s từ 12:15
Size      : 1 HĐ/lệnh (~200tr VND notional), tối đa 10 vị thế đồng thời
Hold      : 40 phút (backstop)
Cooldown  : 30 checks (~45 phút) sau lệnh thua
Daily stop: -8tr VND realized
Daily tgt : +200k VND realized → ngừng vào lệnh mới trong ngày
TP/SL     : adaptive = k × day-range-so-far, clamp [16,250]bps
            <13:53 → 0.15/2.0 ; >=13:53 → 0.25/0.5
Trailing  : arm ở +22bps favorable, thoát 10bps sau peak
Cost      : 6bps round-trip
```

## Kết quả tổng quan ( Conservative = +3bps slippage trên market exits )

| Year | Days | Total P&L | P&L/day | Win days | MaxDD | Trades | Return on 200tr |
|---|---|---|---|---|---|---|---|
| 2018 | 98 | +103.4M | +1.1M | 86.7% | -4.4M | 1247 | +52% |
| 2019 | 250 | +138.0M | +552k | 73.6% | -17.0M | 3268 | +69% |
| 2020 | 249 | +305.5M | +1.2M | 88.4% | -8.3M | 2857 | +153% |
| 2021 | 250 | +253.7M | +1.0M | 88.4% | -11.8M | 2731 | +127% |
| 2022 | 249 | +278.9M | +1.1M | 90.8% | -6.5M | 2818 | +139% |
| 2023 | 126 | +136.9M | +1.1M | 92.1% | -8.0M | 1355 | +68% |
| 2024 | 113 | +111.5M | +987k | 87.6% | -7.7M | 1352 | +56% |
| 2025 | 74 | +95.1M | +1.3M | 95.9% | -4.7M | 831 | +48% |
| 2026 | 241 | +307.8M | +1.3M | 95.9% | -6.6M | 2496 | +154% |
| **ALL** | **1650** | **+1,730.7M** | **+1.0M** | **88.1%** | — | — | **+865%** |

Mỗi năm giả sử budget **200tr VND** margin (~10 HĐ × ~10% margin rate).
Chi tiết từng năm: [results/](results/) — raw backtest vs conservative
(conservative trừ thêm 3bps slippage cho mọi market exit: SL/trail/timeout;
TP limit orders giữ nguyên). Daily P&L data: [data/](data/)

## Disclaimer

- These are **backtest** results, not live trading performance. Past performance does not guarantee future results.
- Estimated edge is ~13bps per trade. The strategy is highly sensitive to execution quality; real-world slippage and commission may reduce or eliminate the edge.
- Conservative figures include an additional 3bps slippage assumption on all market exits (stop-loss, trailing stop, timeout). Limit take-profit orders are assumed to fill at limit price when traded through.
- Data coverage is incomplete: 2023 is a partial year (~50% of trading days), 2018 starts in August, 2024 covers H1 only, and 2025 covers September–December only.
- 2019 (a strong bull-trend year for VN30F1M) is the weakest period: win days ~72–81% depending on scenario. The strategy remained net positive but with materially lower consistency.
- This spec prioritizes win rate over raw P&L. A no-target variant of the same engine produced ~4-5x higher daily P&L with ~5-8pp lower win days; both were evaluated across ~20 candidate configurations.
- Results reflect a single strategy specification selected after extensive research on the same dataset; selection bias cannot be fully excluded. See [METHODOLOGY.md](METHODOLOGY.md) for details and the pre-publication audit.
- Not financial advice. Trading derivatives involves substantial risk of loss.

## Files
- `results/YYYY.md` — benchmark chi tiết từng năm (cả raw + conservative)
- `monthly/2026.md` — breakdown từng tháng 2026
- `data/daily_*.csv` — P&L từng ngày (VND), 2 scenarios
- `METHODOLOGY.md` — data sources, execution model, known limitations