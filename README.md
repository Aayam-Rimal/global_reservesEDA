
# Global Total Reserves Analysis (1990-2024)

## Project Overview
This project analyzes the **total reserves of countries** over the years 1990–2024. Using real-world data from World Bank , it explores trends, growth, and the top/bottom countries in terms of reserves and growth potential. The goal is to **tell insightful stories** from the data using data cleaning, analysis, and visualization.

you can find the dataset in the link attached below:
dataset link= https://databank.worldbank.org/reports.aspx?source=2&series=FI.RES.TOTL.CD&country=


---

## Key Features / Stories

1. **Global Total Reserves Trend**
   - Shows total reserves of all countries over time.
   - Includes a **rolling average** to smooth out year-to-year volatility.

2. **Year-over-Year (YoY) Change**
   - Calculates annual growth percentages for each country.
   - Highlights spikes and dips over the years.

3. **Top 10 Countries by Total Reserves (2024)**
   - Highlights current global leaders in reserves.
   - Horizontal bar chart used for readability.

4. **Bottom 10 Countries by Total Reserves (2024)**
   - Shows countries with the least reserves.
   - Helps visualize economic disparities.

5. **Top 10 Countries by Growth Rate**
   - Identifies countries with the fastest growing reserves.
   - Useful for spotting emerging economies.

6. **Bottom 10 Countries by Growth Rate**
   - Shows countries with declining or slow-growing reserves.

---

## Data Cleaning & Processing
- Removed rows where all reserve values were missing.
- Handled missing values.
- Calculated YoY growth manually for clear storytelling.
- Rounded and formatted numbers for readability (USD trillions).

---

## Visualizations
- **Line charts**: Global reserves trends & rolling averages.
- **Bar charts (horizontal)**: Top/bottom countries by reserves & growth.
- **Annotated charts**: Highlight key countries, trends, and growth rates.

---

## Tools & Libraries
- Python 3.x
- pandas
- matplotlib
- seaborn
- Jupyter Notebook / Colab

---

## Insights
- China leads global reserves, followed by Euro area, Japan, and the US.
- Some emerging economies show rapid growth despite smaller reserves.
- Rolling averages reveal long-term stability trends not visible in YoY changes.
- Visualization clearly distinguishes leaders vs laggards and growth potential.

---

## How to Run
1. Clone the repository
2. Install dependencies:  
   ```bash
   pip install pandas matplotlib seaborn

3. Open the Jupyter Notebook and run all cells.
4. Run and explore various insights


Author: Aayam Rimal 
Aspiring ML engineering and data science enthusiast


