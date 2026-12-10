# Online Retail Sales Analysis & Power BI Dashboard

End-to-end data analysis project on the **UCI Online Retail** dataset. Data cleaning, feature engineering and exploratory analysis were done in Python (Jupyter Notebook), and the results are presented in an interactive Power BI dashboard.

## Tools
- Python (pandas, NumPy, matplotlib), Jupyter Notebook
- Power BI Desktop (DAX)

## Repository Structure
```
├── project_data_analysis_October_26 (2).ipynb   # Cleaning, feature engineering, EDA, visualizations
├── Online_Retail_Sales_Dashboard.pbix           # Power BI dashboard
├── dashboard_screenshot.png                     # Dashboard preview
└── README.md
```

## Data Preparation (Python)
- Converted the Excel source to CSV and checked shape, data types and missing values.
- Removed exact duplicate records.
- Dropped rows with missing `Description`.
- Investigated negative quantities, zero unit prices and cancelled invoices (InvoiceNo starting with `C`).
- Trimmed text columns (`Description`, `Country`) and converted `InvoiceDate` to datetime.
- **Final dataset: 535,187 rows.** `CustomerID` has missing values (about 133K rows), kept in the data.

### Engineered Features
`Revenue` (Quantity x UnitPrice), `InvoiceYear`, `InvoiceMonth`, `InvoiceDay`, `InvoiceHour`, `DayName`, `MonthName`, `IsWeekend`, `IsCancelled`, `OrderType` (Normal Sale / Cancelled), `QuantityCategory` (Small / Medium / Large) and `PriceCategory` (Low / Medium / High).

## Key Findings
| Metric | Value |
|---|---|
| Total Revenue | 9.73M |
| Total Invoices | 24,446 |
| Total Customers | 4,373 |
| Average Order Value | 397.86 |
| Cancelled transactions | 9,251 (1.73%) |

- **United Kingdom** dominates: about 8.17M of revenue and 488,846 transactions. Next by revenue: Netherlands (284.7K), EIRE (263.0K), Germany (221.5K), France (197.3K).
- **Seasonality:** revenue peaks in **November 2011 (1.46M)**, followed by October (1.07M) and September (1.02M). December 2011 is low because the data ends around the start of the month.
- **Top revenue products:** DOTCOM POSTAGE (206K), REGENCY CAKESTAND 3 TIER (164K), WHITE HANGING HEART T-LIGHT HOLDER (100K). Note that postage entries are not physical products.
- **Best-selling by quantity:** WORLD WAR 2 GLIDERS ASSTD DESIGNS (53,751 units), JUMBO BAG RED RETROSPOT (47,260).
- **Top customers:** 14646 (279K), 18102 (256K), 17450 (187K).
- **Correlation:** Revenue is strongly correlated with Quantity (0.89), and weakly with UnitPrice (-0.16).
- **Outliers (IQR):** Quantity, UnitPrice and Revenue all have many outliers. They were retained in the analysis.

## Power BI Dashboard
**KPI cards:** Total Revenue, Total Invoices, Total Customers, Cancellation Rate.

**Visuals:** Top 10 Countries by Revenue, Monthly Revenue Trend, Top 10 Products by Revenue, Top 10 Customers by Revenue, Order Type Distribution.

**Slicers:** Country and InvoiceYear, which filter all visuals.

![Dashboard](dashboard_screenshot.png)

### DAX
```DAX
Cancellation Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS('Online_Retail_Final'),
        'Online_Retail_Final'[IsCancelled] = TRUE()
    ),
    COUNTROWS('Online_Retail_Final'),
    0
)
```
> Note: this is a **row-level** cancellation rate (cancelled rows / total rows), not an invoice-level rate.

## Dataset
UCI Machine Learning Repository: Online Retail (transactions of a UK-based online retailer, Dec 2010 to Dec 2011). The raw dataset is not included in this repository.

## Author
Durgesh Jay
