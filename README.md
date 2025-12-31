# Sales Data Analysis

This project performs basic analysis on sales data using Python and pandas. It loads sales data from a CSV file, handles missing values, and calculates key business metrics such as total sales, best-selling product, average order value, and more.

## Features

- Load and clean sales data
- Handle missing values in quantity and price columns
- Calculate total revenue
- Identify the best-selling product
- Compute average order value
- Find the highest single order value
- Count total orders

## Requirements

- Python 3.x
- pandas

## Installation

1. Clone or download this repository.
2. Install the required dependencies:

   ```
   pip install -r requirement.txt
   ```

## Usage

1. Ensure `sales_data.csv` is in the same directory as the script.
2. Run the analysis script:

   ```
   python sales_analysis.py
   ```

The script will output the following metrics:
- Total Sales
- Best Selling Product
- Average Order Value
- Highest Single Order Value
- Total Orders

## Analysis Findings

Based on the sample data:
- Total revenue: $12,365,048
- Best-selling product: Laptop
- Average order value: $123,650.48
- Highest single order value: $373,932

## File Structure

- `sales_analysis.py`: Main analysis script
- `sales_data.csv`: Sample sales data
- `analysis.md`: Detailed analysis steps and findings
- `requirement.txt`: Python dependencies