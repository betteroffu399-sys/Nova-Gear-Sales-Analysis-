# Nova Gear Online Sales Analysis (2021–2025)

## 📌 Overview
Nova Gear is an online consumer electronics retailer operating across eight international markets: the United States, Canada, Germany, France, Australia, China, Nigeria, and Kenya. Management requested an analysis of five years of sales data (2021–2025) to determine how the business evolved, understand customer behavior across markets, and identify areas of revenue leakage.

The project involved data cleaning, exploratory analysis, pivot table modeling, dashboard development, and business insight generation on 9,849 valid orders (out of 10,000 exported transactions).

## 🎯 Business Questions
1. What changed? — Did revenue grow or decline over time, and where?
2. Who are our customers? — Do customers behave as one global market, or as distinct regional markets?
3. Where are we losing money? — Which countries, categories, and order statuses drive revenue loss?

## 🛠️ Tools & Skills Used
- Google Sheets — data cleaning, pivot tables, dashboard building
- SQL — querying and validation (practiced via sqliteonline.com)
- PowerPoint — stakeholder-ready presentation of findings
- Data Analysis — trend analysis, comparative analysis, revenue-loss/Pareto analysis, chart selection

## 📊 Dataset
- 10,000 exported transactions → 9,849 valid orders after cleaning
- 8 countries, 6 product categories (Computing, Phones & Tablets, Audio, Smart Home, Wearables, Accessories)
- Fields: Order ID, Order Date, Customer Name, Country, City, Product Category, Product Name, Unit Price, Quantity, Device Type, Payment Method, Order Status

### Data Cleaning
Raw data had dates and prices stored as text, inconsistent formatting, blank payment-method values, and extra spaces in text fields. Cleaning steps included date standardization, price conversion to numeric, text standardization (TRIM, PROPER, SUBSTITUTE), and documenting (not assuming) missing values. Three calculated fields were added: Revenue (Unit Price × Quantity), Year, and Month.

## 📁 What's in This Repository
| File | Description |
|------|--------------|
| https://docs.google.com/spreadsheets/d/1qN5bn79dsqmX_81aTr6pyy_CCU1GOwnacoVUZ8u0TAw/edit?usp=drive_link | Full dataset, pivot tables, and dashboard |
| https://docs.google.com/presentation/d/1x_X1MJyrzaIURXMz7ymdu2jW_2Op4msf7KoKdliKM4o/edit?usp=drive_link | 12-slide stakeholder presentation of findings |
| https://docs.google.com/document/d/1WNAgILny8TGxfVBRyXdXq_J3g7u5xR8OiLwc3dlUJVo/edit?usp=drive_link | Full written report — methodology, findings, and recommendations |

## 🔍 Key Findings
- Overall growth: Total revenue grew ~117%, from $687,748 (2021) to $1,491,986 (2025). The biggest single-year jump was 2022→2023 (+$251,755, +32%).
- Top market: The United States generated the highest revenue (~$1.50M, ~29% of total).
- Volume vs. value: China had the second-highest revenue ($669,211) but the lowest average order value ($369) — high volume, lower spend per order. France had the highest average order value ($643).
- Fulfillment: Completed orders made up ~93% of total revenue.
- Revenue loss: Total loss from cancellations/refunds was ~$365,898 (7.1% of revenue). Computing products alone accounted for over $150,000 of that loss, and the US accounted for $110,270 (30.1% of total loss). Computing + Phones & Tablets together drove ~80% of all revenue loss — but also generated 81% of total company revenue, making them the most strategically important categories.
- Payments: Card was the dominant global payment method (3,870 orders), but China relied entirely on Alipay and WeChat Pay with zero card usage — a clear signal that a single global payment strategy doesn't fit every market.
- Market trends: Germany was the only declining market (revenue fell from $135,097 in 2021 to $75,080 in 2025). Nigeria was the fastest-growing market, up ~528% over the same period.

## 📈 Dashboard
A one-page executive dashboard built for a sales-director audience, including KPI cards (Total Revenue: $5,169,243 · Total Orders: 9,849 · Average Order Value: $524.85 · Revenue Loss: $365,898) and visualizations for annual revenue trend, revenue by order status, market performance, payment method analysis, and revenue-loss Pareto analysis.

## 💡 Business Recommendations
1. Prioritize loss-reduction in Computing and Phones & Tablets — they drive most of the revenue loss.
2. Investigate refund/cancellation drivers in the US, which accounts for ~30% of total revenue loss.
3. Continue investing in high-growth markets like Nigeria and Kenya.
4. Build country-specific payment strategies instead of one global model.
5. Review and address the causes of Germany's decline.

## 🤖 AI Usage
AI was used as an analytical assistant for data cleaning suggestions, chart selection, dashboard design, and interpreting results. All recommendations were verified before implementation — some (like dashboard slicers) needed manual testing and adjustment. This reinforced how AI can boost analyst productivity while still requiring human judgment and business understanding.

---
This project reflects my transition from Virtual Assistant work into Data Analytics. Connect with me on LinkedIn [www.linkedin.com/in/better-offu-877308371]
