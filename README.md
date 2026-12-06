
# Excel + Python Data Cleaning Demo

## What this demonstrates
A repeatable workflow for turning inconsistent order/customer spreadsheets into a structured Excel workbook with transparent validation.

## Files
- `sample_input.xlsx` — synthetic raw input with realistic formatting inconsistencies and data-quality issues.
- `clean_data.py` — reusable Python cleaning script.
- `cleaned_output.xlsx` — completed output workbook with four sheets: Raw Data, Cleaned Data, Issues Log, Summary.

## Cleaning steps
1. Standardise whitespace and text casing.
2. Normalise email addresses and validate email format.
3. Parse dates consistently.
4. Convert currency-formatted amounts to numeric values.
5. Detect exact duplicate rows and repeated order IDs.
6. Keep unique records, mark each as Clean or Review, and log issues rather than silently discarding incomplete data.
7. Export a formatted Excel workbook with filters and frozen headers.

## Run it yourself
Install dependencies:
```bash
pip install pandas openpyxl
```
Run:
```bash
python clean_data.py sample_input.xlsx cleaned_output_new.xlsx
```

## Important demo notes
- All names, emails, orders and values are synthetic and created for demonstration.
- The sample intentionally includes missing values, invalid emails, mixed date formats, currency strings, inconsistent casing and duplicate rows.
- Duplicate order IDs are excluded after retaining the first occurrence. For a real client, confirm the correct deduplication key and retention rule before processing.
- Rows with unresolved quality problems are retained and labelled `Review`, not silently deleted.
- This is a demonstration workflow, not a claim of processing any real company's data.
