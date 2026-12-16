# Week 11 Sprint Log — Anomaly Detection, Risk Analytics and Strategic Recommendations

## 1. Sprint Objective

The objective of Week 11 was to identify unusual business patterns, assess operational risks, evaluate predictive vulnerabilities, develop strategic management recommendations and integrate the analytical findings into the existing Power BI dashboard.

## 2. Tasks Completed

### Sales Anomaly Detection
- Validated sales transactions using business rules and statistical methods.
- Applied rolling Z-score analysis to identify unusual monthly product demand patterns.
- Implemented Isolation Forest for sales order anomaly detection.
- Conducted contamination sensitivity analysis.
- Evaluated anomaly distribution across warehouses.

### Inventory and Stock Movement Analysis
- Identified inventory threshold inconsistencies.
- Conducted stock movement quantity and temporal anomaly detection.
- Reconciled inventory balances against stock ledger records.
- Identified inventory stagnation and strategic inventory review priorities.
- Developed warehouse-level inventory risk summaries.

### Warehouse Risk Analysis
- Reconciled historical warehouse performance metrics.
- Standardized revenue and warehouse throughput calculations.
- Evaluated warehouse efficiency using relative performance benchmarks.
- Identified operational improvement priorities.

### Supplier and Procurement Risk Analysis
- Validated procurement transactions and supplier delivery performance.
- Identified unusual procurement values and temporal procurement patterns.
- Assessed supplier reliability and delivery risks.
- Developed consolidated supplier risk profiles.

### Customer Behavioral Analysis
- Reconciled historical customer RFM metrics.
- Applied IQR and Isolation Forest anomaly detection.
- Identified unusual purchasing behavior and customer retention priorities.
- Developed consolidated customer review recommendations.

### Consolidated Risk Assessment
- Integrated historical analytical findings and predictive risk indicators.
- Developed a consolidated register containing 24 risk indicators across six business areas.
- Classified indicators into Critical, High, Medium and Monitoring priorities.
- Evaluated forecast uncertainty and hypothetical inventory stress scenarios.

### Strategic Business Recommendations
- Developed 16 strategic recommendations across 16 risk themes.
- Assigned responsible business departments.
- Defined proposed implementation timelines, dependencies and monitoring KPIs.
- Prepared executive-level recommendations and priority actions.

### Power BI Development
- Imported and configured the consolidated RiskDashboard dataset.
- Developed 12 additional DAX measures, increasing the total to 77.
- Created the eighth dashboard page: Risk & Anomaly Analytics.
- Configured KPI cards, slicers, analytical charts, risk heatmap and strategic recommendation table.
- Implemented conditional formatting, visual interactions, navigation and reset functionality.
- Conducted preliminary numerical and functional validation.

## 3. Key Analytical Findings

| Analytical Indicator | Result |
|---|---:|
| Sales order anomalies | 181 |
| Monthly product demand anomalies | 27 |
| Inventory combinations requiring data verification | 180 |
| Temporal stock movement anomalies | 9 |
| Inventory stagnation cases | 15 |
| Strategic stagnation cases | 11 |
| Warehouses requiring efficiency review | 1 |
| Procurement value anomalies | 503 |
| Temporal procurement anomalies | 4 |
| Customers with behavioral anomalies | 39 |
| Unique customers requiring review | 174 |
| Products requiring forecast review | 16 |
| Combined stress scenario vulnerabilities | 42 |
| Proposed additional buffer units | 234 |

## 4. Consolidated Risk Assessment

| Priority | Number of Indicators |
|---|---:|
| Critical | 1 |
| High | 6 |
| Medium | 14 |
| Monitoring | 3 |
| Total | 24 |

A total of 21 indicators require management review, including seven Critical and High priority indicators.

Inventory data integrity remains the most important management priority. Stock quantities, measurement units and inventory thresholds should be verified before physical inventory adjustments are implemented.

## 5. Validation and Quality Assurance

- Validated 22 input datasets.
- Completed analytical reconciliation and export integrity checks.
- Prepared 72 Power BI benchmark records covering 62 existing measure names.
- Validated the dashboard-ready risk dataset.
- Conducted preliminary validation of the 12 new risk-specific DAX measures.
- Tested the Risk & Anomaly Analytics page, slicers, navigation and reset functionality.
- Exported 123 required CSV deliverables.

The comprehensive audit of all 77 DAX measures, visual aggregations, filter contexts and drill-through functionality remains pending and has been deferred until after the Week 11 submission.

## 6. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Microsoft Power BI
- DAX
- Power Query
- GitHub

## 7. Deliverables

- Week 11 analytical notebook: `notebooks/11_anomaly_detection_risk_analytics.ipynb`
- Analytical datasets and validation reports: `data/week11_risk_analytics/`
- Updated eight-page Power BI dashboard: `dashboards/Heavy_Supplier_Inventory_Warehouse_Analytics.pbix`
- Consolidated risk register
- Strategic implementation plan
- Executive business recommendations
- Power BI reference benchmarks

## 8. Analytical Limitations

Statistical anomalies represent investigation candidates rather than confirmed operational failures. Predictive vulnerabilities are based on hypothetical stress scenarios rather than observed future stockouts.

Flagged records across different risk indicators must not be aggregated because their analytical populations differ and may overlap.

Strategic recommendations and implementation targets remain proposed. Actual business improvements have not yet been measured.

## 9. Next Sprint — Week 12

- Complete comprehensive Power BI and DAX validation.
- Finalize dashboard presentation and analytical consistency.
- Prepare the final project report.
- Develop the final project presentation.
- Complete repository documentation.
- Prepare the final internship project submission.

## 10. Sprint Status

Week 11 analytical development and dashboard implementation have been completed. Preliminary validation has been performed, with the comprehensive Power BI audit deferred to the final project refinement stage.