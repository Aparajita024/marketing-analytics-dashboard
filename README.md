# Marketing Campaign & Customer Segmentation Analysis

A two-page interactive Power BI dashboard analyzing **2,240 customers**, exploring customer spending patterns, customer segments, and responses to six marketing campaigns.

The project combines customer segmentation with campaign performance analysis to identify high-value customer groups and evaluate marketing effectiveness.

## Dashboard Pages

### 1. Customer Segmentation
- Customer distribution by segment, age, education, income group, and marital status.
- Analysis of customer spending patterns and purchase frequency.
- Interactive high-value spending threshold.
- Customer classification into high-value, regular, and low-value segments.

### 2. Campaign Analysis
- Campaign-wise customer conversions and conversion rates.
- Marketing campaign cost and revenue analysis.
- Return on Investment (ROI) comparison.
- Cost Per Acquisition (CPA) analysis.
- Performance comparison across all six campaigns.

## Data Model & DAX

Implemented calculated columns and measures for customer segmentation and campaign evaluation.

**Calculated columns:**
- Customer age and age group.
- Total customer spending.
- Purchase frequency.
- Income group.
- Customer segment.

**Customer segmentation criteria:**

| Segment | Total Spending |
|---|---:|
| High-Value | ≥ 1,500 |
| Regular | 500–1,499 |
| Low-Value | Below 500 |

**DAX functions used:**
- `SWITCH()` – Customer classification and conditional calculations.
- `SUMX()` – Iterative campaign calculations.
- `SELECTEDVALUE()` – Dynamic threshold and selection-based analysis.

## Key Findings

### Customer Response Analysis

| Customer Segment | Last Campaign Response Rate |
|---|---:|
| High-Value | 41.9% |
| Regular | 14.6% |
| Low-Value | 9.8% |

### Campaign Performance

| Metric | Result |
|---|---:|
| Best Campaign Conversion Rate (Last Campaign) | 14.9% |
| Weakest Campaign Conversion Rate (Campaign 2) | 1.3% |
| Overall ROI Across Six Campaigns | -72.7% |

### Business Insights

- High-value customers show substantially stronger responses to the last marketing campaign than regular and low-value customers.
- Campaign 2 records the weakest conversion rate, indicating scope for reviewing its targeting and effectiveness.
- The overall negative ROI suggests that campaign returns did not recover the estimated marketing costs under the project's assumptions.
- Customer segmentation can help businesses prioritize high-value customers and design more targeted marketing strategies.

## Assumptions & Limitations

- Each campaign is assumed to contact all customers.
- Cost per contact and revenue per conversion use fixed values provided in the dataset.
- ROI is indicative and depends on these assumptions; it should not be interpreted as actual financial profitability.
- Campaign response rates represent observed customer responses, not necessarily causal campaign impact.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **DAX** – Customer segmentation, calculated columns, and campaign performance measures.
- **Dataset** – Marketing Campaign dataset containing 2,240 customer records.

## How to Run

1. Clone or download this repository.
2. Locate the `.pbix` dashboard file.
3. Open it using Power BI Desktop.
4. Explore the dashboard pages, filters, and interactive spending threshold.

## Project Objective

To analyze customer behaviour, identify valuable customer segments, and evaluate marketing campaign performance using data visualization and business metrics. The project demonstrates how customer analytics can support data-driven marketing decisions and improve campaign targeting.