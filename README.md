# 👟 Adidas Sales Analytics Dashboard

<p align="center">
  <img src="Adidas_dashboard.png" alt="Adidas Sales Dashboard" width="100%"/>
</p>

---

## 🗂️ Project Overview

This project presents an **interactive sales analytics dashboard** for **Adidas**, built using **Google Looker Studio / Power BI** on US retail transaction data covering **January 2020 – December 2021**. The dataset contains **9,648 records** across **50 US states**, **6 product lines**, **6 retailers**, and **3 sales methods**.

---

## 📁 Dataset Description

**File:** `Adidas.xlsx`

| Column | Description |
|---|---|
| `Retailer` | Retail partner: Foot Locker, Walmart, Sports Direct, West Gear, Kohl's, Amazon |
| `RetailerID` | Unique retailer identifier |
| `InvoiceDate` | Date of the transaction (2020–2021) |
| `Region` | US Region: West, Northeast, South, Southeast, Midwest |
| `State` | US State (all 50 states) |
| `City` | City where the sale occurred |
| `Product` | Product sold (6 product lines) |
| `PriceperUnit` | Selling price per unit ($) |
| `UnitsSold` | Number of units sold |
| `TotalSales` | Total sales revenue ($) |
| `OperatingProfit` | Operating profit ($) |
| `OperatingMargin` | Operating margin (%) |
| `SalesMethod` | Channel: In-store, Outlet, Online |

---

## ❓ Questions Solved / Business Problems Addressed

### 📌 KPI & Summary Metrics
1. **What is the total sales revenue generated across all products and regions?**
   > 💡 *Total Sales = $899.7M*

2. **How many total units were sold?**
   > 💡 *Units Sold = 2.5M*

3. **What is the total operating profit?**
   > 💡 *Operating Profit = $332.0M*

4. **What is the overall operating margin?**
   > 💡 *Operating Margin = 4.08K (avg ~42.3%)*

5. **What is the total number of records in the dataset?**
   > 💡 *Record Count = 9.6K*

---

### 📌 Product Analysis
6. **Which product generates the highest total sales revenue?**
   > 💡 *Men's Street Footwear leads at $208.6M (593.3K units)*

7. **Which product generates the highest unit volume?**
   > 💡 *Men's Street Footwear with 593.3K units sold*

8. **How do all 6 product lines rank by Units Sold and Total Sales?**

   | Rank | Product | Units Sold | Total Sales |
   |---|---|---|---|
   | 1 | Men's Street Footwear | 593.3K | $208.6M |
   | 2 | Women's Apparel | 433.8K | $179.0M |
   | 3 | Men's Athletic Footwear | 435.5K | $153.7M |
   | 4 | Women's Street Footwear | 392.3K | $128.0M |
   | 5 | Men's Apparel | 306.7K | $123.7M |
   | 6 | Women's Athletic Footwear | 317.2K | $106.6M |

---

### 📌 Regional & Geographic Analysis
9. **Which US region contributes the most to total sales?**
   > 💡 *West region leads at $269.9M (100% index), followed by Northeast at $186.1M (72.97%)*

10. **How do all 5 regions compare in terms of sales performance?**

    | Region | Total Sales | Index |
    |---|---|---|
    | West | $269.9M | 100% |
    | Northeast | $186.1M | 72.97% |
    | South | $144.7M | 71.66% |
    | Southeast | $163.2M | 59.24% |
    | Midwest | $135.8M | 56.96% |

11. **Which cities drive the most sales revenue?**
    > Visualized via **Total Sales by City** bar chart — Portland, Charleston, New York, Houston, San Francisco, Los Angeles, Dallas are top performers

12. **What is the geographic distribution of sales across the US?**
    > Shown on an **interactive Google Map** with city-level markers

---

### 📌 Retailer Analysis
13. **Which retail partner generates the most revenue for Adidas?**
    > 💡 *West Gear leads at $243.0M, followed by Foot Locker at $219.9M*

14. **How do all 6 retailers rank by total sales?**

    | Retailer | Total Sales |
    |---|---|
    | West Gear | $243.0M |
    | Foot Locker | $219.9M |
    | Sports Direct | $182.5M |
    | Kohl's | $102.1M |
    | Amazon | $77.7M |
    | Walmart | $74.6M |

---

### 📌 Sales Channel Analysis
15. **Which sales method (channel) contributes the most to revenue?**
    > 💡 *In-store leads at $356.4M, followed by Outlet at $295.6M and Online at $247.7M*

16. **Is online sales a significant channel compared to physical retail?**
    > Online accounts for ~27.5% of total sales — meaningful but trailing In-store and Outlet

---

### 📌 Interactive Filtering
17. **How does performance change when filtered by a specific Product?**
    > Interactive **Product filter** dynamically updates all KPIs and charts

18. **How does performance change when filtered by a specific City?**
    > Interactive **City filter** (two dropdowns) for city-level drill-down

19. **How does performance change when filtered by Region?**
    > Interactive **Region filter** updates all visuals for region-level analysis

---

## 📊 Dashboard Visuals

| Visual | Type | Insight |
|---|---|---|
| Operating Profit / Units Sold / Operating Margin / Total Sales | KPI Cards | High-level performance summary |
| Record Count | Gauge Chart | Total record volume |
| Total Sales by City | Bar Chart | City-wise revenue comparison |
| Region Sales Funnel | Funnel Chart | Region performance indexed to West (100%) |
| Product × UnitsSold × TotalSales | Table | Product ranking by volume and revenue |
| Geographic Map | Google Map | City-level sales distribution across the US |

---

## 🛠️ Tools Used

- **Google Looker Studio / Power BI** — Dashboard creation & visualization
- **Data Range:** January 2020 – December 2021 (9,648 transactions)
- **Regions:** 5 US Regions, 50 States
- **Products:** 6 product lines (Footwear & Apparel for Men & Women)
- **Retailers:** 6 (Foot Locker, Walmart, Sports Direct, West Gear, Kohl's, Amazon)
- **Sales Channels:** 3 (In-store, Outlet, Online)

---

## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/adidas-sales-dashboard.git
   cd adidas-sales-dashboard
   ```

2. **Open the Excel file**
   ```
   Open Adidas.xlsx in Microsoft Excel or import into Power BI / Looker Studio
   ```

3. **Explore the Dashboard**
   - Use the **Product** filter to analyze a specific product line
   - Use the **City** filter to drill into city-level performance
   - Use the **Region** filter to compare regional sales
   - All KPIs and charts update dynamically based on selections

---

## 📂 Repository Structure

```
adidas-sales-dashboard/
│
├── README.md               # Project documentation (this file)
├── Adidas.xlsx             # Raw dataset + Dashboard
└── Adidas_dashboard.png    # Dashboard screenshot
```

---

## 📈 Key Insights

- 👟 **$899.7M total revenue** with **$332M operating profit** (~37% margin)
- 🥇 **Men's Street Footwear** is the #1 product by both units and revenue
- 🌎 **West region** dominates with 100% index; Midwest is the weakest at 56.96%
- 🏪 **West Gear** is the top retail partner, nearly matching Walmart + Amazon combined
- 🛒 **In-store** remains the strongest channel at $356M vs Online at $248M
- 📅 **2-year dataset** (2020–2021) enables year-over-year trend comparison

---

## 🤝 Contributing

Feel free to fork this project, raise issues, or submit pull requests for improvements!

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
  
