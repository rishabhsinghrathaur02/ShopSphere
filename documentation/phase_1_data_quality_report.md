# Phase 1 — Data Understanding & Quality Assessment

## Project: ShopSphere

### 1. Project Overview
ShopSphere is a synthetic e-commerce database created to practise SQL-based business analytics.

### 2. Database Overview
- 13 relational tables
- 5,000 customers
- 1,000 products
- 20,000 orders
- 40,000 order items
- 10,000 product reviews
- 12,000 inventory transactions

### 3. Data Quality Checks
The following areas were validated:
- Duplicate customer IDs
- Missing customer information
- Invalid product prices and stock quantities
- Foreign-key references across related tables
- Payment amount validation
- Shipment date consistency
- Return date consistency
- Product review rating validation
- Promotion data validation
- Inventory transaction validation

### 4. Key Findings

**Customer Signup and Order Date Inconsistency**

- Total orders: 20,000
- Orders before customer signup: 8,348
- Percentage: 41.74%

This inconsistency requires further investigation before customer-related analysis.

**Refund Data**

Negative and missing refund amounts were observed and require further investigation.

### 5. Conclusion
The database structure and major relationships have been reviewed. Several data-quality checks passed, while certain inconsistencies were identified for further investigation.

### 6. Next Phase
Phase 2 — Exploratory Data Analysis (EDA).
