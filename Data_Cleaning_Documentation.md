# Falcon Telecom: Data Cleaning Document

**Stage:** Data cleaning
**Tool:** Power BI, Power Query Editor
**Date:** 9 December 2026

## 1. Data sources

| File | Format | Table | Status in this document |
|---|---|---|---|
| `Cancellations.json` | JSON | Cancellations | Documented |
| `Plans.xlsx` | Excel | Price List | Documented |
| `FalconTelecom_Database.sql` | SQL | Subscribers | Documented |
| `Monthly_Usage.txt` | Text | Monthly Usage | Pending |

## 2. Cancellations table

| # | Issue | Action | Power Query path |
|---|---|---|---|
| 1 | `exported_at`, `source` and `count` are not needed | Remove the columns | Select columns > Home > Remove Columns |
| 2 | Data types must be correct | Check and set the type of every column | Select column > Transform > Data Type |
| 3 | `reason.category` has mixed capitalization (`Relocation`, `relocation`, `RELOCATION`) | Capitalize each word | Transform > Format > Capitalize Each Word |
| 4 | `reason.category` has extra spaces and hidden characters | Clean, then Trim | Transform > Format > Clean, then Trim |
| 5 | 54 duplicated rows | Remove duplicates | Select all columns > Home > Remove Rows > Remove Duplicates |
| 6 | `subscriber_id` must be unique | Check that no ID repeats | View > Column distribution, with profiling on the entire data set |
| 7 | `retention_offer_made` is True/False and a 1/0 version is needed | Duplicate the column and convert the copy | Add Column > Duplicate Column, then set type to Whole Number |



**Final result:** 7 columns and 816 rows.

## 3. Price List table

| # | Issue | Action | Power Query path |
|---|---|---|---|
| 1 | 2 unnecessary rows at the top | Remove them | Home > Remove Rows > Remove Top Rows > 2 |
| 2 | 3 unnecessary rows at the bottom | Remove them | Home > Remove Rows > Remove Bottom Rows > 3 |
| 3 | Column names are in the first data row | Promote it to header | Home > Use First Row as Headers |
| 4 | `plan_name` has inconsistent capitalization | Capitalize each word | Transform > Format > Capitalize Each Word |
| 5 | `monthly_fee_aed` has extra spaces and hidden characters | Clean, then Trim | Transform > Format > Clean, then Trim |
| 6 | Data types must be correct | Set the type of every column (`plan_name`: Text, `monthly_fee_aed`: Decimal Number) | Transform > Data Type |

|
## 4. Subscribers table

| # | Issue | Action | Power Query path |
|---|---|---|---|
| 1 | `msisdn` (phone number) is not needed for the analysis | Remove the column | Home > Remove Columns |
| 2 | Text columns may have extra spaces and hidden characters | Clean, then Trim all text columns | Transform > Format > Clean, then Trim |
| 3 | `emirate` has inconsistent capitalization | Capitalize each word | Transform > Format > Capitalize Each Word |
| 4 | Data types must be correct | Check the type of every column after cleaning | Transform > Data Type |


## 5. Monthly Usage table

-  Correct delimiter and header row on import
-  Data type of every column
-  Missing values
-  Duplicated rows
-  Extra spaces and inconsistent text
-  Negative or unusually high usage values
-  Subscriber IDs that do not exist in the Subscribers table

## 6. Validation before loading

- [ ] Cancellations has 7 columns and 816 rows
- [ ] `subscriber_id` in Cancellations: distinct count equals row count
- [ ] Every subscriber in Cancellations exists in Subscribers
- [ ] Plan names match between Price List and the tables that refer to them
- [ ] No errors or unexpected nulls (View > Column quality)
