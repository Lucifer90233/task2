Sales Data Analysis & Visualization

Project Overview
This project is a Python-based data analysis tool designed to process sales records, generate insightful visualizations, and export key performance indicators. It reads a large dataset (10,000+ records), performs time-series and categorical analysis, and outputs the results as both image charts and a text summary.

Features
* **Time Series Analysis:** * Aggregates sales data by **Month** and **Quarter**.
    * Generates line charts to visualize revenue trends over time.
* **Category Analysis:**
    * Calculates total revenue per product category.
    * Generates a **Bar Chart** for performance comparison.
    * Generates a **Pie Chart** for market share analysis.
* **Automated Reporting:**
    * Exports a `summary_report.txt` file containing total revenue, best-performing months, and top categories.
    * Automatically saves all charts as high-resolution PNG files.

Technologies Used
* **Python 3.x**
* **Pandas** (Data manipulation and aggregation)
* **Matplotlib** (Data visualization)

Project Structure
```text
├── 10000 Sales Records.csv    # The dataset (Input)
├── main.py                    # The analysis script
├── summary_report.txt         # Generated text report (Output)
├── monthly_sales_line.png     # Generated chart (Output)
├── quarterly_sales_line.png   # Generated chart (Output)
├── category_sales_bar.png     # Generated chart (Output)
├── category_share_pie.png     # Generated chart (Output)
└── README.md                  # Project documentation
