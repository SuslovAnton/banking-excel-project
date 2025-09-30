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

- **Pandas (Python):** full dates recovery
- **Power Query (Excel):** data transform and cleaning

## 2. Data Model

- **Power Pivot:** relational model
- **DAX:** essential calculations

## 3. Data Analysis & Dashboard

The **Bank Marketing Campaign Dashboard** provides both high-level KPIs and deep-dive insights into effectiveness.  

- **Campaign Evolution.** These headline KPIs give a quick snapshot of campaign performance.
- **Success Drivers.** Analysis of Top 3 factors associated with high COnversion Rate.
- **Client Insights.** Exploration of clients segments to identify groups most likely to subscribe.

## Business Recommendations

# 1. Data cleaning Pipeline

- **Pandas (Python):** full dates recovery
- **Power Query (Excel):** data transform and cleaning

## Pandas (Python): full dates recovery

It was discovered that entries in dataset are in order, it means knowing `day`, `month` and the fact campaign has started in 2008 (from the description) it's possible to extract **full dates**. What is **extremely helpful** in analysis.

As the result, dataset acquired **two new columns** (`ContactDate` and `Weekday`) and nothing else were touched, cleaned or transformed intentionally: to leave those tasks purely to **Power Query**. Even final dataset was exported as **.csv**.

[Notebook: `Pandas full dates extraction`](python/bank_marketing_clean.ipynb)

## Power Query (Excel): data transform and cleaning

- Data types were cleaned;
- `yes`, `no` categoric values were replaced with `1` and `0`;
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
    - `dim_indicator`

# 2. Data Model

- **Power Pivot:** relational model
- **DAX:** essential calculations

## Power Pivot: relational model

Built Data Model, where `fact_bank` as a **Fact Table**, and **Dimension** Tables have **Relationships**:
- `fact_bank`[job] --> `dim_job[job]`
- `fact_bank`[marital] --> `dim_marital[marital]`
- `fact_bank`[education] --> `dim_education[education]`
- `fact_bank`[contact] --> `dim_contact[contact]`
- `fact_bank`[poutcome] --> `dim_poutcome[poutcome]`

## DAX: essential measures

DAX Measures were added to simplify work with Pivot Tables. Essential measures:

- `Total_Customers`:
```m
Campaign_Reach = COUNTROWS(fact_bank)

Subscribed_Customers = CALCULATE(
    COUNTROWS(fact_bank), 
    fact_bank[y] = 1
)

Conversion_Rate = DIVIDE([Subscribed_Customers], [Campaign_Reach])
```

# 3. Data Analysis & Dashboard

- **Campaign Evolution.** 
- **Success Drivers.** 
- **Client Insights.**

## 3.1 Campaign Evolution.

Contains three components: **Essential KPI metrics**, **KPI Trends over campaign**, and **Previous Campaign Outcomes effect**.
**Essential KPI metrics:**
- `Campaign Reach` = `45,211` clients contacted.
- `Subscribed CLients` = `5,289` successful term deposits.
- `Conversion Rate` = `11.7%` campaign efficiency.
There's also placed the main **Slicer** to quickly filter the most of the **Dashboard** by years.

**KPI Trends over campaign.** Contains a chart that shows how campaign gradually evolved: while it started with an overwhelming speed, yet Conversion Rate was just 3.7%, showing wide audience reach with poor targeting. From year 2009 Conversion Rate was growing rapidly, keeping reach relatively low and demonstrating total change in efficiency.

**Previous Campaign Outcomes effect**. During Analysis it was discovered clear relation between previous marketing campaign outcomes (`unknown` relates to clients who didn't participate) and Conversion Rate in 2008-2010 campaign. As was expected clients with successful history tend to accept new offers better, and clients with `failure` history aren't that interested again.

In general, "Campaign Evolution" section of Dashboard looks like this:

![Campaign Evolution](/Dashboard/01_Campaign_Evolution.png)




