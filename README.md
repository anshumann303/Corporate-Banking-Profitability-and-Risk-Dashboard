# Meridian CreditLens: Corporate Banking Profitability and Risk Dashboard
A banking analytics project using Advanced Excel, Power BI

**Author:** Anshuman Lawankar

## Project Overview
Meridian CreditLens is a teaching project built around a fictional corporate bank, Meridian Corporate Bank. It brings lending income, funding cost, margins, provisions and credit stress into one interactive Power BI report, so management can see what changed and investigate why.

## My Thinking Process
I treated this as a management question rather than a charting exercise: is loan growth actually profitable, and where is risk building? That meant getting the banking logic right. Income and expense are totalled over a period, balances use the latest snapshot, and ratios are recalculated instead of added.

## Business Problem
Profitability, funding cost, margins, overdue loans and provisions sat in separate views. Management had the data but not the complete picture.

## Business Questions Answered
- Why are profit and margins changing?
- Is loan growth actually profitable?
- How much is funding cost reducing NIM?
- Where is credit stress building?
- How much are provisions reducing net profit?

## Key Findings (2025)
- Net profit was ₹479.20M on interest income of ₹1.95bn, with a 5.05% net interest margin.
- September was the only loss-making month (−₹7.46M), mainly due to a ₹76.79M provision expense.
- Margin pressure was highest in June, with NIM about 4.15% and Cost of Funds about 6.01%.
- High-risk exposure was ₹3.73bn, about 18% of the ₹20.74bn loan book.

## Data Source
A 2025 teaching dataset with monthly records on loans, income, expenses, provisions and facilities. It does not represent a real bank.

## Tools and Tech Stack
| Tool | Purpose in this project |
|---|---|
| Advanced Excel | Data preparation and checks |
| Power BI Desktop | Data model and three-page interactive dashboard |
| DAX | KPIs, snapshot logic and time-view calculation group |

## Core Concepts Demonstrated
- **Banking metrics:** NII, NIM, Cost of Funds, Yield on Advances, DPD and provisions
- **Flow vs snapshot logic:** period totals for income, latest values for balances
- **Time views:** Normal, MTD, QTD and rolling 3 months
- **Drill-down reporting:** from portfolio to facility and client

## Project Workflow
1. **Requirements:** defined the business problem, questions and calculation rules.
2. **Excel:** prepared and checked the data.
3. **DAX:** built the measures and calculation group.
4. **Power BI:** designed the dashboard and detail reports.

## Dashboard Structure and Demo
**Page 1, Profitability:** headline KPIs with benchmarks, margin gauges, monthly trends, profitability bridge, exposure summaries and Smart Insights.

![Profitability](https://github.com/anshumann303/Corporate-Banking-Profitability-and-Risk-Dashboard/blob/main/Snapshots%20of%20Dashboard/profitability.png)

**Page 2, Facility Detail:** loan book, income, profit, provisions, risk grade, DPD, overdue principal and limit for each facility.

![Facility Detail](https://github.com/anshumann303/Corporate-Banking-Profitability-and-Risk-Dashboard/blob/main/Snapshots%20of%20Dashboard/facility_details.png)

**Page 3, Client Summary:** profitability and risk by industry and client.

![Client Summary](https://github.com/anshumann303/Corporate-Banking-Profitability-and-Risk-Dashboard/blob/main/Snapshots%20of%20Dashboard/client_summary.png)

## How to Reproduce This Project
1. Download this repository.
2. Open the Power BI file in Power BI Desktop.
3. Point the data source to the Excel file and click **Refresh**.
