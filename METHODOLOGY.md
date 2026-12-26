# Phương pháp & Giới hạn

## Dữ liệu
- Toàn bộ dữ liệu đầu vào publish tại `source_data/` (sắp xếp theo năm):
  - 2018-08 → 2024-06: nến 1 phút OHLCV từ `tempusoneps/vn-stock-data`
  - 2025-09 → 2026-12: tick data từ Hugging Face `smtrading/VN30F1M_CSV`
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
2. **Selection bias**: thông số được tối ưu trên chính dữ liệu đánh giá.
   Giảm thiểu: tham số nằm trên plateau + lãi mọi năm/regime.
3. **2023 partial year**: thống kê chỉ trên ~126 ngày có data.
4. **Hai nguồn dữ liệu**: cũ (nến 1m) vs gần (tick) — giá entry chính
   xác hơn ở giai đoạn gần → số liệu gần có thể conservative hơn thực tế.
5. Chưa bao gồm: rủi ro margin call, giới hạn thanh khoản ở cap cao,
   rủi ro gap qua đêm (strategy flat cuối ngày — không có).

## Ghi chú về spec
Spec trên là cấu hình được sử dụng xuyên suốt toàn bộ backtest.
Mọi tham số đều được công khai đầy đủ trong README để người đọc
tự đánh giá và tái lập.

## Tham chiếu audit
Báo cáo pre-publication audit đầy đủ: `docs/PRE_PUBLISH_AUDIT.md`
trong repo nghiên cứu `reverse` (private).
