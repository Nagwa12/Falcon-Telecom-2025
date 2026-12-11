# Falcon Telecom: Revenue and Churn Analysis (2025)

I built this project to find out where Falcon Telecom makes its money, who is leaving, and why. It starts with four messy files from different sources and ends with a clean data model in Power BI that answers 16 business questions about 2025 revenue and customer churn.


## The business questions

I grouped the 16 questions into three themes.

**Revenue**
1. What was total revenue in 2025, and how many different subscribers received a bill?
2. What is the ARPU (average monthly bill per subscriber) for 2025?
3. How does ARPU compare across Prepaid, Postpaid and Business plans?
4. Which emirate brings in the most revenue, and what share is that?
5. What share of 2025 revenue came from roaming?

**Churn**

6. What was the churn rate in March 2025?
7. Which month of 2025 had the highest churn rate?
8. What was the 2025 churn rate for Prepaid, Postpaid and Business?
9. Which plan has the highest churn rate?
10. How did churn on the Smart Plus plan change between the first and second half of 2025?
11. Which emirate has the highest churn rate?

**Why people leave**

12. What is the most common cancellation reason, and what share of cancellations does it account for?
13. For the plan with the highest churn, what is the main reason customers leave?
14. What share of churners left within their first 12 months?
15. What share of churners were offered a retention deal before leaving?
16. How does the average monthly bill of customers who cancelled compare with customers who stayed?

## Data sources

| File | What it holds | Becomes |
|------|---------------|---------|
| `Cancellations.json` | One record per cancellation, with reason and retention offer info | Cancellations |
| `Plans.xlsx` | Plan names and monthly fees | Price List |
| `FalconTelecom_Database.sql` | Subscriber records (plan, emirate, start date and so on) | Subscribers |
| `Monthly_Usage.txt` | Monthly usage and billing records | Usage |

## Tools

- **Power BI** (Power Query Editor) for cleaning, modelling and the dashboard
- **DAX** for the measures (ARPU, churn rate, revenue share)
- **Python** (planned) for the next phase, forecasting and churn prediction

## Data cleaning

All cleaning is done in Power Query, so the raw files are never touched and every step can be replayed on refresh. The full step-by-step write-up, with the M code, is in [`Data_Cleaning_Documentation.md`](Data_Cleaning_Documentation.md).

The short version:

- **Cancellations:** dropped `exported_at`, `source` and `count`. Removed 54 fully duplicated rows and made `subscriber_id` unique. Standardized `reason.category` (trim, clean, capitalize each word) because the same reason appeared as `Relocation`, `relocation` and `RELOCATION`. Added a 1/0 copy of `retention_offer_made` so it can be summed. Final shape: 7 columns, 816 rows.
- **Price List:** removed 2 junk rows at the top and 3 at the bottom, promoted the header row, capitalized `plan_name`, and split `monthly_fee_aed` into `currency` and `price` so the fee is a real number.
- **Subscribers:** dropped `msisdn`, trimmed and cleaned every text column, and capitalized `emirate`.

## How I define the metrics

These definitions decide the answers, so I'm stating them up front. 

- **Revenue:** the sum of billed amounts during 2025.
- **ARPU:** total 2025 revenue divided by the number of distinct billed subscribers, divided by the number of months. This gives the average monthly bill per subscriber.
- **Churn rate:** subscribers who cancelled in the period divided by subscribers active at the start of that period.
- **Early churn:** a cancellation within 12 months of the subscriber's start date.
- **Roaming share:** roaming revenue divided by total revenue.

## Findings

I'll fill this in as the analysis is finished.

| # | Question | Answer |
|---|----------|--------|
| 1 | Total 2025 revenue and billed subscribers | _TBD_ |
| 2 | 2025 ARPU | _TBD_ |
| 3 | ARPU by plan type | _TBD_ |
| 4 | Top emirate by revenue and its share | _TBD_ |
| 5 | Roaming share of revenue | _TBD_ |
| 6 | Churn rate, March 2025 | _TBD_ |
| 7 | Month with the highest churn | _TBD_ |
| 8 | 2025 churn by plan type | _TBD_ |
| 9 | Plan with the highest churn | _TBD_ |
| 10 | Smart Plus churn, H1 vs H2 | _TBD_ |
| 11 | Emirate with the highest churn | _TBD_ |
| 12 | Most common cancellation reason and share | _TBD_ |
| 13 | Main reason for the highest-churn plan | _TBD_ |
| 14 | Share of churners leaving within 12 months | _TBD_ |
| 15 | Share of churners offered a retention deal | _TBD_ |
| 16 | Avg monthly bill: cancelled vs retained | _TBD_ |






Feedback and suggestions are welcome, so feel free to open an issue.
