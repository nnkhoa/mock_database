# DATA SCHEMA — COLGATE-PALMOLIVE VIỆT NAM | ORAL CARE & PERSONAL CARE BI
## Database: colgate_demo (MySQL 8.0, utf8mb4_unicode_ci)
## Phạm vi: 2024-12-01 – 2026-11-30 (24 tháng) | "Hiện tại" = cuối 11/2026
## Kế hoạch: KH 2025, KH 2026, KH 2027 sơ bộ | Lịch (dim_calendar) đến 2027-12-31

---

## SƠ ĐỒ QUAN HỆ

```
dim_calendar (calendar_date PK)
  ├── fact_sales_invoices.invoice_date
  ├── fact_ecom_daily.order_date
  ├── fact_secondary_sales.week_start_date      (= dim_calendar.week_start_date, Thứ Hai)
  ├── fact_distributor_inventory.snapshot_date  (Chủ Nhật)
  ├── fact_off_invoice_spend.spend_month        (= dim_calendar.month_start_date)
  ├── fact_retail_audit.audit_month             (= month_start_date)
  ├── fact_sales_targets.target_month           (= month_start_date)
  ├── fact_production.production_month          (= month_start_date)
  └── fact_fx_rates.rate_date

dim_regions (region_id PK)
  ├── dim_sales_areas.region_id
  ├── dim_customers.region_id                   (chỉ NPP)
  ├── dim_promotions.region_id                  (NULL = toàn quốc)
  ├── fact_sales_invoices.region_id             (vùng giao hàng; NULL với EXPORT)
  ├── fact_off_invoice_spend.region_id
  ├── fact_secondary_sales.region_id
  ├── fact_retail_audit.region_id
  └── fact_sales_targets.region_id              (NULL với EXPORT)

dim_sales_areas (area_id PK)
  ├── dim_customers.area_id                     (chỉ NPP)
  ├── fact_sales_invoices.area_id               (chỉ GT có giá trị ổn định)
  └── fact_secondary_sales.area_id              (chỉ GT)

dim_channels (channel_id PK)   1=GT 2=MT 3=ECOM 4=PHARMA 5=EXPORT
  ├── dim_customers.channel_id
  ├── dim_promotions.channel_id
  ├── fact_price_list.channel_id
  ├── fact_sales_invoices.channel_id
  ├── fact_off_invoice_spend.channel_id
  ├── fact_secondary_sales.channel_id
  └── fact_sales_targets.channel_id

dim_customers (customer_id PK)
  ├── dim_promotions.customer_id
  ├── fact_sales_invoices.customer_id
  ├── fact_off_invoice_spend.customer_id
  ├── fact_secondary_sales.customer_id
  ├── fact_distributor_inventory.customer_id    (chỉ NPP)
  └── fact_ecom_daily.customer_id               (chỉ sàn)

dim_products (product_id PK)
  ├── bridge_promotion_products.product_id
  ├── fact_price_list.product_id
  ├── fact_sales_invoices.product_id
  ├── fact_off_invoice_spend.product_id         (thường NULL)
  ├── fact_secondary_sales.product_id
  ├── fact_distributor_inventory.product_id
  ├── fact_ecom_daily.product_id
  └── fact_production.product_id

dim_promotions (promo_id PK)
  ├── bridge_promotion_products.promo_id
  ├── fact_sales_invoices.promo_id
  ├── fact_off_invoice_spend.promo_id
  └── fact_ecom_daily.promo_id

dim_price_change_events (event_id PK)
  └── fact_price_list.price_event_id

dim_competitor_brands (brand_id PK)
  └── fact_retail_audit.brand_id

dim_production_lines (line_id PK)
  └── fact_production.line_id
```

**Bảng metadata:** `_meta_tables`, `_meta_columns`, `_meta_kpi`, `_meta_glossary` — mô tả bảng, cột, công thức KPI, thuật ngữ.

---

## DIMENSION TABLES

### 1. dim_calendar (~1.126 dòng)
Lịch ngày 2024-12-01 → 2027-12-31, có đánh dấu Tết và ngày sale TMĐT.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `calendar_date` | DATE PK | Ngày | |
| `year` | SMALLINT | Năm | |
| `quarter` | TINYINT | Quý 1–4 | |
| `month` | TINYINT | Tháng 1–12 | |
| `month_start_date` | DATE | Ngày đầu tháng | JOIN với các fact theo tháng |
| `week_start_date` | DATE | Thứ Hai của tuần | JOIN với fact_secondary_sales |
| `iso_week` | TINYINT | Tuần ISO | |
| `day_of_week` | TINYINT | 1=Thứ Hai … 7=Chủ Nhật | |
| `day_name` | VARCHAR(20) | Tên thứ | |
| `is_weekend` | TINYINT | 1 = Thứ Bảy/Chủ Nhật | |
| `days_to_tet` | SMALLINT | Số ngày so với mùng 1 Tết gần nhất | Âm = trước Tết. Tết: 29/01/2025, 17/02/2026, 06/02/2027 |
| `tet_phase` | VARCHAR(20) | Trước Tết / Tết / Sau Tết / NULL | Trước Tết = −42..−3; Tết = −2..+5; Sau Tết = +6..+26 |
| `is_mega_sale_day` | TINYINT | 1 = ngày đôi sale TMĐT | 1.1 … 12.12 |
| `mega_sale_name` | VARCHAR(20) | Ví dụ "11.11" | |
| `is_payday_sale` | TINYINT | 1 = ngày 15 hoặc 25 | |

### 2. dim_regions (4 dòng)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `region_id` | TINYINT PK | | 1=Miền Bắc, 2=Miền Trung, 3=Đông Nam Bộ, 4=Tây Nam Bộ |
| `region_code` | VARCHAR(10) | MB / MTR / DNB / TNB | |
| `region_name` | VARCHAR(50) | Tên vùng | "Miền Nam" trong câu hỏi = Đông Nam Bộ + Tây Nam Bộ (region_id 3, 4) |

### 3. dim_sales_areas (18 dòng)
Khu vực bán hàng (territory), cấp dưới vùng.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `area_id` | SMALLINT PK | | |
| `area_code` | VARCHAR(10) | | |
| `area_name` | VARCHAR(100) | Ví dụ "Cần Thơ – Hậu Giang – Sóc Trăng", "TP.HCM khu trung tâm" | |
| `region_id` | TINYINT FK | → dim_regions | |
| `population_weight` | DECIMAL(6,4) | Tỷ trọng sức mua trong vùng | Tổng mỗi vùng = 1 |

### 4. dim_channels (5 dòng)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `channel_id` | TINYINT PK | | 1=GT, 2=MT, 3=ECOM, 4=PHARMA, 5=EXPORT |
| `channel_code` | VARCHAR(10) | GT / MT / ECOM / PHARMA / EXPORT | |
| `channel_name` | VARCHAR(50) | Kênh truyền thống / Kênh hiện đại / Thương mại điện tử / Chuỗi nhà thuốc / Xuất khẩu affiliate | |
| `is_domestic` | TINYINT | 1 = nội địa | Lọc `is_domestic = 1` cho mọi phân tích nội địa |

### 5. dim_customers (~87 dòng)
Khách hàng trực tiếp (sell-in).

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `customer_id` | INT PK | | |
| `customer_code` | VARCHAR(20) | NPP001…NPP064, MT…, EC…, PH…, AF… | |
| `customer_name` | VARCHAR(150) | Tên khách | NPP: tên giả định. MT/ECOM/PHARMA: tên thật (Saigon Co.op, WinMart, Bách Hóa Xanh, Central Retail, AEON Việt Nam, Lotte Mart, MM Mega Market; Shopee Mall, TikTok Shop, Lazada Mall; Long Châu, Pharmacity, An Khang). Affiliate: Colgate-Palmolive + tên nước |
| `customer_type` | VARCHAR(50) | Nhà phân phối / Chuỗi bán lẻ hiện đại / Sàn TMĐT / Chuỗi nhà thuốc / Affiliate | |
| `channel_id` | TINYINT FK | → dim_channels | |
| `region_id` | TINYINT FK | Vùng của NPP | NULL với MT, ECOM, PHARMA (khách toàn quốc) và Affiliate |
| `area_id` | SMALLINT FK | Khu vực của NPP | NULL với khách không phải NPP |
| `country_name` | VARCHAR(50) | Việt Nam hoặc nước của affiliate | |
| `billing_currency` | CHAR(3) | VND / USD | Affiliate = USD |
| `payment_terms_days` | SMALLINT | Số ngày công nợ | |
| `start_date` | DATE | Ngày bắt đầu hợp tác | |
| `is_active` | TINYINT | | |

### 6. dim_products (~92 dòng: 72 nội địa + 20 xuất khẩu)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `product_id` | INT PK | | |
| `sku_code` | VARCHAR(20) | CP-TP-xxx (kem), CP-TB-xxx (bàn chải), CP-MW-xxx (Plax), CP-PC-xxx (Palmolive), EX-xxx (xuất khẩu) | |
| `sku_name` | VARCHAR(150) | Ví dụ "Kem đánh răng Colgate MaxFresh Bạc Hà 230g" | |
| `brand_name` | VARCHAR(30) | Colgate / Plax / Palmolive | |
| `category_name` | VARCHAR(50) | Kem đánh răng / Bàn chải / Nước súc miệng / Chăm sóc cá nhân | |
| `sub_brand` | VARCHAR(50) | Ngừa Sâu Răng, MaxFresh, Thảo Dược, Optic White, Total, Sensitive, Kids, SlimSoft, Extra Clean, ZigZag, 360°, Plax, Palmolive Naturals, Palmolive Men… | |
| `segment` | VARCHAR(20) | Core / Premium / Kids | Áp dụng mọi ngành hàng |
| `pack_size` | DECIMAL(8,2) | Quy cách | |
| `pack_unit` | VARCHAR(10) | g / ml / cái / vỉ | |
| `weight_g` | DECIMAL(8,2) | Khối lượng kem (g) | Chỉ kem đánh răng; dùng quy đổi giá/100g |
| `units_per_case` | SMALLINT | Số đơn vị/thùng | |
| `market` | VARCHAR(20) | Nội địa / Xuất khẩu | |
| `source_type` | VARCHAR(50) | Sản xuất tại Mỹ Phước / Nhập khẩu từ affiliate | |
| `launch_date` | DATE | | |
| `is_active` | TINYINT | | Combo Tết chỉ bán T11–T1 |
| `popularity_weight` | DECIMAL(8,5) | Trọng số sinh data | Không dùng cho phân tích |

### 7. dim_competitor_brands (5 dòng)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `brand_id` | SMALLINT PK | | 1=Colgate, 2=P/S, 3=Closeup, 4=Sensodyne, 5=Khác |
| `brand_name` | VARCHAR(50) | | |
| `manufacturer_name` | VARCHAR(100) | Colgate-Palmolive / Unilever / Haleon / Các hãng khác | |
| `is_own_brand` | TINYINT | 1 = Colgate | |

### 8. dim_promotions (~60 dòng)
Promo calendar 12/2024–11/2026.

| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `promo_id` | INT PK | | |
| `promo_code` | VARCHAR(30) | Ví dụ PRM-2026-GT-07 | |
| `promo_name` | VARCHAR(200) | Tên chương trình | |
| `mechanic` | VARCHAR(50) | Tặng kèm / Giảm giá trực tiếp / Chiết khấu thêm NPP / Trưng bày / Voucher sàn / Combo | |
| `channel_id` | TINYINT FK | Kênh chính | Chương trình chạy nhiều kênh: chọn kênh chính, kênh còn lại thể hiện qua promo_id trên fact |
| `region_id` | TINYINT FK | | NULL = toàn quốc |
| `customer_id` | INT FK | Khách cụ thể | NULL = mọi khách trong kênh |
| `start_date` / `end_date` | DATE | Thời gian chạy | |
| `planned_budget_vnd` | DECIMAL(18,2) | Ngân sách duyệt (VND) | Chi phí thực tế tính từ fact (xem SQL template 4) |
| `objective` | VARCHAR(200) | Mục tiêu | |

### 9. bridge_promotion_products (~400 dòng)
| Cột | Kiểu | Mô tả |
|-----|------|-------|
| `promo_id` | INT PK, FK | → dim_promotions |
| `product_id` | INT PK, FK | → dim_products |

### 10. dim_price_change_events (3 dòng)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `event_id` | SMALLINT PK | | |
| `effective_date` | DATE | Ngày hiệu lực | |
| `event_name` | VARCHAR(150) | Tên đợt điều chỉnh | |
| `product_scope` | VARCHAR(200) | Phạm vi SKU | |
| `channel_scope` | VARCHAR(100) | Phạm vi kênh | |
| `avg_list_price_change_pct` | DECIMAL(5,2) | Mức điều chỉnh giá niêm yết bình quân (%) | |
| `note` | VARCHAR(300) | | |

### 11. dim_production_lines (10 dòng)
| Cột | Kiểu | Mô tả | Ghi chú |
|-----|------|-------|---------|
| `line_id` | SMALLINT PK | | |
| `line_code` | VARCHAR(10) | TP-L1…TP-L4 (kem), TB-L1…TB-L6 (bàn chải) | |
| `line_name` | VARCHAR(100) | | |
| `product_category` | VARCHAR(50) | Kem đánh răng / Bàn chải | |
| `capacity_units_per_month` | INT | Công suất thiết kế (đơn vị/tháng) | Kem 5,5 triệu tuýp/line; bàn chải 9 triệu cây/line |

---

## FACT TABLES

### 12. fact_sales_invoices ⭐ (FACT CHÍNH — ~600K dòng)
Sell-in: dòng hóa đơn Colgate-Palmolive VN bán cho khách trực tiếp, gồm nội địa và xuất khẩu affiliate. ECOM ghi 1 dòng/ngày/sàn/SKU.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `invoice_line_id` | BIGINT PK | | |
| `invoice_no` | VARCHAR(20) | Số hóa đơn | |
| `invoice_date` | DATE FK | → dim_calendar | |
| `customer_id` | INT FK | → dim_customers | |
| `channel_id` | TINYINT FK | → dim_channels | |
| `region_id` | TINYINT FK | Vùng giao hàng | NULL với EXPORT |
| `area_id` | SMALLINT FK | Khu vực giao hàng | Chỉ GT; MT/ECOM/PHARMA có thể NULL |
| `product_id` | INT FK | → dim_products | |
| `promo_id` | INT FK | Chương trình áp dụng trên hóa đơn | NULL nếu không có |
| `quantity_units` | INT | Số đơn vị | cái/tuýp/chai |
| `list_price_vnd` | DECIMAL(14,2) | Giá niêm yết áp dụng | VND/đơn vị, chưa VAT |
| `gross_amount_vnd` | DECIMAL(18,2) | quantity × list_price | VND |
| `trade_discount_vnd` | DECIMAL(18,2) | Chiết khấu thương mại trên hóa đơn (ECOM = seller discount) | VND |
| `promo_discount_vnd` | DECIMAL(18,2) | Giảm giá khuyến mại trên hóa đơn (ECOM = voucher brand tài trợ) | VND |
| `net_invoice_amount_vnd` | DECIMAL(18,2) | gross − trade_discount − promo_discount | VND |
| `cogs_vnd` | DECIMAL(18,2) | Giá vốn | VND |
| `currency_code` | CHAR(3) | VND / USD | |
| `amount_usd` | DECIMAL(14,2) | Giá trị USD | USD, chỉ EXPORT |
| `fx_rate` | DECIMAL(10,2) | Tỷ giá áp dụng | VND/USD, chỉ EXPORT |

⚠️ **`net_invoice_amount_vnd` CHƯA phải doanh thu thuần. Doanh thu thuần = net_invoice − khoản giảm trừ ngoài hóa đơn (`fact_off_invoice_spend`, `is_revenue_deduction = 1`).**
⚠️ **Lọc `dim_channels.is_domestic = 1` cho phân tích nội địa. EXPORT có giá trị lớn (~50% tổng), không lọc sẽ làm sai mọi tỷ trọng.**

### 13. fact_off_invoice_spend (~25K dòng)
Trade spend và chi phí bán hàng ngoài hóa đơn theo tháng × khách.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `spend_id` | INT PK | | |
| `spend_month` | DATE | Ngày đầu tháng | |
| `customer_id` | INT FK | → dim_customers | |
| `channel_id` | TINYINT FK | → dim_channels | |
| `region_id` | TINYINT FK | | Có thể NULL |
| `promo_id` | INT FK | Chương trình liên quan | NULL nếu là chi phí thường xuyên |
| `product_id` | INT FK | SKU liên quan | Thường NULL; có giá trị với chi phí quà tặng |
| `spend_type` | VARCHAR(50) | Loại chi phí | Xem bảng dưới |
| `is_revenue_deduction` | TINYINT | 1 = giảm trừ doanh thu; 0 = chi phí bán hàng | |
| `amount_vnd` | DECIMAL(18,2) | Số tiền, luôn dương | VND |

| spend_type | is_revenue_deduction | Kênh |
|---|---|---|
| Thưởng doanh số | 1 | GT, MT, PHARMA |
| Phí trưng bày | 1 | MT |
| Hỗ trợ khuyến mại | 1 | GT, MT, PHARMA |
| Phí sàn TMĐT | 0 | ECOM |
| Phí fulfillment | 0 | ECOM |
| Chi phí KOL-affiliate | 0 | ECOM |
| Chi phí quà tặng | 0 | Mọi kênh nội địa (theo chương trình tặng kèm) |

⚠️ **Grain tháng × khách. Không JOIN trực tiếp với fact_sales_invoices theo dòng — aggregate từng bên theo tháng × kênh (× khách/vùng) rồi mới ghép.**

### 14. fact_secondary_sales (~650K dòng)
Sell-out / secondary sales theo tuần.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `sell_out_id` | BIGINT PK | | |
| `week_start_date` | DATE | Thứ Hai đầu tuần | |
| `customer_id` | INT FK | NPP / chuỗi MT / chuỗi nhà thuốc / sàn | |
| `channel_id` | TINYINT FK | | |
| `region_id` | TINYINT FK | | |
| `area_id` | SMALLINT FK | Chỉ GT | |
| `product_id` | INT FK | | |
| `quantity_units` | INT | Số đơn vị bán ra | đơn vị |
| `sell_out_value_vnd` | DECIMAL(18,2) | Giá trị bán ra theo giá của khách | VND |
| `avg_selling_price_vnd` | DECIMAL(14,2) | Giá bán ra bình quân | VND/đơn vị |
| `is_promo_week` | TINYINT | 1 = tuần có khuyến mại cho SKU × khách | |
| `data_source` | VARCHAR(30) | DMS nhà phân phối / Dữ liệu chuỗi / Dữ liệu sàn | |

⚠️ **Giá trị không cùng cơ sở giữa kênh: GT = giá NPP bán cho điểm lẻ (chưa VAT, ≈ list GT × 1,07); MT/PHARMA = giá kệ có VAT; ECOM = giá người mua trả có VAT. So sánh sell-in vs secondary bằng `quantity_units`.**
⚠️ **Không có EXPORT (không có sell-out của affiliate).**

### 15. fact_distributor_inventory (~360K dòng)
Snapshot tồn kho NPP cuối tuần (Chủ Nhật), từ DMS.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `inventory_id` | BIGINT PK | | |
| `snapshot_date` | DATE | Chủ Nhật | |
| `customer_id` | INT FK | Chỉ NPP | |
| `product_id` | INT FK | | |
| `stock_units` | INT | Tồn cuối tuần | đơn vị |
| `stock_value_vnd` | DECIMAL(18,2) | Giá trị tồn theo giá niêm yết GT | VND |
| `avg_weekly_secondary_units_4w` | DECIMAL(12,2) | Bình quân bán ra/tuần 4 tuần gần nhất | đơn vị/tuần |
| `days_of_stock` | DECIMAL(8,1) | stock / (bán ra bình quân/ngày) | ngày |

⚠️ **SNAPSHOT — luôn lọc một `snapshot_date` cụ thể. KHÔNG SUM qua nhiều snapshot.**

### 16. fact_ecom_daily (~130K dòng)
Chi tiết TMĐT theo ngày × sàn × SKU.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `ecom_id` | BIGINT PK | | |
| `order_date` | DATE FK | | |
| `customer_id` | INT FK | Shopee Mall / TikTok Shop / Lazada Mall | |
| `product_id` | INT FK | | |
| `promo_id` | INT FK | | NULL nếu không có |
| `orders_count` | INT | Số đơn | đơn |
| `quantity_units` | INT | | đơn vị |
| `gmv_vnd` | DECIMAL(18,2) | Theo giá niêm yết trên sàn, có VAT | VND |
| `seller_discount_vnd` | DECIMAL(18,2) | Giảm giá do brand đặt | VND |
| `brand_voucher_vnd` | DECIMAL(18,2) | Voucher brand tài trợ | VND |
| `platform_voucher_vnd` | DECIMAL(18,2) | Voucher sàn tài trợ — không trừ vào doanh thu brand | VND |
| `net_revenue_vnd` | DECIMAL(18,2) | Doanh thu brand trước phí sàn, chưa VAT | VND |

⚠️ **`net_revenue_vnd` đã nằm trong `fact_sales_invoices` (channel ECOM). KHÔNG cộng hai bảng. Dùng fact_ecom_daily cho phân tích GMV, discount, voucher, ngày mega sale.**
⚠️ **Giá người mua trả/đơn vị (có VAT) = (gmv − seller_discount − brand_voucher − platform_voucher) / quantity. Giá thực thu của brand (có VAT) = (gmv − seller_discount − brand_voucher) / quantity.**

### 17. fact_retail_audit (~3K dòng)
Retail audit kem đánh răng (dữ liệu mua ngoài), tháng × vùng × GT/MT × brand × segment.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `audit_id` | INT PK | | |
| `audit_month` | DATE | Ngày đầu tháng | |
| `region_id` | TINYINT FK | | |
| `channel_type` | VARCHAR(5) | GT / MT | |
| `brand_id` | SMALLINT FK | → dim_competitor_brands | |
| `segment` | VARCHAR(20) | Core / Premium / Kids | Một số ô không có (ví dụ Sensodyne Core) |
| `market_value_vnd` | DECIMAL(18,2) | Doanh số bán lẻ | VND, giá lẻ có VAT |
| `volume_100g` | DECIMAL(16,2) | Sản lượng quy đổi 100g | 100g |
| `value_share_pct` | DECIMAL(6,2) | Thị phần giá trị trong ô tháng × vùng × kênh (toàn ngành kem đánh răng) | % |
| `avg_price_per_100g_vnd` | DECIMAL(12,2) | Giá lẻ bình quân/100g | VND |
| `numeric_distribution_pct` | DECIMAL(6,2) | Độ phủ số | % |
| `weighted_distribution_pct` | DECIMAL(6,2) | Độ phủ có trọng số | % |

⚠️ **`value_share_pct` là share của dòng brand × segment trong TOÀN ngành của ô. Share của brand = SUM(value_share_pct) các segment của brand đó trong cùng ô. Không AVG share qua các vùng — tính lại từ market_value_vnd.**
⚠️ **Price index phải so cùng segment. Giá/100g gộp nhiều vùng = SUM(market_value_vnd)/SUM(volume_100g), không AVG avg_price_per_100g_vnd.**

### 18. fact_sales_targets (~2,4K dòng)
Kế hoạch doanh thu thuần theo tháng × kênh × vùng × ngành hàng.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `target_id` | INT PK | | |
| `plan_version` | VARCHAR(20) | KH 2025 / KH 2026 / KH 2027 sơ bộ | |
| `target_month` | DATE | Ngày đầu tháng | |
| `channel_id` | TINYINT FK | | |
| `region_id` | TINYINT FK | | NULL với EXPORT |
| `category_name` | VARCHAR(50) | Ngành hàng | |
| `target_net_revenue_vnd` | DECIMAL(18,2) | Kế hoạch doanh thu thuần | VND |
| `target_volume_units` | BIGINT | Kế hoạch sản lượng | đơn vị |

⚠️ **Luôn lọc một `plan_version`. KH 2027 sơ bộ = baseline (≈ +7% so với ước 2026), chưa gồm sáng kiến mới.**

### 19. fact_production (~4K dòng)
Sản xuất theo tháng × dây chuyền × SKU tại Mỹ Phước.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `production_id` | INT PK | | |
| `production_month` | DATE | Ngày đầu tháng | |
| `line_id` | SMALLINT FK | → dim_production_lines | |
| `product_id` | INT FK | SKU sản xuất tại Mỹ Phước (nội địa + xuất khẩu) | |
| `planned_units` | INT | Kế hoạch | đơn vị |
| `produced_units` | INT | Thực tế | đơn vị |
| `scrap_units` | INT | Hỏng | đơn vị |

### 20. fact_fx_rates (~730 dòng)
| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `rate_date` | DATE PK | | |
| `currency_code` | CHAR(3) PK | USD | |
| `rate_vnd` | DECIMAL(10,2) | VND cho 1 USD | VND (mock) |

### 21. fact_price_list (~700 dòng)
Bảng giá niêm yết theo SKU × kênh, có hiệu lực theo thời gian.

| Cột | Kiểu | Mô tả | Đơn vị |
|-----|------|-------|--------|
| `price_list_id` | INT PK | | |
| `product_id` | INT FK | | |
| `channel_id` | TINYINT FK | | |
| `effective_from` | DATE | | |
| `effective_to` | DATE | NULL = đang hiệu lực | |
| `list_price_vnd` | DECIMAL(14,2) | Giá bán cho khách trực tiếp, chưa VAT | VND/đơn vị; NULL với EXPORT |
| `recommended_retail_price_vnd` | DECIMAL(14,2) | Giá bán lẻ đề xuất có VAT | VND/đơn vị |
| `transfer_price_usd` | DECIMAL(10,4) | Giá chuyển giao affiliate | USD/đơn vị; chỉ EXPORT |
| `price_event_id` | SMALLINT | → dim_price_change_events | NULL nếu không gắn đợt điều chỉnh |

---

## SQL TEMPLATES

### 1. Doanh thu thuần và gross margin nội địa theo tháng × kênh
```sql
-- Doanh thu thuần = net invoice − giảm trừ ngoài hóa đơn; aggregate riêng rồi ghép
WITH inv AS (
  SELECT DATE_FORMAT(f.`invoice_date`, '%Y-%m-01') AS m, f.`channel_id`,
         SUM(f.`gross_amount_vnd`) AS gross, SUM(f.`net_invoice_amount_vnd`) AS net_inv, SUM(f.`cogs_vnd`) AS cogs
  FROM `fact_sales_invoices` f
  WHERE f.`invoice_date` BETWEEN '2025-01-01' AND '2026-11-30'
  GROUP BY m, f.`channel_id`),
ded AS (
  SELECT DATE_FORMAT(o.`spend_month`, '%Y-%m-01') AS m, o.`channel_id`, SUM(o.`amount_vnd`) AS deduction
  FROM `fact_off_invoice_spend` o
  WHERE o.`is_revenue_deduction` = 1 AND o.`spend_month` BETWEEN '2025-01-01' AND '2026-11-01'
  GROUP BY m, o.`channel_id`)
SELECT inv.m, c.`channel_code`,
       ROUND((inv.net_inv - COALESCE(ded.deduction, 0)) / 1e9, 1) AS doanh_thu_thuan_ty,
       ROUND((inv.net_inv - COALESCE(ded.deduction, 0) - inv.cogs) / (inv.net_inv - COALESCE(ded.deduction, 0)) * 100, 1) AS gm_pct
FROM inv
JOIN `dim_channels` c ON c.`channel_id` = inv.`channel_id`
LEFT JOIN ded ON ded.m = inv.m AND ded.`channel_id` = inv.`channel_id`
WHERE c.`is_domestic` = 1
ORDER BY inv.m, c.`channel_code`;
```

### 2. YoY cùng kỳ theo phân khúc × kênh × vùng (sản lượng và giá thực thu)
```sql
-- So T4–T11/2026 với T4–T11/2025; đổi khoảng ngày theo câu hỏi
SELECT p.`category_name`, p.`segment`, c.`channel_code`, r.`region_name`,
  SUM(CASE WHEN f.`invoice_date` BETWEEN '2025-04-01' AND '2025-11-30' THEN f.`quantity_units` END) AS units_ly,
  SUM(CASE WHEN f.`invoice_date` BETWEEN '2026-04-01' AND '2026-11-30' THEN f.`quantity_units` END) AS units_ty,
  ROUND(SUM(CASE WHEN f.`invoice_date` BETWEEN '2025-04-01' AND '2025-11-30' THEN f.`net_invoice_amount_vnd` END)
      / SUM(CASE WHEN f.`invoice_date` BETWEEN '2025-04-01' AND '2025-11-30' THEN f.`quantity_units` END), 0) AS gia_thuc_thu_ly,
  ROUND(SUM(CASE WHEN f.`invoice_date` BETWEEN '2026-04-01' AND '2026-11-30' THEN f.`net_invoice_amount_vnd` END)
      / SUM(CASE WHEN f.`invoice_date` BETWEEN '2026-04-01' AND '2026-11-30' THEN f.`quantity_units` END), 0) AS gia_thuc_thu_ty
FROM `fact_sales_invoices` f
JOIN `dim_products` p ON p.`product_id` = f.`product_id`
JOIN `dim_channels` c ON c.`channel_id` = f.`channel_id`
JOIN `dim_regions` r ON r.`region_id` = f.`region_id`
WHERE c.`is_domestic` = 1
  AND (f.`invoice_date` BETWEEN '2025-04-01' AND '2025-11-30' OR f.`invoice_date` BETWEEN '2026-04-01' AND '2026-11-30')
GROUP BY p.`category_name`, p.`segment`, c.`channel_code`, r.`region_name`
ORDER BY p.`category_name`, p.`segment`, c.`channel_code`, r.`region_name`;
```

### 3. Price index và value share từ retail audit
```sql
-- Price index Colgate vs P/S theo segment; share Colgate theo tháng × vùng × kênh
SELECT ra.`audit_month`, r.`region_name`, ra.`channel_type`, ra.`segment`,
  ROUND( (SUM(CASE WHEN b.`brand_name` = 'Colgate' THEN ra.`market_value_vnd` END)
        / SUM(CASE WHEN b.`brand_name` = 'Colgate' THEN ra.`volume_100g` END))
       / (SUM(CASE WHEN b.`brand_name` = 'P/S' THEN ra.`market_value_vnd` END)
        / SUM(CASE WHEN b.`brand_name` = 'P/S' THEN ra.`volume_100g` END)) * 100, 1) AS price_index_vs_ps
FROM `fact_retail_audit` ra
JOIN `dim_competitor_brands` b ON b.`brand_id` = ra.`brand_id`
JOIN `dim_regions` r ON r.`region_id` = ra.`region_id`
WHERE ra.`audit_month` BETWEEN '2025-01-01' AND '2026-11-01'
GROUP BY ra.`audit_month`, r.`region_name`, ra.`channel_type`, ra.`segment`
ORDER BY ra.`audit_month`;

-- Share theo brand (toàn ngành kem đánh răng) — tính lại từ market_value
SELECT ra.`audit_month`, b.`brand_name`,
  ROUND(SUM(ra.`market_value_vnd`) / SUM(SUM(ra.`market_value_vnd`)) OVER (PARTITION BY ra.`audit_month`) * 100, 1) AS value_share_pct
FROM `fact_retail_audit` ra
JOIN `dim_competitor_brands` b ON b.`brand_id` = ra.`brand_id`
WHERE ra.`audit_month` BETWEEN '2025-01-01' AND '2026-11-01'
  -- thêm: AND ra.`region_id` IN (3,4) AND ra.`channel_type` = 'GT' để xem GT miền Nam
GROUP BY ra.`audit_month`, b.`brand_name`
ORDER BY ra.`audit_month`, value_share_pct DESC;
```

### 4. Chi phí và hiệu quả chương trình khuyến mại
```sql
-- Chi phí thực tế mỗi chương trình + sell-in vs secondary units trong thời gian chạy và cùng kỳ năm trước
WITH cost AS (
  SELECT pr.`promo_id`,
         COALESCE((SELECT SUM(f.`promo_discount_vnd`) FROM `fact_sales_invoices` f WHERE f.`promo_id` = pr.`promo_id`), 0)
       + COALESCE((SELECT SUM(o.`amount_vnd`) FROM `fact_off_invoice_spend` o WHERE o.`promo_id` = pr.`promo_id`), 0) AS promo_cost_vnd
  FROM `dim_promotions` pr),
si AS (
  SELECT pr.`promo_id`,
    SUM(CASE WHEN f.`invoice_date` BETWEEN pr.`start_date` AND pr.`end_date` THEN f.`quantity_units` END) AS sell_in_ty,
    SUM(CASE WHEN f.`invoice_date` BETWEEN DATE_SUB(pr.`start_date`, INTERVAL 1 YEAR) AND DATE_SUB(pr.`end_date`, INTERVAL 1 YEAR) THEN f.`quantity_units` END) AS sell_in_ly
  FROM `dim_promotions` pr
  JOIN `bridge_promotion_products` bp ON bp.`promo_id` = pr.`promo_id`
  JOIN `fact_sales_invoices` f ON f.`product_id` = bp.`product_id` AND f.`channel_id` = pr.`channel_id`
       AND (pr.`region_id` IS NULL OR f.`region_id` = pr.`region_id`)
  GROUP BY pr.`promo_id`),
so AS (
  SELECT pr.`promo_id`,
    SUM(CASE WHEN s.`week_start_date` BETWEEN pr.`start_date` AND pr.`end_date` THEN s.`quantity_units` END) AS sell_out_ty,
    SUM(CASE WHEN s.`week_start_date` BETWEEN DATE_SUB(pr.`start_date`, INTERVAL 1 YEAR) AND DATE_SUB(pr.`end_date`, INTERVAL 1 YEAR) THEN s.`quantity_units` END) AS sell_out_ly
  FROM `dim_promotions` pr
  JOIN `bridge_promotion_products` bp ON bp.`promo_id` = pr.`promo_id`
  JOIN `fact_secondary_sales` s ON s.`product_id` = bp.`product_id` AND s.`channel_id` = pr.`channel_id`
       AND (pr.`region_id` IS NULL OR s.`region_id` = pr.`region_id`)
  GROUP BY pr.`promo_id`)
SELECT pr.`promo_code`, pr.`promo_name`, pr.`start_date`, pr.`end_date`,
       ROUND(cost.promo_cost_vnd / 1e9, 1) AS chi_phi_ty,
       ROUND((si.sell_in_ty / si.sell_in_ly - 1) * 100, 1) AS sell_in_yoy_pct,
       ROUND((so.sell_out_ty / so.sell_out_ly - 1) * 100, 1) AS sell_out_yoy_pct
FROM `dim_promotions` pr
JOIN cost ON cost.`promo_id` = pr.`promo_id`
LEFT JOIN si ON si.`promo_id` = pr.`promo_id`
LEFT JOIN so ON so.`promo_id` = pr.`promo_id`
WHERE pr.`start_date` >= '2026-01-01'
ORDER BY chi_phi_ty DESC;
```
Ghi chú: query này dùng cùng kỳ năm trước làm baseline nhanh. Khi tính Promo ROI chính thức, dùng baseline 8 tuần trước chương trình theo Rule 8 trong system prompt.

### 5. Tồn kho NPP — days of stock tại một snapshot
```sql
SELECT cu.`customer_name`, r.`region_name`, p.`sub_brand`,
       SUM(i.`stock_units`) AS stock_units,
       ROUND(SUM(i.`stock_units`) / NULLIF(SUM(i.`avg_weekly_secondary_units_4w`) / 7, 0), 1) AS days_of_stock
FROM `fact_distributor_inventory` i
JOIN `dim_customers` cu ON cu.`customer_id` = i.`customer_id`
JOIN `dim_regions` r ON r.`region_id` = cu.`region_id`
JOIN `dim_products` p ON p.`product_id` = i.`product_id`
WHERE i.`snapshot_date` = (SELECT MAX(`snapshot_date`) FROM `fact_distributor_inventory` WHERE `snapshot_date` <= '2026-09-30')
GROUP BY cu.`customer_name`, r.`region_name`, p.`sub_brand`
ORDER BY days_of_stock DESC
LIMIT 20;
```

### 6. Gross-to-net và contribution margin theo kênh
```sql
WITH inv AS (
  SELECT `channel_id`, SUM(`gross_amount_vnd`) gross, SUM(`net_invoice_amount_vnd`) net_inv, SUM(`cogs_vnd`) cogs
  FROM `fact_sales_invoices`
  WHERE `invoice_date` BETWEEN '2026-01-01' AND '2026-11-30'
  GROUP BY `channel_id`),
oi AS (
  SELECT `channel_id`,
         SUM(CASE WHEN `is_revenue_deduction` = 1 THEN `amount_vnd` ELSE 0 END) ded,
         SUM(CASE WHEN `is_revenue_deduction` = 0 THEN `amount_vnd` ELSE 0 END) sell_exp
  FROM `fact_off_invoice_spend`
  WHERE `spend_month` BETWEEN '2026-01-01' AND '2026-11-01'
  GROUP BY `channel_id`)
SELECT c.`channel_code`,
  ROUND((inv.net_inv - COALESCE(oi.ded, 0)) / 1e9, 1) AS doanh_thu_thuan_ty,
  ROUND((inv.gross - (inv.net_inv - COALESCE(oi.ded, 0))) / inv.gross * 100, 1) AS gross_to_net_pct,
  ROUND((inv.net_inv - COALESCE(oi.ded, 0) - inv.cogs) / (inv.net_inv - COALESCE(oi.ded, 0)) * 100, 1) AS gm_pct,
  ROUND((inv.net_inv - COALESCE(oi.ded, 0) - inv.cogs - COALESCE(oi.sell_exp, 0)) / (inv.net_inv - COALESCE(oi.ded, 0)) * 100, 1) AS contribution_margin_pct
FROM inv
JOIN `dim_channels` c ON c.`channel_id` = inv.`channel_id`
LEFT JOIN oi ON oi.`channel_id` = inv.`channel_id`
WHERE c.`is_domestic` = 1;
```

### 7. E-com: ngày mega sale và giá thực thu so với MT
```sql
-- Tỷ trọng doanh thu ngày mega sale (±1 ngày) trong ECOM theo tháng
SELECT DATE_FORMAT(e.`order_date`, '%Y-%m') AS thang,
  ROUND(SUM(CASE WHEN EXISTS (SELECT 1 FROM `dim_calendar` d
                              WHERE d.`is_mega_sale_day` = 1
                                AND ABS(DATEDIFF(e.`order_date`, d.`calendar_date`)) <= 1)
            THEN e.`net_revenue_vnd` END) / SUM(e.`net_revenue_vnd`) * 100, 1) AS mega_sale_share_pct,
  ROUND(SUM(e.`net_revenue_vnd`) / 1e9, 1) AS doanh_thu_ty
FROM `fact_ecom_daily` e
WHERE e.`order_date` BETWEEN '2025-01-01' AND '2026-11-30'
GROUP BY thang ORDER BY thang;

-- Giá thực thu của brand (có VAT) cho một SKU trên từng sàn, theo ngày
SELECT e.`order_date`, cu.`customer_name`,
  ROUND((SUM(e.`gmv_vnd`) - SUM(e.`seller_discount_vnd`) - SUM(e.`brand_voucher_vnd`)) / SUM(e.`quantity_units`), 0) AS gia_thuc_thu_co_vat
FROM `fact_ecom_daily` e
JOIN `dim_customers` cu ON cu.`customer_id` = e.`customer_id`
JOIN `dim_products` p ON p.`product_id` = e.`product_id`
WHERE p.`sku_code` = 'CP-TP-020' AND e.`order_date` BETWEEN '2026-09-01' AND '2026-11-30'
GROUP BY e.`order_date`, cu.`customer_name`
ORDER BY e.`order_date`;

-- Giá bán bình quân cùng SKU tại chuỗi MT (có VAT), theo tuần
SELECT s.`week_start_date`, cu.`customer_name`, ROUND(SUM(s.`sell_out_value_vnd`) / SUM(s.`quantity_units`), 0) AS gia_ban_mt
FROM `fact_secondary_sales` s
JOIN `dim_customers` cu ON cu.`customer_id` = s.`customer_id`
JOIN `dim_products` p ON p.`product_id` = s.`product_id`
WHERE p.`sku_code` = 'CP-TP-020' AND s.`channel_id` = 2 AND s.`week_start_date` BETWEEN '2026-08-31' AND '2026-11-30'
GROUP BY s.`week_start_date`, cu.`customer_name`
ORDER BY s.`week_start_date`;
```
Ghi chú: query đầu tính cả ngày đôi ±1 ngày. Khi chỉ cần đúng ngày sale, thay bằng `JOIN dim_calendar d ON d.calendar_date = e.order_date` và lọc `d.is_mega_sale_day = 1`; khi chỉ cần 9.9–12.12, lọc thêm `d.month >= 9`.

### 8. Đạt kế hoạch và ước cả năm
```sql
-- Actual 11T/2026 vs KH 2026 theo kênh (doanh thu thuần)
WITH act AS (
  SELECT f.`channel_id`, SUM(f.`net_invoice_amount_vnd`) net_inv
  FROM `fact_sales_invoices` f WHERE f.`invoice_date` BETWEEN '2026-01-01' AND '2026-11-30' GROUP BY f.`channel_id`),
ded AS (
  SELECT o.`channel_id`, SUM(o.`amount_vnd`) d
  FROM `fact_off_invoice_spend` o WHERE o.`is_revenue_deduction` = 1 AND o.`spend_month` BETWEEN '2026-01-01' AND '2026-11-01' GROUP BY o.`channel_id`),
pl AS (
  SELECT t.`channel_id`, SUM(t.`target_net_revenue_vnd`) plan_year,
         SUM(CASE WHEN t.`target_month` = '2026-12-01' THEN t.`target_net_revenue_vnd` END) plan_dec
  FROM `fact_sales_targets` t WHERE t.`plan_version` = 'KH 2026' GROUP BY t.`channel_id`)
SELECT c.`channel_code`,
  ROUND((act.net_inv - COALESCE(ded.d, 0)) / 1e9, 1) AS actual_11t_ty,
  ROUND((pl.plan_year - pl.plan_dec) / 1e9, 1) AS ke_hoach_11t_ty,
  ROUND((act.net_inv - COALESCE(ded.d, 0)) / (pl.plan_year - pl.plan_dec) * 100, 1) AS dat_ke_hoach_pct,
  ROUND(pl.plan_dec / 1e9, 1) AS ke_hoach_t12_ty
FROM act
JOIN `dim_channels` c ON c.`channel_id` = act.`channel_id`
LEFT JOIN ded ON ded.`channel_id` = act.`channel_id`
LEFT JOIN pl ON pl.`channel_id` = act.`channel_id`
ORDER BY c.`channel_id`;
```

---

## JOIN WARNINGS

1. **fact_sales_invoices ↔ fact_off_invoice_spend:** khác grain (dòng hóa đơn ngày vs tháng × khách). Aggregate từng bảng theo tháng × kênh (× khách/vùng) rồi JOIN. JOIN trực tiếp theo customer_id sẽ nhân dòng.
2. **fact_sales_invoices (ECOM) ↔ fact_ecom_daily:** cùng một doanh thu ở hai bảng. Không cộng. Tổng doanh thu → fact_sales_invoices; phân tích GMV, voucher, mega sale → fact_ecom_daily.
3. **fact_sales_invoices ↔ fact_secondary_sales:** khác grain (ngày vs tuần) và khác cơ sở giá. Aggregate về tuần/tháng, so `quantity_units`. Secondary sales GT có độ trễ ~1–2 tuần so với sell-in.
4. **fact_distributor_inventory = SNAPSHOT:** lọc một `snapshot_date`. Không SUM qua thời gian. Chỉ có NPP (GT).
5. **fact_retail_audit:** chỉ kem đánh răng, chỉ GT/MT, theo vùng (không có khu vực/khách). Không JOIN trực tiếp với fact_sales_invoices; so sánh ở cấp tháng × vùng × kênh × segment sau khi aggregate. Share brand = tính lại từ market_value_vnd.
6. **region_id NULL:** fact_sales_invoices và fact_sales_targets có region_id NULL với EXPORT. JOIN `dim_regions` bằng INNER JOIN sẽ tự loại EXPORT — đúng cho phân tích nội địa theo vùng, sai nếu cần tổng công ty.
7. **dim_customers.region_id:** NULL với MT/ECOM/PHARMA. Phân tích theo vùng dùng `region_id` trên bảng fact (vùng giao hàng), không dùng region của khách.
8. **dim_promotions ↔ fact:** một chương trình có thể có nhiều SKU (bridge) và chạy ngoài kênh chính (ví dụ Kids chạy MT + ECOM). Khi gom theo chương trình, lọc fact bằng `promo_id`, không chỉ bằng channel của chương trình.
9. **fact_price_list:** nhiều dòng giá cho cùng SKU × kênh theo thời gian. Luôn lọc theo hiệu lực: `effective_from <= ngày AND (effective_to IS NULL OR effective_to > ngày)`.
10. **fact_production ↔ dim_production_lines:** công suất nằm ở dim theo line. Utilization theo ngành hàng = SUM(produced_units) / SUM(capacity của các line cùng category), tính capacity bằng subquery từ dim_production_lines, không SUM capacity sau khi JOIN với fact (sẽ nhân theo số SKU).
11. **Tết khác tháng giữa các năm:** Tết 2025 ở T1, Tết 2026 ở T2. So YoY riêng T1 hoặc T2 sẽ lệch lớn; so gộp T12–T2 hoặc theo `days_to_tet`.

---

## ĐƠN VỊ TIỀN TỆ

| Bảng | Cột | Đơn vị | VAT |
|------|-----|--------|-----|
| fact_sales_invoices | list_price_vnd, gross_amount_vnd, trade_discount_vnd, promo_discount_vnd, net_invoice_amount_vnd, cogs_vnd | VND | Chưa VAT |
| fact_sales_invoices | amount_usd | USD | — (chỉ EXPORT) |
| fact_sales_invoices | fx_rate | VND/USD | — |
| fact_off_invoice_spend | amount_vnd | VND | Chưa VAT |
| fact_secondary_sales | sell_out_value_vnd, avg_selling_price_vnd | VND | GT: chưa VAT; MT/PHARMA/ECOM: có VAT |
| fact_distributor_inventory | stock_value_vnd | VND | Chưa VAT (giá niêm yết GT) |
| fact_ecom_daily | gmv_vnd, seller_discount_vnd, brand_voucher_vnd, platform_voucher_vnd | VND | Có VAT |
| fact_ecom_daily | net_revenue_vnd | VND | Chưa VAT |
| fact_retail_audit | market_value_vnd, avg_price_per_100g_vnd | VND | Có VAT (giá lẻ) |
| fact_price_list | list_price_vnd | VND | Chưa VAT |
| fact_price_list | recommended_retail_price_vnd | VND | Có VAT |
| fact_price_list | transfer_price_usd | USD | — |
| fact_sales_targets | target_net_revenue_vnd | VND | Chưa VAT |
| dim_promotions | planned_budget_vnd | VND | Chưa VAT |
| fact_fx_rates | rate_vnd | VND/USD | — |

Format hiển thị cho Ban Giám đốc:
- ≥ 1 tỷ: "X,X tỷ"
- < 1 tỷ: "XXX triệu"
- Giá đơn vị: "42.000đ"
- Phần trăm: 1 chữ số thập phân; chênh lệch tỷ lệ: "điểm %"
- Xuất khẩu: báo cả USD ("triệu USD") và VND khi phân tích tăng trưởng
