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

The project has currently completed Week 8 — Customer Analytics & RFM Segmentation.

Week 8 focused on customer purchasing behaviour, value, segmentation, retention priorities, and customer strategy development.

Week 8 — Customer Analytics & RFM Segmentation

Key work completed:

Built a customer-level RFM analytical base using delivered sales orders.

Calculated Recency, Frequency, and Monetary metrics for all 500 customers.

Created quartile-based RFM scores.

Segmented customers into nine behavioural groups.

Analysed customer segment size, value, activity, and revenue contribution.

Profiled customer segments by customer type, industry, and region.

Measured customer revenue concentration.

Identified high-value at-risk customer groups.

Created segment-specific retention and engagement strategies.

Week 8 Key Findings

Champions are the strongest customer segment and contribute approximately 25.17% of total customer revenue.

At Risk High Value customers contribute approximately 19.30% of total revenue and represent the highest retention priority.

At Risk High Spend and At Risk Loyal customers also represent important re-engagement opportunities.

The main at-risk segments together account for approximately one-third of total customer revenue.

Customer revenue is broadly distributed across the customer base rather than concentrated in a small number of customers.

RFM behaviour provides a stronger basis for customer segmentation than demographic characteristics alone.

Week 8 Outputs

Week 8 analysis outputs are stored in:

data/week8_customer_analysis/

Files include:

customer_rfm_segments.csv

customer_segment_counts.csv

customer_segment_profile.csv

customer_segment_demographics.csv

customer_value_ranking.csv

customer_retention_priority.csv

customer_retention_summary.csv

customer_segment_strategy.csv

Notebook:

notebooks/08_customer_rfm_segmentation.ipynb

Next Step

The project will continue with:

Week 9 — Predictive Analytics: Demand Forecasting, Stockout & Reorder Prediction