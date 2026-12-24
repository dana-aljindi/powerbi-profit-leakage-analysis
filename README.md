# How Discounts Above 20% Cost Superstore $136K in Profit

Power BI dashboard using DAX, Key Influencers and Decomposition Tree to turn discount data into 3 actionable recommendations.

## Business Question
Superstore's sales are growing, but profit is not keeping up. Where is the company losing money, and why?

## Key Findings
- Orders discounted **above 20%** run at a **-37.3% margin**, versus 21.8% for the rest.
- Those orders (1,039 of them) lost about **$136K** in total.
- **Tables** and **Bookcases** lose money once discounts pass 20%.
- **Supplies** loses money even at low discounts (~8%), so the issue there is pricing or cost, not discounting.
- **Binders** and **Machines** stay profitable despite high discounts, but Machines has a thin margin (1.8%).

## Recommendations
1. **Cap discounts at 20%** on Tables and Bookcases.
2. **Review pricing and cost** for Supplies.
3. **Monitor** Machines and Binders.

*These are based on correlation in the data. A next step would be an A/B test of a 20% discount cap.*

## Dashboard

### 1. Executive Summary
![Executive Summary](Executive_Summary.png)

### 2. Profit Leakage Analysis
![Profit Leakage Analysis](Profit_Leakage_Analysis.png)

### 3. Recommendations
![Recommendations](Recommendations.png)

## What I Built
- **Data model:** Orders fact table with a dedicated calendar table
- **DAX:** measures for Profit Margin %, MoM growth, dynamic titles, discount-band logic and action flags
- **AI visuals:** Key Influencers, Decomposition Tree
- **Design:** dynamic chart titles, conditional formatting, bookmarks, synced slicers

## Files
- `Superstore_Profit_Leakage_Dashboard.pbix`: open with Power BI Desktop (free)
- `Superstore_Profit_Leakage_Dashboard.pdf`: static export

## Tools
Power BI, DAX

Data: Superstore sample dataset (public).
