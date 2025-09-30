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

- **Campaign Evolution** 
- **Success Drivers** 
- **Client Insights**

## Campaign Evolution.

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

## Success Drivers

**Top 3 success drivers** in campaign were:
- **Average Call Duration.** Longest calls strongly correlated with subscriptions: 537 vs 221 seconds! Even if this could be considered more as a sign of a successful call rather than it's driver, yet unsuccessful calls had average duration of 212-222 seconds over 3 years, would be safe to say that breaking out of this time should be a goal for caller to significantly raise chances.
- **Timing (Month)** – `March`, `September`, and `December` were peak months. Where Summer months demonstrated the weakest results. Data was analyzed by different filters: job, education, loans, age etc, and the picture is pretty much the same what confirms results.
- **Number of Previous Contacts.** To analyze this factor properly, range of values was binned logically and statistically (to provide secure and useful results). Repeat contacts significantly improved outcomes. As was stated earlier, clients who didn't participated in previous campaign (`0` previous calls) subscribed to a term credit (what was the campaign about) significantly less often: 2-3 times lower rate. Regarding others, more previous contacts guarantied higher chances for success: from 21% for 1 previous contact, all the way up to 29.3% for 6-10 contacts. Also, after 10 contacts we see noticeable decreasing in Conversation Rate: 29.3% to 18.4%, it's a drop.

And, the whole section of success drivers looks like this:

![Success Drivers](/Dashboard/02_Success_Drivers.png)

## Client Insights

Two groups of attributes were studied there: **Social-demographic attributes** (`job`, `age`, `education` and `marital`) and **Financial attributes** (`average yearly balance`, if client had `default credit`, `housing loan` or `personal loan` at time of call). 

The main outcome for **social-demographic** frame was a targeting directions for higher campaigns efficiency: `students` and `retired` were absolute champions by subscription rates, `services`, `housemaid`, `entrepreneur` and `blue-collar` otherwise were the least active groups.

`age` cemented groups by `job`, showing the strongest Conversion Rates for **young (18-25 years)** and **elder (60+ years)** clients. Range of values for `age` was 18-95 years, grouping by logical and statistical reasons was made by adding addition column in Power Query: `Age_Group`.

Study of the distribution clients by `education` showed correlation between higher education and higher Conversion Rates.

Among different marital statuses `single` clients were leading: **15%** against 12% for `divorced` and 10% for `married`.

In general, the main groups should be **students** and **retired** clients.

Analysis of **Financial** profiles showed clients who subscribed had higher `average early balance` than those who didn't: €1,804 vs €1,304 (almost 40% difference!). Yet the difference wasn't that much in 2010: just **4%**, statistically insignificant.

`default credit`, `housing loan`, `personal loan` - the less obligations client had - the higher chances they would subscribe for a term deposit. With the most difference is for `housing loan`: 16.70% (no loan) vs 7.70% (had a loan) Conversion Rates.

There's a whole **Client Insights** section from Dashboard:

![Client Insights](/Dashboard/03_Client_Insights.png)

# Business Recommendations

Based on the analysis, the following recommendations can help optimize future marketing campaigns:

1. **Focus on High-Value Segments**
   - Prioritize outreach to **students**, **retired clients**, and those with **tertiary education**, as these groups showed the highest responsiveness.
   - Age groups **18–25** and **60+** should be considered primary target audiences.

2. **Leverage Call Duration Insights**
   - Train agents to sustain meaningful conversations beyond the 3–4 minute threshold, as longer calls were strongly associated with higher subscription rates.
   - Introduce **call quality monitoring** to balance persistence with client satisfaction.

3. **Optimize Timing**
   - Concentrate campaigns in **March, September, and December**, which consistently delivered peak results.
   - Avoid low-performing summer months unless targeting specific niches.

4. **Utilize Customer History**
   - Clients with previous positive outcomes or multiple past contacts were up to **3× more likely** to subscribe.
   - Build **CRM-driven segmentation** to prioritize repeat outreach while reducing resources spent on non-responsive clients.

5. **Consider Financial Profile**
   - Clients with **higher balances** and **fewer loan obligations** demonstrated stronger willingness to subscribe.
   - Combine marketing campaigns with **financial profiling** to identify customers most likely to accept new deposit products.

6. **Improve Channel Strategy**
   - **Cellular contact** remained more effective than landline, suggesting future campaigns should focus on mobile-first communication.
   - "Unknown" contacts (2008) underperformed drastically; ensuring **cleaner, verified contact lists** will prevent wasted effort.

---

**In summary**: The bank should **narrow targeting** to responsive groups, **train and monitor call quality**, **time campaigns strategically**, and **integrate financial profiling** into customer segmentation. This approach balances efficiency with effectiveness, ensuring higher ROI for future marketing campaigns.

- [See full Dashboard in png](/Dashboard/Dashboard_full.png)
- [or Excel](/workbook/bank-marketing-project.xlsx)

