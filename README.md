# Bank Marketing Campaign Analysis (Excel + Power Query + Power Pivot + DAX)

# Overview

This project analyzes real-world bank marketing campaign data (UCI Bank Marketing dataset).
The goal was to transform raw client interaction logs into actionable insights, focusing on campaign effectiveness, customer behavior, and conversion rates.

Using Python (Pandas) for preprocessing, and Excel (Power Query, Power Pivot, DAX) for modeling and dashboarding, the project demonstrates an end-to-end analytics workflow — from raw data to business-ready insights.

Finally, analysis provides a comprehensive picture of **what worked, who responded, when success was highest, and how the bank should optimize its future marketing campaigns**.

# Executive Summary

Between **2008–2010**, the bank contacted **45,211 clients** and achieved **5,289 subscriptions** (conversion rate **11.7%**).  

The analysis reveals:  
- **Targeting improved over time** — while campaign reach dropped after 2008, conversion steadily increased, showing better focus.  
- **Call duration was the strongest success factor** — average calls with subscribed clients were more than double in length.  
- **Timing mattered** — March, September, and December had peak performance.  
- **Customer familiarity helped** — clients contacted before were up to **3× more likely** to subscribe.  
- **Certain groups outperformed** — students, retired clients, and those with tertiary education were significantly more responsive.  
- **Financial traits played a role** — higher balances and no outstanding loans correlated with success.  

# Key Questions

- How did campaign performance evolve across years?  
- Which factors most influenced customer subscription?  
- Who were the most responsive customer segments?  
- When (months/days) were campaigns most effective?  
- What financial traits differentiated subscribed clients?

# Tools and Technologies

- **Python (Pandas + Jupyter):** full date reconstruction, feature engineering.  
- **Excel Power Query:** data import, cleaning, type casting.  
- **Excel Power Pivot:** relational data modeling, dimensional analysis.  
- **Excel Pivot Tables:** extended use for multi-angle customer segmentation.  
- **DAX:** measures and KPIs.  
- **Excel Dashboarding:** professional visualization design.

# Roadmap

## 1. Data cleaning Pipeline

    1.1. Pandas (Python): full dates recovery
    1.2. Power Query (Excel): data transform and cleaning

## 2. Data Model

    2.1. Power Pivot: relational model
    2.2. DAX: essential calculations

## 3. Data Analysis & Dashboard

The **Bank Marketing Campaign Dashboard** was designed to provide both high-level KPIs and actionable insights for campaign optimization.  

### 3.1 KPI Section

- **Total Customers Contacted** – overall campaign reach.  
- **Total Subscriptions** – number of successful deposits.  
- **Conversion Rate (%)** – effectiveness of the campaign.  

These headline KPIs give a quick snapshot of campaign performance.

### 3.2 Channel Effectiveness

Analysis of how customers were contacted and the quality of those interactions:

- **Contact Method** (cellular vs telephone): success rates by channel.  
- **Previous Outcome** (unknown, success, failure): impact of prior campaigns.  
- **Campaign Intensity** (`campaign` variable): number of contacts per customer and how persistence influences results.  
- **Call Duration** (`duration` variable): relationship between length of last call and probability of subscription.
- **Timing Insights** (`ContactDate (Month)` attribute): overall conversion trend across months, showing seasonal or strategic timing effects.

### 3.3 Customer Insights

Exploration of customer segments to identify groups most likely to subscribe:

- **Job & Education Segments**: occupations and educational levels with higher response rates.  
- **Marital Status**: differences between single, married, and divorced customers.  
- **Financial Profile**: average yearly balance of customers, highlighting whether wealthier clients are more inclined to subscribe.  

## Business Recommendations

# 1. Data cleaning Pipeline

    1.1. Pandas (Python): full dates recovery
    1.2. Power Query (Excel): data transform and cleaning

## 1.1. Pandas (Python): full dates recovery

It was discovered that entries in dataset are in order, it means knowing `day`, `month` and the fact campaign has started in 2008 (from the description) it's possible to extract **full dates**. What is **extremely helpful** in analysis.

As the result, dataset acquired **two new columns** (`ContactDate` and `Weekday`) and nothing else were touched, cleaned or transformed intentionally: to leave those tasks purely to **Power Query**. Even final dataset was exported as **.csv**.

[Notebook: `Pandas full dates extraction`](python/bank_marketing_clean.ipynb)

## 1.2. Power Query (Excel): data transform and cleaning

- Data types were cleaned;
- "yes", "no" categoric values were replaced with '1' and '0';
- Added `ContactedBefore` column:

```m
if Value.Is([pdays], type number) and [pdays] <> -1 then 1 else 0
```

- Dimension relations were added to build Data Model: 
    - `dim_job`
    - `dim_marital` 
    - `dim_education` 
    - `dim_contact`
    - `dim_poutcome`

# 2. Data Model

    2.1. Power Pivot: relational model
    2.2. DAX: essential calculations

## 2.1. Power Pivot: relational model

Built Data Model, where `fact_bank` as a **Fact Table**, and **Dimension** Tables have **Relationships**:
- `fact_bank`[job] --> `dim_job[job]`
- `fact_bank`[marital] --> `dim_marital[marital]`
- `fact_bank`[education] --> `dim_education[education]`
- `fact_bank`[contact] --> `dim_contact[contact]`
- `fact_bank`[poutcome] --> `dim_poutcome[poutcome]`

## 2.2. DAX: essential measures

Three DAX Measures were added to simplify work with Pivot Tables:

- `Total_Customers`:
```m
Total_Customers = COUNTROWS(fact_bank)
```
- `Subscribed`:
```m
Subscribed = CALCULATE( COUNTROWS(fact_bank), fact_bank[y] = 1 )
```

- `Conversion_Rate`:
```m
Conversion_Rate = DIVIDE( [Subscribed], [Total_Customers] )
```

# 3. Data Analysis

    3.1. Conditions of the Campaign (contact method, time etc)
    3.2. Previous Experience with customers
    3.3. Customers Analysis
    3.4. Key Campaign Performance Metrics

# 4. Dashboard

    - 4.1 KPI
    - 4.2 Channel Effectiveness
    - 4.3 Customer Insights
    - 4.4 Timing Insights

## 4.1 KPI


