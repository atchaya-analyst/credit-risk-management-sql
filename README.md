# credit-risk-management-sql
End-to-end MySQL credit risk analysis with CTEs, window functions, views, stored procedures, triggers, indexing, and KPIs.
# Credit Risk Management SQL Analysis

End-to-end MySQL Workbench project analyzing customer creditworthiness, loan defaults, payment punctuality, and risk segmentation.

## Database & Architecture
- **Database:** `credit_risk_management`
- **Core Tables:** `customers`, `loans`, `payments`, `risk_assessment`, `payment_risk_audit`
- **Reporting View:** `credit_risk_report` (joins customer profile, loan status, payment delays, and risk ratings)

## Key SQL Features Implemented
- **Data Modeling & Integrity:** Primary/Foreign keys, relational joins (`INNER`, `LEFT`, `RIGHT`)
- **Analytical Queries:** Aggregations, `GROUP BY`, `CASE` risk/income/age bucketing, subqueries, CTEs (`WITH`)
- **Automation:** `payment_risk_trigger` (logs `Late` and `Missed` payments into `payment_risk_audit`)
- **Stored Procedures:** `get_high_risk_customers`, `get_default_loans`, `get_customer_credit_profile`, `get_customers_by_risk`, `get_loans_above_amount`
- **Window Functions:** `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`, cumulative loan totals, variance from average
- **Performance & QA:** Indexes (`idx_credit_score`, `idx_loan_status`, `idx_payment_status`), `EXPLAIN`, orphan/null/range data quality checks
- **Business KPIs:** Default rate %, repayment rate %, high-risk exposure, estimated annual interest income

## How to Run
1. Open `credit_risk_management_FULL.sql` in MySQL Workbench.
2. Execute top to bottom to create the schema, sample data, objects, trigger test, and analysis queries.
3. For clean baseline KPIs after testing `payment_risk_trigger`, uncomment and run the optional cleanup block at the bottom, then save.
