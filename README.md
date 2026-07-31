# Cosmetic Pop-Up Sales Analytics Dashboard

## 📌 Table of Contents
- [Overview](#-overview)
- [Dataset](#-dataset)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Related Documents](#-related-documents)
- [Key Insights](#-key-insights)
- [Operational Recommendations](#-operational-recommendations)
- [Tech Stack](#-tech-stack)
- [Contributors](#-contributors)

## 📖 Overview
This project analyzes and predicts foot traffic at luxury cosmetics pop-up events, combining a machine learning forecasting model with a Power BI business intelligence dashboard. The goal is to help brand operators identify which pop-up formats, regions, and product strategies drive the strongest results, and to forecast average daily footfall for future events.

## 📐 Dataset
**Source:** *Luxury Beauty Cosmetics Pop-Up Events KPI 2025* (Pratyush Puri, Kaggle)

**Size:** 2,133 records spanning February 18, 2024 to August 11, 2025, capturing per-product performance across pop-up events worldwide.

## 📈 Power BI Dashboard
*This section covers my primary contribution to the project — designing and building the full Power BI dashboard system.*

The dashboard follows an **"Overview to Detail"** analysis principle across 3 pages, with a shared navigation and filter panel (year/month slicers) and a top-level KPI card row (Units Sold, Average Sell-Through %, Revenue, Avg Daily Footfall, Events) that supports automatic month-over-month comparison.

### Tab 1 — Overview Insights

<img width="1413" height="792" alt="image" src="https://github.com/user-attachments/assets/66354651-db07-485d-8fc3-b56b36e9544b" />


- **Revenue & Holiday Trend (combo chart):** Revenue stayed consistently above $20M/month, peaking at ~$30M in June 2024.
- **Event Type Breakdown (donut charts):** Revenue and sell-through were spread fairly evenly across all 5 pop-up formats (Mall Kiosk, Flash Event, Shop-in-Shop, Standalone, Mobile Pop-Up Truck — each ~20% share).
- **Peak Period Comparison (June 2024 vs. June 2025):** June 2024 hit peak revenue (~$30M) on strong holiday timing; June 2025 saw lower revenue (~$15M) after cutting 50% of underperforming events, but operational quality improved — sell-through reached 77% and daily footfall rose 5–10%.
- **Top Events Table:** Leading events like `POP101454` (Mall Kiosk – Sisley-Paris) reached a 93.57% sell-through rate and over $1.7M in revenue.

### Tab 2 — Brand Insights

<img width="1412" height="797" alt="image" src="https://github.com/user-attachments/assets/499a9036-ecce-43b6-88ed-f49168490c96" />

Deep dive into major cosmetics brands (Chanel, Dior, Armani Beauty, Clé de Peau Beauté, MAC, YSL Beauty, Estée Lauder, and others) by region and operating model.

- **Revenue by Region:** Europe led globally (~$90M), followed by Latin America (~$85M) and the Middle East (~$75M); North America and Asia-Pacific held steady (~$72–73M). The U.S. was the strongest single market at over $50M.
- **Lease Length vs. Sell-Through:** Mobile Pop-Up Truck and Mall Kiosk performed best with short durations (<47 days) and sell-through above 75%. Standalone Pop-Up was a concern — long duration paired with low sell-through.
- **Footfall vs. Units Sold (Conversion Quality):** Mall Kiosk converted foot traffic into sales exceptionally well despite average footfall; High-Street drew the most visitors but converted poorly, suggesting it's better suited for brand awareness than direct sales.
- **Brand Case Studies:** Armani Beauty maximized short Flash Events into a top-2 sell-through rate through scarcity dynamics; Clé de Peau Beauté drew the highest Shop-in-Shop foot traffic but converted it worst, while its Mobile Pop-Up Truck sold out quickly.

### Tab 3 — Product Insights

<img width="1416" height="798" alt="image" src="https://github.com/user-attachments/assets/309cb803-f116-4793-af29-41c1ab07cfa7" />


- **Top Product Categories:** Fragrance and premium serums were the strongest revenue drivers — Rare Beauty Noir Fragrance led the entire dataset at ~$2.95M, followed by flagship products from Hourglass and Tom Ford.
- **Price vs. Units Sold vs. Revenue:** The $50–$150 range had the highest sales density (often 10,000+ units), driving stable cash flow. The $200–$400 range sold fewer units but generated strong revenue per unit, especially at Flash Events. Products priced above $300 showed very low unit sales — a clear overstock/dead-inventory risk.
- **Average Price vs. Revenue Trend:** In mid-2025, revenue dropped sharply whenever average prices were pushed too high — a signal that pricing needs to stay within what pop-up shoppers are willing to pay in a short-term setting.

## 📄 Related Documents
- Full Dashboard (PDF export, viewable without a Power BI account): [power_bi_analysis.pdf](power_bi_analysis.pdf)
- Editable Power BI file (requires Power BI Desktop): [power_bi_analysis.pbix](power_bi_analysis.pbix)

## 🔍 Key Insights
- Short-duration, high-frequency formats (Mall Kiosk, Mobile Pop-Up Truck) consistently outperform long-duration formats (Standalone) on sell-through.
- High footfall doesn't guarantee high conversion — High-Street pop-ups are a branding tool, not a sales driver.
- The $50–$150 price band is the true revenue engine of the business; ultra-premium SKUs above $300 tend to sit unsold.
- Cutting event volume in favor of quality (June 2025) improved operational efficiency even as raw revenue dropped.

## 💡 Operational Recommendations
**Pop-up format strategy:** Prioritize Mall Kiosk and Mobile Pop-Up Truck; keep event duration under 47 days to protect sell-through above 75%; restructure or discontinue Standalone pop-ups; reposition High-Street pop-ups as brand-awareness plays rather than sales channels.

**Product & inventory strategy:** Double down on the $50–$150 core price band alongside flagship Fragrance/Serum lines; audit and reduce slow-moving SKUs priced above $300 to free up cash flow.

## 🛠 Tech Stack
* **Business Intelligence & Visualization:** Microsoft Power BI
