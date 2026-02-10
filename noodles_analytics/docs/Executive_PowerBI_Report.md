# Power BI Executive Dashboard – Final Report Documentation

## 1. Project Overview
This project delivers an **Executive-level Power BI Dashboard** for analyzing social media engagement across crypto tokens and platforms (Twitter, Reddit).

The dashboard is designed for:
- Executives & stakeholders
- Quick decision-making
- High-level and drill-down analysis

The solution uses **pre-aggregated database views** for performance and scalability.

---

## 2. Tools & Technologies
- Power BI Desktop
- MySQL Data Warehouse
- SQL (Views, Aggregations)
- DAX (Measures & Time Intelligence)

---

## 3. Data Model
### Tables Used
Dimension Tables:
- DimDate
- DimCurrency
- DimPlatform

Fact / Reporting Views:
- vw_ExecutiveDashboard
- vw_TimeSeries
- vw_SocialAnalytics

Relationships:
- DimCurrency → vw_ExecutiveDashboard (1:*)
- DimCurrency → vw_SocialAnalytics (1:*)
- DimPlatform → vw_SocialAnalytics (1:*)
- DimDate → vw_TimeSeries (1:*)

DimDate is marked as the Date Table.

---

## 4. Report Pages

### Page 1 – Executive Overview
Purpose: High-level market snapshot.

Key Visuals:
- KPI Cards: Total Engagements, Avg Engagement Score, Active Tokens
- Line Chart: Engagement trend over time
- Table: Top tokens by engagement (Top N dynamic)
- Donut Chart: Platform engagement share
- Column Chart: Engagement quality by platform

---

### Page 2 – Platform Performance Analysis
Purpose: Compare social media platforms.

Key Visuals:
- Line Chart: Platform engagement trend
- Table: Platform metrics (likes, retweets, score)

---

### Page 3 – Token Drill-through
Purpose: Deep dive into individual tokens.

Key Visuals:
- Line Chart: Token engagement over time
- Donut Chart: Platform split
- Table: Engagement breakdown by platform

Drill-through enabled from Executive Overview → Token Details.

---

## 5. Key DAX Measures
- Total Engagements
- Avg Engagement Score
- Engagement Growth %
- Engagement 7D Rolling Average
- Platform Engagement Share %
- Token Engagement Rank (Top N)

---

## 6. Interactive Features
- Date range slicer (applies to all pages)
- Dynamic Top N parameter
- Cross-filtering between visuals
- Drill-through navigation
- Conditional formatting for engagement quality

---

## 7. Formatting & UX
- Corporate / Executive theme
- Consistent fonts and spacing
- Conditional formatting:
  - Green = High engagement
  - Yellow = Medium engagement
  - Red = Low engagement
- Tooltips for additional context

---

## 8. Performance Optimization
- Import mode
- SQL views instead of raw tables
- Optimized visuals
- Load time under 3 seconds

---

## 9. Publishing Notes
- Built and tested in Power BI Desktop
- Power BI Service publishing optional (requires Pro license)

---

## 10. Deliverables
- Power BI report (.pbix)
- Screenshots
- Markdown documentation

---

## 11. Conclusion
This project demonstrates practical skills in:
- Data modeling
- DAX
- Business-focused dashboards
- Performance optimization
