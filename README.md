# Bubble Tea Sales Dashboard

A Power BI portfolio project by **Roman Mamatov**, built with a practice bubble tea shop dataset. The report explores sales performance, store and product comparisons, and trading patterns across days and hours.

The project is shared in **Power BI Project (PBIP)** format so reviewers can inspect the data model, Power Query transformations, DAX measures and report definitions.

## Report pages

| Page | What it helps explore |
| --- | --- |
| **Overview** | Sales, transactions, units sold and average transaction value; prior-year comparisons; store contribution; product category performance; and monthly trends. |
| **Monthly Analysis** | Daily sales against a reference target, calendar and hourly heatmaps, and the top and bottom products by sales for a selected month. |

Store and product slicers support exploration across both pages. The monthly page includes month selection and the custom Bubble Cup visual.

## Custom visual: Bubble Cup

The visual presents product sales as pearls inside a bubble tea cup:

- The top five products appear near the top; the bottom five appear near the bottom.
- Bubble size reflects sales value, and colour identifies the product category.
- The middle band summarises the remaining products and their share of sales.
- Changing the selected month animates the bubbles as their sizes and rankings change.

Vertical position represents **sales ranking**, rather than month-on-month growth. The adjacent product lists provide names, ranks and values for precise comparison.

The `Bubble Size Max` measure supplies a common size reference across months, while retaining the store filter.

## Data model

The model follows a star schema, with a transaction fact table linked to date, product and store dimensions.

| Table | Purpose |
| --- | --- |
| `FACT_Transaction` | Transaction rows, product and store keys, date, hourly transaction time, quantity, unit price and calculated sales amount. |
| `DIM_Date` | Calendar generated from the transaction date range, including month, weekday, week and fiscal attributes. |
| `DIM_Product` | Product names, categories and subcategories. |
| `DIM_Store` | Store identifiers and names. |
| `_measures` | Centralised DAX measures for KPIs, time comparisons, conditional formatting and visual scaling. |

Power Query combines transaction Excel files from a folder, applies data types and standardises column names. Transaction times are rounded to the start of the hour for the hourly analysis.

### Key calculations

| Measure | Definition |
| --- | --- |
| Sales | Sum of sales amount, calculated as quantity × unit price. |
| Transactions | Number of rows in `FACT_Transaction`. |
| Units Sold | Sum of transaction quantity. |
| Avg Transaction Value | Average sales amount per source row. |
| Sales LY | Sales for the equivalent prior-year period, when a single year is selected. |
| Sales vs LY | Percentage difference between current and prior-year sales. |
| Sales vs LM | Percentage difference between current and previous-month sales. |

The transaction count and average transaction value follow the source-row grain; they do not use a distinct receipt count.

## Explore the source

| Area | Files |
| --- | --- |
| DAX measures | [`_measures.tmdl`](Bubble%20Tea%20Sales%20Dashboard.SemanticModel/definition/tables/_measures.tmdl) |
| Tables and Power Query transformations | [Table definitions](Bubble%20Tea%20Sales%20Dashboard.SemanticModel/definition/tables) |
| Model relationships | [`relationships.tmdl`](Bubble%20Tea%20Sales%20Dashboard.SemanticModel/definition/relationships.tmdl) |
| Folder-combine helper queries | [`expressions.tmdl`](Bubble%20Tea%20Sales%20Dashboard.SemanticModel/definition/expressions.tmdl) |
| Report pages and visual configuration | [Report definitions](Bubble%20Tea%20Sales%20Dashboard.Report/definition) |
| Packaged custom visual | [CustomVisuals](Bubble%20Tea%20Sales%20Dashboard.Report/CustomVisuals) |

The repository contains the packaged Bubble Cup visual. A separate editable TypeScript development project is not included.

## Open the project locally

1. Install a recent version of **Power BI Desktop for Windows** that supports PBIP, PBIR and TMDL.
2. Clone this repository, or choose **Code → Download ZIP** and extract it. Keep the project folders together.
3. Open `Bubble Tea Sales Dashboard.pbip` in Power BI Desktop.
4. To load data, supply the original practice Excel files and update their paths in **Transform data**:
   - `DIM_Product`: `Product.xlsx`.
   - `DIM_Store`: `Store.xlsx`.
   - `FACT_Transaction`: the transaction Excel folder.
   - `Sample File`: a transaction folder containing a compatible sample workbook.
5. Apply the query changes and refresh the model.

**Data availability:** the source Excel files and local data cache are not included in this repository. The project definitions can be reviewed on GitHub, but reproducing the populated report locally requires the source files. The current queries reference local Windows paths that must be changed on another computer.

See Microsoft's [Power BI Desktop projects documentation](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview) for more about PBIP.

## My contribution and acknowledgements

I built the data model, DAX measures and report pages, and developed the custom Bubble Cup visual with assistance from **Claude**.

Thank you to **Anh Leimer and the learning community** for the practice materials and feedback.

The data is used for learning and portfolio demonstration. Figures shown in the report are practice results.

**Connect:** [Roman Mamatov on LinkedIn](https://www.linkedin.com/in/roman-mamatov-b5937134/)
