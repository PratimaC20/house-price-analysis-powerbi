# DAX Measures & Calculated Columns Reference

This document lists the calculated column and DAX measures built for the **Housing Market Performance & Real Estate Dashboard**. Keeping these formulas in a dedicated `Measures Table` helps keep the report organized and easy to maintain.

---

## 1. Calculated Column (`Housing` Table)

### `Offer Price`
* **Purpose:** Calculates the original offer price for each property row using the final purchase price and the percentage difference between the offer and purchase price.
* **Where it lives:** `Housing` table (evaluated row-by-row).
* **Example Logic:**
```dax
Offer Price = 
DIVIDE(
    Housing[purchase_price],
    1 + (Housing[%_change_between_offer_and_purchase] / 100)
)
```
*(Note: Adjust the division by 100 depending on whether `%_change_between_offer_and_purchase` is stored as a whole number like `5` or a decimal like `0.05`.)*

---

## 2. Sales & Time-Intelligence Measures (`Measures Table`)

### `TotalYTD Sales`
* **Purpose:** Calculates cumulative sales from the start of the selected year up to the latest date in the filter context.
* **Example Formula:**
```dax
TotalYTD Sales = 
TOTALYTD(
    SUM(Housing[purchase_price]),
    Housing[date]
)
```

### `Last 12 Months Sales`
* **Purpose:** Tracks rolling 12-month sales volume to smooth out seasonal ups and downs.
* **Example Formula:**
```dax
Last 12 Months Sales = 
CALCULATE(
    SUM(Housing[purchase_price]),
    DATESINPERIOD(
        Housing[date],
        MAX(Housing[date]),
        -12,
        MONTH
    )
)
```

### `YOY_Sales_Growth`
* **Purpose:** Measures the percentage increase or decrease in sales compared to the same period in the previous year.
* **Example Formula:**
```dax
YOY_Sales_Growth = 
VAR CurrentSales = SUM(Housing[purchase_price])
VAR PriorYearSales = 
    CALCULATE(
        SUM(Housing[purchase_price]),
        SAMEPERIODLASTYEAR(Housing[date])
    )
RETURN
DIVIDE(CurrentSales - PriorYearSales, PriorYearSales)
```

### `Units sold in the latest Year & Quarter`
* **Purpose:** Counts the total number of properties sold during the most recent year and quarter available in the dataset.
* **Example Formula:**
```dax
Units sold in the latest Year & Quarter = 
VAR LatestDate = MAX(Housing[date])
VAR LatestYear = YEAR(LatestDate)
VAR LatestQuarter = QUARTER(LatestDate)
RETURN
CALCULATE(
    COUNTROWS(Housing),
    YEAR(Housing[date]) = LatestYear,
    QUARTER(Housing[date]) = LatestQuarter
)
```

---

## 3. Pricing & Valuation Measures (`Measures Table`)

### `Median Sales Price Change`
* **Purpose:** Finds the middle (median) percentage change between offer price and final purchase price, avoiding distortion from extreme outliers.
* **Example Formula:**
```dax
Median Sales Price Change = 
MEDIAN(Housing[%_change_between_offer_and_purchase])
```

### `Average Price SQM`
* **Purpose:** Calculates the average final purchase price per square meter across selected properties.
* **Example Formula:**
```dax
Average Price SQM = 
DIVIDE(
    SUM(Housing[purchase_price]),
    SUM(Housing[area_sqm])
)
```

### `Offer to SQM Ration`
* **Purpose:** Calculates the average initial offer price per square meter using the `Offer Price` calculated column.
* **Example Formula:**
```dax
Offer to SQM Ration = 
DIVIDE(
    SUM(Housing[Offer Price]),
    SUM(Housing[area_sqm])
)
```

---

## 4. Regional Analysis Measure (`Measures Table`)

### `Sales by Region`
* **Purpose:** Calculates total property sales value grouped dynamically by geographic region.
* **Example Formula:**
```dax
Sales by Region = 
CALCULATE(
    SUM(Housing[purchase_price]),
    ALLEXCEPT(Housing, Housing[region])
)
```