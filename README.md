# Telecommunication Customer Churn Analysis | Power BI

<p align="left">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-3979B9?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20Query-1686A8?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Analytics-8055B5?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Business%20Intelligence-D17A32?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Visualization-168D9B?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Customer%20Churn%20Analysis-555B66?style=for-the-badge&logoColor=white" />
</p>

## Project Dashboard

![Telecommunication Customer Churn Analysis | Power BI Dashboard](image/telecom-churn-dashboard.png)


## 1. Project Overview

This project focuses on analyzing customer churn for **Wavelink Telecom**, a Nigerian mobile network operator, using Microsoft Power BI.

The objective is to investigate subscriber churn patterns, identify the factors contributing to customer attrition, evaluate network and service quality, and uncover opportunities to improve customer retention.

The analysis covers **3,700 subscriber-quarter records across four quarters (January–December 2025)** and examines customer demographics, subscription plans, network types, customer tenure, spending patterns, service quality, and recharge channels.

An interactive Power BI dashboard was developed to provide management with a clear view of churn performance, highlight high-risk customer segments, and support data-driven retention strategies.

## 2. Business Problem

Wavelink Telecom is experiencing an increase in customer churn, particularly over the last two quarters of 2025.

With subscribers free to switch to competing mobile networks, customer retention has become a significant business concern.

The management team needs to understand:

- Why are subscribers leaving the network?
- Which customer segments have the highest churn rates?
- Is network quality contributing to subscriber dissatisfaction?
- Which tariff plans and recharge channels are associated with higher churn?
- Are newly acquired subscribers more likely to leave?
- What retention strategies can help reduce customer attrition?

The objective is to transform subscriber data into actionable business intelligence that helps management identify churn patterns, prioritize interventions, and improve customer loyalty.

## 3. Key Business Questions

The analysis was guided by the following business questions:

**A. Overall Churn Performance**
1. What is the total number of subscribers?
2. How many subscribers have churned?
3. What is the overall customer churn rate?
4. How has churn changed across the four quarters?
5. How does churn in the most recent two quarters compare with the previous two quarters?

**B. Network and Service Quality**
6. Which network type (2G, 3G, 4G, or 5G) has the highest churn rate?
7. How does call drop rate affect customer churn?
8. Do subscribers experiencing unresolved service issues have higher churn rates?
9. What is the relationship between customer complaints and subscriber attrition?

**C. Customer Lifecycle**
10. Which customer tenure group has the highest churn rate?
11. Are newly acquired subscribers more likely to churn than long-term subscribers?
12. How does customer spending relate to retention?

**D. Plan and Channel Performance**
13. Which tariff plan has the highest churn rate?
14. Which recharge channel is associated with the highest churn?
15. How does churn vary across tariff plans and recharge channels?

## 4. Tools and Technologies

- **Microsoft Power BI:** Dashboard development, data visualization, and business intelligence reporting.
- **Power Query:** Data import, transformation, cleaning, and preparation.
- **DAX (Data Analysis Expressions):** KPI calculations, churn rate measures, and analytical metrics.
- **Microsoft Excel:** Source dataset and initial data inspection.

## 5. Dataset Description

The dataset contains 3,700 subscriber-quarter records and 21 columns.

The dataset includes:

| Category | Key Fields |
|---|---|
| Customer Information | Subscriber ID, Age, Gender, State, Region |
| Subscription Details | Plan Type, Tariff Plan, Network Type, Device Type |
| Customer Lifecycle | Tenure Months, Signup Date, Quarter |
| Spending Behaviour | Monthly Spend, Data Purchased, Data Used, Voice Minutes |
| Network Quality | Call Drop Rate |
| Customer Experience | Customer Service Calls, Complaint Flag |
| Payment Behaviour | Recharge Channel |
| Churn Information | Churn Flag |

The `churn_flag` field identifies whether a subscriber churned during the corresponding quarter (1 = Churned, 0 = Not Churned).

## 6. Data Cleaning and Preparation

Data preparation was performed using Power Query in Power BI.

The major preparation steps included:

1. Imported the Excel dataset into Power BI.
2. Reviewed the dataset structure, column names, and data types.
3. Checked for missing and null values across the dataset.
4. Verified data consistency and ensured numerical fields were suitable for analysis.
5. Prepared the signup date field for date-based analysis and filtering.
6. Reviewed categorical fields, including network type, tariff plan, region, and recharge channel.
7. Prepared the churn flag for calculating churned and retained subscriber metrics.
8. Created analytical groupings for customer tenure and call drop performance to support segmentation.
9. Validated the prepared data before building the dashboard.

**Data quality observation:** The original dataset contained 3,700 records with no missing values across its 21 columns.

## 7. Key Performance Indicators (KPIs)

The dashboard tracks the following business metrics:

| KPI | Result |
|---|---:|
| Total Subscribers | 3,700 |
| Churned Subscribers | 456 |
| Overall Churn Rate | 12.32% |
| Recent Two-Quarter Churn Rate | 15.33% |
| Previous Two-Quarter Churn Rate | 8.97% |
| Average Monthly Spend | ₦3,911 |
| Average Call Drop Rate | 3.21% |

## 7. DAX Measures and Calculations

DAX (Data Analysis Expressions) was used to create calculated measures for tracking customer churn, measuring retention performance, and evaluating customer spending and network quality.

### 1. Churned Subscribers

Calculates the total number of subscribers who churned.

```dax
Churned Subscribers =
SUM(Subscribers[churn_flag])
```

### 2. Total Subscribers

Calculates the total number of subscriber records in the dataset.

```dax
Total Unique Subscribers =
DISTINCTCOUNT(Subscribers[Subscriber_id])
```

### 3. Churn Rate

Calculates the proportion of subscribers who churned relative to the total subscriber records.

```dax
Churn Rate =
DIVIDE(
    SUM(Subscribers[churn_flag]),
    [Total Subscribers]
)
```

### 4. Recent Two-Quarter Churn Rate

Calculates the churn rate for the most recent two quarters using the Period Group classification.

```dax
Churn Rate Recent =
CALCULATE(
    [Churn Rate],
    Subscribers[Period Group] = "Recent 2Q"
)
```

### 5. Previous Two-Quarter Churn Rate

Calculates the churn rate for the previous two quarters.

```dax
Churn Rate Previous =
CALCULATE(
    [Churn Rate],
    Subscribers[Period Group] = "Previous 2Q"
)
```

### 6. Average Monthly Spend

Calculates the average monthly spending per subscriber.

```dax
Avg Monthly Spend =
AVERAGE(Subscribers[monthly_spend_naira])
```

### 7. Average Call Drop Rate

Calculates the average call drop rate across subscriber records.

```dax
Avg Call Drop Rate =
AVERAGE(Subscribers[call_drop_rate_pct])
```

### DAX Application

These measures powered the dashboard's KPI cards and analytical visuals, enabling management to monitor:

- Overall subscriber churn performance.
- Churn trends across recent and previous quarters.
- Customer spending behaviour.
- Network service quality.
- Customer retention performance.

## 8. Key Findings and Business Insights

The analysis revealed several important patterns:

### 1. Customer Churn Is Increasing

Churn increased significantly in the last two quarters compared with the previous two quarters.

- T1: 9.18%
- T2: 8.78%
- T3: 14.84%
- T4: 15.80%

The churn rate increased from 8.97% in the previous two quarters to 15.33% in the most recent two quarters.

This represents a 6.36 percentage-point increase, indicating a growing customer retention problem.

### 2. Network Quality Is a Major Churn Indicator

Subscribers primarily using older network technologies experienced higher churn rates.

- 2G: 21.28%
- 3G: 15.30%
- 4G: 9.39%
- 5G: 9.37%

Subscribers on 2G networks recorded the highest churn rate, while 4G and 5G subscribers had considerably lower churn rates.

This highlights the importance of network availability, performance, and infrastructure investment in customer retention.

### 3. High Call Drop Rates Are Associated With Higher Churn

Subscribers with high call drop rates recorded a churn rate of 23.49%, compared with 9.20% among subscribers with normal call drop rates.

This suggests a strong relationship between poor call quality and subscriber attrition.

### 4. Customer Tenure Plays an Important Role

Churn was highest among newly acquired subscribers.

- Less than 6 months: 21.10%
- 6–24 months: 11.60%
- More than 24 months: 5.12%

The findings indicate that customers are significantly more vulnerable to churn during their first six months.

Retention efforts should therefore prioritize the early customer lifecycle.

### 5. Pay As You Go Subscribers Have the Highest Churn

Churn rates across tariff plans were:

- Pay As You Go: 16.27%
- Weekly Bundle: 12.36%
- Monthly Bundle: 10.90%
- Unlimited: 3.76%

Pay As You Go subscribers recorded the highest churn rate, while Unlimited subscribers had the lowest.

This suggests that subscription structure and perceived value may influence customer retention.

### 6. Recharge Channel Influences Churn Patterns

Churn rates by recharge channel:

- Agent: 16.74%
- App: 10.58%
- Bank Transfer: 9.84%
- USSD: 9.16%

Subscribers who primarily recharge through agents recorded the highest churn rate.

This creates an opportunity to investigate whether agent-related service experiences, accessibility, or transaction issues contribute to customer dissatisfaction.

### 7. Customer Service Issues Are Associated With Higher Churn

The dashboard shows the following churn rates by service issue status:

- Unresolved: 29.59%
- Complained: 25.73%
- No Complaint: 10.05%

Subscribers associated with unresolved service issues and complaints show considerably higher churn rates.

This emphasizes the importance of resolving customer complaints quickly and improving service recovery processes.

*Note: Service issue status is a dashboard-level analytical classification and should be interpreted according to its calculated-field definition.*

## 9. Business Recommendations

Based on the findings, the following actions are recommended:

**1. Prioritize Network Infrastructure Improvements**

Invest in improving network coverage and call quality, particularly for subscribers relying on 2G and 3G networks. Investigate areas with persistent call drops and prioritize network optimization.

**2. Develop an Early Customer Retention Programme**

Introduce a structured onboarding and engagement programme for subscribers within their first six months.

This could include welcome offers, onboarding communication, data bonuses, and proactive customer support.

**3. Review the Pay As You Go Tariff Structure**

Investigate why Pay As You Go subscribers experience higher churn. Consider more flexible bundles, loyalty incentives, and personalized offers to improve perceived value.

**4. Improve Customer Complaint Resolution**

Introduce a more effective complaint management process, with clear escalation procedures and timely resolution of unresolved service issues.

**5. Investigate Agent Recharge Experiences**

Review agent-assisted recharge transactions and customer experiences to determine whether service inconsistencies, transaction failures, or other issues contribute to higher churn.

**6. Strengthen Customer Retention Strategies**

Use customer tenure, network type, tariff plan, and service experience to identify high-risk subscriber segments and develop targeted retention campaigns.

**7. Monitor Churn Performance Regularly**

Establish periodic churn monitoring through Power BI dashboards to identify emerging trends and evaluate whether retention initiatives are improving customer outcomes.

## 10. Dashboard Overview

The Power BI dashboard is organized into key analytical sections:

**A. Executive Overview**
- Total Subscribers
- Churned Subscribers
- Recent Churn Rate
- Previous Churn Rate
- Quarterly Churn Trend

**B. Network and Service Quality**
- Churn Rate by Network Type
- Churn Rate by Service Issue Status
- Churn Rate by Call Drop Flag

**C. Customer Lifecycle**
- Average Monthly Spend
- Average Call Drop Rate
- Overall Churn Rate
- Churn Rate by Tenure Group

**D. Plan and Channel Economics**
- Churn Rate by Tariff Plan
- Churn Rate by Recharge Channel
- Tariff Plan and Recharge Channel comparison

**Interactive Filters**
- Signup Date
- Tariff Plan
- Network Type
- Region
- Tenure Group

The dashboard enables users to interactively filter and explore subscriber churn across different customer segments.

## 11. Additional Analytical Insights

Beyond identifying which customer groups have the highest churn, the project highlights several opportunities for deeper investigation:

- **Customer Lifetime Value:** Investigate the revenue implications of losing long-term subscribers compared with newly acquired customers.
- **Network Investment Prioritization:** Combine churn rates with subscriber volumes to identify network segments where improvements could have the greatest retention impact.
- **Customer Segmentation:** Develop risk profiles using tenure, network type, tariff plan, complaints, and call drop rates.
- **Revenue Protection:** Estimate potential monthly revenue losses associated with churned subscribers.
- **Retention Campaign Measurement:** Track churn before and after targeted retention interventions to evaluate their effectiveness.

These opportunities can help management move from reporting historical churn to developing a proactive customer retention strategy.

## 12. Conclusion

This project demonstrates how Power BI can transform raw telecommunications data into meaningful business insights.

The analysis identified a significant increase in subscriber churn during the second half of 2025, with particularly high churn among 2G subscribers, customers experiencing high call drop rates, newly acquired subscribers, and Pay As You Go users.

The findings suggest that network quality, customer experience, subscription structure, and early customer engagement should be key priorities in Wavelink Telecom's retention strategy.

Ultimately, the project demonstrates the importance of using data analytics not just to understand what is happening in a business, but also to identify why it may be happening and recommend actions that can improve business performance.

## 14. Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- DAX
- KPI Development
- Data Visualization
- Interactive Dashboard Development
- Customer Churn Analysis
- Customer Segmentation
- Trend Analysis
- Business Intelligence
- Data Storytelling
- Analytical Thinking
- Business Recommendations

---

**Project Type:** Business Intelligence / Customer Churn Analysis  
**Industry:** Telecommunications  
**Dataset:** Wavelink Telecom Subscriber Churn Dataset  
**Records Analyzed:** 3,700  
**Reporting Period:** January – December 2025  
**Primary Tool:** Microsoft Power BI

**Author:** Ruth Yakubu
