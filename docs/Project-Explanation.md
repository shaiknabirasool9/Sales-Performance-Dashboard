# Project Explanation

> Personalize the **Your Contribution**, **Challenges Faced**, and **Outcomes / Result** sections with what you actually did and found. The project brief describes the requested analysis, but the supplied files do not document individual contributions or final dashboard findings.

## Project Name

**Sales Performance Dashboard**

## Problem Statement

Globex Consumer Solutions wants to better understand sales performance and profitability. The project brief asks for sales data to be cleaned and modeled, then analyzed to identify trends and performance across regions, products, customers, and salespeople. It also asks for a discount-reduction scenario and management recommendations.

## Technologies Used

- **Microsoft Power BI Desktop** — dashboard and `.pbix` report.
- **CSV files** — sales fact data and date, product, customer, and salesperson dimensions.
- **Power Pivot / DAX** — specified in the brief for the data model and requested measures.
- **Git and GitHub** — project file organization and version control.

> Confirm which Power BI features and DAX measures are implemented in the final report before presenting them as completed work.

## Skill Stack

- **Business intelligence:** Power BI Desktop, dashboard design, KPI reporting, sales and profitability analysis.
- **Data modeling:** Star-schema modeling, fact and dimension tables, key relationships.
- **Data and calculations:** CSV data preparation; Power Pivot and DAX measures specified in the project brief.
- **Version control:** Git and GitHub.

## Architecture / Workflow

The project is designed as a star schema. `Sales_Fact` contains transaction measures and foreign keys that connect to the four dimension tables using matching IDs. The model supports analysis over time and by product, customer, salesperson, and region. The Power BI report uses the model to present the requested KPIs, trends, comparisons, and scenario analysis.

![Sales Performance Dashboard architecture](architecture.svg)

The editable [architecture diagram](architecture.svg) shows the tables and their key relationships.

## Key Features

The project brief calls for:

- KPI measures for total sales, cost, profit, gross margin, discount impact, average selling price, and year-to-date sales.
- Monthly sales and profit trends and regional comparisons.
- Product category profitability and top profitable products.
- Salesperson ranking and retail-versus-wholesale analysis.
- Identification of loss-making products or regions.
- Slicers for region, category, salesperson, and month.
- What-if analysis of reducing discounts by 5%, followed by management recommendations.

Check the `.pbix` report to distinguish implemented features from planned requirements.

## Your Contribution

**Replace this section with your actual contribution.** For example, describe the parts you personally completed: preparing or validating the CSV tables, creating relationships and measures, building report visuals and slicers, testing the report, or documenting recommendations. Remove any work you did not perform.

**Resume-ready draft (edit to match your actual work):** I developed a Power BI sales dashboard using a star-schema model connecting transaction data with date, product, customer, and salesperson tables. I created KPI and analysis views for sales, cost, profit, margin, discounts, monthly trends, and regional and product performance. I also organized the report, source data, and project documentation in a GitHub repository.

## Challenges Faced

**Add the challenges you actually encountered and how you addressed them.** Possible areas to consider include validating dimension keys, handling inconsistent data, choosing useful profitability measures, or making the report easy to filter. Do not list these as personal challenges unless they applied to your work.

## Outcomes / Result

The intended outcome is a Power BI report that brings sales and profitability analysis together in one place and supports management review. The supplied brief does not include verified findings or measured results.

**Add results from the completed report before presenting this project**, such as the leading region or product, the margin or profit trend, and the calculated effect of the 5% discount-reduction scenario. Include figures only after checking them in Power BI.

## Future Enhancements

- Add a documented data refresh process and validate source paths.
- Include time comparisons such as year-over-year sales and profit.
- Add data-quality checks for missing keys, duplicate records, and invalid dates.
- Expand the discount scenario analysis to compare several discount levels.
- Publish the report through the Power BI service with access controls appropriate to its audience.
