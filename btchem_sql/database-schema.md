# DATA SCHEMA — BTCHEM SƠN GỖ BI
## Database: btchem_demo (MySQL 8.0, utf8mb4_unicode_ci)
## Phạm vi: 01/01/2024 – 30/11/2026 (35 tháng) | "Hiện tại" = 30/11/2026

Tên công ty và địa danh là thật. Khách hàng, nhà cung cấp, nhân viên kinh doanh, mã SKU là tên giả định. Giá trị ENUM viết tiếng Việt có dấu; gạch nối trong ENUM có dấu cách hai bên (ví dụ 'Tủ bếp - tủ lavabo').

---

## SƠ ĐỒ QUAN HỆ

```
dim_calendar (date_key PK)
  └── JOIN theo ngày với mọi cột ngày (invoice_date, claim_date, production_date, receipt_date...)
  └── month_start_date ↔ period_month của các bảng theo tháng

dim_sales_regions (sales_region_code PK)
  ├── dim_customers.sales_region_code
  ├── dim_sales_reps.sales_region_code
  ├── fact_sales_invoice_lines.sales_region_code
  └── fact_plan_monthly.sales_region_code

dim_sales_reps (sales_rep_id PK)
  ├── dim_customers.sales_rep_id
  └── fact_sales_invoice_lines.sales_rep_id

dim_customers (customer_id PK)
  ├── fact_customer_contracts.customer_id
  ├── fact_sales_invoice_lines.customer_id
  ├── fact_quality_claims.customer_id
  └── fact_ar_snapshots.customer_id

dim_product_lines (product_line_code PK)
  ├── dim_products.product_line_code
  ├── fact_price_list_changes.product_line_code
  ├── fact_production_batches.product_line_code
  ├── fact_sales_invoice_lines.product_line_code
  ├── fact_quality_claims.product_line_code
  ├── fact_fg_inventory_snapshots.product_line_code
  └── fact_plan_monthly.product_line_code

dim_workshops (workshop_id PK)
  ├── dim_product_lines.workshop_id
  ├── fact_production_batches.workshop_id
  └── fact_workshop_monthly.workshop_id

dim_products (product_id PK)
  ├── dim_product_recipes.product_id ──→ dim_raw_materials.material_code
  ├── fact_production_batches.product_id
  ├── fact_sales_invoice_lines.product_id
  ├── fact_quality_claims.product_id
  └── fact_fg_inventory_snapshots.product_id

dim_raw_materials (material_code PK)
  ├── dim_product_recipes.material_code
  ├── fact_raw_material_receipts.material_code
  └── fact_batch_material_usage.material_code

dim_suppliers (supplier_id PK)
  ├── fact_raw_material_receipts.supplier_id
  └── fact_batch_material_usage.supplier_id

fact_raw_material_receipts (receipt_id PK, lot_no UNIQUE)
  └── fact_batch_material_usage.lot_no

fact_production_batches (batch_id PK)
  ├── fact_batch_material_usage.batch_id
  ├── fact_sales_invoice_lines.batch_id
  ├── fact_quality_claims.batch_id
  └── fact_fg_inventory_snapshots.batch_id

fact_customer_contracts (contract_id PK)
  └── fact_sales_invoice_lines.contract_id (NULL nếu không theo hợp đồng)

fact_sales_invoice_lines (invoice_line_id PK) ⭐
  └── fact_quality_claims.invoice_line_id

Bảng tổng hợp (không có FK tới fact khác):
  fact_pnl_monthly (period_month PK)        = tổng hợp từ fact_sales_invoice_lines + fact_quality_claims
  fact_plan_monthly (plan_version, period_month, product_line_code, sales_region_code)
  fact_ar_snapshots (snapshot_date, customer_id) — SNAPSHOT
  fact_fg_inventory_snapshots (snapshot_date, batch_id) — SNAPSHOT
  fact_workshop_monthly (period_month, workshop_id)
```

**Chuỗi truy vết chất lượng:**
```
fact_quality_claims.batch_id
  → fact_production_batches (production_date, qc_result)
    → fact_batch_material_usage (material_code, lot_no, supplier_id)
      → fact_raw_material_receipts (receipt_date, unit_price_vnd) / dim_suppliers (supplier_name, supply_start_date)
```

**Chuỗi giá bán – giá vốn:**
```
fact_raw_material_receipts (giá mua theo lô) → fact_batch_material_usage → fact_production_batches.unit_cost_vnd_per_kg
  → fact_sales_invoice_lines.cogs_vnd
dim_customers.pricing_type / contract_renewal_month → fact_customer_contracts / fact_price_list_changes
  → fact_sales_invoice_lines.unit_price_vnd_per_kg
```

---

## DIMENSION TABLES

### 1. dim_calendar (1.461 dòng)
Lịch ngày 01/01/2024 – 31/12/2027.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `date_key` | DATE PK | Ngày | |
| `calendar_year` | SMALLINT | Năm | |
| `calendar_quarter` | TINYINT | Quý 1–4 | |
| `calendar_month` | TINYINT | Tháng 1–12 | |
| `month_start_date` | DATE | Ngày đầu tháng | JOIN với `period_month` |
| `iso_week` | TINYINT | Tuần ISO | |
| `day_of_week` | TINYINT | 1 = Thứ Hai … 7 = Chủ Nhật | |
| `is_working_day` | TINYINT | 1 nếu là ngày làm việc của văn phòng và kho (Thứ Hai – Thứ Bảy, trừ lễ) | Không xuất hóa đơn ngày Chủ Nhật, ngày lễ |
| `is_holiday` | TINYINT | 1 nếu là ngày nghỉ lễ | |
| `holiday_name` | VARCHAR(50) | Tên ngày lễ | NULL nếu không phải lễ |
| `is_tet_shutdown` | TINYINT | 1 nếu nhà máy dừng sản xuất dịp Tết | 07/02–15/02/2024; 26/01–03/02/2025; 14/02–22/02/2026; 03/02–11/02/2027 |

### 2. dim_sales_regions (4 dòng)
Cụm khách hàng (vùng bán hàng).

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `sales_region_code` | VARCHAR(4) PK | Mã cụm | 'DNB', 'QNH', 'MBC', 'MTN' |
| `sales_region_name` | VARCHAR(60) | Tên cụm | 'Đông Nam Bộ', 'Quy Nhơn – Nam Trung Bộ', 'Miền Bắc', 'Miền Trung – Tây Nguyên khác' |
| `provinces` | VARCHAR(200) | Các tỉnh/thành thuộc cụm | Địa giới từ 01/07/2025 |
| `main_furniture_type` | VARCHAR(100) | Loại đồ gỗ chủ yếu của khách trong cụm | |

### 3. dim_product_lines (7 dòng)
Dòng sản phẩm.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `product_line_code` | VARCHAR(4) PK | Mã dòng | 'PU', 'NC', 'EXT', 'WBI', 'WBE', 'UV', 'AUX' |
| `product_line_name` | VARCHAR(80) | Tên dòng | Sơn PU nội thất; Sơn NC; Sơn ngoại thất gốc dung môi; Sơn hệ nước nội thất; Sơn hệ nước ngoại thất; Sơn UV; Sản phẩm phụ trợ |
| `base_system` | ENUM | Hệ sơn | 'Gốc dung môi' (PU, NC, EXT, AUX), 'Hệ nước' (WBI, WBE), 'UV' |
| `application` | ENUM | Ứng dụng | 'Nội thất', 'Ngoại thất', 'Phụ trợ' |
| `workshop_id` | VARCHAR(6) FK | Xưởng sản xuất chính | → dim_workshops |
| `description` | VARCHAR(255) | Mô tả | |

### 4. dim_workshops (5 dòng)
Xưởng sản xuất.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `workshop_id` | VARCHAR(6) PK | Mã xưởng | 'WS-PU', 'WS-EX', 'WS-WB', 'WS-UV', 'WS-AX' |
| `workshop_name` | VARCHAR(80) | Tên xưởng | |
| `product_lines` | VARCHAR(40) | Dòng sản phẩm sản xuất tại xưởng | Ví dụ 'PU,NC'; 'WBI,WBE' |
| `monthly_capacity_kg` | INT | Công suất danh định, kg/tháng (26 ngày) | WS-PU 650.000; WS-EX 180.000; WS-WB 190.000; WS-UV 90.000; WS-AX 600.000 |

### 5. dim_products (~180 dòng)
Danh mục SKU (mã giả định).

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `product_id` | VARCHAR(12) PK | Mã SKU | Ví dụ 'BT-PU2300', 'BT-WE8300', 'BT-HD9100' |
| `product_name` | VARCHAR(120) | Tên sản phẩm | Ví dụ 'Phủ PU trong mờ 30%' |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | → dim_product_lines |
| `coat_type` | ENUM | Loại lớp sơn / loại sản phẩm | 'Lót', 'Phủ', 'Màu', 'Dầu - stain', 'Đóng rắn', 'Dung môi pha', 'Bột trét', 'Tinh màu', 'Khác' |
| `sheen` | VARCHAR(20) | Độ bóng | NULL với phụ trợ |
| `color_type` | ENUM | Màu sắc | 'Trong', 'Trắng', 'Màu'; NULL với phụ trợ |
| `pack_size_kg` | DECIMAL(6,1) | Quy cách đóng gói, kg/thùng | |
| `list_price_2026_vnd_per_kg` | DECIMAL(12,0) | Giá bảng giá chuẩn đầu năm 2026, đ/kg | Trước các lần điều chỉnh trong năm; giá hiện hành xem `fact_sales_invoice_lines.list_price_vnd_per_kg` |
| `launch_year` | SMALLINT | Năm ra mắt | |
| `product_status` | ENUM | Trạng thái | 'Đang bán', 'Ngừng' |

### 6. dim_raw_materials (18 dòng)
Danh mục nguyên liệu chính.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `material_code` | VARCHAR(8) PK | Mã nguyên liệu | Dung môi: RM-XYL (xylene), RM-TOL (toluene), RM-BAC (butyl acetate). Nhựa: RM-POL (polyol cho PU), RM-ALK (alkyd), RM-NCC (NC chips), RM-AEI (nhũ tương acrylic nội thất), RM-AEX (nhũ tương acrylic ngoại thất), RM-PUD (phân tán PU hệ nước), RM-UVO (oligomer UV), RM-UVM (monomer UV). Đóng rắn: RM-TDI. Bột màu: RM-TIO (TiO₂), RM-OXI (oxit sắt). Phụ gia: RM-ADD, RM-UVA (hấp thụ UV), RM-BIO (chống mốc). Bột độn: RM-TAL (talc) |
| `material_name` | VARCHAR(100) | Tên nguyên liệu | |
| `material_group` | ENUM | Nhóm | 'Dung môi', 'Nhựa - chất tạo màng', 'Chất đóng rắn', 'Bột màu', 'Phụ gia', 'Bột độn' |
| `is_imported` | TINYINT | 1 nếu chủ yếu nhập khẩu | |
| `main_use` | VARCHAR(150) | Dùng cho dòng sản phẩm nào | |

### 7. dim_suppliers (13 dòng)
Nhà cung cấp nguyên liệu (tên giả định).

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `supplier_id` | VARCHAR(8) PK | Mã nhà cung cấp | SUP-S01/S02/S03 (dung môi), SUP-R01/R02 (nhựa), SUP-H01 (TDI), SUP-N01 (NC), SUP-E01/E05 (nhũ tương), SUP-U01 (UV), SUP-P01 (bột màu), SUP-A01 (phụ gia), SUP-F01 (bột độn) |
| `supplier_name` | VARCHAR(150) | Tên nhà cung cấp | |
| `country` | VARCHAR(40) | Quốc gia | |
| `supply_category` | VARCHAR(100) | Nhóm nguyên liệu cung cấp | |
| `supply_start_date` | DATE | Ngày bắt đầu cung cấp cho BTChem | |
| `payment_term_days` | SMALLINT | Thời hạn thanh toán cho nhà cung cấp, ngày | |

### 8. dim_product_recipes (~900 dòng)
Định mức nguyên liệu chính theo SKU.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `product_id` | VARCHAR(12) PK, FK | SKU | → dim_products |
| `material_code` | VARCHAR(8) PK, FK | Nguyên liệu | → dim_raw_materials |
| `qty_kg_per_kg` | DECIMAL(6,4) | kg nguyên liệu cho 1 kg thành phẩm | Không gồm nước (hệ nước) và bao bì; tổng mỗi SKU < 1 |

### 9. dim_sales_reps (22 dòng)
Nhân viên kinh doanh (tên giả định).

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `sales_rep_id` | VARCHAR(6) PK | Mã nhân viên | 'SR01'… 'SR22' |
| `sales_rep_name` | VARCHAR(80) | Họ tên | |
| `sales_team` | ENUM | Nhóm kinh doanh | 'Key Account', 'Nhà máy Đông Nam Bộ', 'Quy Nhơn - Nam Trung Bộ', 'Miền Bắc', 'Dự án - Đại lý' |
| `sales_region_code` | VARCHAR(4) FK | Cụm phụ trách chính | → dim_sales_regions |

### 10. dim_customers (~280 dòng)
Khách hàng (tên giả định). ~260 khách đang giao dịch tại 30/11/2026.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `customer_id` | VARCHAR(6) PK | Mã khách hàng | 'C0001'… |
| `customer_name` | VARCHAR(200) | Tên khách hàng | |
| `customer_segment` | ENUM | Loại khách | 'Nhà máy đồ gỗ xuất khẩu', 'Nhà máy nội thất nội địa', 'Nhà thầu dự án nội thất', 'Đại lý sơn' |
| `product_focus` | ENUM | Nhóm sản phẩm chính của khách | 'Nội thất trong nhà', 'Tủ bếp - tủ lavabo', 'Khung ghế - sofa', 'Đồ gỗ ngoài trời', 'Ván - cửa gỗ', 'Thủ công mỹ nghệ', 'Dự án nội thất', 'Đại lý sơn' |
| `sales_region_code` | VARCHAR(4) FK | Cụm khách hàng | → dim_sales_regions |
| `province_city` | VARCHAR(60) | Tỉnh/thành | Địa giới từ 01/07/2025 (Bình Dương cũ → TP.HCM; Bình Định cũ → Gia Lai) |
| `main_export_market` | ENUM | Thị trường tiêu thụ chính của hàng khách sản xuất | 'Mỹ', 'EU', 'Nhật Bản', 'Hàn Quốc', 'Úc', 'Đa thị trường', 'Nội địa'. Thông tin hồ sơ của phòng kinh doanh |
| `us_export_share_pct` | DECIMAL(5,2) | Tỷ trọng hàng đi Mỹ trong sản lượng của khách, % | Ước tính của phòng kinh doanh |
| `is_key_account` | TINYINT | 1 nếu là Key Account | 25 khách |
| `pricing_type` | ENUM | Cơ chế giá hiện hành | 'Hợp đồng giá năm', 'Bảng giá chuẩn', 'Giá dự án' |
| `contract_renewal_month` | TINYINT | Tháng gia hạn hợp đồng giá năm | 1 hoặc 7; NULL nếu không có hợp đồng |
| `payment_term_days` | SMALLINT | Thời hạn thanh toán, ngày | |
| `credit_limit_vnd` | DECIMAL(18,0) | Hạn mức tín dụng hiện hành, VND | |
| `sales_rep_id` | VARCHAR(6) FK | Nhân viên kinh doanh phụ trách | → dim_sales_reps |
| `relationship_since` | SMALLINT | Năm bắt đầu giao dịch | |
| `customer_status` | ENUM | Trạng thái tại 30/11/2026 | 'Đang giao dịch', 'Ngừng giao dịch' |

---

## FACT TABLES

### 11. fact_sales_invoice_lines ⭐ (FACT CHÍNH — ~130K dòng)
Doanh thu theo dòng hóa đơn. 1 dòng = 1 SKU × 1 mẻ trong một hóa đơn. Ghi nhận doanh thu khi giao hàng.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `invoice_line_id` | BIGINT PK | Mã dòng hóa đơn | |
| `invoice_no` | VARCHAR(16) | Số hóa đơn | |
| `invoice_date` | DATE | Ngày giao hàng, ghi nhận doanh thu | |
| `customer_id` | VARCHAR(6) FK | Khách hàng | → dim_customers |
| `product_id` | VARCHAR(12) FK | SKU | → dim_products |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | → dim_product_lines |
| `batch_id` | VARCHAR(16) FK | Mẻ sản xuất xuất kho | → fact_production_batches |
| `sales_rep_id` | VARCHAR(6) FK | Nhân viên kinh doanh | = của khách |
| `sales_region_code` | VARCHAR(4) FK | Cụm khách hàng | = của khách |
| `pricing_type` | ENUM | Cơ chế giá áp dụng cho dòng hóa đơn | 'Hợp đồng giá năm', 'Bảng giá chuẩn', 'Giá dự án' |
| `contract_id` | VARCHAR(14) FK | Hợp đồng áp dụng | NULL nếu không theo hợp đồng |
| `qty_kg` | DECIMAL(10,1) | Khối lượng giao | kg |
| `list_price_vnd_per_kg` | DECIMAL(12,0) | Giá bảng giá chuẩn hiện hành tại ngày hóa đơn | đ/kg |
| `unit_price_vnd_per_kg` | DECIMAL(12,0) | Đơn giá bán thực tế (đã trừ chiết khấu) | đ/kg |
| `invoice_amount_vnd` | DECIMAL(18,0) | Doanh thu hóa đơn trước VAT, chưa trừ khiếu nại | VND |
| `cogs_vnd` | DECIMAL(18,0) | Giá vốn = qty_kg × giá thành của mẻ | VND |
| `gross_profit_before_claims_vnd` | DECIMAL(18,0) | invoice_amount_vnd − cogs_vnd | VND |

⚠️ **Doanh thu thuần cấp công ty lấy từ `fact_pnl_monthly.net_revenue_vnd` (đã trừ khiếu nại). Bảng này là doanh thu hóa đơn, chưa trừ khiếu nại.**
⚠️ **Biên theo khách hàng, dòng sản phẩm, nhóm khách: `SUM(gross_profit_before_claims_vnd)/SUM(invoice_amount_vnd)`.**

### 12. fact_quality_claims (~1.300 dòng)
Khiếu nại chất lượng đã chấp nhận, ghi giảm trừ doanh thu theo `claim_date`.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `claim_id` | VARCHAR(12) PK | Mã khiếu nại | |
| `claim_date` | DATE | Ngày chấp nhận, ghi giảm trừ doanh thu | |
| `customer_id` | VARCHAR(6) FK | Khách hàng | |
| `product_id` | VARCHAR(12) FK | SKU | |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | |
| `batch_id` | VARCHAR(16) FK | Mẻ sản xuất bị khiếu nại | → fact_production_batches |
| `invoice_line_id` | BIGINT FK | Dòng hóa đơn giao hàng gốc | → fact_sales_invoice_lines |
| `delivery_date` | DATE | Ngày giao hàng gốc | |
| `claim_reason` | ENUM | Lý do | 'Bong tróc - kém bám dính', 'Phồng rộp', 'Mốc - đổi màu', 'Lệch màu', 'Khô chậm - dính', 'Sai quy cách - bao bì', 'Khác' |
| `claim_qty_kg` | DECIMAL(10,1) | Khối lượng sơn bị khiếu nại | kg |
| `product_refund_vnd` | DECIMAL(18,0) | Hoàn tiền / đổi hàng cho phần sơn lỗi | VND |
| `compensation_vnd` | DECIMAL(18,0) | Bồi thường chi phí làm lại sản phẩm của khách | VND |
| `claim_amount_vnd` | DECIMAL(18,0) | Tổng giảm trừ doanh thu = refund + compensation | VND |

⚠️ **Khiếu nại phát sinh sau ngày giao từ vài ngày đến vài tháng. Lỗi ngoài trời thường xuất hiện sau 30–75 ngày. Khi tính tỷ lệ khiếu nại theo mẻ, mẻ giao gần đây chưa đủ thời gian phát sinh.**

### 13. fact_customer_contracts (~80 dòng)
Hợp đồng giá năm với khách Key Account.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `contract_id` | VARCHAR(14) PK | Mã hợp đồng | |
| `customer_id` | VARCHAR(6) FK | Khách hàng | |
| `start_date` | DATE | Ngày hiệu lực | |
| `end_date` | DATE | Ngày hết hạn | |
| `price_adjustment_pct` | DECIMAL(5,2) | Mức điều chỉnh đơn giá so với hợp đồng trước | % |
| `committed_volume_kg` | INT | Sản lượng cam kết cả kỳ | kg |
| `payment_term_days` | SMALLINT | Thời hạn thanh toán | ngày |
| `raw_material_clause` | ENUM | Điều khoản điều chỉnh giá theo nguyên liệu | 'Không có', 'Điều chỉnh khi nguyên liệu biến động trên 10%' |
| `contract_status` | ENUM | Trạng thái tại 30/11/2026 | 'Đã kết thúc', 'Đang hiệu lực' |

⚠️ **Đơn giá theo hợp đồng cố định suốt kỳ hợp đồng.**

### 14. fact_price_list_changes (~20 dòng)
Lịch sử điều chỉnh bảng giá chuẩn.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `change_id` | INT PK | Mã lần điều chỉnh | |
| `effective_date` | DATE | Ngày áp dụng | |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | |
| `adjustment_pct` | DECIMAL(5,2) | Mức điều chỉnh | % |
| `applies_to` | ENUM | Cơ chế giá áp dụng | 'Bảng giá chuẩn', 'Giá dự án' |
| `note` | VARCHAR(200) | Ghi chú | |

### 15. fact_raw_material_receipts (~5.000 dòng)
Nhập kho nguyên liệu theo lô.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `receipt_id` | VARCHAR(14) PK | Mã phiếu nhập | |
| `receipt_date` | DATE | Ngày nhập kho | |
| `material_code` | VARCHAR(8) FK | Nguyên liệu | |
| `supplier_id` | VARCHAR(8) FK | Nhà cung cấp | |
| `lot_no` | VARCHAR(20) UNIQUE | Số lô nguyên liệu | |
| `qty_kg` | DECIMAL(12,1) | Khối lượng nhập | kg |
| `unit_price_vnd` | DECIMAL(12,0) | Đơn giá mua (đã quy VND, gồm chi phí nhập khẩu) | đ/kg |
| `amount_vnd` | DECIMAL(18,0) | Giá trị nhập | VND |

⚠️ **Giá mua bình quân tháng = `SUM(amount_vnd)/SUM(qty_kg)`, không lấy AVG(unit_price_vnd).**

### 16. fact_production_batches (~19.000 dòng)
Mẻ sản xuất thành phẩm.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `batch_id` | VARCHAR(16) PK | Mã mẻ | Ví dụ 'B260612-WB-03' |
| `production_date` | DATE | Ngày sản xuất | |
| `workshop_id` | VARCHAR(6) FK | Xưởng | |
| `product_id` | VARCHAR(12) FK | SKU | |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | |
| `batch_qty_kg` | DECIMAL(10,1) | Sản lượng mẻ | kg |
| `material_cost_vnd` | DECIMAL(18,0) | Chi phí nguyên liệu = SUM(fact_batch_material_usage.cost_vnd) | VND |
| `conversion_cost_vnd` | DECIMAL(18,0) | Chi phí chế biến (nhân công, năng lượng, khấu hao, bao bì, SX chung) | VND |
| `unit_cost_vnd_per_kg` | DECIMAL(12,0) | Giá thành đơn vị | đ/kg |
| `qc_result` | ENUM | Kết quả QC tại nhà máy | 'Đạt', 'Đạt sau điều chỉnh', 'Không đạt - tái chế' |

⚠️ **`qc_result` là kết quả kiểm tra tại nhà máy trước khi xuất, không phản ánh lỗi phát sinh khi khách sử dụng. Mẻ 'Không đạt - tái chế' không có hóa đơn.**

### 17. fact_batch_material_usage (~95.000 dòng)
Nguyên liệu theo lô dùng cho từng mẻ. Phục vụ truy vết.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `batch_id` | VARCHAR(16) PK, FK | Mẻ sản xuất | |
| `material_code` | VARCHAR(8) PK, FK | Nguyên liệu | |
| `lot_no` | VARCHAR(20) PK, FK | Lô nguyên liệu | → fact_raw_material_receipts.lot_no |
| `supplier_id` | VARCHAR(8) FK | Nhà cung cấp của lô | Lặp lại từ phiếu nhập để tiện truy vết |
| `qty_kg` | DECIMAL(10,1) | Khối lượng dùng | kg |
| `cost_vnd` | DECIMAL(18,0) | Giá trị nguyên liệu | VND |

⚠️ **Một mẻ có 4–7 dòng (nhiều nguyên liệu, có thể nhiều lô). JOIN thẳng với hóa đơn sẽ nhân dòng. Lấy `DISTINCT batch_id, supplier_id` theo một `material_code` trước khi JOIN.**

### 18. fact_workshop_monthly (175 dòng)
Sản lượng và mức sử dụng công suất theo xưởng × tháng.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `period_month` | DATE PK | Tháng (ngày đầu tháng) | |
| `workshop_id` | VARCHAR(6) PK, FK | Xưởng | |
| `available_capacity_kg` | INT | Công suất khả dụng trong tháng (đã trừ ngày nghỉ, dừng Tết) | kg |
| `output_kg` | INT | Sản lượng sản xuất | kg |
| `utilization_pct` | DECIMAL(5,2) | output_kg / available_capacity_kg | % |
| `batch_count` | SMALLINT | Số mẻ | |

### 19. fact_fg_inventory_snapshots (~40.000 dòng) — SNAPSHOT
Tồn kho thành phẩm theo mẻ tại cuối tháng. Chỉ ghi mẻ còn tồn.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `snapshot_date` | DATE PK | Ngày chốt (cuối tháng) | |
| `batch_id` | VARCHAR(16) PK, FK | Mẻ còn tồn | |
| `product_id` | VARCHAR(12) FK | SKU | |
| `product_line_code` | VARCHAR(4) FK | Dòng sản phẩm | |
| `on_hand_kg` | DECIMAL(10,1) | Tồn kho | kg |
| `inventory_value_vnd` | DECIMAL(18,0) | Giá trị tồn theo giá thành mẻ | VND |

⚠️ **Lọc một `snapshot_date`. Không SUM nhiều snapshot.**

### 20. fact_ar_snapshots (~9.500 dòng) — SNAPSHOT
Công nợ phải thu theo khách hàng tại cuối tháng.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `snapshot_date` | DATE PK | Ngày chốt (cuối tháng) | |
| `customer_id` | VARCHAR(6) PK, FK | Khách hàng | |
| `not_due_vnd` | DECIMAL(18,0) | Chưa đến hạn | VND |
| `overdue_1_30_vnd` | DECIMAL(18,0) | Quá hạn 1–30 ngày | VND |
| `overdue_31_60_vnd` | DECIMAL(18,0) | Quá hạn 31–60 ngày | VND |
| `overdue_61_90_vnd` | DECIMAL(18,0) | Quá hạn 61–90 ngày | VND |
| `overdue_over_90_vnd` | DECIMAL(18,0) | Quá hạn trên 90 ngày | VND |
| `total_ar_vnd` | DECIMAL(18,0) | Tổng phải thu (trước VAT, đơn giản hóa) | VND |
| `credit_limit_vnd` | DECIMAL(18,0) | Hạn mức tín dụng tại ngày chốt | VND |

⚠️ **Lọc một `snapshot_date`. Không SUM nhiều snapshot. Vượt hạn mức: `total_ar_vnd` > `credit_limit_vnd` cùng dòng.**

### 21. fact_pnl_monthly (35 dòng)
Kết quả kinh doanh theo tháng, chỉ đến lãi gộp.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `period_month` | DATE PK | Tháng (ngày đầu tháng) | |
| `sales_volume_kg` | DECIMAL(14,1) | Sản lượng bán = SUM(qty_kg) hóa đơn | kg |
| `gross_invoiced_vnd` | DECIMAL(18,0) | Doanh thu hóa đơn | VND |
| `claims_vnd` | DECIMAL(18,0) | Giảm trừ khiếu nại (theo claim_date) | VND |
| `net_revenue_vnd` | DECIMAL(18,0) | Doanh thu thuần = gross_invoiced − claims | VND |
| `cogs_vnd` | DECIMAL(18,0) | Giá vốn | VND |
| `gross_profit_vnd` | DECIMAL(18,0) | Lãi gộp = net_revenue − cogs | VND |

⚠️ **Không có chi phí bán hàng, quản lý, tài chính, LNTT, LNST.**

### 22. fact_plan_monthly (336 dòng)
Kế hoạch theo tháng × dòng sản phẩm × cụm khách hàng.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `plan_version` | VARCHAR(10) PK | Phiên bản | Chỉ có 'KH_2026' |
| `period_month` | DATE PK | Tháng | 01/2026 – 12/2026 |
| `product_line_code` | VARCHAR(4) PK, FK | Dòng sản phẩm | |
| `sales_region_code` | VARCHAR(4) PK, FK | Cụm khách hàng | |
| `revenue_plan_vnd` | DECIMAL(18,0) | Doanh thu thuần kế hoạch | VND |
| `volume_plan_kg` | DECIMAL(12,1) | Sản lượng kế hoạch | kg |
| `gross_profit_plan_vnd` | DECIMAL(18,0) | Lãi gộp kế hoạch | VND |

⚠️ **Kế hoạch không chia theo khách hàng hay nhóm khách.**

### Metadata
`_meta_tables`, `_meta_columns`, `_meta_kpi`, `_meta_glossary`: mô tả bảng, cột, công thức KPI và thuật ngữ. Đọc khi cần xác nhận nghĩa của cột hoặc thuật ngữ.

---

## SQL TEMPLATES

### 1. Thực hiện so với kế hoạch và cùng kỳ (lũy kế 11 tháng)
```sql
-- Thực hiện theo năm, 11 tháng đầu
SELECT YEAR(period_month) AS nam,
       SUM(net_revenue_vnd)/1e9 AS dt_thuan_ty,
       SUM(gross_profit_vnd)/1e9 AS lai_gop_ty,
       SUM(gross_profit_vnd)/SUM(net_revenue_vnd)*100 AS bien_pct,
       SUM(sales_volume_kg)/1e3 AS san_luong_tan,
       SUM(claims_vnd)/1e9 AS khieu_nai_ty
FROM fact_pnl_monthly
WHERE MONTH(period_month) <= 11
GROUP BY nam;

-- Kế hoạch 11 tháng 2026
SELECT SUM(revenue_plan_vnd)/1e9 AS kh_dt_ty, SUM(gross_profit_plan_vnd)/1e9 AS kh_lg_ty
FROM fact_plan_monthly
WHERE plan_version = 'KH_2026' AND period_month BETWEEN '2026-01-01' AND '2026-11-01';
```

### 2. Doanh thu, biên theo dòng sản phẩm, so cùng kỳ
```sql
SELECT pl.product_line_name, YEAR(i.invoice_date) AS nam,
       SUM(i.qty_kg)/1e3 AS tan,
       SUM(i.invoice_amount_vnd)/1e9 AS dt_ty,
       SUM(i.invoice_amount_vnd)/SUM(i.qty_kg) AS gia_ban_dkg,
       SUM(i.cogs_vnd)/SUM(i.qty_kg) AS gia_von_dkg,
       SUM(i.gross_profit_before_claims_vnd)/SUM(i.invoice_amount_vnd)*100 AS bien_truoc_kn
FROM fact_sales_invoice_lines i
JOIN dim_product_lines pl ON pl.product_line_code = i.product_line_code
WHERE MONTH(i.invoice_date) <= 11 AND i.invoice_date >= '2025-01-01'
GROUP BY pl.product_line_name, nam
ORDER BY pl.product_line_name, nam;
```

### 3. Biên theo cơ chế giá và nhóm khách theo tháng
```sql
-- Theo cơ chế giá tại thời điểm hóa đơn, có thể tách thêm theo is_key_account, contract_renewal_month, khách hàng
SELECT DATE_FORMAT(i.invoice_date, '%Y-%m') AS thang,
       i.pricing_type,
       SUM(i.invoice_amount_vnd)/1e9 AS dt_ty,
       SUM(i.invoice_amount_vnd)/SUM(i.qty_kg) AS gia_ban_dkg,
       SUM(i.cogs_vnd)/SUM(i.qty_kg) AS gia_von_dkg,
       SUM(i.gross_profit_before_claims_vnd)/SUM(i.invoice_amount_vnd)*100 AS bien_pct
FROM fact_sales_invoice_lines i
WHERE i.invoice_date >= '2025-07-01'
GROUP BY thang, i.pricing_type
ORDER BY thang, i.pricing_type;
```

### 4. Giá mua nguyên liệu theo tháng và nhà cung cấp
```sql
SELECT DATE_FORMAT(r.receipt_date, '%Y-%m') AS thang, m.material_name, s.supplier_name,
       SUM(r.amount_vnd)/SUM(r.qty_kg) AS gia_bq_dkg,
       SUM(r.qty_kg)/1e3 AS tan_nhap
FROM fact_raw_material_receipts r
JOIN dim_raw_materials m ON m.material_code = r.material_code
JOIN dim_suppliers s ON s.supplier_id = r.supplier_id
WHERE r.receipt_date >= '2025-07-01'
  AND m.material_group IN ('Dung môi', 'Nhựa - chất tạo màng', 'Chất đóng rắn')
GROUP BY thang, m.material_name, s.supplier_name
ORDER BY m.material_name, thang;
```

### 5. Công nợ: tổng, DSO, tuổi nợ, khách vượt hạn mức
```sql
-- Tổng và DSO tại một ngày chốt
SELECT SUM(a.total_ar_vnd)/1e9 AS tong_pt_ty,
       SUM(a.overdue_over_90_vnd)/1e9 AS qua_han_90_ty,
       SUM(a.total_ar_vnd) /
         (SELECT SUM(net_revenue_vnd) FROM fact_pnl_monthly
          WHERE period_month BETWEEN '2026-09-01' AND '2026-11-01') * 91 AS dso_ngay
FROM fact_ar_snapshots a
WHERE a.snapshot_date = '2026-11-30';

-- Theo cụm và loại khách (đổi chiều phân nhóm theo câu hỏi: product_focus, main_export_market, sales_rep_id...)
SELECT c.sales_region_code, c.customer_segment,
       COUNT(*) AS so_khach,
       SUM(a.total_ar_vnd)/1e9 AS tong_pt_ty,
       SUM(a.overdue_61_90_vnd + a.overdue_over_90_vnd)/1e9 AS qua_han_tren_60_ty
FROM fact_ar_snapshots a
JOIN dim_customers c ON c.customer_id = a.customer_id
WHERE a.snapshot_date = '2026-11-30'
GROUP BY c.sales_region_code, c.customer_segment
ORDER BY qua_han_tren_60_ty DESC;

-- Khách vượt hạn mức và giá trị hàng giao trong 2 tháng gần nhất
SELECT a.customer_id, c.customer_name,
       a.total_ar_vnd/1e9 AS pt_ty, a.credit_limit_vnd/1e9 AS han_muc_ty,
       a.overdue_over_90_vnd/1e9 AS qua_han_90_ty,
       COALESCE((SELECT SUM(i.invoice_amount_vnd) FROM fact_sales_invoice_lines i
                 WHERE i.customer_id = a.customer_id
                   AND i.invoice_date BETWEEN '2026-10-01' AND '2026-11-30'), 0)/1e9 AS giao_2_thang_ty
FROM fact_ar_snapshots a
JOIN dim_customers c ON c.customer_id = a.customer_id
WHERE a.snapshot_date = '2026-11-30' AND a.total_ar_vnd > a.credit_limit_vnd
ORDER BY pt_ty DESC;
```

### 6. Khiếu nại theo dòng, lý do và cụm
```sql
SELECT DATE_FORMAT(q.claim_date, '%Y-%m') AS thang, q.product_line_code, q.claim_reason,
       i.sales_region_code,
       SUM(q.claim_qty_kg)/1e3 AS tan_kn,
       SUM(q.claim_amount_vnd)/1e9 AS gia_tri_ty
FROM fact_quality_claims q
JOIN fact_sales_invoice_lines i ON i.invoice_line_id = q.invoice_line_id
WHERE q.claim_date >= '2026-01-01'
GROUP BY thang, q.product_line_code, q.claim_reason, i.sales_region_code
ORDER BY thang, gia_tri_ty DESC;
```

### 7. Truy vết khiếu nại theo mẻ → lô nguyên liệu → nhà cung cấp
```sql
-- Tỷ lệ khiếu nại theo mẻ của một dòng, tách theo nhà cung cấp của một nguyên liệu chính
-- Đổi product_line_code và material_code theo dòng cần xét
-- (PU / RM-POL, NC / RM-NCC, EXT / RM-ALK, WBI / RM-AEI, WBE / RM-AEX, UV / RM-UVO)
WITH sup AS (
  SELECT DISTINCT batch_id, supplier_id
  FROM fact_batch_material_usage
  WHERE material_code = 'RM-POL'
),
ship AS (
  SELECT batch_id, SUM(qty_kg) AS kg_giao
  FROM fact_sales_invoice_lines
  WHERE product_line_code = 'PU'
  GROUP BY batch_id
),
cl AS (
  SELECT batch_id, SUM(claim_qty_kg) AS kg_kn, SUM(claim_amount_vnd) AS gt_kn
  FROM fact_quality_claims
  GROUP BY batch_id
)
SELECT DATE_FORMAT(b.production_date, '%Y-%m') AS thang_sx,
       sup.supplier_id,
       COUNT(*) AS so_me,
       SUM(ship.kg_giao)/1e3 AS tan_da_giao,
       SUM(COALESCE(cl.kg_kn, 0))/SUM(ship.kg_giao)*100 AS ty_le_kn_pct,
       SUM(COALESCE(cl.gt_kn, 0))/1e9 AS gia_tri_kn_ty,
       SUM(b.qc_result = 'Đạt')/COUNT(*)*100 AS qc_dat_pct
FROM fact_production_batches b
JOIN sup ON sup.batch_id = b.batch_id
JOIN ship ON ship.batch_id = b.batch_id
LEFT JOIN cl ON cl.batch_id = b.batch_id
WHERE b.product_line_code = 'PU' AND b.production_date >= '2025-07-01'
GROUP BY thang_sx, sup.supplier_id
ORDER BY thang_sx, sup.supplier_id;
```

### 8. Mùa vụ và dự phóng tháng còn lại
```sql
-- Chuỗi tháng 3 năm để tính hệ số mùa vụ (tháng / bình quân năm)
SELECT YEAR(period_month) AS nam, MONTH(period_month) AS thang,
       net_revenue_vnd/1e9 AS dt_ty,
       net_revenue_vnd / AVG(net_revenue_vnd) OVER (PARTITION BY YEAR(period_month)) AS he_so,
       gross_profit_vnd/net_revenue_vnd*100 AS bien_pct
FROM fact_pnl_monthly
ORDER BY period_month;
-- Lưu ý: năm 2026 chỉ có 11 tháng nên hệ số 2026 lệch, dùng 2024–2025 để tính hệ số tháng 12
```

---

## JOIN WARNINGS

1. **fact_sales_invoice_lines ↔ fact_batch_material_usage:** một mẻ có nhiều dòng nguyên liệu và có thể nhiều lô cùng nguyên liệu. JOIN thẳng sẽ nhân doanh thu. Lọc một `material_code`, lấy `DISTINCT batch_id, supplier_id` (hoặc aggregate theo batch) trước khi JOIN.
2. **fact_quality_claims ↔ fact_sales_invoice_lines:** JOIN qua `invoice_line_id` để lấy cụm, nhân viên, đơn giá của lần giao gốc. Không JOIN qua `batch_id` + `customer_id`, vì một khách có thể nhận cùng mẻ nhiều lần.
3. **Doanh thu thuần ≠ doanh thu hóa đơn:** cấp công ty dùng `fact_pnl_monthly`. Nếu tự tính từ hóa đơn thì phải trừ khiếu nại theo `claim_date`. Khiếu nại ghi theo ngày chấp nhận, không theo ngày giao.
4. **fact_ar_snapshots, fact_fg_inventory_snapshots = SNAPSHOT:** dùng `WHERE snapshot_date = 'YYYY-MM-DD'` (ngày cuối tháng). Không SUM nhiều snapshot. So sánh xu hướng thì GROUP BY snapshot_date.
5. **DSO:** mẫu số là doanh thu thuần 3 tháng gần nhất từ `fact_pnl_monthly` (theo `period_month`), không lấy từ bảng công nợ.
6. **fact_customer_contracts ↔ fact_sales_invoice_lines:** mỗi khách KA có nhiều hợp đồng theo năm. JOIN qua `contract_id` trên hóa đơn, không JOIN qua `customer_id` (sẽ nhân dòng).
7. **pricing_type:** `dim_customers.pricing_type` là cơ chế hiện hành; `fact_sales_invoice_lines.pricing_type` là cơ chế tại thời điểm hóa đơn. Phân tích lịch sử dùng cột trên hóa đơn.
8. **fact_plan_monthly:** grain tháng × dòng × cụm. Không có chiều khách hàng. So với thực hiện thì aggregate hóa đơn về cùng grain (dòng, cụm của hóa đơn).
9. **fact_raw_material_receipts:** giá bình quân = `SUM(amount_vnd)/SUM(qty_kg)`. Giá nhập tháng nào chưa chắc là giá vốn tháng đó: nguyên liệu dùng theo FIFO, trễ 2–5 tuần.
10. **Tỷ lệ khiếu nại:** mẫu số là kg đã giao cùng phạm vi (cùng dòng, cùng kỳ hoặc cùng mẻ). Mẻ giao trong 60 ngày gần nhất chưa đủ thời gian phát sinh khiếu nại; nêu rõ khi kết luận.
11. **Thông tin hồ sơ khách** (`main_export_market`, `us_export_share_pct`, `product_focus`) là giá trị hiện hành, không có lịch sử thay đổi.

---

## ĐƠN VỊ TIỀN TỆ VÀ ĐO LƯỜNG

| Bảng | Cột | Đơn vị |
|------|-----|--------|
| fact_sales_invoice_lines | invoice_amount_vnd, cogs_vnd, gross_profit_before_claims_vnd | VND |
| fact_sales_invoice_lines | list_price_vnd_per_kg, unit_price_vnd_per_kg | đ/kg |
| fact_sales_invoice_lines | qty_kg | kg |
| fact_quality_claims | product_refund_vnd, compensation_vnd, claim_amount_vnd | VND |
| fact_quality_claims | claim_qty_kg | kg |
| fact_raw_material_receipts | unit_price_vnd | đ/kg |
| fact_raw_material_receipts | amount_vnd | VND |
| fact_production_batches | material_cost_vnd, conversion_cost_vnd | VND |
| fact_production_batches | unit_cost_vnd_per_kg | đ/kg |
| fact_batch_material_usage | cost_vnd | VND |
| fact_ar_snapshots | tất cả cột *_vnd | VND (trước VAT) |
| fact_fg_inventory_snapshots | inventory_value_vnd | VND |
| fact_pnl_monthly | các cột *_vnd | VND |
| fact_pnl_monthly | sales_volume_kg | kg |
| fact_plan_monthly | revenue_plan_vnd, gross_profit_plan_vnd | VND |
| fact_plan_monthly | volume_plan_kg | kg |
| dim_customers | credit_limit_vnd | VND |
| dim_workshops / fact_workshop_monthly | *_kg | kg |

Format hiển thị cho lãnh đạo:
- > 1 tỷ: "X,X tỷ"
- < 1 tỷ: "XXX triệu"
- Sản lượng: tấn ("15.800 tấn"); giá: "64.500 đ/kg"
- Phần trăm: 1 chữ số thập phân; thay đổi biên dùng "điểm %"
