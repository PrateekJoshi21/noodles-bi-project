# Power BI Report Guide – Top Performers & Social Engagement Analysis

## Project Overview
This report presents an interactive Power BI analysis of cryptocurrency social engagement data.
The objective is to identify top-performing tokens, analyze engagement trends over time, and compare platform-level performance.

## Data Sources
### Views
- vw_ExecutiveDashboard
- vw_TimeSeries
- vw_SocialAnalytics

### Dimension Tables
- DimDate
- DimCurrency
- DimPlatform

## Data Model Relationships
- DimCurrency[Symbol] → vw_ExecutiveDashboard[CurrencySymbol] (1:*)
- DimCurrency[Symbol] → vw_SocialAnalytics[Symbol] (1:*)
- DimPlatform[PlatformName] → vw_SocialAnalytics[PlatformName] (1:*)
- DimDate[FullDate] → vw_TimeSeries[FullDate] (1:*)

DimDate is marked as the Date Table.

## Measures Table
A dedicated Measures table is used to store all DAX calculations.

## Core DAX Measures
Total Engagements = SUM(vw_ExecutiveDashboard[TotalEngagements])
Total Likes = SUM(vw_ExecutiveDashboard[TotalLikes])
Total Comments = SUM(vw_ExecutiveDashboard[TotalComments])
Total Retweets = SUM(vw_ExecutiveDashboard[TotalRetweets])
Avg Engagement Score = AVERAGE(vw_ExecutiveDashboard[AvgEngagementScore])

## Time Intelligence
Engagement Today =
CALCULATE([Total Engagements], LASTDATE(DimDate[FullDate]))

Engagement Yesterday =
CALCULATE([Total Engagements], DATEADD(DimDate[FullDate], -1, DAY))

Engagement Change % =
DIVIDE([Engagement Today] - [Engagement Yesterday], [Engagement Yesterday], 0)

## Ranking
Engagement Rank =
RANKX(ALL(DimCurrency[Symbol]), [Total Engagements], , DESC, DENSE)

## Report Pages
1. Executive Dashboard – Top tokens and KPIs
2. Time Series Analysis – Trends over time
3. Platform Analysis – Twitter vs Reddit
4. Currency Deep Dive – Detailed token analysis

## Report-Level Features
- Date range slicer (mandatory)
- Top N parameter
- Drill-through from overview to deep dive

## Deliverables
- Power BI report (.pbix)
- Screenshots of report pages
- This report guide (.md)
