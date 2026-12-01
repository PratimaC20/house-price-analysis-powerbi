# Housing Market Performance & Real Estate Dashboard (Power BI)

## 📌 Project Overview
This project is an interactive Power BI dashboard built to study housing market trends, property prices, and regional sales across **100,000 real estate transactions**. Using **Power BI**, **Power Query**, and **DAX**, this project turns raw housing data into clear charts and numbers that help users easily understand how the real estate market is performing.

---

## 🎯 Project Goals
* **Track Key Housing Numbers:** Measure total sales, median price changes, average price per square meter, and the difference between offer prices and final purchase prices.
* **Compare Performance Over Time:** Check Year-over-Year (YoY) sales growth, Year-to-Date (YTD) sales, Last 12 Months (LTM) sales, and how many homes were sold in the most recent year and quarter.
* **Explore Locations & Regions:** Compare sales and property prices across different regions and cities to see where the market is strongest.
* **Build an Easy-to-Use Report:** Design a clean dashboard with simple filters (slicers) so anyone can explore the data without needing technical skills.

---

## 🛠️ Tools & Technologies Used
* **Power BI Desktop:** Used to build the data model, write formulas, and design the interactive dashboard.
* **Power Query:** Used to clean, fix, and prepare the raw data before loading it into the report.
* **DAX (Data Analysis Expressions):** Used to write custom formulas for sales growth, time comparisons, and price ratios.
* **Dataset:** Housing Market Dataset (`Housing` table with 100,000 rows and 18 columns).

---

## ⚙️ Step-by-Step Project Workflow

### 1. Data Cleaning & Preparation (Power Query)
* **Full Dataset Check:** Changed Power Query's column profiling setting from the default "top 1,000 rows" to the **entire 100,000-row dataset** so no hidden errors or missing values were missed.
* **Fixing Data Formats:** Updated the `date` column using the `English (United States)` format so dates read properly, and changed economic rate columns into decimal numbers for accurate math.
* **Handling Missing Values:** Replaced blank values in the `city` column with `"Unknown"` so location charts stay accurate. Filled missing economic numbers using the most common values (mode) in the data—`1.85` for inflation and `1.47` for mortgage bond yield.

### 2. Data Model Structure
* **Single-Table Setup:** Kept all 100,000 rows and 18 columns inside one main `Housing` table instead of splitting the data into a complex multi-table star schema. This keeps all property, location, date, and economic details together in one place.
* **Dedicated Measures Table:** Created a separate `Measures Table` (and removed its empty default column) to store all DAX formulas neatly away from the raw data columns.
* **Calculated Column (`Offer Price`):** Added a new row-by-row column inside the `Housing` table to calculate each property's original offer price using its final `purchase_price` and `%_change_between_offer_and_purchase`.

### 3. DAX Formulas & Calculations
Created custom DAX measures inside the `Measures Table` to answer key business questions:
* **Sales & Time Tracking:** `YOY_Sales_Growth`, `TotalYTD Sales`, `Last 12 Months Sales`, and `Units sold in the latest Year & Quarter`.
* **Price & Value Metrics:** `Median Sales Price Change`, `Average Price SQM`, and `Offer to SQM Ration`.
* **Regional Breakdown:** `Sales by Region`.

*(Note: Full details and explanations for every formula are saved in the `DAX_Measures_Reference.md` file in this repository.)*

### 4. Dashboard Design & Visuals
* **Summary Cards:** Added clear KPI cards at the top of the report showing YTD sales, YoY growth, median price changes, and recent quarterly units sold.
* **Price & Location Charts:** Built visual charts to compare average price per square meter, offer-to-purchase ratios, and total sales across regions.
* **Interactive Filters:** Added easy-to-use slicers so users can filter the entire dashboard by year, quarter, region, or city with one click.

---

## 📊 Key Findings & Value
* **Offer vs. Final Price Gaps:** Helped reveal how close initial buyer offers are to final purchase prices per square meter.
* **Clear Growth Trends:** Made it easy to compare recent 12-month sales against past years to spot real market growth versus seasonal slowdowns.
* **Clean, Reliable Data:** Prevented broken date filters and skewed averages by cleaning missing values and data types across all 100,000 rows first.

---

## 🚀 Future Improvements
* **Star Schema Upgrade:** In a future version, the single `Housing` table can be split into a central sales fact table (`Fact_HousingSales`) connected to separate lookup tables (`Dim_Date`, `Dim_Location`, `Dim_Property`, and `Dim_EconomicIndicators`) to make the model faster and easier to scale with new data sources.

---

## 📬 Contact
* **Author:** Pratima Colaco
* **LinkedIn:** www.linkedin.com/in/pratima-colaco-025818106
