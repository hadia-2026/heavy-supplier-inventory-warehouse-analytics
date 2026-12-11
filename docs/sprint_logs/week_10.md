# Week 10 — Power BI Dashboard Development and Business Intelligence

## 1. Sprint Overview

**Project:** Heavy Supplier, Inventory & Warehouse Analytics  
**Role:** Data Scientist Intern  
**Phase:** Phase 4 — Business Intelligence, Strategy & Final Delivery  
**Week:** 10  
**Status:** Dashboard development completed; comprehensive validation pending.

The primary objective of Week 10 was to transform the analytical outputs developed during Weeks 1–9 into an integrated, interactive Power BI dashboard that supports business intelligence, operational monitoring, predictive analytics, and strategic decision-making.

## 2. Sprint Objectives

- Integrate historical datasets and previously generated analytical outputs into Power BI.
- Develop a structured and scalable analytical data model.
- Establish relationships between fact and dimension tables.
- Implement a comprehensive KPI and DAX measure framework.
- Develop interactive dashboards covering major business functions.
- Incorporate demand forecasting, stockout scenario analysis, and replenishment recommendations.
- Establish consistent dashboard navigation, formatting, filtering, and user experience.

## 3. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Python-generated analytical datasets
- CSV data sources
- GitHub
- GitHub Desktop

## 4. Data Integration and Transformation

Historical datasets and analytical outputs from previous project phases were imported into Power BI.

Power Query was used to perform:

- Data type configuration
- Column selection and organization
- Dataset integration
- Analytical table preparation
- Primary key validation
- Foreign key validation
- Analytical consistency checks
- Query organization and load optimization

The Power Query framework consisted of 24 queries, including 13 loaded source tables and 11 supporting queries with loading disabled.

## 5. Analytical Data Model

A star-schema-based analytical model was developed to support structured filtering and measure calculations.

### Dimension Tables

| Table | Purpose |
|---|---|
| DimProduct | Product attributes, classification and analytical characteristics |
| DimBranch | Warehouse and branch characteristics |
| DimCustomer | Customer attributes and RFM segmentation |
| DimSupplier | Supplier attributes and historical risk indicators |
| DimDate | Calendar and time-based analysis |
| DimScenario | Stockout scenario definitions |

### Fact Tables

| Table | Records |
|---|---:|
| FactSales | 130,402 |
| FactProcurement | 24,000 |
| FactProcurementLines | 155,495 |
| FactStockMovement | 237,230 |
| FactInventory | 180 |
| FactDemandForecast | 540 |
| FactForecastEvaluation | 360 |
| FactReplenishmentPlan | 180 |
| FactStockoutScenario | 720 |

The model contains 26 active relationships using single-direction filtering from dimensions to facts.

A dedicated measure table was established to organize DAX calculations.

## 6. DAX Measure Framework

A total of 65 DAX measures were developed and organized into ten functional groups.

| Measure Group | Number of Measures |
|---|---:|
| Executive KPIs | 13 |
| Sales and Profitability | 10 |
| Product Performance | 10 |
| Inventory Analytics | 6 |
| Warehouse Performance | 5 |
| Supplier Performance | 6 |
| Customer Analytics | 4 |
| Demand Forecasting | 2 |
| Model Evaluation | 5 |
| Stockout and Replenishment | 4 |
| **Total** | **65** |

The framework supports financial performance, product classification, inventory monitoring, warehouse benchmarking, supplier reliability, customer segmentation, forecasting evaluation, and replenishment planning.

Comprehensive measure-level validation and reconciliation remain scheduled for the subsequent project refinement stage.

## 7. Dashboard Development

Seven interactive dashboard pages were developed.

### 7.1 Executive Overview

Provides a consolidated view of overall business performance.

Key components:

- Total sales revenue
- Estimated gross profit
- Delivered orders
- Estimated gross margin
- Sales and profitability trends
- Leading product categories
- Warehouse revenue contribution
- Strategic analytical insights

### 7.2 Product Performance

Supports product-level performance evaluation and prioritization.

Key components:

- Product portfolio size
- ABC classification
- Product movement classification
- Leading products by revenue
- Revenue and profitability relationships
- Product performance and strategy matrix

### 7.3 Inventory Health

Supports inventory activity monitoring and potential stagnation identification.

Key components:

- Product–warehouse inventory combinations
- Potential stagnation indicators
- Inbound and outbound stock movements
- Inventory health distribution
- Warehouse-level stock health comparison
- Inventory action recommendations

A data quality warning was included because recorded inventory quantities and stock thresholds require further validation before operational use.

### 7.4 Warehouse Efficiency

Supports comparative warehouse performance monitoring.

Key components:

- Warehouse throughput
- Sales per employee
- Throughput density
- Operating cost ratios
- Bottleneck indicators
- Strategic product–warehouse misalignment
- Warehouse benchmarking matrix

Throughput density is treated as an analytical proxy rather than a direct measurement of physical storage utilization.

### 7.5 Supplier Performance

Supports supplier reliability evaluation and procurement risk monitoring.

Key components:

- Supplier count
- On-time delivery rate
- Late delivery rate
- Cancellation rate
- Purchase order delivery performance
- Actual lead time
- Product category procurement dependency
- Supplier risk assessment matrix

### 7.6 Customer Analytics

Integrates the historical RFM segmentation framework developed during Week 8.

Key components:

- Total customers
- At-risk customers
- At-risk customer value share
- Average order value
- Customer segment distribution
- Historical customer value
- Recency and frequency analysis
- Customer retention strategy matrix

Customer risk classifications represent rule-based retention indicators rather than validated churn predictions.

### 7.7 Predictive Analytics

Integrates the forecasting and replenishment framework developed during Week 9.

Key components:

- Quarterly demand forecast
- Gradient Boosting forecasting error
- Average recommended reorder point
- Additional buffer requirements
- Actual versus predicted demand
- Forecasting model comparison
- Monthly demand forecasts
- Stockout scenario analysis
- Stress-adjusted replenishment recommendations

## 8. Historical Analytical Findings

The dashboards incorporate the following reference results from the previously completed Python analysis.

| Analytical Indicator | Reference Result |
|---|---:|
| Delivered sales revenue, excluding GST | 22,958,987,430 |
| Delivered sales orders | 18,033 |
| Products | 30 |
| Warehouses | 6 |
| Suppliers | 8 |
| Customers | 500 |
| Class A products | 9 |
| Fast-moving products | 8 |
| Inventory combinations | 180 |
| Potential stagnation combinations | 15 |
| Warehouse bottleneck signals | 10 |
| Supplier on-time delivery rate | 80.41% |
| Supplier late delivery rate | 15.10% |
| Supplier cancellation rate | 9.88% |
| At-risk customers | 150 |
| At-risk historical customer value share | 32.97% |
| Q1 2025 forecast demand | 48,511.24 units |
| Gradient Boosting test WAPE | 13.50% |
| Moving Average test WAPE | 13.53% |
| Average recommended reorder point | 97.91 units |
| Combined Stress vulnerable combinations | 42 |
| Combined Stress potential shortage | 212.76 units |
| Additional recommended buffer | 234 units |

These results serve as reconciliation benchmarks for the Power BI implementation. They should not be interpreted as independently validated Power BI results at this stage.

## 9. Forecasting and Scenario Analysis

The Predictive Analytics dashboard integrates the Gradient Boosting model and the 12-month Moving Average baseline.

### Model Evaluation

| Metric | Gradient Boosting | Moving Average 12M |
|---|---:|---:|
| MAE | 74.95 | 75.12 |
| RMSE | 93.14 | 93.60 |
| WAPE | 13.50% | 13.53% |

Gradient Boosting achieved marginally better test performance. However, the improvement was limited, and the Moving Average baseline remains a competitive alternative.

### Stockout Scenario Results

| Scenario | Vulnerable Combinations | Potential Shortage Units |
|---|---:|---:|
| Normal Conditions | 0 | 0 |
| Demand Surge | 0 | 0 |
| Supplier Delay | 1 | 3.74 |
| Combined Stress | 42 | 212.76 |

The Combined Stress scenario identified 42 vulnerable product–warehouse combinations, representing approximately 23.33% of the evaluated combinations.

An additional buffer of 234 units was proposed through stress-adjusted reorder thresholds. The modeled remaining shortage was reduced to zero under the specified scenario assumptions.

## 10. Dashboard Interactivity and User Experience

The dashboards were developed using a consistent business intelligence design framework.

Implemented features include:

- Consistent dashboard theme
- Sidebar page navigation
- KPI cards
- Interactive analytical charts
- Analytical matrices
- Dropdown slicers
- Reset Filters functionality
- Contextual tooltips
- Conditional formatting
- Scenario selection

Functional testing confirmed that the slicers and Reset Filters buttons operate across all seven dashboard pages.

Detailed visual aggregation checks, advanced interactions, tooltip validation, and drill-through refinement remain part of the subsequent quality assurance process.

## 11. Limitations and Analytical Considerations

- Recorded inventory quantities and stock thresholds exhibit a substantial discrepancy requiring business validation.
- Gross profit calculations use estimated product costs.
- Historical classifications and risk indicators are fixed analytical snapshots.
- Supplier risk indicators are relative assessments, not absolute failure probabilities.
- Customer RFM segments are historical and do not represent validated churn predictions.
- Warehouse demand forecasts are allocated from product-level predictions using historical demand shares.
- The Q1 2025 forecasts represent a historical forecasting exercise rather than current operational predictions.
- Stockout scenarios represent hypothetical stress conditions rather than observed stockout events.
- Additional buffer recommendations represent proposed reorder threshold adjustments rather than immediate purchase quantities.
- Comprehensive DAX reconciliation, visual aggregation verification, and formatting checks remain pending.

## 12. Week 10 Deliverables

| Deliverable | Status |
|---|---|
| Power BI analytical data model | Completed |
| Power Query transformation framework | Completed |
| Date and scenario dimensions | Completed |
| 65 DAX measures | Developed |
| Seven interactive dashboard pages | Completed |
| Dashboard navigation | Implemented |
| Slicers and reset functionality | Functionally tested |
| Forecasting and scenario integration | Completed |
| Comprehensive numerical validation | Pending |
| Advanced drill-through refinement | Pending |

### Output File

`dashboards/Heavy_Supplier_Inventory_Warehouse_Analytics.pbix`

### Documentation

`docs/sprint_logs/week_10.md`

## 13. Week 11 Objectives

The next sprint will focus on:

- Anomaly detection and operational risk analysis
- Identification of unusual business performance patterns
- Development of the Risk & Anomaly Analytics dashboard
- Strategic recommendations for products, inventory, suppliers, warehouses, and customers
- Comprehensive DAX measure validation
- Verification of visual aggregation methods and tooltip calculations
- Reconciliation of Power BI results with Python analytical outputs
- Dashboard interaction and drill-through refinement

## 14. Sprint Conclusion

Week 10 established an integrated business intelligence framework connecting historical analytics, operational performance monitoring, customer intelligence, supplier evaluation, demand forecasting, and replenishment planning.

The seven-page Power BI dashboard provides a unified platform for exploring analytical insights generated throughout the previous project phases.

The completed dashboard development establishes the foundation for Week 11 anomaly detection, strategic analysis, and comprehensive quality assurance before final project delivery.