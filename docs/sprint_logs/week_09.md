# Week 9 — Predictive Analytics and Replenishment Planning

## Project: Heavy Supplier Inventory and Warehouse Analytics

**Phase:** Phase 3 — Supplier, Customer and Predictive Analytics  
**Sprint:** Week 09  
**Status:** Completed

---

## 1. Sprint Objective

The objective of Week 9 was to develop a predictive analytics framework that integrates historical demand forecasting, stockout risk assessment, safety-stock estimation, and warehouse-level replenishment planning.

The sprint focused on transforming historical analytical findings into predictive insights that support proactive inventory management, procurement coordination, and operational decision-making.

## 2. Sprint Activities

### 2.1 Historical Demand Analysis

- Analyzed six years of historical delivered sales data from January 2019 to December 2024.
- Developed a complete monthly demand dataset for all 30 products.
- Generated 2,160 product-month observations.
- Evaluated historical demand patterns, fluctuations, and seasonality.

### 2.2 Time-Series Feature Engineering

Developed predictive features using:

- Historical demand lags
- Rolling demand averages
- Rolling standard deviations
- Monthly and quarterly calendar features
- Time indices
- Product identifiers

A total of 1,800 modelling observations were retained after feature engineering.

### 2.3 Forecasting Model Development

Eight forecasting approaches were evaluated:

- Naive Forecasting
- Seasonal Naive Forecasting
- Three-Month Moving Average
- Six-Month Moving Average
- Twelve-Month Moving Average
- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

Chronological training, validation, and testing were implemented to preserve the temporal structure of the dataset.

### 2.4 Model Evaluation and Selection

Gradient Boosting was selected based on validation Mean Absolute Error and evaluated against the strongest statistical baseline.

| Test Metric | Gradient Boosting | 12-Month Moving Average |
|---|---:|---:|
| MAE | 74.95 | 75.12 |
| RMSE | 93.14 | 93.60 |
| WAPE | 13.50% | 13.53% |

Gradient Boosting achieved a marginal improvement of approximately 0.22% in test MAE compared with the statistical baseline.

The 12-month moving average remains a competitive and interpretable forecasting alternative.

### 2.5 Product-Level Forecast Evaluation

- Evaluated forecasting performance across all 30 products.
- Gradient Boosting achieved lower test MAE for 17 products.
- The statistical baseline performed better for 13 products.
- Product-level WAPE ranged from 7.17% to 20.64%.
- Identified strategically important products requiring additional forecasting attention.

### 2.6 Future Demand Forecasting

The selected model was retrained using all 1,800 available modelling observations.

Recursive forecasting was implemented for January–March 2025.

| Forecast Period | Predicted Demand Units |
|---|---:|
| January 2025 | 16,284.66 |
| February 2025 | 15,806.83 |
| March 2025 | 16,419.74 |
| **Total** | **48,511.24** |

A total of 90 product-month forecasts were generated.

### 2.7 Warehouse-Level Demand Allocation

Company-level forecasts were allocated across six warehouses using historical product-level warehouse demand shares from 2024.

The allocation generated:

- 540 warehouse-level monthly forecasts.
- 180 product-warehouse planning combinations.
- Zero missing demand forecasts.
- Zero demand allocation mismatches.

### 2.8 Historical Stockout Risk Assessment

Evaluated 237,230 historical stock movement records.

The assessment identified:

- Zero recorded zero-stock balances.
- Zero negative stock balances.
- One combination reaching or falling below its safety-stock threshold.
- Five combinations reaching or falling below their reorder thresholds.

Insufficient reliable stockout labels and previously identified inventory-scale inconsistencies prevented scientifically justified supervised stockout classification.

A scenario-based risk assessment methodology was adopted instead.

### 2.9 Safety Stock and Replenishment Planning

Developed forecast-driven inventory planning thresholds for all 180 product-warehouse combinations.

| Metric | Minimum | Average | Maximum |
|---|---:|---:|---:|
| Lead Time (Days) | 4 | 17 | 40 |
| Lead-Time Demand | 11.29 | 50.40 | 144.97 |
| Recommended Safety Stock | 19 | 47.01 | 107 |
| Recommended Reorder Point | 32 | 97.91 | 212 |

Safety stock was estimated using historical product-specific lead-time demand distributions.

### 2.10 Scenario-Based Inventory Stress Testing

Four hypothetical operational scenarios were evaluated across 720 observations.

| Scenario | Shortage Cases | Potential Shortage Units | Exposure |
|---|---:|---:|---:|
| Normal Conditions | 0 | 0.00 | 0.00% |
| Demand Surge | 0 | 0.00 | 0.00% |
| Supplier Delay | 1 | 3.74 | 0.56% |
| Combined Stress | 42 | 212.76 | 23.33% |

The combined scenario incorporated a 25% demand increase and an additional seven-day replenishment delay.

### 2.11 Vulnerable Product and Warehouse Assessment

Identified 42 vulnerable product-warehouse combinations under combined stress.

- High-criticality products accounted for 20 vulnerable combinations and approximately 118 potential shortage units.
- Low-criticality products demonstrated the highest relative shortage exposure at 55.56%.
- Chennai and Kolkata accounted for approximately 70% of the total potential shortage quantity.
- Engine Block EB-600 at Chennai recorded the highest individual potential shortage of 15.39 units.

### 2.12 Stress-Adjusted Replenishment Planning

Developed targeted reorder-point adjustments for vulnerable combinations.

| Replenishment Priority | Combinations | Additional Buffer Units |
|---|---:|---:|
| High Priority Review | 20 | 128 |
| Buffer Adjustment Review | 22 | 106 |
| Maintain Proposed Threshold | 138 | 0 |
| **Total** | **180** | **234** |

The additional buffer adjustment eliminated calculated shortages under the specified combined stress scenario.

This represents mathematical scenario coverage rather than independently validated stockout prevention.

---

## 3. Key Sprint Findings

| Performance Indicator | Result |
|---|---:|
| Historical Months Analyzed | 72 |
| Products Forecasted | 30 |
| Warehouses Covered | 6 |
| Historical Demand Observations | 2,160 |
| Modelling Observations | 1,800 |
| Forecasting Approaches Evaluated | 8 |
| Selected Model | Gradient Boosting |
| Test WAPE | 13.50% |
| Three-Month Forecast Demand | 48,511.24 units |
| Warehouse-Level Monthly Forecasts | 540 |
| Replenishment Planning Combinations | 180 |
| Stress-Testing Observations | 720 |
| Vulnerable Combinations | 42 |
| High-Priority Review Combinations | 20 |
| Proposed Additional Inventory Buffer | 234 units |
| Remaining Simulated Shortage Cases | 0 |

## 4. Business Recommendations

1. Implement regularly updated demand forecasts to support inventory and procurement planning.
2. Maintain statistical forecasting benchmarks alongside machine learning models.
3. Monitor product-level forecasting errors, particularly for High-criticality products.
4. Adopt product- and warehouse-specific inventory replenishment thresholds after operational validation.
5. Prioritize the 20 High-criticality combinations identified for replenishment review.
6. Strengthen inventory protection assessments at Chennai and Kolkata warehouses.
7. Integrate supplier delivery reliability into replenishment planning.
8. Conduct periodic scenario-based inventory stress testing.
9. Resolve inventory-scale inconsistencies before implementing actual replenishment quantities or operational stockout alerts.

## 5. Methodological Challenges and Limitations

- Historical fulfilled sales may not represent total customer demand.
- Machine learning demonstrated only marginal improvement over the strongest statistical baseline.
- Test performance represents rolling one-month-ahead forecasting.
- Recursive three-month forecast accuracy has not been independently established.
- Warehouse-level forecasts are allocation-based estimates.
- Reliable positive stockout labels were unavailable.
- Recorded inventory balances exhibit systematic inconsistencies with inventory thresholds.
- Safety-stock estimates assume fixed product lead times.
- Scenario assumptions do not represent validated stockout probabilities.
- Stress-adjusted thresholds cover calculated demand by construction.
- Inventory holding costs, ordering costs, and procurement constraints were not incorporated.
- Actual replenishment quantities require verified inventory positions.

## 6. Data and Model Validation

| Validation Activity | Result |
|---|---|
| Dataset Validation | 11/11 Passed |
| Data Quality Validation | 9/9 Passed |
| Demand Allocation Mismatches | 0 |
| CSV File Verification | 22/22 Passed |
| Exported Metric Verification | 4/4 Passed |
| Model Reload Consistency | Passed |
| Maximum Model Prediction Difference | 0.0 |

All specified structural, computational, export, and model serialization checks passed successfully.

## 7. Sprint Deliverables

### Analytical Notebook

`notebooks/09_predictive_analytics.ipynb`

### Analytical Outputs

Directory: `data/week9_predictive_analytics/`

- historical_monthly_demand.csv
- forecast_model_comparison.csv
- final_forecast_performance.csv
- test_forecast_predictions.csv
- product_forecast_performance.csv
- future_demand_forecast.csv
- future_monthly_summary.csv
- warehouse_demand_distribution.csv
- warehouse_demand_forecast.csv
- historical_stock_risk_audit.csv
- replenishment_plan.csv
- stockout_scenario_analysis.csv
- scenario_risk_summary.csv
- scenario_shortage_summary.csv
- vulnerable_product_warehouse_combinations.csv
- criticality_shortage_summary.csv
- warehouse_shortage_summary.csv
- stress_adjusted_replenishment_plan.csv
- buffer_adjustment_summary.csv
- warehouse_buffer_summary.csv
- final_dataset_validation.csv
- final_quality_checks.csv
- export_manifest.csv

### Preserved Model Assets

Directory: `models/week9_forecasting/`

- gradient_boosting_forecast.joblib
- forecast_history.csv
- model_metadata.json
- requirements.txt

### Sprint Documentation

`docs/sprint_logs/week_09.md`

## 8. Tools and Technologies

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- JSON
- Git
- GitHub

## 9. Sprint Conclusion

Week 9 successfully established an integrated predictive analytics framework connecting historical demand analysis, machine learning forecasting, warehouse demand allocation, inventory protection, and scenario-based replenishment planning.

The developed framework provides transparent decision-support estimates while explicitly recognizing modelling uncertainty, data quality constraints, and operational limitations.

The completion of Week 9 also concludes Phase 3 of the project, covering supplier analytics, customer segmentation, and predictive analytics.

## 10. Next Sprint — Week 10

**Phase 4 — Business Intelligence, Strategy and Final Delivery**

The next sprint will focus on:

- Integrated Power BI dashboard development.
- Business KPI framework design.
- Analytical data modelling and relationships.
- DAX measures and calculations.
- Interactive business visualizations.
- Integration of product, inventory, warehouse, supplier, customer, and predictive analytics findings.

**Week 9 Status: Completed**