# Incident note: store revenue pipeline

**Your name:** Milo Lennox
**Date:** 03/12/26

## Summary

The report had numerous issues along the data pipeline which caused problems for stakeholders. Data was not always extracted in the correct format and cleaning was often faulty or insufficient. Now, the pipeline is much improved - it will safely run repeatedly and produce clean outputs showing the correct data.

## Faults found
### Fault 1

- **Symptom:** Operations observed doubled values in the table - "Operations, 07:45. The nightly job timed out, so we reran it at 07:30. Since the rerun, every figure in the table is double what it was yesterday."
- **Root cause:** In the file ```load.py```, the function ```load_table``` currently appends the new data if the table already exists. This means that running the pipeline multiple times will produce duplicate data.
- **Fix:** Changed value of parameter ```if_exists``` from ```"append"``` to ```"replace"``` within the ```to_sql``` method call in ```load_table```.
- **Prevention:** Check that the number of rows in the outputted table match the number of rows returned by ```load_table```.

### Fault 2

- **Symptom:** Finance saw that targets were not showing up for February, March or April - "Finance, 08:20. We sent targets for both stores for February, March and April. The report doesn't show a single target."
- **Root cause:** In the file ```transform.py```, the function ```clean_targets.py``` was not reading the dates as intended. The intended date format ```dd/mm/yyyy``` had not been specified, so the ```to_datetime``` method defaulted to ```mm/dd/yyyy```. 
- **Fix:** Added a parameter to the ```to_datetime``` call, ```format = "%d/%m/%Y"```.
- **Prevention:** ```test_clean_targets_reads_dates_day_first``` in ```test_transform.py```.

### Fault 3

- **Symptom:** Finance saw that targets were not showing up for February, March or April - "Finance, 08:20. We sent targets for both stores for February, March and April. The report doesn't show a single target."
- **Root cause:** In the file ```transform.py```, the regex in the function ```clean_targets``` does not account for all of the possible formats for ```store_id```.
- **Fix:** Changed regex from ```r"Store (\d)"``` to ```r"(?i)Store[-\s]*[0]*(\d)"``` in the function ```clean_targets```.
- **Prevention:** ```test_clean_targets_reads_every_store_format``` in ```test_transform.py```.

### Fault 4

- **Symptom:** Finance reminded us that outputs should use the most recent targets - "Finance, 08:25. Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one."
- **Root cause:** In the file ```transform.py```, the function ```clean_targets``` did not deal with duplicate targets (targets with matching ```store_id``` and ```month```). When joined onto the ```summary``` table, the first matching row was selected which happened to be the earliest submitted target.
- **Fix:** Updated the ```clean_targets``` function to only keep the most recently submitted target for each store and month.
- **Prevention:** ```test_clean_targets_keeps_only_the_latest_submission``` in ```test_transform.py```.

### Fault 5

- **Symptom:** Store 1's manager observed that the totals for April were short - "Store 1 manager, 08:40. April is about £3,000 below what our tills recorded."
- **Root cause:** In the SQL query ```PAYMENTS_SQL``` in the file ```extract.py```, the report end date is compared against the raw ```payment_date```, which is stored as type ```TIMESTAMP```. This means that payments made on the report end date are not included in the report.
- **Fix:** Edit the query to cast ```payment_date``` to type ```DATE``` before comparison against the report end date.
- **Prevention:** Check that data exists for the final day of any report.

### Fault 6

- **Symptom:** Customer services - Customer services, 09:05. The report says there were no payments for unreturned rentals in any month. We know a film rented from store 2 in March has never come back.
- **Root cause:** In ```transform.py```, the function ```clean_payments.py``` removed NAs. We want to allow NAs for the return date as this is used as an indicator for when the item has not been returned yet.
- **Fix:** Added ```subset = ["payment_id", "amount", "payment_date", "store_id"]``` to the ```dropna``` method call, allowing NA values for ```returned_date``` only.
- **Prevention:** ```test_clean_payments_keeps_unreturned_rentals``` in ```test_transform.py```.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
Connected to PostgreSQL.
Extracted 14414 payments and 7 target rows
 store_id      month  revenue  payments  unreturned  target_gbp  pct_of_target
        1 2007-02-01  4136.19       981           0        4000          103.4
        2 2007-02-01  4215.65      1035           0        4100          102.8
        1 2007-03-01 11826.23      2777           0       12000           98.6
        2 2007-03-01 12060.33      2867           1       11800          102.2
        1 2007-04-01 14423.39      3361           0       14000          103.0
        2 2007-04-01 14136.07      3393           0       14500           97.5
Loaded 6 rows into ml_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True
```

## Anything still open

- Fault 1 could use a more robust fix using try and except so that a faulty run does not load to the database.
- Fault 2 could run into more issues if the month_start was not always formatted in this same way.
- Fault 2 could also reoccur with payment dates and return dates if their formats became inconsistent.
- Fault 3 could still fail if other more wildly different formattings of store id occurred.
- The issue in the stretch goal is caused by ```app.py``` using an old snapshot of the data rather than the updated table. To fix it, replace the ```read_csv``` command with a ```read_sql``` command.
