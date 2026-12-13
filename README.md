<div align="center">

<sub>ANALYTICS PORTFOLIO / SQL BUSINESS INTELLIGENCE</sub>

# AtliQ Hardware | SQL Business Analysis

**From transactional sales records to reusable business intelligence.**

MySQL 8+ · CTEs · Window Functions · Views · Stored Procedures

[**Explore 15 reports**](#04--report-library) · [**Data lineage**](#03--analytical-architecture) · [**SQL review**](docs/sql-review.md) · [**Portfolio**](https://arpan-data.github.io/)

![Executive SQL case study summary derived from saved query results](assets/01-executive-summary.svg)

<sub>FY2020–FY2021 / 15 BUSINESS REPORTS / 3 REUSABLE SALES VIEWS</sub>

</div>

---

## 01 / Executive brief

**Business question:** Which markets, customers and products drive revenue, and where should management focus its commercial analysis?

This Codebasics-guided case study uses MySQL to transform sales, pricing and discount records into reusable reporting views, then applies SQL analytics to revenue rankings, customer contribution, growth, concentration and estimated product profitability.

| FY2021 net sales | Leading market | Leading customer | Top 3 customer share |
| :---: | :---: | :---: | :---: |
| **823.85M** | **India · 210.67M** | **Amazon · 109.03M** | **31.47%** |

*Figures are from saved FY2021 query outputs; M = million in source monetary units. The SQL and Excel case studies have different reported totals and should not be treated as interchangeable. The cover visualizes saved SQL results; the original queries and CSVs are the primary evidence.*

### Start here — three representative queries

For a quick technical review, these reports show the progression from aggregation and ranking to cumulative analysis and financial joins. Each includes the original SQL and its saved result.

| Report | SQL technique | Evidence |
| :--- | :--- | :--- |
| Top products by division | CTEs, `DENSE_RANK()`, `PARTITION BY` | [Query](01_SQL_Business_Reports/09_Top_3_Products_By_Division/query.sql.sql) · [Results](01_SQL_Business_Reports/09_Top_3_Products_By_Division/output.csv.csv) |
| Pareto customer analysis | Windowed sums, cumulative share, `CASE` | [Query](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/query.sql.sql) · [Results](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/12_Pareto_Customer_Revenue_Analysis_Report.csv) |
| Product profitability | Multi-table joins, aggregation, calculated margins | [Query](01_SQL_Business_Reports/15_Product_Profitability_Analysis/query.sql.sql) · [Results](01_SQL_Business_Reports/15_Product_Profitability_Analysis/output.csv.csv) |

## 02 / Decision brief

| Business signal | Evidence | Proposed action |
| :--- | :--- | :--- |
| **Market leadership** | India generated 210.67M, up 145.94M (+225.46%) vs FY2020; USA added 85.70M. | Investigate the customer and product drivers of absolute growth. |
| **Customer dependency** | Amazon accounts for 13.23% of revenue; top three customers account for 31.47%. | Monitor key-account retention and concentration risk. |
| **Pareto concentration** | 32 of 74 customer names contribute 79.43%; 33 reach 80.29%. | Prioritize account coverage using a clearly defined cumulative threshold. |
| **Product economics** | AQ BZ Allin1 leads the saved product profitability report with 33.75M sales and 13.18M estimated profit after manufacturing cost. | Evaluate pricing and full costs before making profitability decisions. |
| **Growth exceptions** | Brazil declined 4.76%; Austria grew 2,753.85% from a small 0.13M base. | Compare absolute changes alongside percentage growth. |

These are historical analytical findings and proposed actions, not measured business outcomes.

<details>
<summary><b>Explore analytical evidence — sales trend and Pareto concentration</b></summary>

![Monthly sales and Pareto visualization from saved SQL CSV outputs](assets/03-query-evidence.svg)

The monthly output is displayed in the original January–December order. Fiscal chronology requires validation before interpreting month-over-month changes.

</details>

## 03 / Analytical architecture

![Logical SQL data lineage showing source joins, reusable views and downstream reporting](assets/02-sql-lineage.svg)

The diagram is a logical join map inferred from the scripts, not an independently verified physical database schema.

| Layer | Implementation |
| :--- | :--- |
| Sales facts | Monthly quantities by date, customer and product |
| Dimensions | Customer, product and date attributes |
| Pricing and deductions | Gross price, pre-invoice and post-invoice deduction facts |
| Reusable views | `sales_preinv_discount` → `sales_postinv_discount` → `net_sales` |
| Product economics | Manufacturing cost joined by product and cost year |
| Business reporting | Aggregations, ranking, growth, segmentation and parameterized procedures |

### SQL in practice

The following excerpt from [Report 09](01_SQL_Business_Reports/09_Top_3_Products_By_Division/query.sql.sql) demonstrates ranking products independently within each division after aggregation:

```sql
DENSE_RANK() OVER (
    PARTITION BY division
    ORDER BY net_sales_mln DESC
) AS product_rank
```

The outer query filters `product_rank <= 3`. Ties can return more than three rows in a division.

## 04 / Report library

Each report links directly to its original SQL and available saved results. The market badge report contains a procedure but no saved CSV.

| # | Business report | Analytical focus | Evidence |
| ---: | :--- | :--- | :--- |
| 01 | [Croma product gross sales](01_SQL_Business_Reports/01_Croma_Monthly_Product_Gross_Sales/) | Product-level pricing and volume | [SQL](01_SQL_Business_Reports/01_Croma_Monthly_Product_Gross_Sales/query.sql.sql) · [CSV](01_SQL_Business_Reports/01_Croma_Monthly_Product_Gross_Sales/output.csv.csv) |
| 02 | [Croma monthly gross sales](01_SQL_Business_Reports/02_Croma_Monthly_Total_Gross_Sales/) | Monthly sales aggregation | [SQL](01_SQL_Business_Reports/02_Croma_Monthly_Total_Gross_Sales/query.sql.sql) · [CSV](01_SQL_Business_Reports/02_Croma_Monthly_Total_Gross_Sales/output.csv.csv) |
| 03 | [Market badge](01_SQL_Business_Reports/03_Market_Badge_Report/) | Parameterized volume classification | [SQL](01_SQL_Business_Reports/03_Market_Badge_Report/query.sql.sql) · Procedure |
| 04 | [Pre-invoice discount](01_SQL_Business_Reports/04_Croma_Pre_Invoice_Discount_Report/) | Discount and gross sales analysis | [SQL](01_SQL_Business_Reports/04_Croma_Pre_Invoice_Discount_Report/query.sql.sql) · [CSV](01_SQL_Business_Reports/04_Croma_Pre_Invoice_Discount_Report/output.csv.csv) |
| 05 | [Top markets, customers & products](01_SQL_Business_Reports/05_Top_5_Customers_By_Net_Sales/) | Revenue rankings | [SQL](01_SQL_Business_Reports/05_Top_5_Customers_By_Net_Sales/query.sql.sql) · [CSV](01_SQL_Business_Reports/05_Top_5_Customers_By_Net_Sales/top_markets_output.csv.csv) |
| 06 | [Customer revenue contribution](01_SQL_Business_Reports/06_Customer_Net_Sales_Contribution/) | Overall share of revenue | [SQL](01_SQL_Business_Reports/06_Customer_Net_Sales_Contribution/query.sql.sql) · [CSV](01_SQL_Business_Reports/06_Customer_Net_Sales_Contribution/output.csv.csv) |
| 07 | [Regional customer contribution](01_SQL_Business_Reports/07_Customer_Net_Sales_Contribution_By_Region/) | Partitioned regional share | [SQL](01_SQL_Business_Reports/07_Customer_Net_Sales_Contribution_By_Region/query.sql.sql) · [CSV](01_SQL_Business_Reports/07_Customer_Net_Sales_Contribution_By_Region/output.csv.csv) |
| 08 | [Market customer contribution](01_SQL_Business_Reports/08_Customer_Net_Sales_Contribution_By_Market/) | Partitioned market share | [SQL](01_SQL_Business_Reports/08_Customer_Net_Sales_Contribution_By_Market/query.sql.sql) · [CSV](01_SQL_Business_Reports/08_Customer_Net_Sales_Contribution_By_Market/output.csv.csv) |
| 09 | [Top products by division](01_SQL_Business_Reports/09_Top_3_Products_By_Division/) | DENSE_RANK within division | [SQL](01_SQL_Business_Reports/09_Top_3_Products_By_Division/query.sql.sql) · [CSV](01_SQL_Business_Reports/09_Top_3_Products_By_Division/output.csv.csv) |
| 10 | [Market growth](01_SQL_Business_Reports/10_Market_Growth_Analysis/) | FY2020–FY2021 growth | [SQL](01_SQL_Business_Reports/10_Market_Growth_Analysis/query.sql.sql) · [CSV](01_SQL_Business_Reports/10_Market_Growth_Analysis/10_Market_Growth_Analysis_Report.csv) |
| 11 | [Product growth](01_SQL_Business_Reports/11_Product_Growth_Analysis/) | Product-level YoY comparison | [SQL](01_SQL_Business_Reports/11_Product_Growth_Analysis/query.sql.sql) · [CSV](01_SQL_Business_Reports/11_Product_Growth_Analysis/11_Product_Growth_Analysis_Report.csv) |
| 12 | [Pareto customer analysis](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/) | Cumulative revenue share | [SQL](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/query.sql.sql) · [CSV](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/12_Pareto_Customer_Revenue_Analysis_Report.csv) |
| 13 | [Monthly sales trends](01_SQL_Business_Reports/13_Monthly_Sales_Trend_Analysis/) | Running total and LAG | [SQL](01_SQL_Business_Reports/13_Monthly_Sales_Trend_Analysis/query.sql.sql) · [CSV](01_SQL_Business_Reports/13_Monthly_Sales_Trend_Analysis/output.csv.csv) |
| 14 | [ABC segmentation](01_SQL_Business_Reports/14_ABC_Customer_Segmentation/) | Customer-market-region classification | [SQL](01_SQL_Business_Reports/14_ABC_Customer_Segmentation/query.sql.sql) · [CSV](01_SQL_Business_Reports/14_ABC_Customer_Segmentation/output.csv.csv) |
| 15 | [Product profitability](01_SQL_Business_Reports/15_Product_Profitability_Analysis/) | Estimated manufacturing-cost margin | [SQL](01_SQL_Business_Reports/15_Product_Profitability_Analysis/query.sql.sql) · [CSV](01_SQL_Business_Reports/15_Product_Profitability_Analysis/output.csv.csv) |

Additional evidence for Report 05: [top customers CSV](01_SQL_Business_Reports/05_Top_5_Customers_By_Net_Sales/top_customer_output.csv.csv) · [top products CSV](01_SQL_Business_Reports/05_Top_5_Customers_By_Net_Sales/top_product_output.csv.csv).

### Original MySQL result grid

![Original MySQL Workbench result grid for top three products by division](01_SQL_Business_Reports/09_Top_3_Products_By_Division/output.png.png)

[Original query](01_SQL_Business_Reports/09_Top_3_Products_By_Division/query.sql.sql) · [Saved CSV](01_SQL_Business_Reports/09_Top_3_Products_By_Division/output.csv.csv). This is a saved result, not a fresh execution.

## 05 / SQL engineering

| Feature | Evidence | Purpose |
| :--- | :--- | :--- |
| Views | [Sales views](02_SQL_Features/SQL_Feature_02_Views.sql) | Centralize gross sales and deduction logic |
| Parameterized procedures | [Top markets](02_SQL_Features/get_top_n_market_by_net_sales.sql) · [Top customers](02_SQL_Features/get_top_n_customer_net_sales.sql) · [Top products](02_SQL_Features/get_top_n_product_by_net_sales.sql) | Reusable top-N reporting |
| Customer sales procedure | [Monthly gross sales](02_SQL_Features/SP_01_Monthly_Gross_Sales_For_Customer.sql) | Report for supplied customer codes |
| Fiscal-year lookup | [Review notes](docs/sql-review.md) | UDF used in queries; actual function definition needs to be exported |
| Optimization | [Fiscal-year lookup alternatives](02_SQL_Features/SQL_Feature_01_Performance_Optimization.sql) | Compare repeated UDF calls with date lookup and stored fiscal-year columns |
| Window functions | [Pareto](01_SQL_Business_Reports/12_Pareto_Customer_Revenue_Analysis/query.sql.sql) · [Monthly trends](01_SQL_Business_Reports/13_Monthly_Sales_Trend_Analysis/query.sql.sql) · [ABC](01_SQL_Business_Reports/14_ABC_Customer_Segmentation/query.sql.sql) | Running totals, LAG and cumulative segmentation |

No measured query speedup is claimed; performance examples require execution-plan and timing validation.

## 06 / Validation & reproducibility

**What was checked:** original SQL logic and selected saved CSV outputs. FY2021 totals reconcile to approximately 823.85M across the monthly, market and customer outputs, with minor differences consistent with rounding.

**What remains:** actual database execution, join cardinality checks, fiscal-year function export and fiscal month sequencing. The pre-invoice report title also needs scope clarification, and the classification threshold convention is documented.

Read the [static SQL review](docs/sql-review.md) for specific findings, suggested corrections and reproducibility prerequisites. Original scripts and saved outputs are preserved.

To reproduce the analysis:

1. Obtain the authorized Codebasics AtliQ database and load it into MySQL 8+.
2. Verify the fiscal-year function and the fact/dimension columns used by the scripts.
3. Create the three sales views in dependency order.
4. Run the selected report query and compare with the saved CSV.
5. Review the audit notes before interpreting fiscal trends, discount scope or profitability.

The repository does not include the raw database. See [dataset information](Dataset/dataset_info.md.md). The visuals above are generated from saved outputs, not newly executed results. Original screenshots remain in their respective report folders as supplementary evidence.

## 07 / About the project

**Arpan Das** · Data Analytics & Business Intelligence

A Codebasics-guided AtliQ Hardware learning project with business-oriented SQL reporting and additional analytical reports. It is an educational portfolio case study, not a commercial client engagement.

[Portfolio ↗](https://arpan-data.github.io/) · [LinkedIn ↗](https://www.linkedin.com/in/arpan-das-785799379/) · [GitHub ↗](https://github.com/arpan-data)

---

<div align="center"><sub>ARPAN DAS / SQL ANALYTICS PORTFOLIO</sub></div>
