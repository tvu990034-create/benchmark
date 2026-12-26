# Phương pháp & Giới hạn

## Dữ liệu
- 2018-08 → 2024-06: nến 1 phút OHLCV (import từ data-repo)
- 2025-09 → 2026-12: nến 1 phút từ tick + giá tick tại giây vào lệnh
- Tổng 1650 ngày giao dịch. Khoảng trống coverage: 2023 thiếu ~50%,
  2024 chỉ nửa đầu năm, 2025 chỉ T9-T12, 2018 chỉ T8-T12.

## Mô hình khớp lệnh (sau audit fix)
- Entry: giá đóng cửa của nến chứa tín hiệu (~30s lookahead trên data 1m;
  giai đoạn gần dùng giá tick chính xác)
- TP: limit order, khớp đúng giá khi nến giao dịch xuyên qua; gap-open
  khớp tại giá mở cửa
- SL/trailing/timeout: market order, fill giá stop + MKT_SLIP bps
  (kịch bản conservative = 3bps; raw = 0bps)
- Cost: 6bps round-trip (ước tính commission + spread)
- Cùng nến chạm cả TP lẫn SL → SL thắng (conservative)

## Giới hạn đã biết
1. **Nhạy slippage**: edge ~13bps/lệnh. Nếu friction thật >10bps
   round-trip → edge suy giảm mạnh (xem stress test trong audit).
2. **Selection bias**: spec là best-of ~750+ configs trên cùng data.
   Giảm thiểu: tham số nằm trên plateau + lãi mọi năm/regime.
3. **2023 partial year**: thống kê chỉ trên ~126 ngày có data.
4. **Hai nguồn dữ liệu**: cũ (nến 1m) vs gần (tick) — giá entry chính
   xác hơn ở giai đoạn gần → số liệu gần có thể conservative hơn thực tế.
5. Chưa bao gồm: rủi ro margin call, giới hạn thanh khoản ở cap cao,
   rủi ro gap qua đêm (strategy flat cuối ngày — không có).

## Chọn version champion
~20 cấu hình ứng viên đã được test lại toàn diện dưới cùng giả định
post-audit (2026-12). Các nhóm đã so sánh: biến thể trailing stop,
daily profit target (200k/300k/500k/1M/1.5M/2M/3M), cap vị thế đồng
thời (10/12/14/20), và các spec cũ (v7.x–v9.x). v9.6b được chọn làm
overall champion: cân bằng tốt nhất giữa PnL, win days, MaxDD và
return trên vốn 200tr. Biến thể DAILY_TGT cho win rate cao hơn (~+5-8pp)
nhưng hy sinh ~75% PnL; biến thể cap cao hơn cần nhiều margin hơn.

## Tham chiếu audit
Báo cáo pre-publication audit đầy đủ: `docs/PRE_PUBLISH_AUDIT.md`
trong repo nghiên cứu `reverse` (private).
