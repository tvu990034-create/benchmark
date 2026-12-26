# Source Data — dữ liệu đầu vào của benchmark

Toàn bộ dữ liệu thị trường dùng để backtest đều nằm trong thư mục này,
sắp xếp theo năm. Không có dữ liệu nào được chỉnh sửa — đây là bản sao
nguyên bản từ các nguồn công khai bên dưới.

## Cấu trúc

```
source_data/
  MANIFEST.csv                          — manifest file tick 2025-2026 (315 files)
  VN30F1M_1M_BARS_SOURCE_MANIFEST.json  — manifest nguồn nến 1m 2018-2024
  SOURCES.md                            — register nguồn dữ liệu đầy đủ
  2018..2024/bars_1m/tempusoneps/       — nến 1 phút OHLCV cả năm (.csv.gz)
  2025/, 2026/                          — tick data theo ngày (.csv.gz)
```

## Nguồn dữ liệu

### Giai đoạn 2018-08 → 2024-06: nến 1 phút

- Nguồn: `tempusoneps/vn-stock-data` (GitHub), revision
  `68f03b8398516b57414a18da5aebe8ae7c079a82`
- File gốc: `datasets/VN30F1M/VN30F1M_1m.csv`
- URL: https://github.com/tempusoneps/vn-stock-data
- Coverage: 2018-08-13 → 2024-06-24 (~323,942 nến)
- Chia theo năm tại `data/{year}/bars_1m/tempusoneps/VN30F1M_1m_{year}.csv.gz`
- SHA-256 toàn file và row counts: xem `VN30F1M_1M_BARS_SOURCE_MANIFEST.json`

### Giai đoạn 2025-09 → 2026-12: tick data

- Nguồn: Hugging Face `smtrading/VN30F1M_CSV`
  https://huggingface.co/datasets/smtrading/VN30F1M_CSV
- Mỗi file = tick trades của 1 ngày giao dịch, đặt tên
  `VN30F<ky>_<yyyymmdd>.csv.gz`
- Coverage: 2025-09-15 → 2026-12-24 (315 ngày)
- Manifest đầy đủ (filename, bytes, sha256, source_url): `MANIFEST.csv`
- Các nến 1 phút trong backtest được tổng hợp lại từ tick data này

## Lưu ý coverage

- 2023 chỉ có ~50% số ngày giao dịch trong nguồn (126/250 ngày)
- 2024 chỉ có nửa đầu năm (đến 2024-06-24)
- 2025 chỉ có từ 2025-09-15
- 2018 bắt đầu từ 2018-08-13
- Các ngày thiếu dữ liệu được bỏ qua hoàn toàn — không nội suy.

## Tái lập

Backtest engine đọc trực tiếp các file này (nến 1m cho giai đoạn cũ,
tick → tổng hợp nến 1m cho giai đoạn gần). Xem `METHODOLOGY.md` ở root
repo cho mô hình khớp lệnh và giả định execution.
