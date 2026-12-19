# Technical Documentation

## 1. Project Architecture

The project integrates operational datasets, Python analytical
workflows, machine learning models, and Power BI reporting.

```text
Raw CSV Datasets
        |
        v
Data Cleaning and Validation
        |
        v
Analysis-Ready Datasets
        |
        v
Exploratory and Statistical Analysis
        |
        v
Forecasting and Risk Analytics
        |
        v
Analytical CSV Exports
        |
        v
Power BI Semantic Model and DAX
        |
        v
Interactive Business Intelligence Dashboard
```

## 2. Source Data Dictionary

| Dataset | Record Grain | Primary Identifiers | Purpose |
|---|---|---|---|
| branches | Warehouse | branch_id | Warehouse characteristics |
| customers | Customer | customer_id | Customer master information |
| products | Product | product_id | Product master information |
| suppliers | Supplier | supplier_id | Supplier characteristics |
| inventory_master | Product-Warehouse | product_id, branch_id | Inventory snapshot |
| sales_orders_header | Sales Order | so_id | Sales transaction details |
| sales_orders_lines | Sales Order Line | so_id, line_number | Product-level sales |
| purchase_orders_header | Purchase Order | po_id | Procurement transaction details |
| purchase_orders_lines | Purchase Order Line | po_id, line_number | Product-level procurement |
| stock_ledger | Stock Movement | movement_id | Inventory movement history |
| invoices | Invoice Record | invoice_id | Billing information |
| payments | Payment Record | payment_id | Payment information |

Invoice identifiers require additional validation before
being treated as unique relationship keys.

---

## 3. Core Analytical Fields

| Field | Definition |
|---|---|
| quantity | Number of units recorded in a transaction |
| line_total | Transaction line value excluding GST |
| line_grand_total | Transaction line value including GST |
| estimated_cost | Quantity multiplied by reference unit cost |
| gross_profit | Revenue less estimated cost |
| gross_margin_percent | Gross profit as a percentage of revenue |
| current_stock | Recorded inventory snapshot balance |
| running_balance | Recorded balance after a stock movement |
| reorder_level | Existing inventory replenishment threshold |
| safety_stock | Existing inventory buffer |
| max_stock | Recorded maximum inventory threshold |
| delivery_delay_days | Difference between received and expected delivery dates |
| actual_lead_time_days | Difference between received and order dates |
| recency_days | Days since the last qualifying customer order |
| frequency | Number of qualifying customer orders |
| monetary | Historical customer transaction value used in RFM |
| abc_class | Historical revenue-based product classification |
| movement_class | Relative product movement classification |
| demand_cv | Coefficient of variation of historical monthly demand |
| predicted_quarterly_demand | Forecast demand over the planning quarter |
| lead_time_demand | Expected demand during the replenishment lead time |
| recommended_safety_stock | Estimated inventory protection buffer |
| recommended_reorder_point | Proposed replenishment trigger |
| potential_shortage_units | Estimated shortage under scenario assumptions |
| additional_buffer_units | Proposed additional stock protection |
| review_priority | Assigned analytical review urgency |

These definitions refer to the source and analytical datasets.
Not every field is necessarily loaded into the Power BI model.

---

## 4. Power BI Semantic Model

### Dimension Tables

| Table | Purpose |
|---|---|
| DimDate | Calendar-based filtering and time analysis |
| DimProduct | Product attributes and classifications |
| DimBranch | Warehouse characteristics |
| DimCustomer | Customer attributes and segmentation |
| DimSupplier | Supplier attributes and classifications |
| DimScenario | Stockout scenario categories |

### Fact and Analytical Tables

| Table | Purpose |
|---|---|
| FactSales | Sales transactions and profitability |
| FactProcurement | Purchase order-level analysis |
| FactProcurementLines | Product-level procurement analysis |
| FactInventory | Product-warehouse inventory assessment |
| FactStockMovement | Historical inventory movement |
| FactDemandForecast | Future demand forecasting |
| FactForecastEvaluation | Historical actual and predicted demand |
| FactReplenishmentPlan | Replenishment planning and buffer adjustments |
| FactStockoutScenario | Hypothetical stockout risk scenarios |
| RiskDashboard | Consolidated risk register and recommendations |
| _Measures | Explicit DAX calculations |

The semantic model follows a dimensional modeling approach,
using shared dimensions to support business-area filtering.

The consolidated risk register is treated as a separate
analytical reporting table.

---

## 5. Key Metric Definitions

| Metric | Calculation or Definition |
|---|---|
| Total Sales Revenue | Sum of delivered sales line values excluding GST |
| Estimated Gross Profit | Delivered revenue less estimated product cost |
| Estimated Gross Margin | Total estimated gross profit divided by total revenue |
| Total Delivered Orders | Distinct count of delivered sales order identifiers |
| Inbound Stock Units | Total quantity associated with inbound movements |
| Outbound Stock Units | Total quantity associated with outbound movements |
| Supplier On-Time Rate | On-time received orders divided by received orders |
| Supplier Late Rate | Late received orders divided by received orders |
| Supplier Cancellation Rate | Cancelled orders divided by all purchase orders |
| Average Order Value | Delivered sales revenue divided by delivered orders |
| At-Risk Customer Value Share | Retention customer monetary value divided by total RFM monetary value |
| Lead-Time Demand | Expected daily demand multiplied by lead-time days |
| Recommended Reorder Point | Lead-time demand plus recommended safety stock, rounded upward |
| Additional Buffer | Nonnegative additional protection required under combined stress |
| Adjusted Reorder Point | Recommended reorder point plus additional buffer |
| Shortage Exposure Rate | Vulnerable combinations divided by evaluated combinations |

Historical classifications are not automatically re-estimated
when a dashboard user selects a different reporting period.

---

## 6. Machine Learning Methodology

### Demand Forecasting

Models evaluated:

- Naive Forecast
- Seasonal Naive Forecast
- Moving Average (3 Months)
- Moving Average (6 Months)
- Moving Average (12 Months)
- Linear Regression
- Random Forest
- Gradient Boosting

The model evaluation used chronological validation and
testing periods to preserve the sequence of historical demand.

Evaluation metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)

Gradient Boosting was selected based on its validation
performance and evaluated against the 12-month moving
average baseline on the 2024 testing dataset.

### Anomaly Detection

Techniques applied:

- Interquartile Range (IQR)
- Historical rolling Z-scores
- Isolation Forest
- Business rule validation
- Reconciliation-based consistency checks

Flagged observations are review candidates rather than
confirmed instances of fraud or operational failure.

---

## 7. Forecasting Model Artifacts

| File | Purpose |
|---|---|
| gradient_boosting_forecast.joblib | Serialized forecasting model |
| model_metadata.json | Model configuration and metadata |
| forecast_history.csv | Historical forecasting input data |
| requirements.txt | Python dependency information |

The serialized model was verified against previously generated
predictions before being included in the project deliverables.

---

## 8. Data Quality and Validation Controls

The analytical workflows include:

- Missing-value assessment.
- Duplicate record detection.
- Identifier and relationship validation.
- Transaction arithmetic verification.
- Revenue and demand reconciliation.
- Inventory balance assessment.
- Continuous monthly coverage checks.
- Forecast prediction validation.
- Model serialization consistency checks.
- Exported analytical dataset verification.
- Power BI reference benchmark generation.

Missing received dates for cancelled purchase orders were
treated according to their operational context rather than
automatically imputed.

Known inventory threshold and invoice identifier limitations
were retained in the project documentation.

---

## 9. Reproducibility Instructions

1. Obtain the project repository.
2. Configure the Python environment using the available
   dependency requirements.
3. Place the source datasets in the expected data directory.
4. Review and update notebook file paths where necessary.
5. Execute the notebooks in their documented weekly sequence.
6. Verify that the required analytical outputs are generated.
7. Open the Power BI project.
8. Update local Power Query source paths if necessary.
9. Refresh the semantic model.
10. Review the dashboard and key reference metrics.

Power BI Desktop is required to open and modify the PBIX file.

---

## 10. Maintenance and Future Development

Recommended maintenance activities include:

- Periodic source data quality verification.
- Scheduled refresh of analytical datasets.
- Monitoring of forecasting model accuracy.
- Review of business thresholds and anomaly detection rules.
- Documentation of changes to DAX calculations.
- Updating customer and product classifications when new
  historical data becomes available.
- Version control of notebooks, model artifacts, and reports.