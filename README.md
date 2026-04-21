# 🚀 Meta Ads Performance Dashboard (Power BI)

## 📊 Project Overview
This project presents an interactive **Meta Ads Performance Dashboard** built using Power BI to analyze and optimize marketing campaigns across Facebook and Instagram.

The dashboard transforms raw campaign data into actionable insights for data-driven decision-making.

---

## Dataset

Ads_Events : what type ads along with TIME and DATE 

Ads : On which platform, what type ad it is, Genders their intrest

Campaigns: what type of campaign their budget and duration 

User : what type users based on their age, location, countries

## 🎯 Key Features

- 📈 KPI Tracking:
  - Impressions
  - Clicks
  - Purchases
  - Engagements

- 📊 Performance Metrics:
  - CTR (Click Through Rate)
  - Conversion Rate
  - Purchase Rate

- 💰 Budget Insights:
  - Total Budget
  - Average Budget per Campaign
  - Top Campaigns by Budget

- 👥 Audience Analysis:
  - Gender-wise impressions
  - Age-wise distribution

- 🌍 Geo Analysis:
  - Country-wise campaign performance

- 📅 Trend Analysis:
  - Weekly impressions trend
  - Monthly performance insights

- 🎛️ Dynamic Filters:
  - Campaign Name
  - Ad Type
  - Metrics selection

## 📐 DAX Formulas

Impression = COUNTROWS(FILTER(ad_events,ad_events[event_type] ="Impression"))

Clicks = COUNTROWS(FILTER(ad_events,ad_events[event_type] ="Clicks"))

Engagement = COUNTROWS(FILTER(ad_events,ad_events[event_type] ="Engagement"))

Purchase = COUNTROWS(FILTER(ad_events,ad_events[event_type] ="Purchase"))

Total Campaigns = count of campaign name

CTR (Click Through Rate) = DIVIDE([Clicks],[Impression],0)

Conversion Rate = DIVIDE([Purchases],[Clicks],0)

Purchase Rate = DIVIDE([Purchases],[Impression],0)

Total Budget = SUM(campaigns[total_budget])

Avg. Budget per Campaign = AVERAGE(campaigns[total_budget])


## 🛠️ Tools & Technologies

- Power BI
- DAX (Data Analysis Expressions)
- Power Query (Data Cleaning & Transformation)
- Data Visualization
- Business Analytics

---

## 💡 Business Insights

This dashboard helps:
- Identify high-performing campaigns
- Optimize ad spend
- Understand audience behavior
- Improve conversion strategies

---

## 📂 Project Files

- `Meta_Ads_Dashboard.pbix` → Power BI Dashboard
  
## 🚀 How to Use

1. Download the `Meta_Ads_Dashboard.pbix` file
2. Open in Power BI Desktop
3. Explore interactive dashboard

---

## 📌 Author

**Aruna**  
Aspiring Data Analyst | Power BI | SQL | Data Visualization  

---
