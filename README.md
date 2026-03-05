# Sales-Pipeline-Analysis
## Project Overview

This project presents an Enterprise Sales Pipeline Analytics Dashboard built in Power BI to provide executives and sales leaders with clear visibility into pipeline health, revenue performance, and deal engagement patterns.

The objective of this analysis is to transform complex sales pipeline data into actionable revenue intelligence, enabling organizations to understand where revenue is predictable, where it is at risk, and where strategic intervention is needed.

The dashboard analyzes pipeline value, engagement activities, deal progression, regional performance, and revenue outcomes to help sales leaders make informed decisions on forecasting, resource allocation, and pipeline management.

## Business Problem

- Sales organizations often struggle with:

- Inaccurate revenue forecasts

- Deals stagnating in the pipeline

- Over-reliance on a few large deals

- Lack of visibility into engagement effectiveness

- Poor pipeline hygiene and deal qualification

Without a centralized analytical view, it becomes difficult for leadership to determine which deals are progressing, which are at risk, and which sales representatives are managing healthy pipelines.

This project solves that problem by providing a comprehensive pipeline intelligence dashboard that combines sales performance metrics with engagement insights.

## Dataset Overview

The dataset represents a B2B enterprise sales pipeline, containing deal information, engagement activity, company attributes, and sales performance metrics.

### Key Data Areas

- Deals Data

- Deal Value

- Stage

- Status (Open, Won, Lost)

- Deal Probability

- Sales Representative

- Industry

- Region

- Product Category

### Engagement Data

- Calls

- Meetings

- Total activities

- Last Activity Date

## Dashboard Structure

The dashboard consists of three main analytical views designed for different levels of decision-making.

### 1. Executive Revenue Confidence Overview

This page provides leadership with a high-level view of pipeline strength and revenue predictability.

#### Key KPIs

- Total Pipeline Value – Total value of all open deals

- Weighted Pipeline – Probability-adjusted pipeline value

- Revenue at Risk – Pipeline value with low win probability

- Open Deals by Stage

- Stage Pipeline Value Distribution

- Win Probability vs Stage Win Rate

##### Purpose

Helps executives understand:

- How reliable revenue forecasts are

- Which stages contain the most revenue

- Where deals are most likely to drop off

- Where pipeline risk is concentrated
<img width="927" height="557" alt="Screenshot (120)" src="https://github.com/user-attachments/assets/c37f841d-1731-4bd4-814c-4dc5105923ae" />


### 2. Revenue & Deal Performance Analysis

This section focuses on revenue generation and market performance.

#### Key KPIs

- Actual Revenue

- Forecast Revenue

- Deal Volume

- Revenue by Industry

- Revenue by Region

- Revenue by Product Category

- Deal Status Distribution

 ##### Purpose

Provides insights into:

- Which industries generate the most revenue

- Regional sales performance

- Product category performance

- Conversion from pipeline to revenue
<img width="921" height="554" alt="Screenshot (119)" src="https://github.com/user-attachments/assets/177a2bf6-e180-4b6d-81d1-a07e379875af" />



### 3. Sales Engagement & Deal Health

This page analyzes sales activity and engagement effectiveness.

#### Key Metrics

- Total Activities

- Total Engagement

- Total Calls

- Pipeline Inactivity Buckets

- Deal Volume vs Revenue by Sales Rep

- Engagement by Activity Type

##### Purpose

Helps identify:

- Which engagement types drive deals forward

- Sales reps managing the most effective pipelines

- Deals that are stagnating due to inactivity
<img width="929" height="557" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/090a58eb-120f-4492-9e2b-5cafd8c8340e" />

## Key Insights
### 1. Pipeline Concentration in Early Stages

 A significant portion of pipeline value is concentrated in the Lead In and Qualified stages, indicating a large pipeline but lower revenue certainty.

This suggests that many deals have not yet reached late-stage negotiation or closing.

### 2. Revenue Dominated by a Few Regions

The analysis shows that Europe contributes the largest share of revenue, followed by North America and Asia-Pacific.

This indicates potential market expansion opportunities in underperforming regions.

### 3. Technology and Financial Services Drive Most Revenue

The Technology and Financial Services industries generate the highest revenue, suggesting strong product-market fit in these sectors.

These industries should remain a strategic focus for sales teams.

### 4. Engagement Activity is Highly Email Driven

Email represents the largest share of engagement activity, while demos and workshops represent smaller portions.

However, higher-value deals tend to involve meetings and demos, indicating that deeper engagement is required to close deals.

### 5. Sales Rep Performance Varies Significantly

The sales rep scatter analysis reveals that some representatives generate higher revenue with fewer deals, indicating stronger deal qualification and higher-value opportunities.

Others manage higher deal volume but lower revenue impact.

### 6. Pipeline Inactivity Signals Revenue Risk

Deals with 60+ days of inactivity represent the largest share of stagnant pipeline value, highlighting the need for stronger pipeline management and follow-up processes.

## Business Recommendations
### 1. Improve Deal Qualification Framework

Many deals remain in early stages with low probability of closing.

Implement stricter qualification frameworks such as MEDDICC or BANT to improve pipeline quality.

### 2. Strengthen Pipeline Governance

Introduce rules such as:

- Automatic deal review after 30 days of inactivity

- Mandatory stage exit criteria

- Pipeline cleanup cycles

This will improve forecast reliability.

### 3. Focus Sales Efforts on High-Value Industries

- Technology and Financial Services show the strongest revenue potential.

- Sales leadership should prioritize these industries through targeted marketing campaigns and dedicated account teams.

### 4. Encourage High-Impact Engagement

- Deals involving demos, meetings, and workshops tend to progress further.

- Sales reps should prioritize deeper engagement rather than relying heavily on email communication.

### 5. Expand in Underperforming Regions

- Regions such as Latin America and Asia-Pacific show lower revenue contribution.

- These markets represent potential growth opportunities through localized sales strategies.

### 6. Monitor Sales Rep Pipeline Health

Use rep-level dashboards to track:

- Win rate

- Average deal size

- Deal inactivity

- Stage progression

- This ensures consistent sales performance across the team.

## Tools & Technologies

### Power BI

- Data modeling

- DAX calculations

- Interactive dashboard design

### DAX Functions Used

- CALCULATE

- FILTER

- SUMX

- AVERAGEX

- SAMEPERIODLASTYEAR

- DIVIDE

- COUNTROWS

## Project Impact

This dashboard enables sales leaders to:

- Identify pipeline risk early

- Improve revenue forecasting accuracy

- Optimize sales engagement strategies

- Focus resources on high-value opportunities

By transforming raw sales data into actionable insights, the project supports data-driven sales decision-making and sustainable revenue growth.
