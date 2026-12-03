# RFM Customer Segmentation & Revenue Analysis

## Project Overview

Customer segmentation helps businesses understand customer purchasing behavior and develop targeted marketing strategies.

In this project, I performed RFM (Recency, Frequency, Monetary) analysis using the UCI Online Retail II dataset to identify customer segments based on their purchasing activity and spending patterns.

Using Python for data cleaning and customer-level aggregation, I developed a rule-based segmentation model and visualized the results in an interactive Tableau dashboard.

The analysis aims to help businesses:
- Identify high-value customers and loyal customers.
- Recognize customers at risk of becoming inactive.
- Identify potential customers for upselling and cross-selling.
- Understand revenue contribution across customer segments.
- Develop targeted customer retention and reactivation strategies.

## Tools & Technologies

- **Python:** Data cleaning, preprocessing and analysis
- **Pandas:** Data manipulation and customer-level aggregation
- **Jupyter Notebook:** Exploratory data analysis and RFM calculations
- **Tableau:** Interactive dashboard development and data visualization

## Dataset

**Source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains transactional records from a UK-based online retailer between December 2009 and December 2011. It includes invoice details, product information, quantities, transaction dates, unit prices, customer IDs and countries.

The dataset contains more than one million transaction records and is suitable for customer behavior and retail analytics.

## Project Workflow

### 1. Data Cleaning & Preprocessing

Performed data quality checks and prepared the transactional dataset for customer-level analysis.

Key steps:
- Inspected missing values and duplicate records.
- Removed records with missing Customer IDs.
- Excluded cancelled transactions identified by invoice numbers beginning with 'C'.
- Removed transactions with negative quantities.
- Removed records with negative unit prices.
- Prepared the cleaned transaction data for aggregation.

### 2. RFM Calculation

Aggregated transaction records by Customer ID to calculate three customer behavior metrics:

| Metric | Definition | Business Interpretation |
|---|---|---|
| Recency (R) | Time since the customer's latest purchase | How recently the customer purchased |
| Frequency (F) | Number of purchases | How often the customer purchases |
| Monetary (M) | Total customer spending | How much the customer spends |

Customers were assigned RFM scores from 1 to 5 based on project-defined scoring thresholds.

A higher Recency score represents more recent purchasing activity, while higher Frequency and Monetary scores represent more frequent purchases and higher spending.

### 3. Rule-Based Customer Segmentation

Applied custom Python business rules to classify customers into seven segments.

| Customer Segment | Segmentation Logic |
|---|---|
| Champions | High Recency, Frequency and Monetary scores (all ≥ 4) |
| Loyal Customers | Frequency score ≥ 4 |
| Big Spenders | Monetary score ≥ 4 |
| At Risk | Recency score ≤ 2 and Frequency score ≥ 3 |
| Churned | Recency, Frequency and Monetary scores all ≤ 2 |
| Potential Loyalists | Recency score ≥ 4 and Frequency score of 2 or 3 |
| Others | Customers who do not meet the preceding rules |

The classification follows the order of the Python conditions, so earlier matching rules take priority.

### 4. Tableau Dashboard Development

Exported the cleaned customer-level RFM dataset to CSV and used it as the data source for Tableau.

The dashboard includes:

**Customer & Revenue KPIs**
- Total customers
- Total sales
- Average recency
- Average frequency
- Average monetary value

**Customer Segmentation**
- Customer distribution across seven segments
- Revenue contribution by customer segment
- RFM score distribution

**Customer Behavior Analysis**
- Frequency versus monetary value
- Customer purchasing patterns
- Identification of high-value and at-risk customer groups

**Actionable Business Recommendations**
- Strengthen loyalty programs for Champions and Loyal Customers.
- Develop reactivation campaigns for At Risk and Churned customers.
- Use upselling and cross-selling strategies to grow Potential Loyalists and Big Spenders.

## Key Findings

Based on the dashboard results:

- **4,338 customers** were included in the customer-level analysis.
- **8.91M in reported sales** was represented in the dashboard.
- Champions accounted for 22.18% of customers.
- Loyal Customers represented 17.82% of customers.
- Churned customers accounted for 18.99% of customers.
- A relatively small group of high-value customers contributed disproportionately to total revenue.

These findings highlight the importance of customer retention and targeted marketing strategies rather than treating all customers equally.

## Project Deliverables

1. Cleaned transactional dataset.
2. Customer-level RFM analysis.
3. Rule-based customer segmentation using Python.
4. Interactive Tableau dashboard.
5. Business insights and customer retention recommendations.

## Repository Structure

The project contains the Jupyter Notebook used for data preparation and RFM analysis, the processed customer-level dataset, and the Tableau dashboard.

## Dataset Attribution

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository.

https://doi.org/10.24432/C5CG6D

Dataset license: Creative Commons Attribution 4.0 International (CC BY 4.0).
