# Final Project Report

## Heavy Supplier, Inventory & Warehouse Analytics

**Internship Role:** Data Scientist  
**Program:** CadetX Internship  
**Duration:** 12 Weeks  
**Year:** 2026  

---

## 1. Executive Summary

This project developed an end-to-end supply chain intelligence
solution integrating data preparation, exploratory analytics,
statistical analysis, machine learning, risk assessment,
and interactive business intelligence reporting.

The analysis covered sales, product performance, inventory
management, warehouse efficiency, supplier performance,
customer segmentation, demand forecasting, and operational
risk identification.

The final solution provides an interactive eight-page
Power BI dashboard supported by reproducible Python notebooks,
analytical datasets, forecasting models, and documented
business recommendations.

---

## 2. Project Objectives

- Consolidate and validate multiple operational datasets.
- Analyze sales performance and product profitability.
- Identify inventory health and operational concerns.
- Benchmark warehouse efficiency.
- Assess supplier reliability and procurement dependency.
- Segment customers using RFM analysis.
- Develop and evaluate demand forecasting models.
- Assess potential stockout and replenishment risks.
- Detect unusual business patterns using statistical and
  machine learning methods.
- Translate analytical findings into actionable recommendations.
- Develop an interactive business intelligence dashboard.

---

## 3. Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and analytical development |
| Pandas and NumPy | Data manipulation and numerical analysis |
| Matplotlib and Seaborn | Exploratory data visualization |
| Scikit-learn | Machine learning and anomaly detection |
| Jupyter Notebook | Reproducible analytical workflows |
| Power BI | Interactive business intelligence reporting |
| Power Query | Data transformation |
| DAX | Business metrics and analytical calculations |
| GitHub | Version control and project documentation |
| Joblib | Forecasting model serialization |

---

## 4. Dataset Overview

| Dataset | Records |
|---|---:|
| Products | 30 |
| Warehouses | 6 |
| Customers | 500 |
| Suppliers | 8 |
| Sales Orders | 20,000 |
| Sales Order Lines | 130,402 |
| Purchase Orders | 24,000 |
| Purchase Order Lines | 155,495 |
| Inventory Combinations | 180 |
| Stock Movement Records | 237,230 |

The primary historical sales analysis covers January 2019
through December 2024.

Stock movement records extend through January 2025,
which represents a partial reporting month.

---

## 5. Analytical Methodology

The project followed an iterative analytical workflow:

1. Data collection and familiarization.
2. Data cleaning and quality assessment.
3. Data transformation and relational integration.
4. Exploratory and diagnostic analysis.
5. Business performance measurement.
6. Statistical analysis and segmentation.
7. Machine learning model development.
8. Forecasting and scenario-based risk assessment.
9. Business intelligence visualization.
10. Strategic recommendations and final review.

Analytical scopes were documented to distinguish delivered
sales, received procurement orders, historical classifications,
and hypothetical future planning scenarios.

---

## 6. Sales and Product Performance

### Key Results

| Metric | Result |
|---|---:|
| Delivered Sales Orders | 18,033 |
| Delivered Sales Lines | 117,656 |
| Total Units Sold | 1,234,939 |
| Delivered Revenue Excluding GST | INR 22,958,987,430 |
| Estimated Gross Profit | INR 4,950,006,740 |
| Weighted Estimated Gross Margin | 21.56% |
| Class A Products | 9 |
| Class B Products | 7 |
| Class C Products | 14 |

ABC classification, product movement analysis, profitability
assessment, and demand stability analysis were used to
identify strategic products and prioritize inventory decisions.

Revenue and estimated gross profit calculations excluded
cancelled sales orders.

---

## 7. Inventory and Warehouse Analysis

The inventory assessment covered all 180 product-warehouse
combinations across six warehouses.

### Key Findings

- All 180 inventory combinations exceeded recorded maximum
  stock thresholds.
- 15 potential stagnation combinations were identified.
- 11 stagnation cases required strategic attention.
- Nine unusual monthly stock movement observations were
  identified.
- No inventory-ledger balance mismatches were detected.
- No negative or zero running balances were identified.
- No inconsistencies were detected in eligible balance
  transitions.

The unusually high inventory quantities relative to recorded
thresholds represent an important data quality limitation.

Inventory valuations, overstock estimates, and conventional
inventory turnover indicators should therefore be interpreted
cautiously until inventory parameters are independently verified.

Warehouse performance was assessed through sales density,
throughput density, workforce productivity, operating cost
ratios, and stock health indicators.

The standardized Week 11 efficiency assessment identified
Delhi Central as requiring review for relatively low sales
density.

Historical warehouse benchmarks and the standardized
Week 11 assessment use different calculation scopes and
should not be interpreted as directly equivalent.

---

## 8. Supplier and Procurement Analysis

| Metric | Result |
|---|---:|
| Total Suppliers | 8 |
| Total Purchase Orders | 24,000 |
| Received Purchase Orders | 21,630 |
| On-Time Received Orders | 17,392 |
| Late Received Orders | 3,267 |
| Early Received Orders | 971 |
| Cancelled Purchase Orders | 2,370 |
| Received On-Time Rate | 80.41% |
| Received Late Rate | 15.10% |
| Cancellation Rate | 9.88% |
| Average Actual Lead Time | 17.91 Days |

Supplier performance was evaluated using delivery reliability,
lead-time variability, procurement contribution, dependency,
and relative risk indicators.

Anomaly analysis identified 503 unusually high received
procurement order values and four unusual monthly
procurement observations.

These observations represent review candidates rather than
confirmed procurement errors.

---

## 9. Customer Segmentation and Retention

RFM analysis was applied to 500 customers using recency,
purchase frequency, and monetary value.

### Key Findings

| Metric | Result |
|---|---:|
| Total Customers | 500 |
| Customer Segments | 9 |
| Customers Identified for Retention Review | 150 |
| Retention Customer Monetary Share | 32.97% |
| Combined Behavioral Anomaly Candidates | 39 |
| Unique Customers Requiring Review | 174 |
| Review Candidate Monetary Share | 37.29% |

Customer segmentation supported differentiated strategies
for customer retention, engagement, and value development.

Historical RFM monetary values include GST and should be
distinguished from delivered sales revenue excluding GST.

---

## 10. Predictive Analytics

Demand forecasting was performed at the monthly product level.

Multiple baseline and machine learning models were evaluated
using Mean Absolute Error, Root Mean Squared Error, and
Weighted Absolute Percentage Error.

### Final Testing Results — 2024

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Gradient Boosting | 74.9513 | 93.1439 | 13.5008% |
| Moving Average (12 Months) | 75.1164 | 93.6015 | 13.5306% |

Gradient Boosting achieved a small improvement over the
12-month moving average baseline.

The difference was approximately 0.03 percentage points
in WAPE. Consequently, the results do not demonstrate
substantial machine learning superiority across all products.

### Q1 2025 Demand Forecast

- Products forecasted: 30
- Forecast months: 3
- Product-month predictions: 90
- Total forecast demand: approximately 48,511 units
- Missing predictions: 0
- Negative predictions: 0

Forecast demand was allocated across six warehouses,
producing 540 product-warehouse-month predictions.

---

## 11. Stockout Risk and Replenishment

Four hypothetical replenishment scenarios were evaluated.

| Scenario | Potential Shortage Combinations |
|---|---:|
| Normal Conditions | 0 |
| Demand Surge | 0 |
| Supplier Delay | 1 |
| Combined Stress | 42 |

Under combined stress, 42 of 180 combinations were
identified as potentially vulnerable.

The proposed replenishment adjustments included:

- 20 high-priority review combinations.
- 22 additional buffer review combinations.
- 234 additional buffer units.
- Zero remaining modeled shortages after adjustment.

These results represent hypothetical planning outcomes,
not confirmed future stockouts or guaranteed operational
improvements.

---

## 12. Anomaly Detection and Risk Analytics

Statistical anomaly detection methods included the
Interquartile Range method and rolling Z-score analysis.

Isolation Forest was applied to identify unusual behavioral
patterns in sales orders and customer records.

### Consolidated Findings

| Indicator | Result |
|---|---:|
| Unusual Sales Order Candidates | 181 |
| Monthly Product Demand Anomalies | 27 |
| Temporal Stock Movement Anomalies | 9 |
| Unusual Procurement Value Candidates | 503 |
| Monthly Procurement Anomalies | 4 |
| Customer Behavioral Anomaly Candidates | 39 |
| Products Requiring Forecast Review | 16 |
| Consolidated Risk Indicators | 24 |
| Indicators Requiring Review | 21 |
| Critical and High-Priority Indicators | 7 |
| Strategic Recommendations | 16 |

Anomaly candidates were treated as observations requiring
investigation rather than confirmed errors, losses, or fraud.

The consolidated risk register integrates analytical evidence,
review priorities, business implications, and recommended
management actions.

---

## 13. Business Intelligence Dashboard

The final Power BI dashboard contains eight interactive
report pages.

1. Executive Overview
2. Product Performance
3. Inventory Health
4. Warehouse Efficiency
5. Supplier Performance
6. Customer Analytics
7. Predictive Analytics
8. Risk and Anomaly Analytics

Dashboard features include:

- Business performance KPI cards.
- Interactive slicers and reset controls.
- Navigation and report bookmarks.
- Trend and comparative visualizations.
- Product and supplier classification matrices.
- Customer segmentation visualizations.
- Demand forecasting comparisons.
- Stockout scenario analysis.
- Conditional formatting and risk heatmaps.
- Consolidated strategic recommendations.

---

## 14. Validation and Quality Assurance

The project incorporated validation procedures throughout
the analytical workflow.

These included:

- Dataset integrity and missing-value checks.
- Duplicate and relationship assessments.
- Business rule consistency checks.
- Revenue and demand reconciliation.
- Forecast evaluation against baseline models.
- Saved forecasting model consistency checks.
- Exported dataset and metric verification.
- Power BI reference benchmark generation.

During Week 12, all eight dashboard pages underwent a
targeted visual review.

Key KPIs were compared against previously established
Python results. Formatting, labeling, chart selection, and
replenishment aggregation issues were identified and corrected.

The dashboard review also incorporated previously completed
user testing of slicers, navigation, and visual interactions.

A comprehensive independent audit of every DAX formula and
every possible filter context was outside the scope of this
targeted final review.

---

## 15. Strategic Business Recommendations

### Inventory Management

- Validate inventory records and maximum stock thresholds.
- Prioritize strategically important stagnation cases.
- Review replenishment parameters for vulnerable combinations.

### Warehouse Operations

- Investigate low sales density and operational bottlenecks.
- Monitor warehouse productivity and throughput.

### Supplier Management

- Investigate unusually high procurement order values.
- Monitor supplier delivery reliability and lead-time variability.
- Review procurement dependency and supplier risk signals.

### Customer Management

- Prioritize high-value customers requiring retention review.
- Apply differentiated engagement strategies by customer segment.

### Predictive Planning

- Monitor forecast performance at the individual product level.
- Retain simple forecasting baselines for comparison.
- Review additional buffer requirements under combined stress.

A proposed 90-day implementation roadmap and associated
monitoring indicators were developed during Week 11.

---

## 16. Project Limitations

- Recorded inventory thresholds may not accurately reflect
  operational inventory requirements.
- Product selling prices and unit costs are fixed within
  the available historical data.
- Historical customer classifications represent defined
  analytical observation periods.
- The forecasting model provides only a marginal aggregate
  improvement over the strongest baseline model.
- Warehouse-level demand forecasts rely on historical
  demand allocation patterns.
- Statistical and machine learning anomalies require
  contextual business investigation.
- Stockout scenarios depend on predefined planning assumptions.
- Proposed business recommendations have not been implemented
  or evaluated in a live operational environment.

---

## 17. Future Improvements

- Improve inventory data governance and source-system validation.
- Incorporate dynamic pricing and external demand information.
- Develop warehouse-level forecasting where sufficient
  historical observations are available.
- Implement ongoing forecast monitoring and periodic retraining.
- Automate analytical data refresh and risk monitoring.
- Evaluate the operational impact of recommended actions.
- Expand dashboard testing across additional filter contexts.

---

## 18. Conclusion

The Heavy Supplier, Inventory & Warehouse Analytics project
demonstrates an end-to-end application of data science and
business intelligence within supply chain analytics.

The project integrates descriptive, diagnostic, predictive,
and prescriptive analytical approaches into a unified
decision-support solution.

Through reproducible Python workflows, statistical analysis,
machine learning, risk assessment, and interactive Power BI
reporting, the project identifies important operational
concerns and provides evidence-based recommendations for
business review.

The final solution establishes a foundation for improved
inventory planning, supplier monitoring, customer retention,
warehouse performance assessment, and operational
decision-making.