# Inventory Management Report: Power BI

**Can we trust our stock status? And what do we need to reorder today?**

A 4-page Power BI report built on 5,000 products across 7 categories, 10 countries and 50 suppliers. It turns one flat inventory table into a star-schema model and a guided report that answers one business question per page, from "where are we?" to "who do we call?"

**Inventory Overview** <img width="775" height="431" alt="Inventory Overview (Page-1)" src="https://github.com/user-attachments/assets/a149d25f-1c88-4afb-9fdc-6e374b605bf8" />

---

## The business problem

The warehouse tracks every product with a status flag: *In Stock* or *Out of Stock*. Purchasing teams use that flag to decide what to reorder.

The flag is wrong for **775 products (15.5%)**. Its status contradicts the actual stock quantity, so products that need reordering can look healthy. A buyer who trusts the flag will miss real shortages.

This report recalculates each product's status from **quantity vs. reorder point**, shows where the flag fails, and turns the result into a ready-to-use reorder list.

---

## Key findings

| | Findings |
|---|---|
| 1. | **2.50M units** in stock, worth **€1.25bn**. Home & Garden holds the most stock and the most value. |
| 2. | **262 products (5.2%)** are at or below their reorder point. |
| 3. | **79% of those at-risk products (208)** still show *In Stock* on the old flag. They are the hidden risk this report catches. |
| 4. | Refilling them needs **10,351 units**, costing about **€4.96M**. 2,188 of those units come only from suppliers' minimum order quantities. |
| 5. | **Books** has the most products below reorder (47) and the highest reorder cost. |
| 6. | Average supplier lead time is **15.0 days**. **SUP041** is slowest (17.3 days) and **SUP050** fastest (12.1 days). |
| 7. | Restocking peaked in **Jul 2024 (234 products)**. The last 12 months saw **1,347 restocks vs. 2,476** the year before, a **46% drop**. |
| 8. | **Germany** holds the most stock (276,598 units, 11%) and **France** the least. Stock is spread fairly evenly across all 10 countries. |
| 9. | **Aisle 02** is the busiest aisle (280 products). 989 of 1,000 shelf slots are used, and three shelves tie as fullest with 13 products each. |


---

## Report pages

Each page answers one question, with a navigation menu, shared filters (category and country), and round buttons for **How to use**, **About data** and **Reset**.

### 1. Inventory Overview: *Where are we?*
Total stock, inventory value, stock-level mix, and a check of whether the status flag can be trusted.

<img width="775" height="431" alt="Inventory Overview (Page-1)" src="https://github.com/user-attachments/assets/cbcc6b0e-6274-4d23-8f26-0bacdaee4cfb" />


### 2. Reorder Action: *What needs action?*
A scatter of stock vs. reorder point (products in the red zone need ordering), units to order by supplier, and a full reorder list sorted by order size. Amber rows highlight products the old flag marked *In Stock*.

<img width="778" height="434" alt="Reorder Action (Page-2)" src="https://github.com/user-attachments/assets/8d28eeee-ca54-4d8d-a74c-6ab6d784fe48" />


### 3. Suppliers & Restocking: *Who is slow, and when do we restock?*
The 15 slowest suppliers against the average, a turnover index by category, the restock trend over time, and a year × month seasonality heatmap.

<img width="776" height="434" alt="Suppliers   Restocking (Page-3)" src="https://github.com/user-attachments/assets/9c099975-f719-4b57-801c-0ead314d33d2" />


### 4. Warehouse & Geography: *Where is the stock?*
Stock by country, the top 3 countries in each category (heatmap matrix), and products stored by aisle, with drill-down to the 50 shelves in each aisle.

<img width="779" height="436" alt="Warehouse   Geography (Page-4)" src="https://github.com/user-attachments/assets/be641fe4-8f64-4040-bb44-ca87ef835138" />


### Built-in guidance
Every page has a **How to use** tour that spotlights each visual with numbered tips, and an **About data** panel that lists the assumptions and data quality checks.

<img width="776" height="435" alt="How to use tour (Screenshot)" src="https://github.com/user-attachments/assets/140480cb-6b0d-405d-ac81-87d56ba9979a" />


---

## Data model

The source is one flat table with 17 columns. I split it into a **star schema** with one fact table and six dimensions. All relationships are many-to-one with single-direction filtering.

```mermaid
erDiagram
    Fact_Inventory }o--|| Dim_Product : "Product Key"
    Fact_Inventory }o--|| Dim_Supplier : "Supplier Key"
    Fact_Inventory }o--|| Dim_Location : "Location Key"
    Fact_Inventory }o--|| Dim_Country : "Country Key"
    Fact_Inventory }o--|| Dim_StockLevel : "Stock Level Key"
    Fact_Inventory }o--|| Dim_Date : "Last_Restock_Date (active)"
    Fact_Inventory }o..|| Dim_Date : "Entry_Date (inactive)"
```

| Table | Type | Contents |
|---|---|---|
| `Fact_Inventory` | Periodic snapshot fact | One row per product: stock, reorder point, MOQ, lead time, dates, original status, recalculated status |
| `Dim_Product` | Dimension | Product name, category, unit price |
| `Dim_Supplier` | Dimension | Supplier ID |
| `Dim_Location` | Dimension | Aisle → Shelf hierarchy (20 aisles × 50 shelves) |
| `Dim_Country` | Dimension | 10 countries |
| `Dim_StockLevel` | Dimension | Low / Medium / High, with a sort column |
| `Dim_Date` | DAX calendar | Role-playing date: active on restock date, inactive on entry date (used via `USERELATIONSHIP`) |
| `Measures_Table` | Measures only | Measures in 6 display folders |

<img width="880" height="383" alt="Data Model (Inventory Report)" src="https://github.com/user-attachments/assets/59bd872a-a0f2-4336-9885-4d3e18a1558b" />

---

## Power Query (ETL)

- One **staging query** (load disabled) imports and types the raw table. Every dimension references it, so the source is read once.
- Each dimension gets an **integer surrogate key**, and the fact table swaps text columns for those keys.
- Three new fact columns:
  - `Calculated_Status`: *Healthy*, *Below Reorder* or *Out of Stock*, based on quantity vs. reorder point
  - `Status_Flag_Check`: whether the original flag matches the recalculated status
  - `Units_To_Reorder`: `MAX(reorder point − stock, minimum order qty)` for products below their reorder point
- Data quality checks: 0 blanks, 0 duplicate product IDs, 0 restock dates before entry dates.

---

## DAX highlights

The model has measures in display folders: Base, one folder per page, and Formatting & Titles.

**Hidden risk: products below reorder that the old flag still calls *In Stock***
```dax
Hidden Risk =
CALCULATE ( [Products Below Reorder], Fact_Inventory[Status] = "In Stock" )
```

**Reorder cost: units to order × unit price from the product dimension**
```dax
Reorder Cost =
SUMX ( Fact_Inventory, Fact_Inventory[Units_To_Reorder] * RELATED ( Dim_Product[Unit_Price] ) )
```

**Rolling 12 months anchored to the snapshot date**
```dax
Restocks Last 12M =
VAR _End = [Snapshot Date]
RETURN CALCULATE ( [Products Restocked], DATESINPERIOD ( Dim_Date[Date], _End, -12, MONTH ) )
```

**Dynamic titles that state the insight, not just the chart name**
```dax
Title Stock by Category =
[Top Category by Stock] & " holds the most stock: "
    & FORMAT ( MAXX ( VALUES ( Dim_Product[Category] ), [Total Stock] ), "#,0" ) & " units"
```

---

## Design and UX

- **Custom theme JSON**: dark teal, navigation panel, coral for risk, amber for warnings
- **Background images** designed outside Power BI for clean card layouts, with visuals placed on a fixed grid
- **KPI cards**: a headline number, two supporting facts and a small chart per card
- **Highlight, don't decorate**: colour measures make only the most important bar dark teal and the rest grey, so the eye goes straight to the answer
- **Dynamic titles and subtitles** that update with filters and state the takeaway
- **Bookmarks** for page navigation, Reset, the About panel and the How to use tour

---

## Assumptions

- Prices are assumed to be in euros (€).
- Status is recalculated from quantity vs. reorder point instead of taken from the original flag.

---
---

Email: momnabutt61@gmail.com  LinkedIn: https://www.linkedin.com/in/momna-butt-power-bi-developer/
