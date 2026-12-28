# Databricks Medallion Project: Retail Sales

A data pipeline in Databricks that turns raw CSV files into clean Delta tables, using PySpark, Delta Lake and Unity Catalog.

**Status:** Silver layer done. Gold layer in progress.

## Architecture

CSV files (Unity Catalog volume) → Silver Delta tables → Gold star schema (planned)

- **Catalog:** databricks_nedja
- **Schemas:** bronze (raw files in a volume), silver (clean tables)

## Silver tables

| Table | Rows | Key | Transformations |
|---|---|---|---|
| customers_enr | 200 | customer_id | Name in uppercase, email domain extracted |
| products_enr | 100 | product_id | Process date added |
| store_enr | 20 | store_id | Underscore removed from store name |
| sales_enr | 1,000 | sales_id | Unit price after discount calculated |

Every table has a `processDate` column that shows when the row was last loaded.

## How loading works

Each table is loaded with an upsert:

1. If the table does not exist, it is created.
2. If it exists, a Delta MERGE updates matching keys and inserts new ones.

Running the notebook again does not create duplicate rows.

## Notebooks (in the notebooks folder)

| Notebook | Purpose |
|---|---|
| 1_volumes_and_dbutils | Volumes, file operations and notebook parameters |
| 2_silver_transformations | Reads CSV files, transforms them and loads the silver tables |

## How to run

1. Create a Databricks Free Edition account.
2. Create the catalog, the bronze and silver schemas, and a volume named bronze_volume.
3. Upload the CSV files into the folders customers, products, stores and sales.
4. Run 2_silver_transformations.

## Next steps

- [ ] One reusable upsert function
- [ ] Data quality checks before the merge
- [ ] Gold layer: star schema for Power BI
- [ ] Scheduled job

## Credits

Based on a Databricks course by Ansh Lamba. I am extending it with my own improvements, listed in Next steps.
