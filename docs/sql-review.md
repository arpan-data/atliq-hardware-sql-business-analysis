# SQL review and reproducibility notes

Scope: static review of the original report scripts, feature scripts and selected saved CSV outputs. No source database was available for query execution, schema constraint inspection, or performance measurement. Original SQL and outputs are retained.

## Priority findings

| Priority | Location | Finding | Suggested next step |
| --- | --- | --- | --- |
| High | `02_SQL_Features/UDF_01_Get_Fiscal_Year.sql` | The file contains the monthly gross-sales stored procedure, not the fiscal-year function. Several reports depend on `GET_FISCAL_YEAR()`. | Export the actual function definition from the original MySQL database and verify fiscal-year boundaries. |
| High | Report 04 | The pre-invoice discount query filters FY2021 but does not filter Croma, despite its title. | Confirm whether the intended report is all customers or Croma only. For Croma only, add the appropriate customer-code filter after confirming the business scope, then regenerate the output. |
| High | Report 13 | `MONTH(date)` is used for sorting, running totals and LAG. The saved output runs January–December. If the fiscal year begins in another month, the running total and MoM comparisons are not in fiscal chronological order. | Use the actual month-start date or a verified fiscal-month index. |
| Medium | Reports 06–12 | Several calculations round revenue to millions before computing ratios, rankings or growth. Report 10 returns 0% growth for a zero prior-year base, whereas Report 11 returns NULL. | Calculate on unrounded values; round final presentation only. Use NULL or a clearly defined new-market flag for zero base. |
| Medium | Reports 12 and 14 | Classification uses cumulative-share upper bounds. The threshold-crossing row is placed in the next group. Report 12 has 32 core accounts at 79.43%; 33 accounts are required to reach at least 80%. | Define the intended threshold policy and use deterministic tie-breaking for cumulative ranking. |
| Medium | Report 15 | Estimated gross profit deducts manufacturing cost only, not full cost of goods sold or operating expenses. | Keep the estimated manufacturing-cost margin label. Do not equate it with full gross margin or net profit. |
| Medium | Feature 01 | Fiscal-year lookup alternatives are illustrated, but no execution-plan comparison or timing benchmark is included. Some examples are repeated. | Compare equivalent queries using EXPLAIN ANALYZE on the same database and verify row counts before claiming a speedup. |
| Medium | Stored procedures | Some exported definitions contain a local root DEFINER or lack standalone delimiter wrappers. | Review permissions and use suitable delimiters for the MySQL client before importing. |

## Saved-output reconciliation

- Report 13 ends at 823.85 million in FY2021 net sales.
- Report 10's 27 market rows sum to 823.84 million in FY2021 and 267.97 million in FY2020.
- Report 06's 74 rounded customer rows sum to 823.90 million in FY2021.
- These small differences are consistent with aggregating individually rounded results, but a source-level reconciliation remains outstanding.
- Report 12 shows 31.47% cumulative revenue from the top three customers and 49.68% from the top ten.
- Report 14 contains 204 customer-market-region groups: 63 A, 66 B and 75 C. These are groups, not 204 distinct customers.
- Report 15 ranks AQ BZ Allin1 first by estimated manufacturing-cost profit (13.18 million).

## Example improvements (illustrative, not executed)

For a true Croma-only Report 04, verify customer code 90002002 (used in Reports 01 and 02) before applying:

```sql
WHERE GET_FISCAL_YEAR(s.date) = 2021
  AND s.customer_code = 90002002;
```

For monthly trends, retain the actual date in the monthly aggregation and use it consistently in the window order, rather than month number alone. For growth, compute `(current_sales - prior_sales) / NULLIF(prior_sales, 0)` before rounding.

## Uploaded local script notes

The separately supplied local files are not automatically substituted for repository versions. The uploaded `06_Net_Sales_Contribution_By_Customer_Report.sql` contains regional contribution logic; the repository's Report 06 correctly groups by customer only. The uploaded `03_Croma_Pre_Invoice_Discount_Report.sql` contains an optimization experiment with a pre-invoice join that does not constrain the deduction table's fiscal year. These local copies should not overwrite the repository versions without review.

## Reproduction prerequisites

MySQL 8+; authorized Codebasics source database; required fiscal-year function; matching fact and dimension schemas and fiscal-year columns. The raw database is not included in this repository. Saved CSVs and screenshots are evidence of prior outputs, not proof of a fresh successful execution.
