# Heavy Supplier, Inventory & Warehouse Analytics

## Project Overview

This project is a comprehensive 12-week Data Science internship project conducted as part of the CadetX Data Science program.

The project integrates historical warehouse, inventory, supplier, product, sales, and customer data to develop an analytical framework supporting operational efficiency, predictive analytics, and strategic business decision-making.

## Project Problem

Warehouse and supply chain operations generate large volumes of interconnected data. When this information is stored and analyzed independently, businesses face difficulties understanding operational performance and making informed decisions.

The project addresses the following business questions:

- Which products generate the highest sales and profitability?
- Which products are fast-moving or slow-moving?
- Are inventory levels appropriate for business demand?
- Which warehouses require operational improvements?
- Which suppliers demonstrate reliable delivery performance?
- Where do supplier dependencies and operational risks exist?
- Which customers contribute the most business value?
- Which customer segments require retention strategies?
- How can future product demand be forecasted?
- How can potential stockout exposure and replenishment requirements be assessed?
- How can management monitor operational performance through an integrated dashboard?

## Project Goal

**Build a unified analytics framework that uses historical warehouse and supplier data to analyse, predict, and optimise product movement, inventory levels, and warehouse performance.**

The project combines data preparation, exploratory analysis, statistical analysis, machine learning, predictive analytics, and business intelligence to support evidence-based decision-making.

---

## Project Roadmap

The project follows a structured 12-week Data Science roadmap.

### Phase 1 — Foundation & Exploration

- ✅ Week 1 — Data Understanding & Profiling
- ✅ Week 2 — Data Cleaning & Validation
- ✅ Week 3 — Data Integration & Feature Engineering

### Phase 2 — Core Product, Inventory & Warehouse Analytics

- ✅ Week 4 — Product Performance Analysis
- ✅ Week 5 — Inventory Analytics
- ✅ Week 6 — Warehouse Analytics

### Phase 3 — Supplier, Customer & Predictive Analytics

- ✅ Week 7 — Supplier Reliability & Risk
- ✅ Week 8 — Customer Analytics & RFM Segmentation
- ✅ Week 9 — Predictive Analytics: Demand Forecasting, Stockout & Reorder Prediction

### Phase 4 — BI, Strategy & Final Delivery

- ⏳ Week 10 — BI Dashboard & KPI Framework
- ⏳ Week 11 — Anomaly Detection & Strategic Recommendations
- ⏳ Week 12 — Final Presentation, Documentation & Project Delivery

---

## Current Progress

**Latest completed analytical stage:** Week 9 — Predictive Analytics

**Completed weeks:** 9 out of 12

**Overall analytical progress:** 75%

**Completed phases:** 3 out of 4

**Next stage:** Week 10 — Business Intelligence Dashboard & KPI Framework

---

## Dataset Overview

The project integrates 12 interconnected datasets representing major supply chain operations.

| Dataset | Records |
|---|---:|
| Branches | 6 |
| Customers | 500 |
| Inventory Master | 180 |
| Invoices | 18,033 |
| Payments | 19,257 |
| Products | 30 |
| Purchase Order Headers | 24,000 |
| Purchase Order Lines | 155,495 |
| Sales Order Headers | 20,000 |
| Sales Order Lines | 130,402 |
| Stock Ledger | 237,230 |
| Suppliers | 8 |

The integrated analytical environment supports product, inventory, warehouse, supplier, customer, and predictive analytics.

---

## Completed Project Activities

### Week 1 — Data Understanding & Profiling

- Examined dataset structures and relationships.
- Identified primary and foreign keys.
- Evaluated missing values, duplicate records, and data types.
- Investigated numerical and categorical distributions.
- Identified initial data quality challenges.

### Week 2 — Data Cleaning & Validation

- Cleaned and standardized the 12 source datasets.
- Converted relevant date columns into datetime formats.
- Investigated ambiguous invoice and payment identifiers.
- Validated purchase and sales transaction calculations.
- Evaluated missing values and logical business inconsistencies.
- Confirmed referential integrity across the datasets.

### Week 3 — Data Integration & Feature Engineering

- Developed integrated analytical datasets.
- Established relationships across operational entities.
- Engineered business-related analytical features.
- Developed preliminary operational KPIs.
- Identified systematic inconsistencies between recorded inventory balances and inventory thresholds.

All 180 product-warehouse combinations exceeded their recorded maximum stock thresholds.

This finding was treated as a data quality concern rather than confirmed operational overstocking.

### Week 4 — Product Performance Analysis

- Evaluated product sales, demand, revenue, and estimated profitability.
- Conducted ABC classification.
- Identified relative fast-moving and slow-moving products.
- Evaluated product categories and strategic importance.

#### Key Findings

| Product Classification | Products |
|---|---:|
| Class A | 9 |
| Class B | 7 |
| Class C | 14 |
| Fast-Moving | 8 |
| Medium-Moving | 14 |
| Slow-Moving | 8 |

Total delivered sales revenue excluding GST was approximately 22.96 billion in dataset currency units.

### Week 5 — Inventory Analytics

- Evaluated recorded inventory quantities and values.
- Investigated inventory turnover and stock movement.
- Developed relative inventory movement classifications.
- Identified potential stagnation.
- Created product-specific inventory management strategies.

#### Stock Health Classification

| Classification | Combinations |
|---|---:|
| Normal | 97 |
| Monitor | 35 |
| Healthy | 33 |
| Potential Stagnation | 15 |

Conventional inventory coverage and turnover indicators were affected by the previously identified inventory-scale inconsistency.

Relative movement indicators were therefore used to support analytical comparisons without treating unreliable inventory quantities as validated business KPIs.

### Week 6 — Warehouse Analytics

- Evaluated warehouse throughput and operational performance.
- Developed warehouse benchmarking indicators.
- Compared sales activity, movement density, and operational costs.
- Identified relative operational bottlenecks.
- Evaluated strategic product-warehouse alignment.

#### Key Findings

- Delhi showed the highest number of relative operational bottleneck indicators.
- Six strategically important product-warehouse combinations demonstrated potential stagnation.
- Kolkata recorded the highest number of strategic product-warehouse misalignment cases.

Throughput density was used as a relative benchmarking indicator rather than a direct measure of physical warehouse space utilization.

### Week 7 — Supplier Reliability & Risk

- Evaluated delivery performance across all eight suppliers.
- Analyzed procurement contribution and sourcing dependencies.
- Examined product and category sourcing diversification.
- Evaluated supplier lead-time consistency.
- Developed relative supplier risk classifications.
- Compared supplier reliability scores with observed delivery performance.

#### Key Findings

- Overall received-order on-time delivery performance was approximately 80.4%.
- All 30 products were historically sourced from all eight suppliers.
- Shanghai demonstrated the highest relative supplier risk score.
- Hangzhou also demonstrated elevated relative risk.
- Existing supplier reliability scores were not sufficiently supported as standalone indicators of observed delivery performance.

Historical sourcing diversification does not independently establish future supplier substitution capacity.

### Week 8 — Customer Analytics & RFM Segmentation

- Developed Recency, Frequency, and Monetary metrics for all 500 customers.
- Created quartile-based RFM scores.
- Segmented customers into nine behavioral groups.
- Evaluated customer value and purchasing activity.
- Analyzed customer demographics and value concentration.
- Developed segment-specific retention strategies.

#### Customer Segmentation Results

| Customer Segment | Customers |
|---|---:|
| Champions | 103 |
| Loyal | 33 |
| At Risk High Value | 81 |
| High-Value Active | 30 |
| Recent | 39 |
| At Risk Loyal | 33 |
| At Risk High Spend | 36 |
| Regular | 48 |
| Low Engagement | 97 |
| **Total** | **500** |

#### Key Findings

- Champions contribute approximately 25.17% of historical customer order value.
- At Risk High Value customers contribute approximately 19.30%.
- The three main at-risk segments contain 150 customers and represent approximately one-third of historical customer order value.
- Behavioral segmentation supports targeted retention and engagement strategies.

The at-risk classifications are rule-based retention indicators rather than validated churn predictions.

Customer monetary values are based on delivered sales order totals including GST.

---

## Week 9 — Predictive Analytics

Week 9 focused on developing an integrated predictive analytics framework for demand forecasting, warehouse demand allocation, inventory protection, and scenario-based replenishment planning.

### Historical Demand and Feature Engineering

- Analyzed historical delivered sales from January 2019 to December 2024.
- Constructed monthly demand histories for all 30 products.
- Generated 2,160 historical product-month observations.
- Developed historical lag features, rolling statistics, and calendar features.
- Retained 1,800 observations for model development and evaluation.

### Forecasting Models

Eight forecasting approaches were evaluated:

- Naive Forecasting
- Seasonal Naive Forecasting
- Three-Month Moving Average
- Six-Month Moving Average
- Twelve-Month Moving Average
- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

Chronological training, validation, and testing were implemented to preserve temporal consistency.

### Model Performance

Gradient Boosting was selected based on validation Mean Absolute Error.

| Test Metric | Gradient Boosting | 12-Month Moving Average |
|---|---:|---:|
| MAE | 74.95 | 75.12 |
| RMSE | 93.14 | 93.60 |
| WAPE | 13.50% | 13.53% |

Gradient Boosting achieved approximately 0.22% improvement in test MAE over the strongest statistical baseline.

The marginal improvement demonstrates the importance of evaluating machine learning against simpler forecasting alternatives.

### Product-Level Forecasting Performance

- Gradient Boosting outperformed the statistical baseline for 17 products.
- The baseline performed better for 13 products.
- Product-level WAPE ranged from 7.17% to 20.64%.

Products requiring additional forecasting attention include:

- Swing Motor SWM-350
- Radiator RD-250
- Boom Cylinder BC-400
- Control Valve CV-75
- Fuel Injector FI-220

### Demand Forecasting

The selected forecasting model was retrained using all 1,800 available modelling observations.

Recursive forecasting was implemented for the three months following the historical data cutoff.

| Forecast Month | Predicted Demand Units |
|---|---:|
| January 2025 | 16,284.66 |
| February 2025 | 15,806.83 |
| March 2025 | 16,419.74 |
| **Total** | **48,511.24** |

The forecast generated 90 product-month predictions across all 30 products.

These predictions represent a historical forecasting scenario based on the December 2024 data cutoff, not verified actual demand for 2025.

### Warehouse-Level Demand Forecasting

Company-level demand forecasts were allocated across six warehouses using historical warehouse demand shares from 2024.

- Warehouse-level monthly forecasts: 540
- Product-warehouse combinations: 180
- Missing forecasts: 0
- Demand allocation mismatches: 0

Warehouse-level forecasts are allocation-based estimates rather than independently trained warehouse forecasting models.

### Historical Stockout Risk Assessment

Historical inventory balances were evaluated using 237,230 stock movement records.

No recorded zero or negative stock balances were identified.

Reliable positive stockout labels were unavailable, and existing inventory-scale inconsistencies limited the development of supervised stockout classification.

A scenario-based risk assessment framework was therefore developed.

### Safety Stock and Replenishment Planning

Forecast-driven safety stock and reorder points were calculated for all 180 product-warehouse combinations.

| Metric | Minimum | Average | Maximum |
|---|---:|---:|---:|
| Lead Time (Days) | 4 | 17 | 40 |
| Lead-Time Demand | 11.29 | 50.40 | 144.97 |
| Recommended Safety Stock | 19 | 47.01 | 107 |
| Recommended Reorder Point | 32 | 97.91 | 212 |

Engine Block EB-600 and Transmission Assembly TA-800 demonstrated the highest recommended reorder-point requirements.

### Scenario-Based Stockout Risk Assessment

Four hypothetical operational scenarios were evaluated across 720 observations.

| Scenario | Potential Shortage Cases | Shortage Units | Exposure |
|---|---:|---:|---:|
| Normal Conditions | 0 | 0.00 | 0.00% |
| Demand Surge | 0 | 0.00 | 0.00% |
| Supplier Delay | 1 | 3.74 | 0.56% |
| Combined Stress | 42 | 212.76 | 23.33% |

The combined stress scenario incorporated a 25% demand increase and an additional seven-day replenishment delay.

#### Key Risk Findings

- 42 product-warehouse combinations demonstrated potential shortages.
- 20 vulnerable combinations involved High-criticality products.
- Chennai and Kolkata accounted for approximately 70% of potential shortage units.
- Engine Block EB-600 at Chennai demonstrated the largest individual potential shortage.
- Low-criticality products demonstrated the highest relative shortage exposure.

### Stress-Adjusted Replenishment Framework

Targeted inventory threshold adjustments were developed for vulnerable combinations.

| Replenishment Priority | Combinations | Additional Buffer Units |
|---|---:|---:|
| High Priority Review | 20 | 128 |
| Buffer Adjustment Review | 22 | 106 |
| Maintain Proposed Threshold | 138 | 0 |
| **Total** | **180** | **234** |

The proposed adjustment of 234 additional buffer units eliminated calculated shortages under the specified combined stress scenario.

These adjustments represent hypothetical threshold requirements rather than actual purchase quantities or independently validated stockout prevention.

### Week 9 Validation Results

| Validation Activity | Result |
|---|---|
| Dataset Validation | 11/11 Passed |
| Data Quality Validation | 9/9 Passed |
| Demand Allocation Mismatches | 0 |
| CSV Verification | 22/22 Passed |
| Exported Metric Verification | 4/4 Passed |
| Model Reload Consistency | Passed |
| Maximum Prediction Difference | 0.0 |

### Week 9 Deliverables

- Predictive analytics notebook
- 22 analytical CSV datasets
- Export manifest
- Trained Gradient Boosting pipeline
- Historical forecasting context
- Model metadata
- Software dependency documentation
- Week 9 sprint report

---

## Methodological Limitations

The project explicitly recognizes the following analytical limitations:

- Systematic inconsistencies exist between recorded inventory quantities and inventory thresholds.
- Historical fulfilled sales may exclude unmet customer demand.
- Relative inventory and warehouse indicators are not validated absolute operational performance measures.
- Supplier risk classifications are relative analytical assessments.
- RFM retention classifications are not validated churn probabilities.
- Machine learning demonstrated only marginal improvement over the statistical forecasting baseline.
- Forecast test performance represents rolling one-month-ahead forecasting.
- Recursive three-month forecasting accuracy has not been independently established.
- Warehouse forecasts depend on historical demand allocation.
- Reliable stockout classification labels were unavailable.
- Safety-stock calculations assume fixed product lead times.
- Scenario-based shortage exposure does not represent actual stockout probabilities.
- Proposed inventory threshold adjustments do not incorporate formal cost optimization.
- Actual replenishment quantities require verified inventory positions.

These limitations are documented to ensure transparent and responsible interpretation of analytical results.

---

## Business Value

The integrated analytical framework supports:

- Product performance monitoring
- Inventory management and movement analysis
- Warehouse operational benchmarking
- Supplier reliability assessment
- Customer segmentation and retention planning
- Demand forecasting
- Scenario-based inventory risk assessment
- Replenishment planning
- Strategic operational decision-making

---

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Data analysis and predictive modelling |
| JupyterLab | Interactive analytical development |
| Pandas | Data cleaning, integration and transformation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning and model evaluation |
| Joblib | Trained model preservation |
| JSON | Model metadata and configuration |
| Git | Version control |
| GitHub | Repository management and documentation |
| Power BI | Upcoming dashboard development |

---

## Repository Structure

```text
heavy-supplier-inventory-warehouse-analytics/
│
├── data/
│   ├── processed/
│   ├── analysis_ready/
│   ├── week4_product_analysis/
│   ├── week5_inventory_analysis/
│   ├── week6_warehouse_analysis/
│   ├── week7_supplier_analysis/
│   ├── week8_customer_analysis/
│   └── week9_predictive_analytics/
│
├── notebooks/
│   └── 09_predictive_analytics.ipynb
│
├── docs/
│   └── sprint_logs/
│       ├── week_01.md
│       ├── week_02.md
│       ├── week_03.md
│       ├── week_04.md
│       ├── week_05.md
│       ├── week_06.md
│       ├── week_07.md
│       ├── week_08.md
│       └── week_09.md
│
├── models/
│   └── week9_forecasting/
│       ├── gradient_boosting_forecast.joblib
│       ├── forecast_history.csv
│       ├── model_metadata.json
│       └── requirements.txt
│
├── dashboards/
├── reports/
├── presentation/
├── images/
│
└── README.md
```

The notebooks directory also contains the analytical notebooks developed during previous weeks.

## Weekly Sprint Documentation

Detailed weekly activities, methodologies, findings, challenges, and deliverables are documented in the sprint logs.

- [Week 1 — Data Understanding & Profiling](docs/sprint_logs/week_01.md)
- [Week 2 — Data Cleaning & Validation](docs/sprint_logs/week_02.md)
- [Week 3 — Data Integration & Feature Engineering](docs/sprint_logs/week_03.md)
- [Week 4 — Product Performance Analysis](docs/sprint_logs/week_04.md)
- [Week 5 — Inventory Analytics](docs/sprint_logs/week_05.md)
- [Week 6 — Warehouse Analytics](docs/sprint_logs/week_06.md)
- [Week 7 — Supplier Reliability & Risk](docs/sprint_logs/week_07.md)
- [Week 8 — Customer Analytics & RFM Segmentation](docs/sprint_logs/week_08.md)
- [Week 9 — Predictive Analytics](docs/sprint_logs/week_09.md)

## Next Stage — Week 10

The next project stage focuses on Business Intelligence Dashboard and KPI Framework development using Power BI.

Planned activities include:

- Integrating analytical outputs from previous weeks.
- Designing a structured analytical data model.
- Establishing appropriate table relationships.
- Developing business KPIs and DAX measures.
- Creating interactive analytical visualizations.
- Integrating demand forecasts and replenishment planning.
- Developing an executive-level operational dashboard.

---

## Project Status

**In Progress — Week 9 analytical work completed**

**Overall Progress: 75%**

**Upcoming: Week 10 — BI Dashboard & KPI Framework**

This repository is continuously updated as part of the CadetX Data Science internship project.