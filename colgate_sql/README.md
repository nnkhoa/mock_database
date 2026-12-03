# `colgate_demo` — Colgate-Palmolive Việt Nam | Oral care & Personal care FMCG

Database mock cho demo AI-for-BI. Người xem demo là CEO / Tổng Giám đốc Colgate-Palmolive Việt Nam, dùng để trình HĐQT.
AI engine (Open WebUI + MCP, model Claude) kết nối MySQL ở chế độ READ-ONLY, nhận câu hỏi tiếng Việt, tự viết SQL rồi trả lời kèm insight và biểu đồ.

| | |
|---|---|
| Phạm vi dữ liệu | **01/12/2024 → 30/11/2026** (24 tháng). "Hiện tại" = cuối 11/2026 |
| Kế hoạch | `KH 2025`, `KH 2026`, `KH 2027 sơ bộ`; `dim_calendar` tới 31/12/2027 |
| Quy mô | Doanh thu thuần 2025: nội địa ~1.459 tỷ, xuất khẩu affiliate ~1.450 tỷ |
| Tên thật | Colgate-Palmolive VN, chuỗi MT (Co.op, WinMart, Bách Hóa Xanh, AEON, Central Retail, Lotte Mart, MM Mega Market), sàn (Shopee, TikTok Shop, Lazada), chuỗi nhà thuốc (Long Châu, Pharmacity, An Khang), affiliate Colgate-Palmolive ở nước ngoài |
| Tên giả định | 64 nhà phân phối, mã SKU, toàn bộ số liệu |
| Schema | 21 bảng nghiệp vụ + 4 bảng metadata, **khớp y hệt [database-schema.md](database-schema.md)** (tên bảng, tên và thứ tự cột, kiểu, PK, FK, NULL). Kiểm tra bằng `colgate_scripts/verify_schema.py` |
| Kết quả kiểm tra | **88/100 PASS**; toàn bộ kiểm tra kỹ thuật và calibrate PASS. Các FAIL còn lại là điểm lệch đã thống nhất (mục 5). Chi tiết: [validation_report.txt](validation_report.txt) |
| Seed | `20261130`. Chạy lại `colgate_scripts/run_all.sh` cho ra kết quả y hệt |

## 1. Nạp dữ liệu

Nếu container `mock_database` đang chạy: `./populate.sh colgate` (chạy từ thư mục gốc repo).

Làm từ đầu với container mới:

```bash
# 1. Khởi tạo MySQL container
docker run --name mock_database \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=colgate_demo \
  -p 3306:3306 \
  -d mysql:8.0 \
  --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_unicode_ci

# 2. Chờ MySQL sẵn sàng
docker exec mock_database mysqladmin ping -uroot -proot --wait=30

# 3. Populate data theo thứ tự
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < colgate_sql/01_ddl_schema.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < colgate_sql/02_metadata.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < colgate_sql/03_master_data.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < colgate_sql/04_transaction_data.sql

# 4. Verify
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < colgate_sql/05_validation_queries.sql

# 5. Reset (nếu cần làm lại)
docker exec -i mock_database mysql -uroot -proot -e \
  "DROP DATABASE IF EXISTS colgate_demo; CREATE DATABASE colgate_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
# Rồi chạy lại bước 3-4
```

Kết nối: host `localhost`, port `3306`, user `root`, password `root`, database `colgate_demo`, charset `utf8mb4`.
Nên giữ `--default-character-set=utf8mb4` khi nạp để tên tiếng Việt hiển thị đúng. Nạp toàn bộ mất khoảng 20–30 giây.

## 2. Các file

| File | Kích thước | Nội dung |
|---|---|---|
| `01_ddl_schema.sql` | 20 KB | CREATE DATABASE, 25 bảng, FK, index, COMMENT tiếng Việt |
| `02_metadata.sql` | 43 KB | `_meta_tables` (25), `_meta_columns` (202, kèm đơn vị và giá trị ví dụ), `_meta_kpi` (18), `_meta_glossary` (42) |
| `03_master_data.sql` | 155 KB | Lịch 1.126 ngày, 4 vùng, 18 khu vực, 5 kênh, 87 khách hàng, 92 SKU, 5 thương hiệu, 60 chương trình KM (527 dòng SKU), 3 đợt điều chỉnh giá, 10 dây chuyền |
| `04_transaction_data.sql` | 172 MB | 10 bảng fact (dưới 300 MB nên không tách file), batch 1.000 dòng/INSERT |
| `05_validation_queries.sql` | 11 KB | Dry-run S1–S6, fallback, kiểm tra kỹ thuật (chỉ SELECT) |
| `validation_report.txt` | 24 KB | Báo cáo PASS/FAIL + kết quả các truy vấn dry-run |
| `database-schema.md` | 38 KB | Tài liệu schema (nguồn chuẩn), SQL template, cảnh báo JOIN |

Số dòng fact: `fact_sales_invoices` 555.872 · `fact_secondary_sales` 697.525 · `fact_distributor_inventory` 437.680 · `fact_ecom_daily` 149.008 ·
`fact_off_invoice_spend` 7.311 · `fact_retail_audit` 2.304 · `fact_sales_targets` 2.232 · `fact_production` 1.680 · `fact_fx_rates` 730 · `fact_price_list` 548.

## 3. Kịch bản demo và số thực tế

| # | Câu hỏi | Số chính trong data | Trạng thái |
|---|---|---|---|
| S1 | 11 tháng 2026 so với cùng kỳ và kế hoạch? | Nội địa 11T/2026 1.401 tỷ, **+6,8% YoY** (11T/2025 1.312 tỷ), thấp hơn KH 11T 1.452 tỷ **−3,5%**. Xuất khẩu +3,1%. GM nội địa 46,0% → 44,9%. ECOM +38%, Optic White doanh thu +20%. Tín hiệu: Core GT miền Nam giảm từ T4; sell-in GT T10–T11 −10% (MaxFresh −44%) | PASS |
| S2 | Đợt tăng giá tháng 4 được gì, mất gì? | Core +6%, Optic White +4% từ 01/04/2026. Sản lượng Core T4–T11 YoY: GT ĐNB+TNB −10,7%, GT MB+MTR −4,2%, MT −2,3%, ECOM −3,0%. Giá thực thu Core +5,3%. Price index Core 96,6 → 102,4; share toàn quốc 28,9% → 27,2%; GT miền Nam 26,0% → 22,8%. Elasticity GT miền Nam ≈ −1,65 | PASS (trừ sản lượng Optic White, xem mục 5) |
| S3 | Chương trình KM nào hiệu quả, nào đốt tiền? | PRM-2026-GT-07: chi phí 38,0 tỷ, sell-in MaxFresh GT Q3 +37% nhưng sell-out chỉ +6%; tồn kho NPP (MaxFresh 230g/180g) 21 → 41 → 33 ngày; 8 NPP 58–68 ngày cuối T9; ROI −0,9. PRM-2026-MT-08: uplift +32%, ROI +1,64. PRM-2026-ALL-08 (Kids): ROI +1,4 | Pattern PASS; một số mốc A2 lệch (mục 5) |
| S4 | Có nên dồn ngân sách cho Shopee, TikTok Shop? | ECOM 14,2% → 18,1% doanh thu nội địa, +38% YoY. Contribution margin ECOM 9,5% so với MT 43%. Ngày 9.9/10.10/11.11: Optic White 100g trên Shopee thực thu 41.756đ so với giá kệ Co.op 50.900đ (−18%). Sell-out Optic White tại Co.op + WinMart T1–T8 +11%, T9–T11 −8%. Ngày mega sale chiếm 34,9% doanh thu ECOM T9–T11/2026 (2025: 20,9%) | PASS (trừ GTN, GMV e-com) |
| S5 | Tăng giá Optic White +5% từ 01/2027? | Có lịch sử giá, elasticity Optic White (tăng giá 4% nhưng sản lượng vẫn tăng), price index Premium so với P/S và `KH 2027 sơ bộ` | Data sẵn sàng |
| S6 | Doanh thu nội địa 2027 +12% mà GM không giảm? | Ước 2026 ≈ 1.539 tỷ; `KH 2027 sơ bộ` 1.647 tỷ (= ước 2026 × 1,07). Đủ dữ liệu cho các đòn bẩy: giá premium, chuyển 38 tỷ A2, hỗ trợ GT miền Nam, sàn giá e-com | PASS |

Câu hỏi ngoài kịch bản có data đầy đủ: doanh thu theo chuỗi MT, nhà thuốc, bàn chải, Plax, Palmolive, xuất khẩu theo affiliate (USD và VND), nhà máy (utilization ~78%), Tết (`tet_phase`), từng NPP và khu vực bán hàng, ngày payday trên sàn.

## 4. Lưu ý cho người kết nối AI engine

- Đọc metadata trước: `_meta_tables`, `_meta_columns`, `_meta_kpi`, `_meta_glossary`. Metadata không nhắc tới anomaly hay số kịch bản.
- **Doanh thu thuần = `net_invoice_amount_vnd` − khoản giảm trừ ngoài hóa đơn** (`fact_off_invoice_spend`, `is_revenue_deduction = 1`). Aggregate từng bảng theo tháng × kênh rồi mới ghép.
- EXPORT chiếm khoảng 50% tổng doanh thu. Phân tích nội địa phải lọc `dim_channels.is_domestic = 1`.
- `fact_ecom_daily.net_revenue_vnd` đã nằm trong `fact_sales_invoices` (ECOM). Không cộng hai bảng.
- `fact_distributor_inventory` là snapshot: luôn lọc một `snapshot_date` (Chủ Nhật).
- Known limitations:
  - Off-invoice ở grain tháng × khách (× vùng).
  - Retail audit chỉ có kem đánh răng, GT/MT, theo vùng.
  - Secondary sales GT tính theo giá NPP bán ra (list GT × 1,07, chưa VAT), không phải giá lẻ.
  - Giá kệ MT là RRP × hệ số chuỗi (0,89–0,94).
  - Không có chi phí PG, merchandising, quảng cáo.

## 5. Khác biệt so với brief (đã thống nhất ở các checkpoint)

| # | Điểm | Brief | Data | Lý do |
|---|---|---|---|---|
| 1 | Công suất dây chuyền | 5,5 tr tuýp, 9 tr cây/tháng/line | 1,57 tr tuýp, 2,69 tr cây/tháng/line | Sản lượng thực (~5 tr tuýp + ~12 tr cây/tháng) chỉ đạt utilization ~23% với công suất brief. Đã chỉnh để utilization 72–85% |
| 2 | Chi phí và ngân sách KM | MT-08 9 tỷ, Kids 6 tỷ… | MT-08 0,7 tỷ, Kids 1,1 tỷ; chương trình thường 0,05–1,2 tỷ | Ở quy mô doanh thu này, uplift +31% không bù được 9 tỷ. Chi phí suy ra từ ROI mục tiêu để giữ thứ tự ROI. A2 giữ 38 tỷ; Tết giữ 12,6 / 15,1 tỷ |
| 3 | ROI A2 | ≈ −0,7 | −0,9 | Chi phí 38 tỷ quá lớn so với phần sell-out tăng thêm có thể có |
| 4 | Gross-to-net ECOM | 35% → 41% | 31,9% → 35,5% | Ưu tiên giá Optic White ngày mega sale 42k < giá kệ Co.op 51k. GTN 41% sẽ đẩy giá ngày thường xuống ~34k |
| 5 | GMV ECOM 11T YoY | +55% | +46% | Hệ quả của #4 (doanh thu thuần vẫn +38%) |
| 6 | Contribution margin GT / MT | ~24% / ~21% | 41,6% / 43,4% | Schema chỉ có chi phí bán hàng cho ECOM và quà tặng, không có PG/merchandising. Khoảng cách ECOM (9,5%) và MT vẫn rõ |
| 7 | Sản lượng Optic White T4–T11 | +7% | +17% (doanh thu +20%) | Brief tự mâu thuẫn với S1 "+18% doanh thu" khi giá chỉ +4%. Giữ khớp S1 |
| 8 | A2: sell-in MaxFresh GT | Q3 +42%, T10–T11 −28%; sell-out +4% | Q3 +37%, T10–T11 −44%; sell-out +6% | Muốn tồn kho về ~30–35 ngày cuối T11 thì phải xả mạnh hơn, vì sell-out GT Core cũng giảm do tăng giá |
| 9 | A2: sell-in toàn GT | Q3 +14%, T10–T11 −9% | Q3 −0,7%, T10–T11 −10% | MaxFresh 230g/180g chỉ ~15% sản lượng GT. Theo quyết định checkpoint, giữ mix SKU; cú tăng Q3 lộ khi drill vào MaxFresh |
| 10 | Thị trường kem đánh răng (retail audit) 2025 | ≈ 5.300 tỷ | ≈ 4.600 tỷ | Ưu tiên khớp ±5% giữa doanh số Colgate trong audit và sell-out × RRP (97,5%). Share và price index đúng mục tiêu |
| 11 | Calibrate 11T/2025 vs cả năm 2025 | 1.320 / 1.450 tỷ | 1.312 / 1.459 tỷ | T12/2025 cao do mùa vụ (×1,06, combo Tết, 12.12). Cân giữa hai mục tiêu, cả hai trong ±1,5% |
| 12 | Giá vốn 2026 | +2% | +3,5% | Để GM nội địa 11T/2026 ≈ 44,8% (đạt 44,9%) |
| 13 | Tăng trưởng nền | Premium +16%, nhà thuốc +10%… | Premium GT/MT +2%, nhà thuốc +5%, bàn chải +2%… | Brief yêu cầu nội địa +6,8% trong khi ECOM +38%, nên các kênh còn lại chỉ ~+2% |
| 14 | Giá kệ MT | RRP × (1 − KM) | RRP × hệ số chuỗi 0,89–0,94 × (1 − KM) | Để giá kệ Optic White tại Co.op ≈ 51k như S4 |
| 15 | File 04 | 04a/04b khi > 300 MB | Một file `04_transaction_data.sql` (172 MB) | Không vượt ngưỡng tách |

## 6. Sinh lại dữ liệu

```bash
colgate_scripts/run_all.sh     # ~1,5 phút: DDL → master → mô phỏng → fact → SQL → nạp → metadata → verify → validate
```

| Script | Vai trò |
|---|---|
| `common.py` | Cấu hình (seed, đường dẫn, phạm vi ngày, ngày Tết), hàm ghi SQL, truy vấn MySQL |
| `gen_master.py` | Phase B: lịch, vùng, khu vực, kênh, khách hàng, SKU, thương hiệu, chương trình KM, đợt giá, dây chuyền |
| `sim.py` | Phase C: 3 lớp (base → mùa vụ → anomaly A1/A2/A3), sinh hóa đơn, TMĐT, xuất khẩu, sell-out, tồn kho NPP, chi phí KM, off-invoice; calibrate nhiều lượt theo kênh × năm |
| `build_facts.py` | Chuyển kết quả mô phỏng thành fact table; sinh retail audit, kế hoạch, sản xuất, bảng giá, tỷ giá |
| `write_sql.py` | Ghi `03` (ngân sách KM, công suất sau mô phỏng) và `04` |
| `gen_metadata.py` | Ghi `02` từ COMMENT trong DDL + giá trị ví dụ từ data |
| `verify_schema.py` | So khớp schema MySQL với `database-schema.md` |
| `validate.py` | Phase D: kiểm tra PASS/FAIL, dry-run, ghi `validation_report.txt` và `05_validation_queries.sql` |
