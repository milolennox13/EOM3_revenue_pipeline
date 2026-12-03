# Incident note: store revenue pipeline

**Your name:**
**Date:**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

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

- **Symptom:** The outputs were not using the latest targets - "Finance, 08:25. Reminder: we resubmitted store 2's April target on 10 April. The later submission replaces the earlier one."
- **Root cause:** In the file ```transform.py```, the function ```clean_targets``` did not deal with duplicate targets (targets with matching ```store_id``` and ```month```). When joined onto the ```summary``` table, the first matching row was selected which happened to be the earliest submitted target.
- **Fix:** Updated the ```clean_targets``` function to only keep the most recently submitted target for each store and month.
- **Prevention:** ```test_clean_targets_keeps_only_the_latest_submission``` in ```test_transform.py```.

### Fault 5

- **Symptom:** Store 1's manager observed that the totals for April were short - "Store 1 manager, 08:40. April is about £3,000 below what our tills recorded."
- **Root cause:** In the SQL query ```PAYMENTS_SQL``` in the file ```extract.py```, the report end date is compared against the raw ```payment_date```, which is stored as type ```TIMESTAMP```. This means that payments made on the report end date are not included in the report.
- **Fix:** Edit the query to cast ```payment_date``` to type ```DATE``` before comparison against the report end date.
- **Prevention:** Check that data exists for the final day of any report.

### Fault 6

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
