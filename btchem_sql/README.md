# `btchem_demo` — BTChem (Hóa Keo Bình Thạnh) | Sơn gỗ công nghiệp

Database mock cho demo AI-for-BI. Người xem demo là Tổng Giám đốc BTChem, dùng để trình Hội đồng thành viên.
AI engine (Open WebUI + LLM) kết nối MySQL qua MCP ở chế độ READ-ONLY. AI nhận câu hỏi tiếng Việt, tự viết SQL rồi trả lời kèm phân tích và biểu đồ.

| | |
|---|---|
| Phạm vi dữ liệu | **01/01/2024 → 30/11/2026** (35 tháng). "Hiện tại" = 30/11/2026 |
| Kế hoạch | Chỉ có `KH_2026` (12 tháng) |
| Tên thật | BTChem / Hóa Keo Bình Thạnh, địa danh (địa giới sau 01/07/2025) |
| Tên giả định | Toàn bộ khách hàng, nhà cung cấp, nhân viên kinh doanh, mã SKU |
| Schema | 22 bảng nghiệp vụ + 4 bảng metadata, **khớp y hệt [database-schema.md](database-schema.md)** về tên bảng, tên và thứ tự cột, kiểu, PK, FK, UNIQUE, NULL. Kiểm tra bằng `btchem_scripts/verify_schema.py` |
| Kết quả kiểm tra | **125/133 PASS**, toàn bộ kiểm tra kỹ thuật PASS. Chi tiết trong [validation_report.txt](validation_report.txt) |
| Seed | `20261201`. Chạy lại `btchem_scripts/run_all.sh` cho ra kết quả y hệt |

## 1. Nạp dữ liệu

Nếu container `mock_database` đang chạy: `./populate.sh btchem` (chạy từ thư mục gốc repo).

Làm từ đầu với container mới:

```bash
# 1. Khởi tạo MySQL container
docker run --name mock_database \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=btchem_demo \
  -p 3306:3306 \
  -d mysql:8.0 \
  --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_unicode_ci

# 2. Chờ MySQL sẵn sàng
docker exec mock_database mysqladmin ping -uroot -proot --wait=30

# 3. Populate data theo thứ tự
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < btchem_sql/01_ddl_schema.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < btchem_sql/02_metadata.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < btchem_sql/03_master_data.sql
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < btchem_sql/04_transaction_data.sql

# 4. Verify
docker exec -i mock_database mysql -uroot -proot --default-character-set=utf8mb4 < btchem_sql/05_validation_queries.sql

# 5. Reset (nếu cần làm lại)
docker exec -i mock_database mysql -uroot -proot -e \
  "DROP DATABASE IF EXISTS btchem_demo; CREATE DATABASE btchem_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
# Rồi chạy lại bước 3-4
```

Kết nối: host `localhost`, port `3306`, user `root`, password `root`, database `btchem_demo`, charset `utf8mb4`.

## 2. Các file

| File | Nội dung |
|---|---|
| `01_ddl_schema.sql` | CREATE DATABASE, 26 bảng, FK, index, COMMENT |
| `02_metadata.sql` | `_meta_tables` (26), `_meta_columns` (191), `_meta_kpi` (25), `_meta_glossary` (47) |
| `03_master_data.sql` | 10 bảng dim: lịch 1.461 ngày, 4 cụm, 5 xưởng, 7 dòng, 180 SKU, 18 nguyên liệu, 13 nhà cung cấp, 820 định mức, 22 NVKD, 281 khách hàng |
| `04_transaction_data.sql` | 12 bảng fact (~34 MB): ~149K dòng hóa đơn, ~15K mẻ, ~72K dòng nguyên liệu theo mẻ, ~3,4K phiếu nhập, ~950 khiếu nại, ~9,1K snapshot công nợ, ~11K snapshot tồn kho, 78 hợp đồng |
| `05_validation_queries.sql` | Dry-run S1–S6, fallback, kiểm tra kỹ thuật (chỉ SELECT) |
| `validation_report.txt` | Báo cáo PASS/FAIL so với mốc C0 của brief |
| `database-schema.md` | Schema chuẩn, SQL templates, JOIN warnings, cung cấp cho AI engine |

## 3. Lưu ý cho người kết nối AI engine

- Đọc metadata (`_meta_*`) và `database-schema.md`, nhất là phần JOIN WARNINGS.
- **Doanh thu thuần = doanh thu hóa đơn − khiếu nại.** Nguồn chuẩn cấp công ty là `fact_pnl_monthly`. Biên theo chiều chi tiết (khách, dòng, nhóm khách) tính trước khiếu nại từ `fact_sales_invoice_lines`.
- P&L chỉ đến lãi gộp: không có chi phí bán hàng, quản lý, tài chính.
- Hai bảng snapshot: `fact_ar_snapshots` và `fact_fg_inventory_snapshots`. Lọc một `snapshot_date` (ngày cuối tháng).
- `fact_batch_material_usage` có nhiều dòng mỗi mẻ: lấy `DISTINCT batch_id, supplier_id` theo một `material_code` trước khi JOIN với hóa đơn.
- Có 1 số mẻ tồn đầu kỳ sản xuất từ 18/12/2023 và lô nguyên liệu nhập từ 01/12/2023 (phục vụ hóa đơn đầu tháng 1/2024). Các ngày này nằm ngoài `dim_calendar`.

## 4. Khác biệt so với brief

| Hạng mục | Brief | Thực tế | Lý do |
|---|---|---|---|
| FK | DDL brief không có FK `dim_product_lines.workshop_id`, `fact_fg_inventory_snapshots.product_line_code`; tạo `dim_product_lines` trước `dim_workshops` | Có 2 FK này; `dim_workshops` tạo trước | database-schema.md ghi FK cho 2 cột này; yêu cầu schema giống hệt md |
| Định mức nguyên liệu (B6) | Mẫu ± 10% | UV ~−50% (tăng talc), chất đóng rắn TDI 0,45 + BAC 0,40, NC ~−20%, EXT ~+35%, WBI/WBE ~+40%; tổng mỗi SKU ≤ 0,97 | Định mức mẫu × giá nguyên liệu C0.8 vượt giá bán (UV, chất đóng rắn) hoặc lệch xa chi phí chế biến brief. Chốt ở checkpoint 1 |
| Chi phí chế biến 2026 | ~+3%/năm | ~+14% từ 01/2026 và thêm ~+10% từ Q2/2026 (dồn dần T4–T7) | Tăng giá nguyên liệu (C0.8) và bảng giá (C0.9) chỉ kéo lãi gộp 11T/2026 về ~257 tỷ, cao hơn cùng kỳ. Cần thêm chi phí để về 247 tỷ (C0.1). Chốt ở checkpoint 1 |
| Biên theo dòng 11T/2026 | PU 21,6%; AUX 21,3% | PU ~23,5%; AUX ~20%; WBI/WBE/UV thấp hơn mục tiêu 1–1,3 điểm | Tăng giá vốn PU tối đa ~16% theo C0.8, không đủ để về 21,6% |
| Nhóm khách 11T/2026 (C0.4) | Các nhóm cộng lại ~983 tỷ < 1.020 | KA, nhóm Mỹ đúng mục tiêu; nhóm Nhật/EU/Hàn/Úc +35%, nội địa/dự án/đại lý +34% | Bù phần thiếu ~37 tỷ. Chốt ở checkpoint 1 |
| Công nợ 18 khách Mỹ chịu thuế | Phải thu ~62 tỷ, DSO ~112 ngày | ~75 tỷ, DSO nhóm ~230 ngày | Phải thu ~62 tỷ không thể đi với doanh thu 3 tháng ~28 tỷ ở DSO 112. Giữ số tiền, DSO theo số liệu. Chốt ở checkpoint 1 |
| Quy tắc "phải thu ≤ doanh thu 120 ngày" | Mọi khách | Không áp cho 18 khách Mỹ chịu thuế; 8 dòng snapshot của khách trả chậm khác vượt nhẹ | Nợ quá hạn >90 ngày của 3 khách vượt hạn mức buộc phải vượt quy tắc này |
| Hạn mức tín dụng | 1–15 tỷ với khách thường | 20 khách tăng trưởng nhanh được nâng hạn mức (≥ 1,25 × phải thu cao nhất) | Để đúng 3 khách vượt hạn mức như kịch bản S3 |
| Top 30 khách | ~60% doanh thu | ~51% | Quy mô KA brief cho (top 25 = 450 tỷ) và hạn mức 1–15 tỷ của khách còn lại không cho phép 60% |
| Thị trường xuất khẩu | Mỹ 48%, EU 18% | Mỹ ~39%, EU ~24%, Nhật ~15% | Danh sách KA brief cho và C0.4 không đủ khách Mỹ ngoài 2 nhóm Mỹ |
| Mã SKU biến thể | `BT-PU2300-M30` | `BT-PU2300M30` | `product_id` VARCHAR(12), mã có gạch nối dài 13 ký tự |
| Pareto SKU | popularity 1/rank^1,1 | 1/rank^1,35; top 20% SKU ≈ 75–79% kg | Để đạt 70–75% |
| Bán kèm phụ trợ | Đóng rắn 0,5 + dung môi pha 0,6 kg/kg PU | Phụ trợ theo cơ cấu dòng của khách (~0,35 + 0,35) | Theo tỷ lệ brief, phụ trợ vượt tổng sản lượng AUX của C0.2 |
| Khiếu nại nền | kg ~0,3–0,4%, giá trị ~0,3% DT | kg ~0,2–0,25%, giá trị ~0,25–0,3% | Hoàn tiền = kg × đơn giá, nên kg 0,35% đã vượt 0,3% giá trị |
| Tỷ lệ khiếu nại WBE theo tháng SX | T6–T8: QNH ~11%, khác ~3% | QNH ~7–8%, khác ~2,5%; giá trị và khối lượng tổng (~9,3 tỷ, ~21 tấn) đúng | WBE tập trung ở khách QNH (~390/420 tấn hàng đã giao chưa khiếu nại ở QNH, brief ~180) |
| Lượng KA nhóm tháng 1 | Đơn giá PU ~61–62k, giá vốn 45,5k → 50,5k | ~63–65k; 48k → 55k | Giá vốn bao gồm tăng chi phí chế biến 2026 |
| Khách bảng giá: sản lượng gốc dung môi | Q1 +12% → T10–11 +8% | Q1 +12%, các quý sau ~+16% | Nhóm Nhật/EU/Hàn và nội địa phải tăng mạnh để bù phần thiếu ở C0.4 |
| Công suất | 2026 ~84%; WS-WB 2024 ~55% | 2026 ~90%; WS-WB 2024 ~43% | Sản lượng WBI+WBE 2024 theo C0.2 chỉ ~45% công suất 190 tấn/tháng |
| Tồn kho thành phẩm | 900–1.300 tấn (18–25 ngày) | 500–900 tấn (~15–17 ngày) | Hiệu chỉnh ở mức gần đúng theo yêu cầu |
| Số dòng | hóa đơn ~130K, mẻ ~19K, nguyên liệu theo mẻ ~95K | ~149K, ~15K, ~72K | Mẻ lớn hơn để tăng tồn kho; dòng hóa đơn tách theo mẻ (FIFO) |

## 5. Sinh lại dữ liệu

```bash
btchem_scripts/run_all.sh     # cần python3.12 + numpy + pandas, container mock_database đang chạy
```

Thứ tự: `gen_metadata.py` → `gen_master.py` (Phase B) → `sim_sales.py` → `sim_prod.py` → `sim_fin.py` (Phase C) → `write_sql.py` → nạp → `verify_schema.py` → `validate.py` (Phase D).
