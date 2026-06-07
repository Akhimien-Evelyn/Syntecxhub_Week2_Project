# Syntecxhub_Week2_Project
Power BI dashboard performing RFM (Recency, Frequency, Monetary) Analysis on the AdventureWorks dataset. Segments 18k+ customers into 11 groups  with targeted marketing recommendations. Built with DAX, Power Query and Interactive Visuals.

# CUSTOMER SEGMENTATION USING RFM ANALYSIS
# Project Overview
This project performs a full **RFM (Recency, Frequency, Monetary) Analysis** on the AdventureWorks dataset to segment customers based on their purchasing behaviour. The goal is to help businesses understand who their best customers are, who is at risk of churning, and how to target each group with the right marketing strategy.
The final deliverable is a **4-page interactive Power BI dashboard** covering customer profiling, segmentation metrics, individual customer details, and segment descriptions with marketing recommendations.

# Business Problem
Not all customers are equal. A business that treats its Champions the same way it treats its Lost Customers wastes marketing budget and misses retention opportunities. This analysis answers:
- Who are our most valuable customers?
- Which customers are about to churn?
- Where are our customers located geographically?
- How should we market to each customer group?

# Dashboard Pages
# Page 1 — Customer Profile
 **High-level overview of the customer base**
- **$29.36M** Total Sales across all customers
- **18.48K** Total Customers
- Sales split by **Gender** (Female 49.54% | Male 50.46%) via donut chart
- - Sales split by **Marttal Status** (Single 48.27% | Married 51.73%) via donut chart
- **Sales by Age Band** — bar chart showing peak spending in the 45–54 and 55–64 age groups
- **Sales by Country** — world map visual showing customer concentration across the **United States, United Kingdom, France, Germany, Canada, and Australia**
- Slicers for **Year** and **Product** filtering
<img width="1329" height="752" alt="RFM 1" src="https://github.com/user-attachments/assets/27294a7c-09ea-4f25-9f02-5d10aff39fb6" />

  # Page 2 — Customer Segmentation
**Core RFM segmentation metrics and comparisons**

| KPI Card | Value |
|:-----------|--------:|
| Order Quantity | 60K |
| Avg. Recency Value | 6.71K |
| Avg. Monetary Value | 1.59K |
| Avg. Frequency Value | 1.50 |

**Visuals included:**
- **No. of Customers by Segment** — horizontal bar chart ranking all 11 segments
- **Sales by Segment** — Champions lead at $8.3M, followed by At Risk ($7.3M) and Loyal ($6.2M)
- **Recency Value by Segment** — lollipop chart showing which segments purchased most recently
- **Frequency Value by Segment** — Champions and At Risk customers order most frequently
- **Monetary Value by Segment** — Champions dominate at $8.3M total spend
- **Sales and No. of Customers by Segment** — combined treemap/matrix visual for cross-metric comparison
<img width="1335" height="744" alt="RFM 2" src="https://github.com/user-attachments/assets/77a790ed-c595-4a65-a6a8-b1e85f4813e7" />

# Page 3 — Customer Details
> *Drillthrough table for individual customer records*
A fully sortable table displaying:
`Customer Key | First Name | Last Name | Email Address | Marital Status | Age | Gender | City | Country | Sales`

- Top customers by sales value are visible at a glance
- Supports filtering from other pages via Power BI cross-filtering
- **Total Sales:** $29,358,677.22
<img width="1333" height="742" alt="RFM 3" src="https://github.com/user-attachments/assets/d4658b8a-dae7-421f-9d5b-7c7d8ddb1360" />

# Page 4 — Segment Description
> *Business context and marketing action guide*

Explains the **RFM framework** and defines each of the 11 segments with:
- A plain-language **description** of the customer behaviour
- A specific **marketing action** recommended for each group

| Segment | Description | Marketing Action |
|------------|-----------|----------------|
| Champions | Most loyal, highest value, frequent buyers | Loyalty programs, exclusive previews |
| At Risk | Declining frequency, potential churn | Incentives, loyalty rewards |
| Loyal | Consistent buyers | Personalized communication, rewards |
| Cannot Lose Them | High-value with recent inactivity | VIP treatment, personalized outreach |
| Promising | Occasional buyers with good potential | Special offers, loyalty invitations |
| Potential Loyalist | Growing interest and engagement | Nurture with personalized offers |
| New Customers | First-time buyers | Welcome emails, repeat purchase incentives |
| Need Attention | Decent engagement, early decline signs | Personalized recommendations |
| About To Sleep | Declining engagement, previously active | Re-engagement campaigns, discounts |
| Hibernating Customers | Once active, now long inactive | Targeted reactivation campaigns |
| Lost Customers | Completely disengaged | Win-back campaigns or exit surveys |
<img width="1319" height="733" alt="RFM 4" src="https://github.com/user-attachments/assets/5952a6ad-14ff-4433-bdcf-bce6b33389bb" />

# Dataset

| Detail | Info |
|----------|---------------------|
| Source | AdventureWorks Data Warehouse (AdventureWorksDW) |
| Tables Used | FactInternetSales, DimCustomer, DimGeography, DimProduct, DimDate, DimSalesTerritory |
| Total Records | 60,398 sales transactions |
| Customers | 18,484 unique customers |
| Date Range | July 2005 – July 2008 |
| Snapshot Date | August 1, 2008 |

# RFM Methodology

RFM scores each customer on three dimensions using **quintile scoring (1–5)**:

| Dimension | Definition | Scoring Logic |
|--------------|---------------|----------------|
| **Recency (R)** | Days since last purchase | Lower days = Higher score (5 = most recent) |
| **Frequency (F)** | Number of unique orders | Higher orders = Higher score |
| **Monetary (M)** | Total spend | Higher spend = Higher score |

Each customer receives a **3-digit RFM code** (e.g., 555 = Champion, 111 = Lost Customer). These codes are mapped to **11 named segments** using a standardised RFM lookup table.

**Example:**
- Customer with R=5, F=5, M=4 → RFM Code: 554 → **Champion**
- Customer with R=1, F=2, M=5 → RFM Code: 125 → **At Risk**

## Tools & Skills Used

| Tool | Purpose |
|------------------|---------------------------|
| **Power BI Desktop** | Dashboard design, DAX measures, interactive visuals |
| **Power Query (M)** | Data cleaning, transformation, table merging |
| **DAX** | KPI measures (Total Sales, Avg Recency, RFM scoring) |
| **Microsoft Excel** | Initial data exploration and RFM lookup table |
| **AdventureWorksDW** | Source dataset (multi-table relational schema) |

##  Key DAX Measures

```dax
-- Total Sales
Total Sales = SUM(FactInternetSales[SalesAmount])

-- Average Recency
Avg Recency = AVERAGE(RFM_Table[Recency])

-- Average Monetary Value
Avg Monetary = AVERAGE(RFM_Table[Monetary])

-- Average Frequency
Avg Frequency = AVERAGE(RFM_Table[Frequency])

-- Total Customers
Total Customers = DISTINCTCOUNT(FactInternetSales[CustomerKey])

## 💡 Key Insights

1. **Champions generate the most revenue** ($8.3M) despite not being the largest segment — proving that quality of customer matters more than quantity.

2. **At Risk customers** represent a critical business threat — 1.8K customers with $7.3M in historical spend are showing signs of churn. Immediate retention campaigns are recommended.

3. **New Customers and Potential Loyalists** make up a large portion of the base but contribute low monetary value — this is a nurturing opportunity.

4. **France leads** in top individual customer spend, with several customers billing over $13,000 each.

5. **Gender split is nearly even** (49.54% Female vs 50.46% Male), meaning gender-neutral marketing campaigns are appropriate at a broad level.

6. **Age band 45–54** is the highest spending group at $11.5M — a key demographic to protect and retain.

*This project was completed as part of a structured Data Analytics program. Dataset used is the publicly available Microsoft AdventureWorks sample database.*
