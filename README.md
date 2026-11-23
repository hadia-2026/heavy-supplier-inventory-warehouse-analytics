\# Heavy Supplier, Inventory \& Warehouse Analytics



\## Project Problem



Large warehouse and supply-chain operations generate significant amounts of data across suppliers, products, inventory, purchase orders, sales orders, customers, payments, and warehouse movements.



However, when these datasets are analysed separately, it becomes difficult to answer important business questions such as:



\- Which products are performing well and which are moving slowly?

\- Are inventory levels healthy or excessive?

\- Which warehouses are operating efficiently?

\- Which suppliers are reliable and which require closer monitoring?

\- Is the business too dependent on particular suppliers?

\- Which products or categories carry higher operational risk?

\- Which customers contribute the most value?

\- Can future demand, stockouts, and reorder requirements be predicted?

\- How can management monitor the most important operational KPIs in one place?



The project therefore addresses the problem of fragmented operational data by integrating multiple warehouse, inventory, supplier, sales, and customer datasets into one analytical framework.



\---



\## Project Goal



The goal of this project is to:



\*\*Build a unified analytics framework that uses historical warehouse and supplier data to analyse, predict, and optimise product movement, inventory levels, supplier performance, customer behaviour, and warehouse performance.\*\*



The project combines data cleaning, integration, exploratory analysis, KPI development, supplier and customer analytics, predictive modelling, and business intelligence to support better operational and strategic decision-making.



\---



\## Project Roadmap



This project follows the 12-week CadetX Data Science roadmap.



\### Phase 1 — Foundation \& Exploration

\- \*\*Week 1 — Data Understanding \& Profiling\*\* ✅

\- \*\*Week 2 — Data Cleaning \& Validation\*\* ✅

\- \*\*Week 3 — Data Integration \& Feature Engineering\*\* ✅



\### Phase 2 — Product, Inventory \& Warehouse Analytics

\- \*\*Week 4 — Product Performance Analysis\*\* ✅

\- \*\*Week 5 — Inventory Analytics\*\* ✅

\- \*\*Week 6 — Warehouse Analytics\*\* ✅



\### Phase 3 — Supplier, Customer \& Predictive Analytics

\- \*\*Week 7 — Supplier Reliability \& Risk\*\* ✅ \*\*Current Stage\*\*

\- \*\*Week 8 — Customer Analytics \& RFM Segmentation\*\* ⏳

\- \*\*Week 9 — Predictive Analytics: Demand Forecasting, Stockout \& Reorder Prediction\*\* ⏳



\### Phase 4 — BI, Strategy \& Final Delivery

\- \*\*Week 10 — BI Dashboard \& KPI Framework\*\* ⏳

\- \*\*Week 11 — Anomaly Detection \& Strategic Recommendations\*\* ⏳

\- \*\*Week 12 — Final Presentation, Documentation \& Project Delivery\*\* ⏳



\---



\## Current Progress



The project has currently completed \*\*Week 7 — Supplier Reliability \& Risk\*\*.



Weeks 1–6 established the data foundation and completed the core product, inventory, and warehouse analysis.



Week 7 extends the project into supplier performance, sourcing dependency, supplier criticality, lead-time analysis, and relative supplier-risk benchmarking.



\---



\## Week 7 — Supplier Reliability \& Risk



\### Work Completed



\- Rebuilt and validated supplier delivery-performance metrics.

\- Measured supplier procurement contribution.

\- Analysed overall supplier concentration.

\- Evaluated product-level supplier dependency.

\- Evaluated category-level supplier dependency.

\- Analysed supplier exposure to High-criticality products.

\- Compared stated supplier lead times with actual procurement lead times.

\- Evaluated supplier on-time delivery, late deliveries, cancellations, and average delay.

\- Compared supplier master reliability scores with observed operational performance.

\- Created a transparent quartile-based relative supplier-risk benchmark.

\- Identified supplier monitoring priorities and sourcing recommendations.



\### Key Findings



\- Procurement value is highly balanced across all 8 suppliers.

\- All 30 products are sourced from all 8 suppliers.

\- All 15 product categories are sourced from all 8 suppliers.

\- Product- and category-level supplier concentration is low.

\- Approximately 94% of each supplier's procurement value is associated with High-criticality products.

\- Supplier lead times closely align with observed procurement lead times.

\- Supplier operational performance is relatively similar across the supplier base.

\- Shanghai Distributor Supplies has the highest relative operational risk signal count.

\- Hangzhou OEM Supplies shows the next-highest relative risk signals.

\- The supplier master reliability score does not consistently align with observed delivery performance.

\- Current sourcing is already highly diversified, so aggressive supplier diversification is not required.



\### Week 7 Outputs



Week 7 analysis outputs are stored in:



`data/week7\_supplier\_analysis/`



Files include:



\- `supplier\_delivery\_performance.csv`

\- `supplier\_procurement\_contribution.csv`

\- `product\_supplier\_dependency.csv`

\- `category\_supplier\_dependency.csv`

\- `supplier\_criticality\_analysis.csv`

\- `supplier\_lead\_time\_performance.csv`

\- `supplier\_risk\_summary.csv`

\- `supplier\_monitoring.csv`



Notebook:



`notebooks/07\_supplier\_reliability\_risk.ipynb`



\---



\## Next Step



The project will continue with:



\*\*Week 8 — Customer Analytics \& RFM Segmentation\*\*

