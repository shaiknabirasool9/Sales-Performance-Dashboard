# Sales Performance Dashboard

A Power BI project for exploring sales, profitability, discounts, products, customers, regions, and salesperson performance.

## Project files

- [Power BI report](report/Sales-Performance-Dashboard.pbix) — GitHub can store the file, but cannot render or host an interactive PBIX report.
- CSV source tables:
  - [Sales_Fact.csv](data/Sales_Fact.csv) — sales transactions and dimension keys.
  - [Date_Dim.csv](data/Date_Dim.csv) — calendar attributes.
  - [Product_Dim.csv](data/Product_Dim.csv) — product attributes.
  - [Customer_Dim.csv](data/Customer_Dim.csv) — customer attributes.
  - [Salesperson_Dim.csv](data/Salesperson_Dim.csv) — salesperson attributes.
- [Project brief](docs/Problem-Statement.docx) — analysis and dashboard requirements.
- [Project explanation](docs/Project-Explanation.md) — project overview using the requested explanation format.
- [Architecture diagram](docs/architecture.svg) — data sources, relationships, and report flow.
- The local Power BI service link is kept in `local-private/` and excluded from Git.

## Open or publish the report

1. Download `report/Sales-Performance-Dashboard.pbix` and open it with Power BI Desktop.
2. To make the report interactive online, publish it through Power BI Desktop to the Power BI service and configure sharing there. GitHub is for source files, not Power BI report hosting.
3. If you refresh the report from the CSVs, verify the data source paths in Power BI Desktop.

## Data model and analysis

![Sales Performance Dashboard data architecture](docs/architecture.svg)

The model is a star schema: `Sales_Fact` connects to the date, product, customer, and salesperson dimensions using their matching ID columns. The brief calls for sales, cost, profit, gross margin, discount impact, average selling price, and year-to-date measures, plus trend, region, product, and salesperson analysis.

View or download the [architecture image](docs/architecture.svg).

## GitHub preparation

Create an empty repository on GitHub, then run these commands from this folder:

```powershell
git init
git add .
git commit -m "Prepare sales performance dashboard project"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
git push -u origin main
```

The Power BI file is about 6 MB, below GitHub's 100 MB per-file limit, so Git LFS is not needed for this project as currently sized.

Before making a repository public, confirm you have permission to publish the report and all source data. The local Power BI service link is intentionally excluded.
