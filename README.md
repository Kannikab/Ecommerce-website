# E-commerce Data Sandbox

This project creates a small synthetic e-commerce dataset, ingests it into a local SQLite database, and provides SQL tooling for querying and exporting detailed order reports.

## Contents

- data/: Generated CSV files (customers.csv, products.csv, orders.csv, order_items.csv, payments.csv).
- generate_csvs.py: Script that produces the synthetic dataset (~30 rows per table).
- ingest.py: Loads the CSVs into ecommerce.db using pandas + sqlite3.
- output.sql: SELECT statement joining all tables for a detailed report.
- 
un_query.py: Helper script to display the report in the terminal.
- export_report.py: Exports the report to order_report.csv.
- order_report.csv: Result of output.sql saved as CSV.

## Setup

1. Ensure Python 3.9+ and pip are available.
2. Install dependencies:
   `ash
   pip install pandas
   `

## Usage

1. **Generate CSVs** (optional if already present):
   `ash
   python generate_csvs.py
   `
2. **Ingest into SQLite**:
   `ash
   python ingest.py
   `
   This creates/overwrites ecommerce.db with five tables.
3. **Preview report in terminal**:
   `ash
   python run_query.py
   `
4. **Export report to CSV**:
   `ash
   python export_report.py
   `

## SQL Query Reference

output.sql contains the clean, alias-based query that joins all five tables and returns customer/product/order/payment details, including calculated line totals.

## Notes

- Re-run generate_csvs.py anytime to refresh data (IDs stay consistent by design).
- Update output.sql to add filters (e.g., by date or payment status) as needed.
- Use any SQLite client to inspect ecommerce.db directly.
