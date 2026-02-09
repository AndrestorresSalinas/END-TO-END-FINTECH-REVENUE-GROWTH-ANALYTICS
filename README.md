# End-to-End Fintech Revenue & Growth Analytics

## Context
This project simulates an end-to-end revenue and growth analytics workflow for a London-based B2C fintech startup.  
The dataset is **synthetic but realistic**, reflecting monthly subscriptions, churn, and upsell behavior.

## Business Assumptions
- **Business model:** Subscription-based (B2C fintech)
- **Plans & Pricing:** 
  - Basic: £10 / month, 6% monthly churn
  - Pro: £25 / month, 4% monthly churn
  - Premium: £50 / month, 2% monthly churn
- **Growth:** 3–7% new users per month
- **Upsell:** Users can move up plans
- **Dataset duration:** 24 months
- **Geography:** London, UK

## Data Generation
- Python script (`data_generation.py`) generates:
  - Customers
  - Subscriptions
  - Transactions
- Rules:
  - Churn applied monthly
  - No negative revenue
  - Poisson distribution for new users

## SQL Database Design
- **Tables:** customers, subscriptions, transactions, monthly_metrics
- **Keys:** Primary & Foreign Keys implemented
- **Queries:** Monthly revenue, churn rate, active users

## Analysis
- Performed in Python (pandas, matplotlib/seaborn)
- Metrics:
  - Revenue growth (MoM)
  - ARPU
  - Churn by plan
  - Revenue by plan
- Simple revenue forecast using linear regression

## Power BI Dashboard
- **Executive Dashboard:** Total revenue, growth rate, active users, forecast vs actual
- **Analytical Dashboard:** Revenue by plan, churn by plan, customer segmentation

## Key Business Insights
- Retention improvements in Pro and Premium plans have higher revenue impact than acquiring new Basic users
- Churn reduction strategies can increase MoM revenue significantly

## Next Steps
- Connect MySQL database directly to Power BI for live dashboards
- Expand forecasting using advanced time-series models
