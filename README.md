\# Cafe Sales Data Cleaning (Mini ETL)



Cleaning 10,000 rows of dirty cafe transaction data with Python, loading it into SQLite, and analyzing it with SQL.



\*\*Dataset:\*\* \[Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) (synthetic data from Kaggle)

\*\*Tools:\*\* Python (pandas, NumPy), SQLite, SQL



\## Problems found

\- Invalid values (`ERROR`, `UNKNOWN`) and blank cells

\- Numeric columns stored as text

\- No duplicated rows



\## Cleaning decisions

\- Replaced `ERROR` and `UNKNOWN` with missing values

\- Recovered price, quantity and total using `Total Spent = Quantity x Price Per Unit`

\- Filled missing prices from the item's price

\- Filled missing items from price, only when that price belongs to a single item

\- Labelled remaining missing items, payment methods and locations as `Unknown`

\- Dropped 26 rows whose numbers could not be recovered

\- Kept 460 rows with missing dates, but excluded them from monthly analysis



\## Results

\- 9,974 clean rows, total revenue 89,042 (row count and revenue match between pandas and SQLite)

\- Best-selling item by quantity: Coffee (3,904)

\- Highest revenue item: Salad (19,095)

\- Monthly revenue in 2023: about 6.6k to 7.4k (average 7,072)



\## How to run

1\. Open the notebook in Google Colab or Jupyter

2\. Install the requirements if needed: `pip install pandas numpy kagglehub`

3\. Run all cells. The dataset is downloaded with `kagglehub`.

