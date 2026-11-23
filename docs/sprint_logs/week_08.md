# Week 8 — Customer Analytics & RFM Segmentation

## Objective
Analyse customer purchasing behaviour and value using RFM analysis to identify meaningful customer segments and support targeted retention, engagement, and customer-value strategies.

## Work Completed

### 1. Customer-Level RFM Base
Built a customer-level analytical dataset using delivered sales orders.

For each customer, the analysis calculated:
- Last order date
- First order date
- Purchase frequency
- Monetary value
- Average order value
- Recency in days

All 500 customers had at least one delivered order and were included in the RFM analysis.

### 2. RFM Scoring
Created quartile-based RFM scores for:
- Recency
- Frequency
- Monetary value

Higher scores represent stronger customer behaviour, with lower recency receiving a higher Recency score.

A combined RFM score was also created for customer comparison.

### 3. Customer Segmentation
Customers were classified into nine behavioural segments:

- Champions
- Loyal Customers
- High-Value Active
- Recent Customers
- At Risk High Value
- At Risk High Spend
- At Risk Loyal
- Regular Customers
- Low Engagement

Champions represented the strongest overall customer group.

### 4. Segment Performance Analysis
Analysed each segment using:
- Customer count
- Average recency
- Average frequency
- Average monetary value
- Average order value
- Average RFM score
- Revenue contribution

Champions contributed approximately 25.17% of total customer revenue.

At Risk High Value customers contributed approximately 19.30% of total revenue and were identified as the most important retention segment.

### 5. Customer Segment Profiling
Profiled RFM segments by:
- Customer type
- Industry segment
- Region

Some segment-level patterns were identified, but dominant demographic categories generally represented only moderate shares of each segment.

Therefore, behavioural RFM characteristics remain the primary basis for segmentation, while demographic characteristics are used as supporting context.

### 6. Customer Value Concentration
Analysed cumulative customer revenue contribution.

Approximately:
- 41.2% of customers generated the first 50% of total revenue.
- 72.8% of customers generated the first 80% of total revenue.

This indicates that customer revenue is relatively distributed and does not follow a strong 80/20 concentration pattern.

### 7. Retention Priority Analysis
Identified three important at-risk groups:

- At Risk High Value
- At Risk High Spend
- At Risk Loyal

Together, these segments represent approximately one-third of total customer revenue.

At Risk High Value customers were identified as the highest retention priority because they combine strong historical frequency and monetary value with weaker recent activity.

### 8. Customer Strategy Development
Created recommended customer strategies for each RFM segment.

Strategies included:
- Retention and premium service for Champions
- Loyalty strengthening for Loyal Customers
- Increased engagement for High-Value Active customers
- Repeat-purchase development for Recent Customers
- Immediate re-engagement for At Risk High Value customers
- Win-back campaigns for At Risk High Spend customers
- Reactivation for At Risk Loyal customers
- Targeted offers for Regular Customers
- Low-cost engagement for Low Engagement customers

## Key Findings
- All 500 customers were included in the RFM analysis.
- Customer purchasing behaviour shows meaningful variation across recency, frequency, and monetary value.
- Champions are the strongest segment and contribute approximately 25.17% of revenue.
- At Risk High Value customers represent the most important retention opportunity.
- The three main at-risk segments together account for roughly one-third of total revenue.
- Customer revenue is broadly distributed across the customer base rather than heavily concentrated.
- Demographic characteristics provide useful context but do not strongly define customer behaviour.
- RFM segmentation provides a practical basis for targeted customer-management strategies.

## Outputs Created
- `customer_rfm_segments.csv`
- `customer_segment_counts.csv`
- `customer_segment_profile.csv`
- `customer_segment_demographics.csv`
- `customer_value_ranking.csv`
- `customer_retention_priority.csv`
- `customer_retention_summary.csv`
- `customer_segment_strategy.csv`

## Week 8 Status
Completed.