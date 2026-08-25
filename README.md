# 🛒 BlinkIT Grocery Sales — Power BI Analysis

Interactive Power BI dashboard analyzing BlinkIT's grocery sales data across outlets, item categories, and city tiers to uncover trends in sales performance, item visibility, and outlet efficiency.

## 📊 Project Overview

This project explores grocery sales data from BlinkIT outlets across India using Power BI, connecting item-level, outlet-level, and location-level data into a single data model to answer questions like:

- Which item categories and outlet types drive the most sales?
- How does outlet size, establishment year, and location tier impact performance?
- What's the relationship between item visibility, weight, and sales?
- How are outlets distributed across city tiers (Tier 1 / 2 / 3)?

## 🗂️ Data Model

The report is built on a star-schema style model covering:

- **Sales Fact Data** — item-level sales, visibility, weight, and rating per outlet
- **Item Details** — item category and fat content lookups
- **Outlet Details** — establishment year, size, and outlet type
- **Location Details** — city and location tier (Tier 1 / Tier 2 / Tier 3) mapping

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, dashboard design
- **Power Query** — data cleaning and transformation

## 📁 Repository Structure

```
blinkit-grocery-analysis/
│
├── Blinkit_Grocery_Data_Power_Bi_Project.pbix   # Main Power BI report
└── README.md
```

## 🚀 How to Use

1. Clone this repository:
   ```bash
   git clone https:(https://github.com/vaishnavi19-coder/BlinkIT_Grocery_Data_Power_BI_project)
   ```
2. Open `"D:\innomatics lab\Power Bi\Power BI Project\Blinkit_Grocery_Data_Power_Bi_Project.pbix"` in **Power BI Desktop**.
3. Explore the report pages and interact with the slicers and visuals.

## 📈 Key Insights

- **Fruits & Vegetables and Snack Foods** are the top-selling item categories, together contributing over ₹3.5 lakh in sales — nearly 30% of total revenue.
- **Supermarket Type1** outlets dominate sales, generating ₹7.87 lakh (~66% of total sales) — far ahead of Grocery Stores and other supermarket types.
- **Medium-sized outlets** outperform Small and High-size outlets in total sales, suggesting a "sweet spot" in store footprint for revenue generation.
- **Tier 3 cities** lead in total sales (₹4.72 lakh), followed closely by Tier 2 and Tier 1 — indicating strong grocery demand beyond metro cities.
- Outlets established in **2018** recorded the highest sales among all establishment years, hinting at strong performance from newer store formats.
- **Item visibility shows little to no positive impact on sales** — average sales for low-visibility items (₹139.5) were actually slightly higher than high-visibility items (₹136.1), suggesting shelf placement alone doesn't drive purchases.


## 📬 Contact

Feel free to reach out if you have questions or suggestions about this project.

---
⭐ If you found this project useful, consider giving it a star!
