# Methodology & Limitations

## Data
- 2018-08 → 2024-06: 1-minute OHLCV bars (nguồn: data-repo import)
- 2025-09 → 2026-12: tick-derived 1m bars + tick prices tại entry second
- 1650 trading days total. Coverage gaps: 2023 ~50% missing, 2024 chỉ H1,
  2025 chỉ T9-T12, 2018 chỉ T8-T12.

## Execution model (sau audit fix)
- Entry: bar-close của bar chứa signal (~30s lookahead trên 1m data;
  recent period dùng tick price chính xác)
- TP: limit order, fill exact khi bar trade-through; gap-open fill tại open
- SL/trail/timeout: market order, fill stop price + MKT_SLIP bps
  (conservative scenario = 3bps; raw = 0bps)
- Cost: 6bps round-trip (commission + spread ước tính)
- Same-bar TP+SL tie → SL thắng (conservative)

## Known limitations
1. **Slippage sensitivity**: edge ~13bps/lệnh. Nếu friction thật >10bps
   round-trip → edge suy giảm mạnh (xem stress test trong audit).
2. **Selection bias**: spec là best-of ~750 configs trên cùng data.
   Mitigation: parameter plateau + profit mọi năm/regime.
3. **2023 partial year**: stats chỉ trên ~126 ngày có data.
4. **Two data sources**: old (1m bars) vs recent (tick) — entry price
   chính xác hơn ở recent → số recent có thể conservative hơn thực tế.
5. Chưa bao gồm: margin call risk, liquidity limits ở cap cao,
   overnight gap risk (strategy flat cuối ngày — không có).

## Version selection
~20 candidate configurations were re-tested end-to-end under identical
post-audit assumptions (2026-12). Families compared: trailing-stop
variants, daily profit targets (200k/300k/500k/1M/1.5M/2M/3M),
concurrent-position caps (10/12/14/20), and legacy spec families
(v7.x–v9.x). v10.0 (v9.6b + DAILY_TGT=200k) was selected for maximum
win-day consistency: highest or tied-highest win days in nearly every
year, including the weakest year (2019). Trade-off: ~75% lower daily
PnL than the no-target variant. Higher-cap variants (cap12-20) improve
both metrics but require proportionally more margin capital.

## Audit reference
Full pre-publication audit: `docs/PRE_PUBLISH_AUDIT.md` trong repo
`reverse` (private research repo).
